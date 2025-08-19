## 測試環境

* **主機環境**：MacBook Pro M1 / 16GB RAM
* **容器架構**：Docker (nginx + php-fpm + MariaDB + WordPress)
* **WordPress**：6.8.2
* **WooCommerce**：10.1.0（已啟用 High-Performance Order Storage）
* **測試工具**：Grafana k6

---
## 測試場景

### a. Ramp-up 首頁測試

* **目標**：測試單純首頁在不同併發數下的延遲與穩定性
* **流量設計**：

  * 5 → 40 VUs，逐步增加並觀察效能
  * 每階段持續 30 秒

### b. 模擬購物流程測試

* **目標**：模擬實際購物流程（首頁 → 商品 → 加入購物車 → 結帳頁），觀察多頁請求下的效能
* **流量設計**：同上
---
## 優化
1. 應用層
    * 使用 Page Cache 或是 Object Cache。
2. 資料庫層
    * 分析查詢 SQL，避免不必要的 `JOIN` 或 `SELECT *`。
    * 在高讀取量的表上加索引
3. 基礎設施層
    * 調整 PHP-FPM worker 數量，避免高併發時排隊過久。
    * 增加 CPU / RAM 配置。