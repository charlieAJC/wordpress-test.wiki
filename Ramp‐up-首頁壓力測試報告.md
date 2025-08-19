### 測試結果

* Requests per second (RPS)：
  *  5 VUs → 24.5 RPS
  * 10 VUs → 32.9 RPS
  * 20 VUs → 37.4 RPS
  * 30 VUs → 38.8 RPS
  * 40 VUs → 38.4 RPS

* Latency (p95)：
  *  5 VUs → 122.27 ms
  * 10 VUs → 246.95 ms
  * 20 VUs → 454.82 ms
  * 30 VUs → 661.35 ms
  * 40 VUs → 926.13 ms

* Error Rate：0%

***

### 分析

1. RPS 成長趨勢
   * 在 5 → 20 VUs 階段，RPS 有明顯成長（24.5 → 37.4 RPS）。
   * 20 VUs 之後，RPS 幾乎停滯在 ~38 RPS，即使增加更多 VUs，系統吞吐量不再上升。
   * → 伺服器無法再有效處理更多請求。

2. Latency 變化
   * 5 VUs 時，p95 僅 122ms。
   * 10 VUs → 247ms，延遲開始翻倍。
   * 20 VUs → 455ms，明顯接近半秒。
   * 30 VUs → 661ms，40 VUs → 926ms，延遲快速增加。
   * → 延遲與 VUs 呈現非線性上升，代表請求開始排隊。

3. 規律與瓶頸徵兆
   * RPS 平頂 (~38 RPS) 與 Latency 持續增加 → 系統瓶頸已出現。
   * 大約在 20 VUs 之後，WordPress + WooCommerce 的效能就達到極限。

***

### 優化

1. 應用層
   * 使用 Page Cache 或是 Object Cache。
2. 資料庫層
   * 分析首頁查詢 SQL，避免不必要的 `JOIN` 或 `SELECT *`。
   * 在高讀取量的表上加索引
3. 基礎設施層
   * 調整 PHP-FPM worker 數量，避免高併發時排隊過久。
   * 增加 CPU / RAM 配置。
