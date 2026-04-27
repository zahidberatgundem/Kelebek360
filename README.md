<div align="center">

# Kelebek360

### Sinav Yonetim ve Oturma Plani Sistemi

[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![EF Core](https://img.shields.io/badge/EF%20Core-9.0-purple?style=for-the-badge&logo=nuget&logoColor=white)](https://learn.microsoft.com/ef/)
[![SignalR](https://img.shields.io/badge/SignalR-Real--Time-blue?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/aspnet/signalr/)
[![Hangfire](https://img.shields.io/badge/Hangfire-Background%20Jobs-green?style=for-the-badge)](https://www.hangfire.io/)

Kelebek360, okullarin sinav sureclerini uctan uca dijitallestiren, Multi-Tenant SaaS mimarisinde gelistirilmis bir web uygulamasidir. Ogrenci dagitim algoritmasi, drag-and-drop oturma editoru, kisiye ozel sinav kagidi uretimi ve gercek zamanli bildirim sistemiyle donatilanmistir.

[Ozellikler](#temel-ozellikler) · [Mimari](#sistem-mimarisi) · [Teknolojiler](#teknoloji-yigini) · [Veritabani](#veritabani-tasarimi) · [Guvenlik](#guvenlik-altyapisi)

</div>

---

## Ekran Goruntuleri

<div align="center">

### Yonetim Paneli
<img src="docs/images/dashboard.png" alt="Kelebek360 Dashboard" width="90%">

Okul idarecileri tum istatistiklerini tek bir ekrandan anlik olarak takip eder.

### Oturma Plani Editoru
<img src="docs/images/seating-editor.png" alt="Oturma Plani Editoru" width="90%">

Drag-and-drop ile ogrenci tasima, kural ihlali tespiti ve otomatik dagitim. Kirmizi ile isaretlenen koltuklar komsuluk kuralini ihlal eden ogrencileri gosterir.

</div>

---

## Temel Ozellikler

### Multi-Tenant SaaS Platformu
- Her okul tamamen izole calisir, bir okulun verileri baska bir okul tarafindan asla goruntuelenemez
- Entity Framework Core Global Query Filter mekanizmasi ile veritabani seviyesinde veri izolasyonu
- Merkezi SuperAdmin paneli ile tum okullar tek noktadan yonetilir

### Sinav Dagitim Algoritmasi
- Ogrencileri salonlara otomatik olarak yerlestirir
- Ayni dersi alan veya ayni siniftaki ogrenciler yan yana oturamaz
- Ozel ihtiyacli ogrenci destegi ile sabit koltuk atamasi ve oncelikli yerlestirme
- Kapasite yetersizliginde kalan ogrencileri raporlar
- Kural ihlali sayisini hesaplar ve gorsel olarak isaretler

### Drag-and-Drop Oturma Editoru
- Otomatik dagitimdan sonra manuel duzenleme imkani
- Ogrenci tasima, yer degistirme, kaldirma islemleri
- Gercek zamanli kural ihlali kontrolu, AJAX tabanli aninda geri bildirim
- Gorsel Editoru ve Klasik Grid olmak uzere iki farkli salon layout destegi

### PDF ve Excel Islemleri
- Kisiye ozel sinav kagidi uretimi, her ogrenciye ozel soru siralamasi (iText7)
- Salon bazli toplu sinav kagidi indirme (ZIP)
- Imza listesi, sinif listesi ve salon listesi PDF ciktilari
- Excel ile toplu ogrenci aktarma, hem .xlsx hem .xls destegi (NPOI)

### Sinav Oturumu Sihirbazi
- Uc adimli sinav olusturma: Bilgiler, Ders-Sinif Eslestirme, Salon Secimi
- Ders bazli sinif atama, hangi siniflar hangi dersten sinava girecek
- Coklu salon secimi ve kapasite hesaplamasi
- Mevcut sinavlari duzenleme ve silme

### Gercek Zamanli Bildirimler (SignalR)
- Yeni okul basvurularinda anlik bildirim
- Arka plan dagitimi tamamlandiginda otomatik bildirim
- Okul bazli bildirim odalari

### Arka Plan Is Yonetimi (Hangfire)
- Buyuk sinav dagitimlari arka planda calisir
- MySQL tabanli kalici is kuyrugu
- SuperAdmin icin /hangfire dashboard'u

### Destek Bileti Sistemi
- Okullar sorunlarini bilet acarak bildirir
- SuperAdmin yanitlari ve dosya eki destegi
- Otomatik e-posta bildirimi
- Surukle-birak ile bilet durumu guncelleme

### Lisans ve Onay Sistemi
- Okul kaydi, SuperAdmin onayi, 14 gun demo, lisans kodu ile aktivasyon
- Lisans suresi dolan okullar salt-okunur moda gecer
- Cevrimdisi lisans anahtari uretme ve yonetme

---

## Sistem Mimarisi

<div align="center">
<img src="docs/images/architecture.png" alt="Sistem Mimarisi" width="85%">
</div>

### Katmanli Mimari

```
Presentation Layer
  Razor Views, ViewComponents, SignalR

Controller Layer
  13 Controller, BaseTenantController (Lisans + Auth)

Service Layer
  CQRS Pattern: Command Services, Query Services
  Distribution, PDF, Excel, Email, Cache, Tenant

Data Layer
  EF Core 9, Global Query Filters, Multi-Tenant

Infrastructure
  MySQL 8, Hangfire, SignalR, Rate Limiter
```

### Multi-Tenant Veri Izolasyonu Akisi

```
HTTP Istegi --> TenantMiddleware --> Cookie'den SchoolId Al
                     |
              TenantProvider.SetTenantId(schoolId)
                     |
              AppDbContext.CurrentSchoolId = schoolId
                     |
              Global Query Filter: WHERE SchoolId = @id
                     |
              Sadece o okulun verileri doner
```

### CQRS-Benzeri Servis Yapisi

| Tip | Servisler | Sorumluluk |
|---|---|---|
| Command | ExamSessionCommandService, SeatingCommandService, ExamDocumentService | Veri degistiren islemler |
| Query | ExamSessionQueryService, SeatingQueryService, SeatingValidationService | Salt-okunur sorgular |
| Domain | ExamDistributionService | Sinav dagitim algoritmasi |
| Infrastructure | PdfService, ExcelService, EmailService, MemoryCacheService | Altyapi servisleri |

---

## Teknoloji Yigini

### Backend
| Teknoloji | Versiyon | Kullanim |
|---|---|---|
| ASP.NET Core MVC | 9.0 | Web framework, Razor Views |
| Entity Framework Core | 9.0 | ORM, Migration, Global Query Filter |
| Pomelo.EntityFrameworkCore.MySql | 9.0 | MySQL EF Core saglayici |
| SignalR | Built-in | Gercek zamanli WebSocket iletisimi |
| Hangfire | 1.8.23 | Arka plan is kuyrugu |
| iText7 | 9.5 | PDF uretimi ve birlestirme |
| NPOI | 2.7.2 | Excel okuma/yazma |
| FreeSpire.Doc | 12.2 | Word belge islemleri |

### Veritabani ve Altyapi
| Teknoloji | Kullanim |
|---|---|
| MySQL 8.0 | Ana veritabani + Hangfire storage |
| In-Memory Cache | Lisans bilgisi, 2FA kodlari, OTP |

### Guvenlik
| Teknoloji | Kullanim |
|---|---|
| Cookie Authentication | Oturum yonetimi |
| PasswordHasher (PBKDF2) | Sifre hashleme |
| CSRF (AntiForgeryToken) | Form guvenligi |
| Rate Limiting | DDoS korumasi |
| 2FA (E-posta OTP) | Iki faktorlu dogrulama |

---

## Veritabani Tasarimi

### Entity-Relationship Yapisi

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

GlobalAnnouncements (Tenant-bagimsiz)
ContactMessages     (Tenant-bagimsiz)
SystemLogs          (Tenant-filtrelemeli)
```

### Tablo Sayisi: 18 tablo

| Kategori | Tablolar |
|---|---|
| Cekirdek | Schools, Users, AcademicYears |
| Akademik | StudentGroups, Students, Courses |
| Sinav Motoru | ExamSessions, ExamAssignments, ExamAssignmentGroups, ExamSessionHalls, SessionPlacements |
| Altyapi | ExamHalls |
| Lisans | LicenseKeys |
| Destek | SupportTickets, TicketMessages, ContactMessages |
| Sistem | SystemLogs, GlobalAnnouncements |

### Performans Indeksleri: 17 bilesik indeks
- (SchoolId, IsActive) ile Tenant filtreleme hizlandirma
- (SchoolId, StudentNumber) ile ogrenci arama
- (ExamSessionId, ExamHallId) ile Placement sorgulari
- Username uzerinde UNIQUE indeks

---

## Guvenlik Altyapisi

### Katmanli Guvenlik Modeli

```
Rate Limiting
  IP bazli: 60 istek/dk/IP
  Sunucu geneli: 3000 istek/dk
      |
HTTPS Redirect + Forwarded Headers
  Reverse Proxy destegi (Cloudflare uyumlu)
      |
Cookie Auth + 2FA
  E-posta OTP, 5 dk TTL
      |
CSRF Protection
  Global AntiForgery
      |
Tenant Isolation
  EF Core Global Query Filter, DB seviyesinde izolasyon
      |
License Enforcement
  BaseTenantController ile suresi dolani engelleme
      |
File Validation
  Extension blacklist + whitelist + Magic Number kontrolu
```

### Guvenlik Detaylari

| Ozellik | Uygulama |
|---|---|
| Zincirleme Rate Limiting | IP bazli (60/dk) + sunucu geneli (3000/dk), IP Spoofing'e karsi cift katman |
| 2FA Dogrulama | E-posta ile 6 haneli OTP, MemoryCache tabanli, tek kullanimlik GUID token |
| Sifre Guvenligi | PBKDF2 hashleme + otomatik eski sifre migration |
| Dosya Yukleme | Extension blacklist + whitelist + Magic Number (binary header) dogrulama |
| Impersonation | SuperAdmin gölge giris yapabilir, OriginalAdminId claim ile geri donebilir |
| E-posta Degisikligi | 3 adimli OTP dogrulama (mevcut mail, yetkilendirme, yeni mail) |

---

## Dagitim Algoritmasi

Projenin cekirdegi olan sinav dagitim algoritmasi su adimlari izler:

```
1. Sinav oturumunu ve atanan salonlari yukle
2. Salonlarin koltuk haritasini cikar (LayoutString veya Grid bazli)
3. Ders-Sinif eslestirmesinden ogrenci havuzlarini olustur
4. Ogrencileri karistir (Randomize), adaletli dagilim icin
5. Ozel ihtiyacli ogrencileri sabit koltuklarina yerlestir (oncelikli)
6. Ana dongu: Her koltuk icin en kalabalik gruptan aday sec
     Koltuk guvenli mi? (IsSeatSafe kontrolu)
       Evet --> Yerlestir
       Hayir --> Sonraki grubu dene
     Hicbir grup uygun degilse --> Mecburi yerlestir (kural ihlali say)
7. Sonuc: Yerlesim sayisi + Kalan ogrenci + Kural ihlali raporu
```

### Komsuluk Kurallari
- Ayni ders: Sol, sag, capraz komsu olamaz
- Ayni sinif: Sol, sag, capraz komsu olamaz
- Tam arkasindaki koltuk: Kabul edilir (on-arka istisna)

---

## Performans Optimizasyonlari

| Optimizasyon | Detay |
|---|---|
| Response Compression | Brotli + Gzip (HTTPS dahil aktif) |
| Static File Caching | 7 gun Cache-Control: public |
| In-Memory Cache | Lisans bilgisi 12 saat, 2FA kodlari 5 dk |
| AsNoTracking | Tum okuma sorgularinda EF change tracking kapali |
| Execution Strategy | MySQL retry-on-failure (3 deneme, 5 sn) |
| Composite Indexes | 17 adet performans odakli bilesik indeks |

---

## Proje Yapisi

```
Kelebek360/
  Controllers/              13 MVC Controller
    AccountController         Giris, 2FA, Kayit, Sifre Sifirlama
    BaseTenantController      Ortak yetkilendirme + lisans kontrolu
    ExamSessionsController    Sinav CRUD + Dagitim + Oturma Editoru
    SuperAdminController      Platform yonetimi
    HomeController            Dashboard + Landing Page
    StudentsController        Ogrenci CRUD + Excel Import
    CoursesController         Ders yonetimi
    HallsController           Salon yonetimi (Gorsel Kroki Editoru)
    StudentGroupsController   Sinif/Sube yonetimi
    SpecialStudentsController Ozel ihtiyacli ogrenci yonetimi
    SettingsController        Okul ayarlari
    LicenseController         Lisans aktivasyonu
    SupportController         Destek bileti sistemi

  Services/
    Interfaces/             13 servis arayuzu
    Implementations/        13 servis implementasyonu
      ExamDistributionService   Dagitim algoritmasi
      PdfService                iText7 ile PDF uretimi
      ExcelService              NPOI ile Excel islemleri
      ...

  Models/                   20 Entity + 15 ViewModel + Enum
  Data/                     EF Core DbContext + Global Query Filters
  Middlewares/              Tenant cozumleme middleware
  Hubs/                     SignalR gercek zamanli iletisim
  Helpers/                  Dosya dogrulama + Hangfire yetkilendirme
  ViewComponents/           Duyuru bileseni
  Views/                    13 View dizini + Shared layout
  Migrations/               EF Core migration dosyalari
  wwwroot/                  Statik dosyalar (CSS, JS, uploads)
```

---

## Proje Istatistikleri

| Metrik | Deger |
|---|---|
| Toplam Controller | 13 |
| Toplam Servis | 13 Interface + 13 Implementasyon |
| Veritabani Tablosu | 18 |
| Entity Model | 20 |
| ViewModel | 15 |
| Veritabani Indeksi | 17 bilesik |
| Backend Boyutu | ~320 KB |
| Hedef Framework | .NET 9.0 |
| Veritabani | MySQL 8.0 |
| Mimari Desen | Multi-Tenant SaaS + CQRS-benzeri |

---

## Gelistiriciler

**Zahid Berat Gundem** · **Omer Kuzey Aksu**

Bu proje, Turkiye'deki okullarin sinav organizasyon sureclerini dijitallestirmek amaciyla sifirdan tasarlanip gelistirilmistir.

---

## Lisans

Bu proje tescilli yazilimdir (Proprietary). Kaynak kodlari gizlidir. Tum haklari saklidir.

---

<div align="center">

*Kelebek360 -- Her sinav, mukemmel bir planlama hak eder.*

</div>
