## Gemini Fullstack LangGraph 專案深度解析（中文）

本文件面向完全的 LangGraph 初學者，帶你結構化理解此專案：它如何把 React 前端、LangGraph 後端代理（Agent）、以及 Google Gemini 與原生 Google Search 工具整合在一起，完成「迭代式的研究與回答」。

### 這是不是 Google 官方示範？

- **結論**：此專案示範了如何使用 Google 的 Gemini 模型與 Google Search 工具，但從檔案版權與原始碼結構看，並未標註為「Google 官方」範例。它是以 Apache-2.0 授權釋出的一個教學/範例型專案。

### 它算是「LangGraph React 框架」嗎？

- **結論**：不是。**LangGraph** 是用來在後端（這裡為 Python）定義與執行智能體工作流程（graphs）的框架；**React** 是前端 UI 框架。此專案是「React 前端 + LangGraph 後端」的全端整合示例，而不是所謂「LangGraph React 框架」。

## 專案總覽與目標

- **核心目標**：針對使用者問題，自動產生搜尋查詢 → 進行網路搜尋 → 反思是否有知識缺口 → 需要時再搜 → 產生含引用之最終答覆。
- **重點特性**：
  - 使用 LangGraph 定義節點（nodes）與邊（edges），形成可控的研究循環。
  - 使用 Gemini 生成查詢、反思、與最後答案。
  - 使用 Gemini 原生工具 `google_search` 取得搜尋結果與 grounding metadata，以便抽取引用。
  - 前端以 React 呈現對話與結果。

### 目錄結構（節選）

- `frontend/`：React（Vite）前端。
- `backend/`：LangGraph/FastAPI 後端與 agent 邏輯。
  - `src/agent/graph.py`：定義 LangGraph 的節點與流程。
  - `src/agent/state.py`：定義 Graph 狀態（State）。
  - `src/agent/prompts.py`：查詢生成、搜尋、反思、最終回答的提示詞。
  - `src/agent/configuration.py`：可配置參數（模型、回圈次數等）。
  - `src/agent/utils.py`：網址解析、引用抽取與插入等輔助方法。
  - `src/agent/app.py`：掛載前端（/app）以避免與 LangGraph API 衝突。

## 後端：LangGraph Agent 工作流

核心工作流定義於 `backend/src/agent/graph.py`，以 `StateGraph` 建構並編譯為 `graph`：

1. `generate_query`：依使用者訊息產生初始搜尋查詢（可多個）。
2. `continue_to_web_research`：將每個查詢分派到平行的 `web_research` 節點。
3. `web_research`：使用 Gemini 的原生 `google_search` 工具執行搜尋並彙整結果，擷取 grounding 資訊生成引用。
4. `reflection`：判斷目前彙整是否足以回答；若否，產生追問查詢（follow-up queries）。
5. `evaluate_research`（條件路由）：
   - 若足夠或達到最大研究回圈，轉 `finalize_answer`。
   - 否則把追問查詢再次分派到 `web_research`（形成迭代）。
6. `finalize_answer`：整合所有結果，替換短網址為原始來源，產生含引用的最終答案。

### 狀態（State）設計

定義於 `backend/src/agent/state.py`：

- `OverallState`：圖的主狀態，包含：
  - `messages`：對話訊息（使用 LangGraph 的 `add_messages` 聚合器）。
  - `search_query`、`web_research_result`、`sources_gathered`：多次節點輸出使用 `operator.add` 聚合。
  - `initial_search_query_count`、`max_research_loops`、`research_loop_count`、`reasoning_model`：控制研究流程。
- `ReflectionState`：反思節點的結構化輸出（是否足夠、知識缺口、追問清單）。
- `QueryGenerationState`、`WebSearchState`：節點輸入/輸出所需的型別。

這種「以型別明確描述節點 I/O + 使用聚合器合併多輪結果」是 LangGraph 常見的設計手法，讓循環式工作流可維持清晰的資料流動。

### 各節點重點

- `generate_query`
  - 使用 `ChatGoogleGenerativeAI` 搭配 `with_structured_output(SearchQueryList)`，直接讓 LLM 輸出結構化 JSON（查詢清單與 rationale）。
  - 初始查詢數量由 `Configuration.number_of_initial_queries` 或狀態中的 `initial_search_query_count` 控制。

- `web_research`
  - 以 `google.genai.Client` 呼叫 `models.generate_content` 並傳入 `tools: [{"google_search": {}}]` 啟用原生搜尋工具。
  - 從 `grounding_metadata` 取得 `grounding_chunks` 與 `grounding_supports`，搭配 `utils.resolve_urls` 產生短網址，並用 `utils.get_citations`、`utils.insert_citation_markers` 把引用標記插入生成文字。
  - 回傳：更新 `sources_gathered`、`search_query`（追蹤已跑過的查詢）、`web_research_result`（彙整文本）。

- `reflection`
  - 以 `ChatGoogleGenerativeAI`（可設定 `reflection_model`）從彙整結果中找出知識缺口並產生追問。
  - 使用 `with_structured_output(Reflection)`，讓回傳結構固定且便於路由決策。

- `evaluate_research`
  - 根據 `is_sufficient` 或 `max_research_loops` 判斷是否收斂。
  - 若需繼續，將每個追問查詢透過 `Send("web_research", ...)` 再次平行搜。

- `finalize_answer`
  - 以 `answer_model` 生成最終答案。
  - 將短網址替換為原網址，並只保留最終答覆中實際引用到的來源，確保引用乾淨可驗證。

### 設定與可調參數

`backend/src/agent/configuration.py` 透過 Pydantic 定義可配置項目，可從環境變數或 LangGraph 的 `configurable` 傳入：

- `query_generator_model`（預設 `gemini-2.0-flash`）
- `reflection_model`（預設 `gemini-2.5-flash`）
- `answer_model`（預設 `gemini-2.5-pro`）
- `number_of_initial_queries`（預設 3）
- `max_research_loops`（預設 2）

此外，必須設定 `GEMINI_API_KEY` 才能呼叫 Gemini 與其原生工具。

## 前端：React 整合

- `backend/src/agent/app.py` 以 FastAPI 掛載前端靜態檔到 `/app`，避免與 LangGraph API 路由衝突。
- 開發時可同時啟動前後端；另可用 `langgraph dev` 啟動後端（會同時啟動 LangGraph UI），前端以 `npm run dev` 啟動。

## 搜尋功能如何構建？（與 Tavily + 瀏覽器工具對比）

此專案的搜尋由 `web_research` 節點完成，核心作法：

- 透過 `google.genai.Client(...).models.generate_content(..., config={"tools": [{"google_search":{}}]})` 啟用 Gemini 的原生 Google Search 工具。
- 模型在回應中附帶 `grounding_metadata`：包含與回覆文字對應的來源片段（chunks）與對應網址。
- 以 `utils.get_citations` 解析 grounding 支援、生成引用清單；用 `utils.insert_citation_markers` 在文字適當位置插入引用標記；以 `utils.resolve_urls` 產生短網址節省 Token，最後在 `finalize_answer` 還原為原始網址。

> 註：你在問題中寫的是「Travily」，常見的服務名為「Tavily」。

### 與「Tavily + 內建瀏覽網頁工具」的差異

- **資料來源與整合方式**：
  - **本專案（Gemini 原生 Google Search）**：由模型工具直接回傳搜尋結果與 grounding 資訊；引用抽取與對齊更直接。
  - **Tavily + 瀏覽器工具**：以獨立搜尋 API（如 Tavily）獲得連結，再用瀏覽器/抓取工具（如 Playwright、BrowserToolkit、WebBaseLoader 等）抓取頁面內容，通常需自行做摘要與引用對齊。

- **優點**：
  - **Gemini 原生 Search**：
    - 有 grounding metadata，便於把生成文字與來源位置對齊，引用更穩定。
    - 整合度高、程式量少（不用自己抓網頁與解析）。
  - **Tavily + 瀏覽器**：
    - 可跨模型與供應商，避免綁定單一 LLM 提供者。
    - 可抓取完整頁面內容，對長文、表格或受限內容有更高掌控度。

- **缺點**：
  - **Gemini 原生 Search**：
    - 供應商綁定（依賴 Gemini 與 Google Search 工具的可用性與政策）。
    - 搜尋結果與片段由模型層決定，對深度抓取與自定義解析的控制較少。
  - **Tavily + 瀏覽器**：
    - 架構更複雜（要處理抓取、渲染、反爬、清洗與對齊）。
    - 成本與延遲較高（多階段請求；需要額外的錯誤處理與快取）。

- **典型使用情境**：
  - 想快速做「帶引用」的廣度調研、且願意使用 Google 生態：選本專案作法。
  - 想要深度抓取特定網站、做客製化解析或維持供應商中立：選 Tavily + 瀏覽器工具。

## 如何運行與學習路徑（新手友好）

1. 安裝依賴與設定金鑰（詳見根目錄 `README.md`）。
2. 啟動開發模式：
   - `make dev`（同時啟動前後端）
   - 或後端 `langgraph dev`（會有 LangGraph UI 與 API）、前端 `npm run dev`。
3. 打開前端 `/app`，輸入問題，觀察回答與引用。
4. 建議學習順序：
   - 先讀 `graph.py` 了解節點與路由，再讀 `state.py` 看狀態聚合。
   - 看 `prompts.py` 理解每個步驟的提示詞與結構化輸出。
   - 讀 `utils.py` 理解引用抽取與短網址處理。
   - 修改 `configuration.py` 的模型與迭代次數，觀察行為變化。

## 可以如何擴充

- 加入抓取原文內容與摘要（結合瀏覽器或抓取器），做更深的 RAG。
- 引入向量資料庫，將多輪研究結果持久化並做去重與檢索。
- 增加工具：如 PDF/表格解析、程式碼執行、特定 API 查詢等。
- 在 `evaluate_research` 中加入品質評估（例如引用覆蓋率或事實核驗分數）。
- 前端新增「研究過程可視化」：顯示每輪查詢與引用。

---

若你是 LangGraph 新手，建議從此專案著手實做：跟著上述檔案閱讀順序，調整設定、增刪節點，你會很快掌握以 LangGraph 建構可觀察、可控制的 AI 研究代理的核心心法。

