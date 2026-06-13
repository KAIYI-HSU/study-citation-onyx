# Onyx Citation 完整機制深度分析

> 研究分支:`claude/research-search-citation-31L9m`
> 日期:2026-05-13
> 範圍:從檢索到的 chunk 的儲存管理、去重複、呈現格式、Prompt、優缺點,到「如何做到精準 citation 避免幻覺」的完整剖析

---

## 目錄

- [1. 檢索 context (chunk) 的儲存管理](#1-檢索-context-chunk-的儲存管理)
- [2. 去重複機制(每一層)](#2-去重複機制每一層)
- [3. LLM 回應中的 Citation 呈現格式](#3-llm-回應中的-citation-呈現格式)
- [4. 使 LLM 產出 Citation 的 Prompt 全集](#4-使-llm-產出-citation-的-prompt-全集)
- [5. 目前 Citation 機制的優缺點](#5-目前-citation-機制的優缺點)
- [6. 如何做到「精準 Citation」 — 避免遺漏與幻覺](#6-如何做到精準-citation--避免遺漏與幻覺)

---

## 1. 檢索 context (chunk) 的儲存管理

Onyx 在一次聊天對話中,從 Vespa/OpenSearch 撈出來的 chunk 走過下列幾個「容器」:

### 1.1 In-memory:檢索期間的型別鏈

```
Vespa hit (JSON)
   → InferenceChunk             # 單一 chunk
   → InferenceSection           # 同一文件相鄰 chunk 合併
   → SearchDoc                  # 給 UI 用的精簡視圖
   → SearchDocsResponse         # SearchTool 的 rich_response
   → ToolResponse               # Agent 迴圈接到的工具回傳
```

**關鍵類別**

| 類別 | 位置 | 用途 |
|---|---|---|
| `InferenceChunk` | `backend/onyx/context/search/models.py:139-218` | 含 document_id、chunk_id、score、match_highlights、metadata、doc_summary、chunk_context;`content`/`blurb`/`source_links` 等繼承自 `BaseChunk` |
| `InferenceSection` | `backend/onyx/context/search/models.py:235-242` | 包 `center_chunk + chunks[] + combined_content` |
| `SearchDoc` | 同上 244-340 | UI 視圖,含 link、updated_at、primary_owners、is_internet |
| `SearchDocsResponse` | 同上 343-360 | `search_docs[] + displayed_docs[] + citation_mapping: dict[int, str]` |
| `ToolResponse` | `backend/onyx/tools/models.py` | 同時帶 `rich_response`(給後續模組用) 和 `llm_facing_response`(給 LLM 讀的字串) |

### 1.2 SearchTool 回傳的兩種型態

`backend/onyx/tools/tool_implementations/search/search_tool.py:991-1000`:

```python
return ToolResponse(
    rich_response=SearchDocsResponse(
        search_docs=search_docs,
        citation_mapping=citation_mapping,
        displayed_docs=final_ui_docs,
    ),
    llm_facing_response=docs_str,
)
```

兩者分工:

- `rich_response`(物件):**給後端與 UI 用**。`citation_mapping: dict[int, str]` 即 `{citation_num: document_id}` 的對應表,是後續 Citation Processor 的查表來源。
- `llm_facing_response`(字串):**給 LLM 讀的**。實際是 JSON 編碼的 markdown,每個文件帶有 `"document": N` 的編號欄位,告訴模型「請引用 1、2、3...」。

### 1.3 LLM 看到的「文件清單」長相

由 `backend/onyx/tools/tool_implementations/utils.py:29-119` 的
`convert_inference_sections_to_llm_string()` 組裝:

```json
{
  "results": [
    {
      "document": 1,
      "title": "RAG 系統設計指南",
      "updated_at": "2024-05-13T10:00:00",
      "authors": ["Author Name"],
      "source_type": "file",
      "url": "https://example.com",
      "content": "文件內容片段...",
      "metadata": "{\"key\": \"value\"}"
    },
    { "document": 2, "title": "...", "content": "..." }
  ]
}
```

關鍵欄位:`"document": N` — 模型看到的「編號」就是<strong>未來</strong> citation 的 N。
這個 N 來自 `citation_start` 參數(預設 1),呼叫者可指定起始號以避免多次工具呼叫互相覆蓋(見 §2.5)。

### 1.4 Postgres 持久化:讓引用可重現

聊天結束後,以下三張表持久化結果:

| 表 | 內容 |
|---|---|
| `search_doc` | 每個被引用的文件一筆;含 `document_id`、`chunk_ind`、`semantic_id`、`link`、`blurb`、`source_type`… |
| `chat_message__search_doc` | 關聯表:把 `ChatMessage` 與其引用的 `SearchDoc` 關起來 |
| `chat_message.citations` JSONB | **`{citation_num: search_doc_id}` 對應表** — 重新整理頁面後也能還原 [1] 對應哪一份文件 |

這代表:**Onyx 的引用是可重現的**。即使原始連接器同步資料變更,過去答案中 [1] 仍指向當時擷取到的 `SearchDoc` 列(內容已快照)。

### 1.5 Redis 與快取

**沒有**對 chunk 做 per-session Redis 快取。`backend/onyx/redis/` 與 `backend/onyx/cache/`
僅服務連接器狀態、權限、索引進度等。chunk 的生命週期僅活在
單次 `SearchTool.run()` 的 stack 上,結束即釋放;之後唯一的持久化是上述 Postgres 表。

唯一例外:**Query Embedding Cache**(`backend/onyx/context/search/utils.py`),由
`QUERY_EMBEDDING_CACHE_ENABLED` 控制,以 `query + model_id` 為 key 將 query 向量
快取於 Redis,TTL 由 `QUERY_EMBEDDING_CACHE_TTL_S` 決定。

### 1.6 跨多次工具呼叫的 citation_mapping 維護

在一次回合裡,LLM 可能<strong>多次</strong>呼叫 search 工具(或同時呼叫 search + web_search + open_url)。每一次工具回傳後,`backend/onyx/chat/citation_utils.py:10-53` 的
`update_citation_processor_from_tool_response()` 都會呼叫 processor 上的:

```python
self.citation_to_doc.update(non_duplicate_mapping)
```

— 即<strong>累積式合併</strong>到同一個 `DynamicCitationProcessor` 實例上。每次新工具回傳的 `citation_mapping` 都加入 processor,所以同一個回合內所有 [N] 共用同一個對應表。

**避免號碼撞號的關鍵**:`search_tool.py:976` 的 `convert_inference_sections_to_llm_string()` 接受 `citation_start` 參數;呼叫方傳入 `override_kwargs.starting_citation_num` 來確保第二次以後的工具呼叫從現有最高號 +1 開始編號(不會把第一次的 [1] 蓋掉)。

---

## 2. 去重複機制(每一層)

Onyx 在 chunk → citation 路徑上,共有<strong>六層</strong>不同維度的去重複,合起來才能避免使用者看到「同一文件被引用十次」的爆量畫面。

### 2.1 第 1 層:檢索結果合併

`backend/onyx/context/search/retrieval/search_runner.py:32-53` 的
`combine_retrieval_results()`:

```python
def combine_retrieval_results(chunk_sets):
    all_chunks = [c for cs in chunk_sets for c in cs]
    unique_chunks: dict[tuple[str, int], InferenceChunk] = {}
    for chunk in all_chunks:
        key = (chunk.document_id, chunk.chunk_id)
        if key not in unique_chunks:
            unique_chunks[key] = chunk
            continue
        if (unique_chunks[key].score or 0) < (chunk.score or 0):
            unique_chunks[key] = chunk
    return sorted(unique_chunks.values(),
                  key=lambda x: x.score or 0, reverse=True)
```

- **Key**:`(document_id, chunk_id)`
- **規則**:同一 chunk 重複出現時,**保留最高分**那一份。

### 2.2 第 2 層:跨查詢 Weighted RRF

`backend/onyx/tools/tool_implementations/search/search_utils.py:28-111`
的 `weighted_reciprocal_rank_fusion()`:

```python
rrf_scores: dict[str, float] = defaultdict(float)
for source_idx, (result_list, weight) in enumerate(zip(ranked_results, weights)):
    for rank, item in enumerate(result_list, start=1):
        item_id = id_extractor(item)
        rrf_scores[item_id] += weight / (k + rank)
```

- **Key**:`f"{chunk.document_id}_{chunk.chunk_id}"`(search_tool.py:823)
- **規則**:不是淘汰,而是**累積分數** — 同一 chunk 在多個查詢(semantic / keyword / 改寫)裡出現,各自 `weight / (k + rank)` 全加上;k=60。最後依累積分排序。

### 2.3 第 3 層:相鄰 chunk 合併為 Section

`backend/onyx/context/search/pipeline.py:151-265` 的 `merge_individual_chunks()`:

```python
for i in range(1, len(doc_chunk_list)):
    prev_chunk = doc_chunk_list[i - 1]
    curr_chunk = doc_chunk_list[i]
    if curr_chunk.chunk_id == prev_chunk.chunk_id + 1:
        current_section_chunks.append(curr_chunk)
    else:
        # 結束目前 section,開新的
```

- **Key**:同一 `document_id` 內連號的 `chunk_id`
- **規則**:連號 chunk 合併為單一 `InferenceSection`,`combined_content` 是接起來的長文字。讓 LLM 看到的是「一段話」而非「分裂的小片段」。

### 2.4 第 4 層:擴展後的 Section 重疊合併

`backend/onyx/tools/tool_implementations/search/search_utils.py:208-348` 的 `merge_overlapping_sections()`:

```python
is_adjacent = (min_current == max_merged + 1) or (min_merged == max_current + 1)
is_overlapping = bool(merged_chunk_ids & current_chunk_ids)
if is_adjacent or is_overlapping:
    current_merged_chunks.update(current_section_chunks)
```

- **Key**:同文件內 chunk_id 的<strong>區間</strong>
- **規則**:LLM 篩選後,Onyx 還會用 `expand_section_with_context()` 擴展鄰近 chunk,擴展完很容易產生「Section A 含 chunks 5-7,Section B 含 chunks 7-9」的重疊。這一層把它們合併成 5-9 一段,避免同段文字餵給 LLM 兩遍。

### 2.5 第 5 層:Citation Processor 內的「近期重複壓制」

`backend/onyx/chat/citation_processor.py:486-510`:

```python
# 不論模式,都記錄 seen_citations(供日後查詢)
self.seen_citations[num] = search_doc

if self.citation_mode != CitationMode.HYPERLINK:
    continue

formatted_citation_parts.append(f"[[{num}]]({link})")

# 短時間內同一文件已引用過 → 仍輸出文字,但不再發 CitationInfo
if doc_id in self.recent_cited_documents:
    continue
self.recent_cited_documents.add(doc_id)

if doc_id not in self.cited_document_ids:
    self.cited_document_ids.add(doc_id)
    self.cited_documents_in_order.append(search_doc)
    citation_info_list.append(CitationInfo(citation_number=num, document_id=doc_id))
```

關鍵窗口邏輯(line 349-350):

```python
if self.non_citation_count > 5:
    self.recent_cited_documents.clear()
```

- **Key**:`document_id`
- **規則**:
  - `seen_citations`:**永遠**記錄(供 UI 側邊欄列出整體引用清單)。
  - `recent_cited_documents`:**5 個非 citation 字元的滑動窗口** — 同一文件連續被引用時不會重複丟 `CitationInfo` 封包(降低前端壓力);但 `[[N]](url)` 文字仍會渲染。
  - `cited_document_ids`:整輪中**每個文件最多一次** `CitationInfo`。

### 2.6 第 6 層:多次工具呼叫的合併策略

`backend/onyx/chat/citation_processor.py:221-234` 的 `update_citation_mapping()`:

```python
if update_duplicate_keys:
    self.citation_to_doc.update(citation_mapping)
else:
    duplicate_keys = set(citation_mapping.keys()) & set(self.citation_to_doc.keys())
    non_duplicate_mapping = {
        k: v for k, v in citation_mapping.items() if k not in duplicate_keys
    }
    self.citation_to_doc.update(non_duplicate_mapping)
```

**重要觀察**:

- 若兩次 search call 都回傳 `document_X`,因為 `citation_start` 已偏移,**它會獲得兩個不同的編號** (例如 [1] 與 [3]),Onyx <strong>不</strong>會把它們自動合併成同一號。
- 但因為第 5 層的 `recent_cited_documents` 視窗,使用者畫面上不會看到爆量重複的封包;若 LLM 真的同時引用 [1] 與 [3] 指向同一文件,**仍會渲染為兩個 badge**。

### 2.7 六層去重複總覽

| 層 | 觸發時機 | Key | 規則 | 檔案 |
|---|---|---|---|---|
| 1 | 多查詢結果合併 | `(doc_id, chunk_id)` | 留最高分 | search_runner.py:32-53 |
| 2 | Weighted RRF | `doc_id_chunk_id` | 累加分 | search_utils.py:28-111 |
| 3 | Section 合併 | doc_id + 連號 chunk_id | 連號者連起來 | pipeline.py:151-265 |
| 4 | Section 重疊合併 | chunk_id 區間 | 鄰接/重疊者併集 | search_utils.py:208-348 |
| 5 | Citation 串流 | `document_id` 滑窗 | 5 字內不重發封包 | citation_processor.py:414-519 |
| 6 | 多工具呼叫 | citation 編號 | 編號分離、`recent` 抑制封包 | citation_processor.py:221-234 |

---

## 3. LLM 回應中的 Citation 呈現格式

### 3.1 LLM 原始輸出(模型實際吐出的 token)

模型被訓練成輸出 ASCII 方括號內聯引用:

| 形式 | 範例 |
|---|---|
| 單一 | `[1]` |
| 多個逗號分隔 | `[1, 2, 3]` |
| 雙括號(部分模型偏好) | `[[1]]` |
| 全形(極少數情況) | `【1】`、`［1］` |

### 3.2 偵測 Regex

`backend/onyx/chat/citation_processor.py:199-201`:

```python
self.citation_pattern = re.compile(
    r"([\[【［]{2}\d+[\]】］]{2})|([\[【［]\d+(?:, ?\d+)*[\]】］])"
)
```

兩個 group:
- Group 1:`[[1]]`、`【【1】】` 雙括號形式
- Group 2:`[1]`、`[1, 2, 3]`、`【1】` 單括號(可含逗號分隔)

### 3.3 Citation Processor 改寫後的「線上格式」

`citation_processor.py:494`:

```python
formatted_citation_parts.append(f"[[{num}]]({link})")
```

實際 wire format(HYPERLINK 模式):

```
[[1]](https://example.com/doc-a)
```

若文件無連結:

```
[[1]]()
```

### 3.4 串流封包協定

`backend/onyx/server/query_and_chat/streaming_models.py:137-144`:

```python
class CitationInfo(BaseObj):
    type: Literal["citation_info"] = StreamingType.CITATION_INFO.value
    citation_number: int   # LLM 寫的編號
    document_id: str       # 對應的 SearchDoc.document_id
```

**關鍵時序**(`citation_processor.py:358-370`):

```python
if self.citation_mode == CitationMode.HYPERLINK:
    # 先送 metadata
    for citation in citation_info_list:
        yield citation
    # 再送可顯示文字
    if citation_text:
        yield citation_text
```

`CitationInfo` 一定<strong>先於</strong>對應的 `[[N]](url)` 文字 token 送達,讓前端能先準備 tooltip 資料、再渲染 badge,避免閃爍。

### 3.5 前端顯示樣式

`web/src/app/app/message/MemoizedTextComponents.tsx:48-49`:

```typescript
const match = value.match(/\[(D|Q)?(\d+)\]/);
```

`(D|Q)?` 表示:除了純數字 `[1]` 外,也接受 `[D1]`(文件)、`[Q1]`(子問題,deep research 用)兩種前綴 — 這是 deep research 多輪研究的延伸用法。

`web/src/components/search/results/Citation.tsx` 將其渲染為:

- 一個小型 **SourceTag chip**,內含截斷的標題或來源名稱(`MAX_CITATION_TEXT_LENGTH = 40`)
- Hover → Radix Tooltip 顯示 `CompactDocumentCard`(完整標題、blurb、metadata)
- Click → 在側欄打開文件
- **若 metadata 還沒到達**(資料尚未串流完),整個引用<strong>暫時隱藏</strong>,避免顯示破碎的 `[[1]](url)` 原始字串

### 3.6 同一格式統一所有來源

不論文件來源是:
- 內部連接器(Slack、Confluence…)
- Slack 聯邦搜尋(`source_type=SLACK`)
- Web Search(`source_type=WEB, is_internet=True`)
- 使用者專案檔(`source_type=FILE`)

**全部走相同的 `[N]` 數字編號協定**。`is_internet`、`source_type` 是 metadata,不會影響 citation 格式 — UI 透過 `getDisplayNameForSource()` 決定 badge 的視覺(網路圖示、檔案圖示等)。

---

## 4. 使 LLM 產出 Citation 的 Prompt 全集

### 4.1 四個核心字串(`backend/onyx/prompts/chat_prompts.py`)

#### REQUIRE_CITATION_GUIDANCE(lines 40-44)
```
CRITICAL: If referencing knowledge from searches, cite relevant statements INLINE
using the format [1], [2], [3], etc. to reference the "document" field.
DO NOT provide any links following the citations. Cite inline as opposed to
leaving all citations until the very end of the response.
```

#### CITATION_REMINDER(lines 48-50)
```
Remember to provide inline citations in the format [1], [2], [3], etc. based on
the "document" field of the documents.
```

#### LAST_CYCLE_CITATION_REMINDER(lines 52-54)
```
You are on your last cycle and no longer have any tool calls available.
You must answer the query now to the best of your ability.
```

#### OPEN_URL_REMINDER(lines 58-63)
```
Remember that after using web_search, you are encouraged to open some pages to
get more context unless the query is completely answered by the snippets.
Open the pages that look the most promising and high quality by calling the
open_url tool with an array of URLs. Open as many as you want.

If you do have enough to answer, remember to provide INLINE citations using
the "document" field in the format [1], [2], [3], etc.
```

### 4.2 注入時機

| Prompt | 注入點 | 觸發條件 |
|---|---|---|
| `REQUIRE_CITATION_GUIDANCE` | system prompt(`prompt_utils.py:196-229` `build_system_prompt()`) | `should_cite_documents=True`,即 **search tool 已執行過** 或 **附加了專案檔** |
| `CITATION_REMINDER` | 工具回傳後的 reminder 訊息(`build_reminder_message()` line 136) | `include_citation_reminder=True` |
| `LAST_CYCLE_CITATION_REMINDER` | 同上 line 134 | `is_last_cycle=True`(達工具呼叫上限) |
| `OPEN_URL_REMINDER` | `llm_loop.py:811` | 剛跑完 `web_search` 之後 |

**機制設計亮點**:`REQUIRE_CITATION_GUIDANCE` <strong>不會</strong>在 system prompt 開頭就無條件加入;只在搜尋實際發生後注入。沒搜尋就不要求引用,避免模型對閒聊問題硬塞 `[1]`。

### 4.3 文件呈現給 LLM 的格式(再次強調)

LLM 在工具回傳訊息中看到的不是純文字,而是 JSON:

```json
{
  "results": [
    {"document": 1, "title": "...", "content": "...", ...},
    {"document": 2, "title": "...", "content": "...", ...}
  ]
}
```

Prompt 字面寫 "reference the **"document"** field" — 把 JSON 欄位名直接寫進指令,讓 LLM 能清楚把數字對應到自己腦中的 `[N]` 標記。

### 4.4 Deep Research 的差異

`backend/onyx/prompts/deep_research/research_agent.py:54-55` 終版報告生成指令:

```
Cite all sources INLINE using the format [1], [2], [3], etc. based on the
`document` field of the source.
Cite inline as opposed to leaving all citations until the very end of the response.
```

中間多個研究 agent 的迴圈本身**不**處理 citation(processor 傳 `None` 或 `KEEP_MARKERS` 模式),直到最後一次彙整才走 HYPERLINK 並用 `collapse_citations()` 重新編號為連續小號。

### 4.5 專案檔案的引用

當使用者拖入專案檔,`llm_loop.py:249-283` 的
`_build_context_file_citation_mapping()` 會:

1. 把每個檔案包成 `SearchDoc(source_type=DocumentSource.FILE)`
2. 用 `starting_citation_num` 給予編號
3. <strong>在 LLM 迴圈開始前</strong>就塞入 citation_processor

因此即使該回合不呼叫 search,模型依然會被告知 `[1]`、`[2]` 對應到哪些檔案。

---

## 5. 目前 Citation 機制的優缺點

### 5.1 優點

1. **串流期即時改寫**:在 token 串流過程中就把 `[1]` 變成 `[[1]](url)`,使用者一邊看答案一邊就能 hover 引用,UX 流暢無斷裂。
2. **完備的邊界處理**:跨 token 切斷、code block、全形括號、未對應編號等都不會讓 pipeline 崩潰(統一以 warning 記錄)。
3. **三種輸出模式**:`HYPERLINK` / `KEEP_MARKERS` / `REMOVE` 涵蓋使用者面、研究中間態、Bot 場景。
4. **多層去重複**:六層獨立去重複(§2.7),從檢索到 wire format 都有對應策略。
5. **可重現性**:`chat_message.citations` JSONB 把編號對應快照,重整網頁仍可正確還原。
6. **動態映射累積**:多次工具呼叫的編號分離與累積,讓 agent 可在同一回合內持續擴張可引用來源池。
7. **編號統一**:Slack/Web/File/內部連接器全用 `[N]` 同一協定,前端視覺再依 metadata 區分,降低模型負擔。
8. **解耦封包**:`CitationInfo` 早於文字送達,前端能無感準備 tooltip。

### 5.2 缺點與風險

1. **「文件級」而非「片段級」引用**
   `[1]` 對應整份 SearchDoc,並未指明引文到底來自其中哪段話。
   使用者點開後仍需自行掃讀文件確認 — 對長文件特別痛苦。

2. **無 grounding 驗證**
   Onyx **完全信任 LLM** 把 `[N]` 放在正確位置。若 LLM 把無關文件的編號放在某句話後面(或反過來,該引用卻沒引),系統無從察覺、無從修正。

3. **跨次工具呼叫不會合併**
   第一次回傳的 `document_X` 編 [1],第二次再回傳 `document_X` 編 [3] — 答案中可能同時出現 `[1]` 與 `[3]` 指向同一文件,使用者誤以為是不同來源。雖然 `recent_cited_documents` 抑制封包,但<strong>文字仍渲染為兩個 badge</strong>。

4. **無「強制引用」校驗**
   Prompt 用「請」「critical」等措辭,但若 LLM 因為 prompt 過長或注意力分散漏掉 `[N]`,系統無 fallback 將沒引用的句子標記/補回。

5. **長 chunk 容易混淆來源**
   `merge_overlapping_sections()` 把同文件大區段合一,LLM 看到一大段時,可能把跨段的事實全歸到同一 `[N]`,但其中其實有可進一步切分的多個論點。

6. **無「引用品質分數」**
   每個 `[N]` 都同等對待,但向量檢索分數差異大、是否經 LLM 篩選相關性也不同;UI 沒辦法呈現「這個 [1] 比 [3] 信心高」。

7. **僅在內聯偵測,事後校正不足**
   一旦串流結束,Onyx 不會做「再讀一次答案 → 驗證每句都有對應引用 → 補上缺漏」的 post-hoc 校驗。

8. **跨 chunk 的同一論點可能漏引**
   若一個論點需要綜合 chunk A、chunk B 才能成立,LLM 可能只引其中一個。沒有「multi-source 必選」的提示或檢核。

9. **Prompt 偏依賴模型自律**
   `REQUIRE_CITATION_GUIDANCE` 是英文純文字、無範例(few-shot)、無禁止子句。對能力較弱模型容易失效。

10. **無 quote-style citation**
    沒有要求模型「引用時順帶 quote 一句來源原文」,難以做 trace。

---

## 6. 如何做到「精準 Citation」 — 避免遺漏與幻覺

精準 citation 的目標可拆解為四個子目標:

- **覆蓋(coverage)**:每個事實性陳述都應有引用。
- **正確(correctness)**:`[N]` 對應的文件確實支持該陳述。
- **完整(multi-source)**:多份來源支持的論點都應引用,不挑食。
- **粒度(granularity)**:引用到段落/句子,而非整份文件。

以下 11 個改進策略,**前 6 個是直接可落地的低成本改動**,後 5 個是中長期改良。

### 6.1 策略 1:把「文件級」改為「片段級」引用(高優先)

**現況**:`citation_mapping: dict[int, document_id]`。

**改法**:`dict[int, (document_id, chunk_id_range)]` 或 `(document_id, span: (start_char, end_char))`。

**做法**:
1. `convert_inference_sections_to_llm_string()` 改為每個 `InferenceSection` 拆成多個小段、各給獨立編號(例如 [1.1]、[1.2])或扁平編號。
2. 對應前端 Citation 元件展開時直接定位到該 span。
3. Prompt 微調:「cite the **specific passage** by [N], not the whole document」。

**好處**:使用者點 [1] 直接跳到那一段;LLM 也被迫思考「我在引用哪段」。

### 6.2 策略 2:Quote-Anchored Citation(強制引用必帶引文)

**現況**:LLM 寫 `... 因此產品 A 增長 30% [1]`,系統不檢查文件中是否真有「30%」。

**改法**:Prompt 要求模型輸出格式為:

```
... 因此產品 A 增長 30%。[1: "Q3 revenue grew 30% YoY"]
```

即<strong>引用 + 來源原文摘錄</strong>。然後 post-hoc 用字串比對(或 fuzzy match / embedding similarity)驗證該句確實出現在 `[1]` 對應的 chunk 中。

**做法**:
1. 修改 `REQUIRE_CITATION_GUIDANCE`,加入 quote 要求並給 1-shot 範例。
2. `DynamicCitationProcessor` 擴充,在偵測到 `[N: "..."]` 時,把 quote 字串對照 `citation_to_doc[N].chunks` 做 substring / 模糊比對。
3. 不通過的引用標記為「未驗證」(UI 用灰色或加 warning icon)。

**好處**:幾乎完全消除虛構引用 — 模型沒辦法引用文件中根本不存在的句子。

### 6.3 策略 3:Claim-Citation 圖驗證(post-hoc 校驗)

**做法**:答案串流完成後,以「廉價」LLM 跑一次校驗:

1. 把答案切成句子。
2. 對每個事實性句子,問:「此句有 `[N]` 嗎?若有,`[N]` 對應的 chunk 是否支持此句?」
3. 不通過者:
   - **缺引用** → 用 small LLM 從現有 citation pool 找最佳匹配,自動補上(顯示為「自動補引」)。
   - **錯引用** → 標紅或剝離。
4. 輸出修正後版本給使用者,並把驗證結果以 `CitationVerified` 事件流送出供 UI 顯示。

**位置**:可加在 `llm_loop.py` 答案結束 hook,或新增 `citation_verifier.py`。

**好處**:Coverage 與 correctness 同時提升,代價是多一次 LLM call(可用小模型如 Haiku)。

### 6.4 策略 4:強制 multi-source 提示

當檢索結果中**多個文件**支持同一主題(例如 LLM 篩選後 5 份都被選),Prompt 應提示:

```
You have N sources covering this topic. For claims supported by multiple
sources, cite ALL of them: e.g., [1, 2, 4]. Single-source citation is
acceptable only when no other retrieved source mentions the claim.
```

**做法**:在 `build_reminder_message()` 動態根據檢索量加入此句。

**好處**:強制模型表達「這論點不是孤證」,讓使用者看到多重佐證。

### 6.5 策略 5:Cross-Encoder Reranker 提升精選命中率

**現況**:Onyx 直接信任 Vespa hybrid ranking + LLM 篩選,**沒有**獨立 reranker。

**改法**:在 SearchTool 第 5 步(weighted RRF)和第 6 步(LLM 篩選)之間插入 cross-encoder reranker(例如 BGE-reranker、Cohere Rerank)。

**好處**:
- 喂進 LLM 篩選的 top-k 品質更高 → 最終引用對應的 chunk 更相關 → 引用「正確性」自然上升。
- 對 ambiguous query 特別有效。

**取捨**:多 50-200ms 延遲,但對精準度敏感場景值得。

### 6.6 策略 6:Forbid-Uncited-Claims 模式

**做法**:增加 prompt 變體 `STRICT_CITATION_GUIDANCE`:

```
CRITICAL: Every factual sentence MUST contain at least one citation [N].
If no retrieved document supports a factual claim, you MUST NOT make that
claim. Instead, write "the retrieved sources do not contain this information".
```

可選性開啟(persona 設定),做為「法務/醫療/合規」場景的高保守模式。配合策略 3 後處理驗證效果更佳。

### 6.7 策略 7:Citation Confidence Score

對每個 `CitationInfo` 加上 `confidence: float`,來源:
- Vespa 原始 score
- LLM 篩選時的相關性判斷
- (策略 2 啟用時)quote 比對 similarity

前端用顏色深淺 / 圓點數量 表示。低信心引用使用者可一眼分辨。

### 6.8 策略 8:Chunk Re-retrieval 二次確認

對每個 `[N]` 句子,把 (句子文字, 對應 chunk) 餵入專門的 NLI(自然語言推論)模型,判斷 entailment / contradiction / neutral。Neutral 與 contradiction 都標警告。

可用輕量 transformers model(如 DeBERTa-NLI),本機 model_server 跑,避免 LLM 成本。

### 6.9 策略 9:多文檔合併引用的自動偵測

**問題**:當答案內某句話實際綜合多文件,LLM 容易只引一個。

**做法**:對每個有 `[N]` 的句子,用 embedding 比對該句與所有 retrieved chunks 的相似度;若有<strong>多個</strong>分數高於門檻,自動把缺漏的編號補入(顯示為「自動補引」)。

### 6.10 策略 10:跨工具呼叫合併同文件

**現況**(§2.6):多次 search call 同一文件得不同號碼。

**改法**:在 `update_citation_mapping()` 接到新 mapping 時,反查 `citation_to_doc` 內已存在的 `document_id`,**重用同號**。

實作:

```python
def update_citation_mapping(self, new_mapping):
    existing_doc_to_num = {d.document_id: n for n, d in self.citation_to_doc.items()}
    for num, doc in new_mapping.items():
        if doc.document_id in existing_doc_to_num:
            # 重用既有號碼,稍後可在 prompt 中告知 LLM 使用該號
            continue
        self.citation_to_doc[num] = doc
```

並把「請繼續使用已分配的編號」加入工具回傳訊息,讓 LLM 不會出現 [1] 與 [3] 指向同一文件的窘境。

### 6.11 策略 11:可解釋的 Citation Trail

整個回應結束時,生成一個 `CitationTrail` 結構:

```json
{
  "claim": "產品 A 增長 30%",
  "citations": [
    {"num": 1, "doc_id": "abc", "supporting_quote": "...", "confidence": 0.92},
    {"num": 4, "doc_id": "def", "supporting_quote": "...", "confidence": 0.78}
  ],
  "verification": "verified"
}
```

UI 提供「查看引用 trail」開關,讓進階使用者可審計每一句的來源全貌。這對企業/合規場景極為重要。

---

### 6.12 落地優先順序建議

| 優先序 | 策略 | 工時(estimated) | 預期收益 |
|---|---|---|---|
| P0 | §6.10 跨工具呼叫合併同文件 | 半天 | 消除「同文件多號碼」誤會 |
| P0 | §6.4 強制 multi-source 提示 | 半天 | 多源論點不再漏引 |
| P0 | §6.2 Quote-Anchored Citation | 2-3 天 | 直接消除虛構引用 |
| P1 | §6.5 加 Cross-Encoder Reranker | 1-2 天 | 提升整體 retrieval 品質 |
| P1 | §6.3 Claim-Citation 圖驗證 | 3-5 天 | Coverage + correctness 雙提升 |
| P1 | §6.7 Confidence Score | 1-2 天 | UX 透明度 |
| P2 | §6.1 片段級引用 | 1 週 | 大幅改善使用者驗證效率 |
| P2 | §6.6 Strict 模式 prompt | 0.5 天 | 為合規場景開後門 |
| P2 | §6.8 NLI 驗證 | 1-2 週 | 推論層級的精準度 |
| P2 | §6.9 多文檔自動補引 | 1 週 | 漏引修補 |
| P3 | §6.11 Citation Trail | 1 週 | 企業審計需求 |

---

## 結論

Onyx 的 citation 機制是「串流式 + 多層去重複 + 三模式」的工程結晶,對一般 RAG 場景表現可靠。
但它的核心假設是<strong>「LLM 會自律地正確引用」</strong>,在事實精準度要求高的場景(法務、醫療、財務、學術)會顯露:

- 無 grounding 校驗
- 無 quote 對照
- 文件級而非片段級
- 跨工具呼叫不合併
- 漏引無修補

要做到「LLM 多源論述精準引用、不遺漏、不幻覺」,**最有效的三招**是:

1. **Quote-anchored citation**(§6.2) — 強制引用帶來源原文,讓虛構無處遁形。
2. **Claim-citation 校驗回合**(§6.3) — 答完答案後用小模型再跑一次驗證,自動補/剝引用。
3. **跨工具呼叫合併**(§6.10) — 直接修復現有的明顯瑕疵。

只要實作這三項,精準度可顯著提升,而工程成本與架構侵入性相對可控。其餘策略可依場景與資源分階段加入。
