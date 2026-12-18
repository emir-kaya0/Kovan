# Kovan

Kovan, Windows 10 ve 11 için düzenli bir uygulama yöneticisidir. Seçtiğin uygulamaları kendi belirlediğin kök klasörlerin (`C:\Kovan`, `D:\Kovan`) altında kategori klasörlerine kurar. Kurulumdan önce ve sonra sistemi tarayıp uygulamanın bıraktığı dosya, klasör, kısayol ve kayıt defteri izlerini kendi veritabanına kaydeder. Bir uygulamayı kaldırdığında da yalnızca ona ait bu kayıtlı izleri önizleme ve onay sonrasında temizler.

## Ekran görüntüleri

| Uygulamalar kataloğu | Uygulama sayfası |
| --- | --- |
| ![Uygulamalar](ekranlar/1-uygulamalar.png) | ![Uygulama sayfası](ekranlar/15-uygulama-sayfasi.png) |

| Kaldırma önizlemesi | Ayarlar |
| --- | --- |
| ![Tamamen kaldır önizlemesi](ekranlar/4b-tamamen-kaldir-onizleme.png) | ![Ayarlar](ekranlar/3-ayarlar.png) |

## Özellikler

- **Düzenli kurulum:** Uygulamalar sabit NTFS disklerdeki kök klasörlerin altında kategori klasörlerine kurulur (ör. `C:\Kovan\Medya\VLC media player`). Birden fazla diske ayrı kök ekleyebilirsin.
- **İz takibi ve temiz kaldırma:** Kurulum öncesi/sonrası fark analiziyle uygulamanın eklediği dosya ve kayıt defteri öğeleri kaydedilir. Normal **Kaldır...** veya **Tamamen kaldır...** ile silmeden önce tam listeyi görürsün.
- **Toplu kurulum, güncelleme ve kaldırma:** Birden fazla uygulamayı seçip tek plan hâlinde sırayla kurabilir, güncelleyebilir ya da kaldırabilirsin.
- **Güncelleme denetimi:** Yeni sürüm kaynağı tanımlı uygulamalar için yeni sürümleri kontrol eder, onaylarsan manifesti günceller. Kovan'ın kendi güncellemeleri kriptografik olarak imzalıdır (ECDSA P-256) ve kullanıcı onayı olmadan kurulmaz.
- **Format sonrası geri kurulum:** Kurulu uygulamalarının listesini, köklerini ve ortam ayarlarını `.kovan.json` dosyasına dışa aktarıp başka bir bilgisayarda veya format sonrasında tek onayla sırayla geri kurabilirsin.
- **Kayıt defteri yedekleri:** Her kaldırmadan önce silinecek kayıt defteri girdileri 30 gün süreyle yedeklenir ve Ayarlar'dan yalnızca eksik olanlar geri alınabilir.
- **Veri klasörü yönlendirmesi (isteğe bağlı):** Uygulamaların `AppData` / `ProgramData` altında açtığı klasörler kökteki `_Veri` klasörüne alınabilir (eski yerde yönlendirme bırakılır).

## İndirme ve kurulum

1. [Releases](../../releases) sayfasından güncel `Kovan.exe` dosyasını indir.
2. `Kovan.exe` dosyasına çift tıkla ve Windows'un yönetici izni (UAC) isteğini onayla.
   - Kovan dijital olarak imzalı olmadığı için Windows **"Windows kişisel bilgisayarınızı korudu"** (SmartScreen) uyarısı gösterebilir. **Ek bilgi → Yine de çalıştır**'a bas. Dosyanın değişmediğini Releases sayfasındaki SHA256 özetiyle karşılaştırarak doğrulayabilirsin (PowerShell: `Get-FileHash .\Kovan.exe`).
3. İlk açılışta açılan **Kurulum Sihirbazı** adımlarını izle:

   ![Kurulum sihirbazı](ekranlar/sihirbaz-kok.png)

   - Kök klasörünü seç (varsayılan `C:\Kovan`; istersen başka bir sabit NTFS disk seçebilirsin).
   - Masaüstü ve Başlat menüsü kısayol seçeneklerini belirle ve **Kur**'a bas.
4. Sihirbaz Kovan'ı `C:\Kovan\_Kovan` klasörüne kopyalar, klasör izinlerini kilitler, seçtiğin kökü ekler ve Windows'un "Uygulamalar ve özellikler" listesine kaydeder. Kurulum bitince indirdiğin kurulum dosyasını silebilirsin.

## Sistem gereksinimleri

- **İşletim sistemi:** Windows 10 veya Windows 11 (64-bit)
- **Disk:** Kovan kökleri için sabit bir NTFS disk (çıkarılabilir USB sürücüler kök olarak kullanılamaz)
- **Yetki:** Kurulum ve kaldırma işlemleri için yönetici yetkisi (UAC)

## Güvenlik ilkesi

- **Sadece kayıtlı öğeler silinir:** Kovan yalnızca kendi veritabanında ilgili uygulamaya ait kayıtlı öğeleri siler; Kovan dışında kurulmuş programlara (**Diğer programlar**) dokunmaz.
- **Önce önizleme, sonra onay:** Hiçbir kaldırma işlemi sen silinecek listeyi görüp onaylamadan başlamaz.
- **Sistem koruması:** Windows, System32, Program Files kökü ve ortak sistem alanları asla silinmez.
- **Kilitli klasör ve imzalı güncelleme:** `C:\Kovan\_Kovan` klasörü yalnızca yöneticilerin yazabileceği şekilde kilitlidir; Kovan'ın kendi güncellemeleri imza doğrulamasından geçmeden kabul edilmez.
- **Doğrulanmış indirmeler:** Uygulama kurulum dosyaları resmi kaynaklardan indirilir ve SHA256 özeti doğrulanır.

## Kılavuz ve sık sorulan sorular

Adım adım kullanım talimatları, sık sorulan sorular ve sorun giderme için [Kullanım Kılavuzu (KILAVUZ.md)](KILAVUZ.md) sayfasına bak. Aynı sık sorulan sorulara Kovan içindeki sol menüden **Yardım** sayfasıyla da ulaşabilirsin.

## Lisans

Kovan ücretsizdir, ancak kaynak kodu kapalıdır (freeware); kişisel ve ticari bilgisayarlarda ücretsiz kullanabilir, değiştirmeden paylaşabilirsin. Uygulama "olduğu gibi" sunulur ve hiçbir garanti verilmez; kullanım öncesinde önemli verilerini yedeklemen gerekir. Ayrıntılı kullanım koşulları için [LICENSE.md](LICENSE.md), Kovan içinde yer alan üçüncü taraf kütüphane ve yazı tipleri için [UCUNCU-TARAF.md](UCUNCU-TARAF.md) dosyasına bak.

---

## English

Kovan is an application manager for Windows 10 and 11 (64-bit) that installs chosen apps into organized category folders under user-defined roots such as `C:\Kovan` or `D:\Kovan`. Before and after each installation, Kovan scans the system and records added files, folders, shortcuts, and registry entries in its local SQLite database. When uninstalling, it always shows a full preview of items to be removed and asks for confirmation before deleting only the entries owned by that app, never touching system directories or apps installed outside Kovan. It supports batch install/update/uninstall, export/import of app lists (`.kovan.json`) for reinstalling after a clean Windows setup, 30-day registry uninstall backups, and cryptographically signed self-updates. Download `Kovan.exe` from Releases, run it with administrator permission (UAC), and follow the setup wizard to get started. Kovan is not code-signed, so Windows SmartScreen may warn you: click **More info → Run anyway**, and compare the SHA256 hash shown on the Releases page if you want to verify the file.
