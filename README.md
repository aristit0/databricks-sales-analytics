# Databricks Sales Analytics — Big Mart Sales

Project end-to-end analisa penjualan Big Mart Sales di Databricks: file CSV → tabel raw → silver → gold (Iceberg) → dashboard AI/BI.

## Struktur Repo

* `sales_pipeline_setup` — notebook setup: schema, raw load, silver, gold
* `dashboard/analisa_penjualan_big_mart_sales.lvdash.json` — AI/BI Dashboard "Analisa Penjualan Big Mart Sales"

## Arsitektur Data (Medallion)

| Layer | Tabel | Format | Partisi | Clustering |
| --- | --- | --- | --- | --- |
| Raw | `workspace.sales_analysis.big_sales_data` | Delta | — | — |
| Silver | `workspace.sales_analysis.big_sales_data_silver` | Iceberg | `item_type` (16 partisi) | sorted by `outlet_identifier, item_identifier` |
| Gold | `workspace.sales_analysis.outlet_item_type_sales_gold` | Iceberg | `outlet_location_type` (3 partisi) | sorted by `outlet_type, item_type, item_fat_content` |

Pembersihan di silver: `item_fat_content` dinormalisasi (LF/low fat → Low Fat, reg → Regular), `item_weight` yang null (2.389 baris) diisi rata-rata per item, kolom baru `outlet_age` (2026 − tahun berdiri). Gold berisi 281 baris ringkasan per outlet × item type × fat content dengan metrik `unique_items`, `total_sales`, `avg_sales_per_item`, `avg_item_mrp`.

## Dashboard

"Analisa Penjualan Big Mart Sales": 4 KPI (Total Penjualan ~31M, 10 outlet, 1.559 item unik, rata-rata penjualan per item ~19,9 rb), bar chart penjualan per tipe outlet & per tier lokasi, pie chart komposisi Low Fat vs Regular, bar chart Top 10 kategori item, line chart penjualan per tahun berdirinya outlet, tabel ringkasan per outlet, dan 4 filter global (tipe outlet, ukuran outlet, tier lokasi, kandungan lemak).

## Cara Pakai

1. Upload `Big Sales Data.csv` ke volume `workspace.default.dla-sales`, atau sesuaikan path di notebook.
2. Jalankan notebook `sales_pipeline_setup` secara berurutan (schema → raw → silver → gold).
3. Import dashboard: di Databricks SQL, buka Dashboards → Create dashboard → pilih import file `dashboard/analisa_penjualan_big_mart_sales.lvdash.json`.
