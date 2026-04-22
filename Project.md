📦 Mini Stok Takip Sistemi - Proje Ödevi
Bu proje, bir işletmenin temel stok ve ürün yönetimini dijital ortama taşımayı amaçlayan bir web uygulamasıdır. Backend tarafında Laravel, frontend tarafında ise React kullanılacaktır.
🛠 Kullanılacak Teknolojiler

    Backend: Laravel 10+ (PHP 8.1+)
    Frontend: React (Vite önerilir) + Tailwind CSS
    Veritabanı: MySQL / PostgreSQL
    API Yapısı: Laravel Sanctum (Auth için) ve RESTful API

🏗 Veritabanı Yapısı (ERD)
Stajyerlerin aşağıdaki tabloları ve aralarındaki ilişkileri kurması beklenmektedir:
1. categories (Kategoriler)

    id (Primary Key)
    name (string)
    description (text, nullable)

2. products (Ürünler)

    id (Primary Key)
    category_id (Foreign Key - belongsTo)
    name (string)
    sku (string, unique) - Barkod/Stok kodu
    quantity (integer) - Mevcut stok miktarı
    price (decimal, 10,2) - Satış fiyatı

3. stock_movements (Stok Hareketleri)

    id (Primary Key)
    product_id (Foreign Key - belongsTo)
    type (enum: 'in', 'out') - Giriş mi, çıkış mı?
    quantity (integer) - Hareket miktarı
    reason (string, nullable) - Örn: "Satış", "Yeni Alım", "İade"
    created_at (timestamp)

🎯 Beklenen Özellikler (Görevler)
1. Bölüm: Laravel Backend

    Kullanıcı Yönetimi: Laravel Sanctum kullanarak Login/Logout API'larını hazırlayın.
    CRUD API: Kategori ve Ürünler için tam CRUD (Ekle/Listele/Güncelle/Sil) API uçlarını yazın.
    Stok Yönetimi: Bir ürüne stok eklendiğinde veya çıkarıldığında hem products tablosundaki quantity güncellenmeli hem de stock_movements tablosuna kayıt atılmalıdır.
    Validation: API isteklerinde mutlaka Request validation sınıflarını kullanın.

2. Bölüm: React Frontend

    Admin Paneli Düzeni: Sidebar (Menü) ve Header içeren temel bir Layout oluşturun.
    Dashboard: Toplam ürün sayısı, düşük stok uyarısı (stok < 5 olanlar) gibi özet bilgileri gösterin.
    Ürün Yönetimi: Ürünlerin listelendiği, arama yapılabildiği ve filtrelenebildiği bir tablo oluşturun.
    Stok İşlemi Modalı: Ürün listesinde "Stok Ekle/Çıkar" butonu olsun, tıklandığında bir modal açılarak işlem yapılsın.

🚀 Kurulum Adımları

    Backend: .env dosyasını yapılandırın, migrate komutunu çalıştırın ve db:seed ile örnek veriler (Kategori vb.) oluşturun.
    Frontend: axios paketini kurun, API baseURL tanımını yapın.
    Admin Girişi: Statik bir admin kullanıcısı oluşturarak (tinker ile) sisteme girişi test edin.

📝 Bonus Görevler (Zorlayıcı)

    Stok hareketlerini tarih bazlı raporlayan bir sayfa ekleyin.
    Ürünlere görsel yükleme (File Upload) özelliği ekleyin.
    Stok kritik seviyeye düştüğünde arayüzde kırmızı uyarı gösterin.