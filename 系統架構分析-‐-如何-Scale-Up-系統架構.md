* 應用層
   * 建立 Object Cache
   * 建立 Page Cache
   * 把繁重的工作（寄信、同步、報表重建）交給 Action Scheduler 背景執行
* 資料庫層
   * Woocommerce 用 HPOS 做訂單主表
   * 檢查並維護 WooCommerce 的 `*_lookup` 資料表，確保資料一致
   * 建立排程清除資料表 `wp_woocommerce_sessions` 中過期的 session
   * 檢視慢查詢日誌找出執行時間過長的 SQL 查詢
   * 在高讀取量的表上加索引
   * 讀寫分離
   * 將歷史訂單歸檔
* 基礎設施層
   * 啟用 PHP-FPM OPcache
   * 建立 CDN 快取