# 📦 Mini Stock Management System / Mini Stok Takip Sistemi

This is a full-stack application developed for intern training, focusing on React and Laravel integration.
Bu proje, stajyer eğitimi için geliştirilmiş, React ve Laravel entegrasyonuna odaklanan bir full-stack uygulamadır.

---

## 🇹🇷 Türkçe Proje Özeti

### 🎯 Amaç
Bu proje, temel envanter yönetimi süreçlerini (Ürün, Kategori, Stok Hareketleri) kapsayan bir Admin Paneli uygulamasıdır. Stajyerlerin API yönetimi, veritabanı ilişkileri ve state management konularında pratik yapması hedeflenmiştir.

### 🚀 Temel Özellikler
- **Kimlik Doğrulama:** Laravel Sanctum ile güvenli giriş.
- **Kategori Yönetimi:** Ürünleri gruplandırmak için CRUD işlemleri.
- **Ürün Yönetimi:** Ürün ekleme, listeleme, güncelleme ve silme.
- **Stok Takibi:** Otomatik stok güncellemeli giriş/çıkış hareketleri.
- **Dinamik Dashboard:** Kritik stok uyarıları ve hızlı istatistikler.

### 🛠 Kurulum
1. **Backend:** 
   - `composer install`
   - `.env` dosyasını düzenleyin ve `php artisan migrate --seed` çalıştırın.
   - `php artisan serve`
2. **Frontend:**
   - `npm install`
   - `npm run dev`

---

## 🇺🇸 English Project Summary

### 🎯 Purpose
This project is an Admin Panel application covering core inventory management processes (Products, Categories, Stock Movements). It aims to help interns practice API management, database relationships, and state management.

### 🚀 Key Features
- **Authentication:** Secure login with Laravel Sanctum.
- **Category Management:** CRUD operations for grouping products.
- **Product Management:** Create, Read, Update, and Delete products.
- **Stock Tracking:** Stock in/out movements with automated inventory updates.
- **Dynamic Dashboard:** Critical stock alerts and quick statistics.

### 🛠 Installation
1. **Backend:** 
   - Run `composer install`.
   - Configure `.env` and run `php artisan migrate --seed`.
   - Run `php artisan serve`.
2. **Frontend:**
   - Run `npm install`.
   - Run `npm run dev`.

---

## 📊 Database Schema / Veritabanı Şeması

- **categories:** `id, name, description`
- **products:** `id, category_id, name, sku, quantity, price`
- **stock_movements:** `id, product_id, type (in/out), quantity, reason, created_at`

---

## 📝 License / Lisans
Distributed under the MIT License. / MIT Lisansı ile dağıtılmaktadır.
