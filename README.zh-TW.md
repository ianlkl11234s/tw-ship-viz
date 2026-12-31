# 台灣海域船舶動態

**重播台灣周邊海域的船怎麼移動。**

地圖讀取 AIS 訊號（船舶自己廣播的位置回報），依時間播放。程式裡的名稱是「Mini Taiwan - Waters」，介面是中文。

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/tw-ship-viz/issues)

這是較早期的實驗，沒有公開網站。想在即時地圖上看台灣周邊的船，請用 [Mini Taiwan Pulse](https://mini-taiwan-pulse.itsmigu.com/)（[程式碼](https://github.com/ianlkl11234s/mini-taiwan-pulse)）。

## 你可以做什麼

- **播放航跡**：看船移動，速度 1 到 8 倍，也可以拖曳時間軸。
- **看船聚在哪裡**：切換成網格、六角網格或熱力圖。
- **篩選**：10 種船舶類型，例如漁船、貨船、油輪。
- **追蹤一艘船**：點選後顯示它的軌跡，鏡頭跟著走。
- **查港口**：277 座港口，以及用來判斷船是否停在港內的範圍圈。
- **換外觀**：日間或夜間底圖，航跡有四種配色。

## 使用前請先知道

- **repo 裡沒有船舶資料。** 你要自己準備。
- **點與點之間的線是推測的。** 顯示單一船舶的軌跡時，訊號中斷 4 到 8 小時用虛線表示，更久就不連線。
- **有些航跡是刻意切斷的。** 例如速度高得不可能，或連線會穿過台灣本島。

請不要用這個程式做航行或安全相關的決定。

## 資料從哪裡來

| 資料 | 來源 |
|---|---|
| 船舶位置 | 交通部航港局的 AIS 資料 |
| 港口 | 交通部 TDX、農業部 |
| 底圖 | CARTO |

## 怎麼做到的

- **切掉不可能的航跡**：直接把原始的點連起來，船會翻山越嶺。速度超過 45 節、連線穿過陸地，或船在港內停超過一小時，程式就[另起一段航跡](scripts/generate_arrow.py)。
- **停著的船少存點**：停泊中的船一直回報幾乎一樣的位置。程式[只保留緊鄰移動狀態的低速點](scripts/generate_arrow.py)，例如靠港和離港那一刻。
- **分批處理，不一次塞進記憶體**：程式[先一次處理一個 10 分鐘時段，再一次處理一艘船](scripts/generate_arrow.py)。結果存成 Apache Arrow（瀏覽器能直接讀的精簡表格格式）。
- **播放保持流暢**：航跡資料留在顯示卡上，[每個畫面只更新目前時間](frontend/src/layers/trips.js)。其他檢視模式[只有換到下一個 10 分鐘時段或改篩選時才重畫](frontend/src/main.js)。
- **熱力圖淡入淡出，不閃爍**：程式準備[兩層熱力圖](frontend/src/layers/heatmap.js)，先把下一時段載入看不見的那層，再交叉淡化。

## 在自己的電腦執行

你需要 Python 3.12 以上、[Node.js](https://nodejs.org) 20 以上，以及放在你自己的 Amazon S3（或相容服務）裡的 AIS 檔案。程式預期的路徑像是 `ship_ais/年/月/日/ship_ais_時分.json`。我們的儲存空間沒有公開。**沒有資料的話，網頁會一直停在載入畫面。** 抓取這些位置的收集程式在 [GIS Data Collectors](https://github.com/ianlkl11234s/gis-data-collectors)。

```bash
git clone --depth 1 https://github.com/ianlkl11234s/tw-ship-viz.git
cd tw-ship-viz
cp .env.example .env
pip3 install -r scripts/requirements.txt
python3 scripts/import_to_db.py --days 14
python3 scripts/optimize_db.py
python3 scripts/generate_arrow.py --days 14
uvicorn api.main:app --port 8000
```

匯入資料前，先把儲存空間的設定填進 `.env`。接著在同一個資料夾開第二個終端機：

```bash
cd frontend
npm ci
npm run dev
```

打開 http://localhost:3000。

使用 MapLibre GL JS、deck.gl、Apache Arrow、Vite、FastAPI 和 SQLite 製作。資料處理流程和部署方式請看[技術文件](docs/TECHNICAL.md)。

## 授權

這個 repo 目前還沒有授權條款。你可以閱讀程式碼；如果想拿去使用，請[先詢問](https://github.com/ianlkl11234s/tw-ship-viz/issues)。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
