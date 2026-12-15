# Proyek Analisis Data: Brazilian E-Commerce Public Dataset by Olist

## Deskripsi Proyek
Proyek ini menganalisis **Brazilian E-Commerce Public Dataset by Olist** untuk menemukan *insight* strategis terkait performa penjualan kategori produk, efisiensi logistik pengiriman, serta dampaknya terhadap kepuasan pelanggan (*review score*).

Selain analisis deskriptif, proyek ini dilengkapi dengan **Analisis Lanjutan RFM (Recency, Frequency, Monetary)** untuk memahami segmentasi pelanggan, serta model **Supervised Machine Learning (Klasifikasi Biner)** menggunakan algoritma **HistGradientBoosting** untuk memprediksi risiko keterlambatan pengiriman paket (`is_late`).

## Dataset
Dataset yang digunakan adalah **Brazilian E-Commerce Public Dataset by Olist** yang berisi informasi riil dari 100 ribu pesanan dari tahun 2016 hingga 2018 di Brasil. Dataset ini terdiri dari 9 tabel relasional:
- `olist_customers_dataset.csv`
- `olist_geolocation_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_order_payments_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_orders_dataset.csv`
- `olist_products_dataset.csv`
- `olist_sellers_dataset.csv`
- `product_category_name_translation.csv`

## Cara Menjalankan Proyek

### 1. Prasyarat (Prerequisites)
Pastikan Anda telah menginstal Python (versi 3.8 atau lebih baru) di komputer Anda.

### 2. Instalasi Dependensi
Instal seluruh pustaka (*library*) yang dibutuhkan dengan menjalankan perintah berikut di terminal Anda:

```bash
pip install -r requirements.txt