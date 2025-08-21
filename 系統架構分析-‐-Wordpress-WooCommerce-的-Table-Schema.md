### 測試環境

* WordPress：6.8.2
* WooCommerce：10.1.0（已啟用 High-Performance Order Storage）
---
### 資料庫實體關聯圖

![dogcatstar-wordpress-DB-ERD](https://github.com/user-attachments/assets/c021b36b-8c4c-4bb4-a767-1eff7e3925b4)

---
### Table Schema 分析

* Entity-Attribute-Value(EAV) 模型
   * 一種資料庫的設計模式，適合用來處理屬性數量多且不固定的資料
   * EAV 模型將屬性名稱與屬性值拆分成兩個欄位，每筆屬性資料都以一列的形式存在
   * Wordpress + WooCommerce 系統中有部分資料表依此模型設計
   * 優點：
      * 彈性與擴展性：可以輕鬆地新增、刪除或修改屬性，而不需要更改表格結構
      * 節省儲存空間：由於只儲存有值的屬性，因此不會產生大量的 `NULL` 值。對於屬性非常稀疏的資料集，EAV 模型能夠更有效地利用儲存空間
      * 動態架構：能快速適應需求變化，方便快速迭代和新增功能
   * 缺點：
      * 查詢複雜度高：要取得一個實體的完整屬性資訊，需要執行 JOIN 操作來串聯表格。當資料量龐大時，查詢性能會下降
      * 資料完整性難以維護：在 EAV 模型中，所有屬性值都儲存在單一的 `value` 欄位中，可能為字串類型，因此無法用資料型別、外鍵（Foreign Key）和約束（Constraint）來確保資料的正確性
      * 索引及性能優化難度高：由於資料分散儲存，需對多表進行索引，並考慮不同的查詢條件，因此增加維護的複雜度
      * → WooCommerce 建立了一些 `*_lookup` 快取表，裡面儲存某些實體的常用屬性，雖能加速查詢，但也增加同步和儲存成本

* 商品資料表設計
   * 使用資料表 `wp_posts`(`post_type = product`) + `wp_postmeta` 儲存商品資訊
   * 由於資料表 `wp_postmeta` 以 EAV 作為設計模式，因此繼承了 EAV 的優缺點
   * 優點：
      * 延續 WordPress 既有的架構，商品、文章、頁面、媒體都統一存放在 `wp_posts`，降低學習成本
      * 可以使用 WordPress 核心的查詢 API（`WP_Query`）

* 訂單資料表設計 (HPOS)
   * 優點：
      * HPOS 拆分結構後，比舊架構快（舊版訂單放在 `wp_posts` + `wp_postmeta`）
      * 訂單相關效能大幅提升（[WooCommerce 官方](https://woocommerce.com/posts/platform-update-high-performance-order-storage-for-woocommerce/#section-1)聲稱訂單建立最多可達 5.x 倍、結帳最多可達 1.5x 倍，訂單查詢最多可達 40x 倍）
   * 缺點：
      * 資料表 `wp_woocommerce_order_itemmeta` 還是採 key-value 形式，可能降低相關的查詢效率

* 購物車資訊
   * 資料表 `wp_woocommerce_sessions` 用於儲存購物車資訊（欄位 `session_value` 存著序列化的 PHP 陣列，內含 `customer`, `cart`, `shipping`, `chosen_payment_method` 等）
   * 優點：
      * 可以支援「未登入訪客」購物
   * 缺點：
      * 序列化的字串無法用 SQL 直接查詢或報表分析
      * 如果大量訪客同時購物，session table 容易膨脹，影響效能
