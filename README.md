# eBird 工具

![Project preview](docs/project-preview.webp)

[鳥訊快報整理](https://christorng.idv.tw/eBird/alerts/)：貼上 [eBird 鳥訊快報](https://ebird.org/alerts) 郵件，將相同地點的鳥種群組、簡化中英名稱，並將網址放在地點與時間上，支援清單及表格。

![清單](images/eBirdList.png)
![表格](images/eBirdTable.png)

[近期熱門鳥點](https://christorng.idv.tw/eBirdRecentHotspot/) 由 [eBirdRecentHotspot](https://github.com/ChrisTorng/eBirdRecentHotspot) 提供；[eBird Scripts](https://github.com/ChrisTorng/eBirdScripts) 提供計鳥與網站操作助手。

## 本機使用

開啟 `alerts/index.html`，或 `python -m http.server 8000 --bind 127.0.0.1` 後瀏覽 http://localhost:8000/alerts/ 。

Node.js 22+ 執行 `npm test`，比對各種郵件格式、合併回報人、連結與顯示結果。

[MIT License](LICENSE)。
