<div align="center">

# Kelebek360

### Sınav Yönetim ve Oturma Planı Sistemi

[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![EF Core](https://img.shields.io/badge/EF%20Core-9.0-purple?style=for-the-badge&logo=nuget&logoColor=white)](https://learn.microsoft.com/ef/)
[![SignalR](https://img.shields.io/badge/SignalR-Real--Time-blue?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/aspnet/signalr/)
[![Hangfire](https://img.shields.io/badge/Hangfire-Background%20Jobs-green?style=for-the-badge)](https://www.hangfire.io/)

Kelebek360, okulların sınav süreçlerini uçtan uca dijitalleştiren, Multi-Tenant SaaS mimarisinde geliştirilmiş bir web uygulamasıdır. Öğrenci dağıtım algoritması, sürükle-bırak oturma editörü, kişiye özel sınav kağıdı üretimi ve gerçek zamanlı bildirim sistemi gibi modüller barındırır.

[Özellikler](#temel-özellikler) · [Mimari](#sistem-mimarisi) · [Teknolojiler](#teknoloji-yığını) · [Veritabanı](#veritabanı-tasarımı) · [Güvenlik](#güvenlik-altyapısı)

</div>

---

## Ekran Görüntüleri

<div align="center">

### Ana Sayfa
<img src="docs/images/home.png" alt="Ana Sayfa" width="90%">

Okul idarecileri kayıtlı öğrenci sayısı, salon kapasitesi, tanımlı şube ve toplam sınav bilgilerini tek ekrandan takip edebilir.

### Salon Kroki Editörü
<img src="docs/images/salon.png" alt="Salon Kroki Editörü" width="70%">

Her salon için sütun ve sıra bazlı kroki çizilir. Tekli veya çiftli sıra tanımlanabilir, toplam kapasite otomatik hesaplanır.

### Oturma Planı Editörü
<img src="docs/images/seating-editor.png" alt="Oturma Planı Editörü" width="90%">

Dağıtım sonrası öğrenciler sürükle-bırak ile taşınabilir. Solda açıkta kalan öğrenciler, sağda salon yerleşimi görünür.

### Sınav Kağıdı Ayarları
<img src="docs/images/sınav.png" alt="Sınav Kağıdı Ayarları" width="40%">

Sınav kağıtlarının başlığına basılacak okul adı, eğitim öğretim yılı, dönem ve sınav sırası buradan ayarlanır.

</div>

---

## Temel Özellikler

### Multi-Tenant SaaS Platformu
- Her okul birbirinden tamamen izole şekilde çalışır; bir okulun verileri başka bir okul tarafından görüntülenemez.
- Entity Framework Core üzerindeki Global Query Filter mekanizması sayesinde veri izolasyonu veritabanı seviyesinde sağlanır.
- Merkezi SuperAdmin paneli üzerinden tüm okullar tek noktadan yönetilebilir.

### Sınav Dağıtım Algoritması
- Öğrencileri salonlara otomatik olarak yerleştirir.
- Aynı dersi alan veya aynı sınıftaki öğrenciler yan yana oturtulmaz.
- Özel ihtiyaçlı öğrenciler için sabit koltuk ataması yapılabilir ve bu öğrenciler öncelikli olarak yerleştirilir.
- Kapasite yetersiz kaldığında yerleştirilemeyen öğrenci sayısı raporlanır.
- Kural ihlali olan yerleşimler sayılır ve editörde görsel olarak işaretlenir.

### Sürükle-Bırak Oturma Editörü
- Otomatik dağıtımdan sonra manuel müdahale yapılabilir.
- Öğrenci taşıma, iki öğrencinin yerini değiştirme ve koltuktan kaldırma işlemleri desteklenir.
- Her işlemde kural ihlali kontrolü AJAX ile anlık olarak yapılır.
- Görsel editör ve klasik grid olmak üzere iki farklı salon düzeni tanımlanabilir.

### PDF ve Excel İşlemleri
- iText7 kütüphanesi ile kişiye özel sınav kağıdı üretilir.
- Salon bazlı toplu sınav kağıtları ZIP formatında indirilebilir.
- İmza listesi, sınıf listesi ve salon listesi PDF olarak çıktı alınabilir.
- NPOI kütüphanesi ile .xlsx ve .xls formatlarında toplu öğrenci aktarımı yapılabilir.

### Sınav Oturumu Sihirbazı
- Üç adımlı sınav oluşturma akışı: sınav bilgileri, ders-sınıf eşleştirme ve salon seçimi.
- Hangi sınıfların hangi dersten sınava gireceği belirlenir.
- Birden fazla salon seçilebilir ve toplam kapasite hesaplanır.
- Oluşturulmuş sınavlar düzenlenebilir veya silinebilir.

### Gerçek Zamanlı Bildirimler
- SignalR üzerinden yeni okul başvurularında anlık bildirim gönderilir.
- Arka planda tamamlanan dağıtım işlemleri için otomatik bildirim yapılır.
- Her okul kendi bildirim odasına sahiptir.

### Arka Plan İş Yönetimi
- Hangfire kullanılarak büyük sınav dağıtımları arka planda çalıştırılır.
- İş kuyruğu MySQL üzerinde kalıcı olarak tutulur.
- SuperAdmin için /hangfire adresi üzerinden izleme paneli bulunur.

### Destek Bileti Sistemi
- Okullar karşılaştıkları sorunları bilet açarak bildirebilir.
- SuperAdmin biletlere yanıt verebilir ve dosya ekleyebilir.
- Yanıt verildiğinde okul yöneticisine otomatik e-posta gönderilir.
- Bilet durumları sürükle-bırak ile güncellenebilir: Bekliyor, İşlemde, Çözüldü.

### Lisans ve Onay Sistemi
- Okul kaydından sonra SuperAdmin onayı beklenir. Onaylanan okullara 14 günlük demo süresi verilir.
- Demo süresi içinde lisans kodu girilmezse sistem salt okunur moda geçer; veriler görüntülenebilir ancak yeni işlem yapılamaz.
- Çevrimdışı lisans anahtarları SuperAdmin tarafından üretilebilir ve yönetilebilir.

---

## Sistem Mimarisi

<div align="center">
<img src="docs/images/architecture.png" alt="Sistem Mimarisi" width="85%">
</div>

### Katmanlı Mimari

```
Sunum Katmanı
  Razor Views, ViewComponents, SignalR

Controller Katmanı
  13 Controller, BaseTenantController (Lisans + Yetkilendirme)

Servis Katmanı
  CQRS Deseni: Command ve Query servisleri ayrı tutulur.
  Dağıtım, PDF, Excel, E-posta, Önbellek, Tenant servisleri

Veri Katmanı
  EF Core 9, Global Query Filters ile Multi-Tenant izolasyon

Altyapı
  MySQL 8, Hangfire, SignalR, Rate Limiter
```

### Multi-Tenant Veri İzolasyonu

```
HTTP isteği --> TenantMiddleware --> Cookie'den SchoolId okunur
                     |
              TenantProvider.SetTenantId(schoolId)
                     |
              AppDbContext.CurrentSchoolId ayarlanır
                     |
              Global Query Filter: WHERE SchoolId = @id
                     |
              Yalnızca ilgili okulun verileri döner
```

### CQRS Benzeri Servis Yapısı

| Tip | Servisler | Sorumluluk |
|---|---|---|
| Command | ExamSessionCommandService, SeatingCommandService, ExamDocumentService | Veri değiştiren işlemler |
| Query | ExamSessionQueryService, SeatingQueryService, SeatingValidationService | Salt okunur sorgular |
| Domain | ExamDistributionService | Sınav dağıtım algoritması |
| Altyapı | PdfService, ExcelService, EmailService, MemoryCacheService | Altyapı servisleri |

---

## Teknoloji Yığını

### Backend
| Teknoloji | Sürüm | Kullanım Alanı |
|---|---|---|
| ASP.NET Core MVC | 9.0 | Web framework, Razor Views |
| Entity Framework Core | 9.0 | ORM, Migration, Global Query Filter |
| Pomelo.EntityFrameworkCore.MySql | 9.0 | MySQL için EF Core sağlayıcı |
| SignalR | Dahili | Gerçek zamanlı WebSocket iletişimi |
| Hangfire | 1.8.23 | Arka plan iş kuyruğu |
| iText7 | 9.5 | PDF üretimi ve birleştirme |
| NPOI | 2.7.2 | Excel okuma ve yazma |
| FreeSpire.Doc | 12.2 | Word belgesi işlemleri |

### Veritabanı ve Altyapı
| Teknoloji | Kullanım Alanı |
|---|---|
| MySQL 8.0 | Ana veritabanı ve Hangfire depolama |
| In-Memory Cache | Lisans bilgisi, 2FA kodları, OTP |

### Güvenlik
| Teknoloji | Kullanım Alanı |
|---|---|
| Cookie Authentication | Oturum yönetimi |
| PasswordHasher (PBKDF2) | Şifre hashleme |
| CSRF (AntiForgeryToken) | Form güvenliği |
| Rate Limiting | DDoS koruması |
| 2FA (E-posta OTP) | İki faktörlü doğrulama |

---

## Veritabanı Tasarımı

### İlişki Yapısı

```
Schools
  |-- Users
  |-- Students -- StudentGroups
  |-- ExamHalls
  |-- Courses
  |-- ExamSessions
  |     |-- ExamAssignments -- ExamAssignmentGroups
  |     |-- ExamSessionHalls
  |     |-- SessionPlacements
  |-- SupportTickets -- TicketMessages
  |-- LicenseKeys

GlobalAnnouncements (Tenant bağımsız)
ContactMessages     (Tenant bağımsız)
SystemLogs          (Tenant filtreli)
```

### Toplam 18 tablo

| Kategori | Tablolar |
|---|---|
| Çekirdek | Schools, Users, AcademicYears |
| Akademik | StudentGroups, Students, Courses |
| Sınav | ExamSessions, ExamAssignments, ExamAssignmentGroups, ExamSessionHalls, SessionPlacements |
| Altyapı | ExamHalls |
| Lisans | LicenseKeys |
| Destek | SupportTickets, TicketMessages, ContactMessages |
| Sistem | SystemLogs, GlobalAnnouncements |

### Performans İndeksleri
Toplamda 17 bileşik indeks tanımlanmıştır:
- (SchoolId, IsActive) ile tenant filtreleme hızlandırılır.
- (SchoolId, StudentNumber) ile öğrenci numarası aramaları optimize edilir.
- (ExamSessionId, ExamHallId) ile yerleşim sorguları hızlandırılır.
- Username alanında tekil (UNIQUE) indeks bulunur.

---

## Güvenlik Altyapısı

### Katmanlı Güvenlik Modeli

```
Rate Limiting
  IP bazlı: 60 istek/dk/IP
  Sunucu geneli: 3000 istek/dk
      |
HTTPS Yönlendirme + Forwarded Headers
  Cloudflare uyumlu reverse proxy desteği
      |
Cookie Authentication + 2FA
  E-posta ile tek kullanımlık doğrulama kodu, 5 dakika geçerlilik
      |
CSRF Koruması
  Tüm formlarda otomatik AntiForgeryToken doğrulaması
      |
Tenant İzolasyonu
  EF Core Global Query Filter ile veritabanı seviyesinde izolasyon
      |
Lisans Kontrolü
  BaseTenantController üzerinden süresi dolan hesaplar engellenir
      |
Dosya Doğrulama
  Uzantı kara listesi + beyaz listesi + Magic Number kontrolü
```

| Özellik | Detay |
|---|---|
| Zincirleme Rate Limiting | IP bazlı (60/dk) ve sunucu geneli (3000/dk) olmak üzere çift katmanlı koruma. IP spoofing'e karşı dayanıklıdır. |
| 2FA Doğrulama | E-posta ile 6 haneli kod gönderilir. Kodlar bellekte tutulur ve 5 dakika sonra geçersiz olur. |
| Şifre Güvenliği | PBKDF2 ile hashleme yapılır. Eski sistemden kalan düz metin şifreler ilk girişte otomatik olarak hashlenir. |
| Dosya Yükleme | Uzantı kontrolü, MIME tipi doğrulama ve dosyanın binary başlığı (magic number) kontrol edilir. |
| Impersonation | SuperAdmin herhangi bir okul yöneticisi olarak oturum açabilir. Geri dönüş için OriginalAdminId claim'i saklanır. |
| E-posta Değişikliği | Üç aşamalı OTP doğrulaması: mevcut adrese kod gönderme, yetkilendirme ve yeni adrese kod gönderme. |

---

## Dağıtım Algoritması

Sınav dağıtım algoritması aşağıdaki adımları izler:

```
1. Sınav oturumu ve atanan salonlar yüklenir.
2. Salonların koltuk haritası çıkarılır (LayoutString veya Grid bazlı).
3. Ders-sınıf eşleştirmesine göre öğrenci havuzları oluşturulur.
4. Öğrenciler adil dağılım için karıştırılır.
5. Özel ihtiyaçlı öğrenciler belirlenen sabit koltuklarına öncelikli olarak yerleştirilir.
6. Kalan her koltuk için en kalabalık gruptan aday seçilir:
     Koltuk uygun mu? (IsSeatSafe kontrolü)
       Uygunsa yerleştirilir.
       Uygun değilse bir sonraki grup denenir.
     Hiçbir grup uygun değilse zorunlu yerleştirme yapılır ve kural ihlali sayılır.
7. Sonuçta yerleşim sayısı, açıkta kalan öğrenci sayısı ve kural ihlali raporu döner.
```

### Komşuluk Kuralları
- Aynı dersi alan öğrenciler sol, sağ veya çapraz komşu olamaz.
- Aynı sınıftaki öğrenciler sol, sağ veya çapraz komşu olamaz.
- Tam arkadaki koltuk bu kuralın dışındadır (ön-arka istisnası).

---

## Performans

| Yöntem | Açıklama |
|---|---|
| Response Compression | Brotli ve Gzip sıkıştırma HTTPS dahil aktiftir. |
| Static File Caching | Statik dosyalar 7 gün boyunca önbelleğe alınır. |
| In-Memory Cache | Lisans bilgisi 12 saat, 2FA kodları 5 dakika bellekte tutulur. |
| AsNoTracking | Okuma sorgularında EF Core değişiklik takibi kapatılmıştır. |
| Execution Strategy | MySQL bağlantı hatalarında 3 denemeye kadar otomatik yeniden bağlanır. |
| Bileşik İndeksler | 17 adet performans odaklı bileşik indeks tanımlanmıştır. |

---

## Proje Yapısı

```
Kelebek360/
  Controllers/              13 MVC Controller
    AccountController         Giriş, 2FA, Kayıt, Şifre Sıfırlama
    BaseTenantController      Ortak yetkilendirme ve lisans kontrolü
    ExamSessionsController    Sınav CRUD, Dağıtım, Oturma Editörü
    SuperAdminController      Platform yönetimi
    HomeController            Dashboard ve açılış sayfası
    StudentsController        Öğrenci CRUD ve Excel ile içe aktarma
    CoursesController         Ders yönetimi
    HallsController           Salon yönetimi ve görsel kroki editörü
    StudentGroupsController   Sınıf ve şube yönetimi
    SpecialStudentsController Özel ihtiyaçlı öğrenci yönetimi
    SettingsController        Okul ayarları
    LicenseController         Lisans aktivasyonu
    SupportController         Destek bileti sistemi

  Services/
    Interfaces/             13 servis arayüzü
    Implementations/        13 servis implementasyonu
      ExamDistributionService   Dağıtım algoritması
      PdfService                iText7 ile PDF üretimi
      ExcelService              NPOI ile Excel işlemleri

  Models/                   20 Entity, 15 ViewModel, Enum tanımları
  Data/                     EF Core DbContext ve Global Query Filter yapılandırması
  Middlewares/              Tenant çözümleme middleware'i
  Hubs/                     SignalR gerçek zamanlı iletişim hub'ı
  Helpers/                  Dosya doğrulama ve Hangfire yetkilendirme filtreleri
  ViewComponents/           Duyuru bileşeni
  Views/                    13 View dizini ve paylaşılan layout
  Migrations/               EF Core migration dosyaları
  wwwroot/                  Statik dosyalar (CSS, JS, yüklenen dosyalar)
```

---

## Proje İstatistikleri

| Metrik | Değer |
|---|---|
| Controller sayısı | 13 |
| Servis sayısı | 13 arayüz, 13 implementasyon |
| Veritabanı tablosu | 18 |
| Entity modeli | 20 |
| ViewModel | 15 |
| Veritabanı indeksi | 17 bileşik |
| Backend boyutu | ~320 KB |
| Hedef framework | .NET 9.0 |
| Veritabanı | MySQL 8.0 |
| Mimari desen | Multi-Tenant SaaS, CQRS benzeri servis ayrımı |

---

## Geliştiriciler

**Zahid Berat Gündem** · **Ömer Kuzey Aksu**

Bu proje, Türkiye'deki okulların sınav organizasyon süreçlerini dijitalleştirmek amacıyla sıfırdan tasarlanıp geliştirilmiştir.

---

## Lisans

Bu proje tescilli bir yazılımdır. Kaynak kodları gizlidir ve tüm hakları saklıdır.

</div>
