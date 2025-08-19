## 測試環境

* **主機環境**：MacBook Pro M1 / 16GB RAM
* **容器架構**：Docker (nginx + php-fpm + MariaDB + WordPress)
* **WordPress**：6.8.2
* **WooCommerce**：10.1.0（已啟用 HPOS）
* **測試工具**：Grafana k6

---
## 測試場景

### a. Ramp-up 首頁測試）

* **目標**：測試單純首頁在不同併發數下的延遲與穩定性
* **流量設計**：

  * 15s → 5 VUs
  * 30s → 20 VUs
  * 30s → 50 VUs
  * 15s → 收尾

### b. 模擬購物流程測試

* **目標**：模擬實際購物流程（首頁 → 商品 → 加入購物車 → 結帳頁），觀察多頁請求下的效能
* **流量設計**：同上（最高 50 VUs）