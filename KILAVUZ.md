# Kovan Kullanım Kılavuzu

Bu kılavuz Kovan'ı ilk kurulumdan günlük kullanıma ve sorun gidermeye kadar adım adım anlatır. Kovan içindeki sol menüdeki **Yardım** sayfası da buradaki bilgilerin kısa bir özetini içerir.

## İçindekiler

1. [Kurulum sihirbazı](#1-kurulum-sihirbazı)
2. [Uygulama kurma](#2-uygulama-kurma)
3. [Toplu kurulum, güncelleme ve kaldırma](#3-toplu-kurulum-güncelleme-ve-kaldırma)
4. [Kaldırma ve "Tamamen kaldır"](#4-kaldırma-ve-tamamen-kaldır)
5. [Güncellemeler ve internet kullanımı](#5-güncellemeler-ve-internet-kullanımı)
6. [Köklerin ve veri klasörlerinin yönetimi](#6-köklerin-ve-veri-klasörlerinin-yönetimi)
7. [Liste dışa / içe aktarma](#7-liste-dışa--içe-aktarma)
8. [Kaldırma yedekleri](#8-kaldırma-yedekleri)
9. [Kovan'ı kaldırma](#9-kovanı-kaldırma)
10. [Sorun giderme](#10-sorun-giderme)

---

## 1. Kurulum sihirbazı

`Kovan.exe` dosyasını ilk kez açtığında (yönetici izni / UAC onayından sonra) 4 adımlı kurulum sihirbazı açılır:

1. **Hoş geldin:** Kovan'ın ne yapacağını ve kendi dosyalarının `C:\Kovan\_Kovan` klasörüne yerleşeceğini özetler.
2. **Kök klasör:** Uygulamaların kurulacağı ilk kökü seçersin (varsayılan `C:\Kovan`). Bilgisayarındaki uygun sabit NTFS diskler listelenir; istersen **Başka klasör seç** ile farklı bir klasör belirleyebilirsin. USB gibi çıkarılabilir diskler kök olarak seçilemez.
3. **Seçenekler:** Masaüstü ve Başlat menüsü kısayollarının oluşturulup oluşturulmayacağını seçer, yapılacak işlemlerin özetini görüp **Kur**'a basarsın.
4. **Kurulum:** Kovan kendini ve uygulama manifestlerini `C:\Kovan\_Kovan` klasörüne kopyalar, bu klasörün izinlerini yalnızca yöneticilerin yazabileceği şekilde kilitler, seçtiğin kökü ekler, kısayolları ve Windows'un **Uygulamalar ve özellikler** kaydını oluşturur. Bitince Kovan'ı doğrudan açabilir ve indirdiğin ilk `Kovan.exe` dosyasını silebilirsin.

---

## 2. Uygulama kurma

1. Sol menüden **Uygulamalar** sayfasına gel. Kategori çiplerini, durum filtrelerini veya arama kutusunu kullanarak istediğin uygulamayı bul.
2. Uygulama kartındaki **Kur** düğmesine bas ya da karta tıklayıp uygulama sayfasından kurulumu başlat.
3. Kurulum seçeneklerinde hedef kökü (birden fazla kökün varsa) ve varsa ortam/kurulum seçeneklerini seç.
4. Kovan kurulum dosyasını resmi kaynaktan indirir, SHA256 doğrulamasını yapar, kurulum öncesi sistemi tarar ve kurulumu çalıştırır.
5. Kurulum sonrası sistem tekrar taranır; aradaki farklar (dosya, klasör, kısayol, kayıt defteri girdileri) o uygulamaya ait olarak `kovan.db` veritabanına kaydedilir.
6. Uygulamalar kökün altında kategori klasörlerine yerleşir (ör. `C:\Kovan\Medya\VLC media player`).

---

## 3. Toplu kurulum, güncelleme ve kaldırma

Birden fazla uygulamayı tek tek beklemek yerine sırayla işleyebilirsin:

1. **Uygulamalar** sayfasında kartların üzerindeki onay kutularını işaretle (veya üstteki **Tümünü seç** kutusunu kullan).
2. Alt kısımda açılan toplu işlem çubuğundan yapmak istediğin işlemi (toplu kur, güncelle veya kaldır) seç.
3. İşlem başlamadan önce hangi uygulamaların hangi sırayla işleneceğini gösteren **Plan** ekranı açılır. Onayladığında Kovan uygulamaları sırayla işler.
4. İstersen çalışan kuyruğu **Durdur** düğmesiyle durdurabilirsin: henüz başlamamış uygulamalar atlanır; indirme sürüyorsa durur, başlamış bir kurulum/kaldırma programı ise bozulma olmaması için bitene kadar beklenir.

---

## 4. Kaldırma ve "Tamamen kaldır"

Kurulum sırasında kaydedilen her öğeye bir güven derecesi atanır (**yüksek** veya **düşük**):

- **Kaldır... (normal kaldırma):** Güvenli varsayılandır. Önce uygulamanın kendi kaldırıcısı çalışır, ardından yüksek güvenli kayıtlı öğeler silinir; düşük güvenli öğeler ve istersen kullanıcı verisi korunur.
- **Tamamen kaldır...:** Yüksek güvenli öğelerin yanında düşük güvenli öğeleri, kullanıcı verisini ve kilitli kayıtları da temizler.

İki seçenekte de:
- Silme başlamadan önce **önizleme tablosu** gösterilir; sen onaylamadan hiçbir şey silinmez.
- Sadece veritabanında o uygulamaya kayıtlı öğeler silinir; Windows, System32, Program Files kökü ve ortak sistem alanlarına asla dokunulmaz.
- Listede hangi düğmenin öne çıkacağını **Ayarlar → Kaldırma ve denetim** bölümünden seçebilirsin (iki seçenek de uygulama sayfasında her zaman bulunur).

> **Not — "Diğer programlar" neden kaldırılamıyor?**  
> Sol menüdeki **Diğer programlar** sayfası, Kovan dışında kurulmuş programları yalnızca bilgi amaçlı gösterir. Kovan bu programların kurulumunu izlemediği için hangi dosyanın onlara ait olduğunu bilmez; bu yüzden Kovan içinden silinmezler. Onları Windows **Ayarlar → Uygulamalar** üzerinden kaldırabilirsin.

---

## 5. Güncellemeler ve internet kullanımı

### Uygulama güncellemeleri ("Güncellemeleri denetle")
- **Uygulamalar** sayfasının sağ üstündeki **Güncellemeleri denetle** düğmesi kurulu uygulamaların yeni sürümü için GitHub, winget ya da yayıncı sayfasını kontrol eder (kendi kendini güncelleyenler hariç).
- Kurulu olmayan bir uygulamanın yeni sürümüne, kurulum ekranını açtığında bakılır. **Tüm kataloğu denetle** hepsine birden bakar; uzun sürer ve GitHub'ın saatlik sınırına takılabilir.
- Bulunan yeni sürümler **Yeni sürümler** ekranında eski ve yeni sürüm/adres bilgileri yan yana olacak şekilde gösterilir.
- Manifest ancak sen karttaki **Manifesti güncelle** düğmesiyle onaylarsan değişir (eski manifest yedeklenir). Ardından **Uygulamalar** veya **Güncellemeler** bölümünden **Güncelle...** diyerek yeni sürümü kurabilirsin.

### Kovan'ın kendi güncellemesi
- Kovan açılışta kendi yeni sürümünü arka planda sessizce denetler; yeni sürüm varsa pencerenin üstünde kehribar bir bildirim şeridi görünür. İstediğin zaman **Ayarlar → Güncellemeler → Şimdi denetle** ile de kontrol edebilirsin.
- Her Kovan sürümü kriptografik imza (**ECDSA P-256**) ile doğrulanır; imzası tutmayan paket reddedilir.
- Kovan kendi kendine kurulmaz; yalnızca sen **Güncelle...** deyip onayladığında ve Kovan kendi kilitli klasöründen (`C:\Kovan\_Kovan`) yönetici olarak çalışıyorsa güncellenir.

### Kovan ne zaman internete çıkar?
Kovan yalnızca şu durumlarda internete bağlanır:
1. Açılışta Kovan'ın kendi yeni sürümünü sessizce denetlerken.
2. Sen **Güncellemeleri denetle** düğmesine bastığında ya da bir uygulamanın kurulum ekranını açtığında yeni sürümü kontrol ederken.
3. Bir uygulamayı kurarken veya güncellerken kurulum dosyasını resmi kaynaktan indirirken.
4. Ayarlar'da **Kovan açılınca uygulama güncellemelerini denetle** açıksa (varsayılan kapalı) her açılışta.

Uygulama simgeleri Kovan ile birlikte gelir; katalogda gezinirken internete çıkılmaz.

---

## 6. Köklerin ve veri klasörlerinin yönetimi

### Kök ekleme ve yönetme
- **Ayarlar → Diskler ve Kovan Kökleri** bölümünden birden fazla sabit NTFS diske yeni kök ekleyebilir (`D:\Kovan` gibi), birini **Varsayılan** yapabilir veya listeden çıkarabilirsin.
- Bir kökü **Listeden çıkar** demek diskteki klasöre veya kurulu uygulamalara dokunmaz; yalnızca yeni kurulumlarda seçilebilecek kökler listesinden kaldırır.
- Kökler sabit NTFS disklerde olmalıdır; sürücü kökü (`C:\`), `Windows`, `Program Files` ve `ProgramData` kök olarak seçilemez.
- Kurulu uygulamalar kurulduktan sonra yerinden taşınmaz; hangi diske kurulduysa orada kalır.

### Veri klasörlerinin Kovan'a alınması (`_Veri`)
- **Ayarlar → Veri klasörleri** altındaki **"Uygulamaların veri klasörlerini de Kovan'a al"** seçeneği açıkken, kurulan uygulamanın `AppData` veya `ProgramData` altında oluşturduğu klasörler kökteki `_Veri` klasörüne taşınır ve eski konumda bir yönlendirme (**junction**) bırakılır.
- Uygulama bunu fark etmez ve normal çalışmaya devam eder. Windows'un ve başka programların ortak klasörlerine dokunulmaz, taşınamayanlar yerinde kalır.
- Bu ayarı kapatırsan daha önce kurulmuş uygulamalar değişmez; yalnızca bundan sonraki kurulumlar etkilenir.

---

## 7. Liste dışa / içe aktarma

Format atmadan önce veya yeni bir bilgisayara geçerken kullandığın uygulamaları kolayca taşıyabilirsin:

1. **Ayarlar → Dışa / İçe Aktar → Dışa aktar** düğmesine bas ve `.kovan.json` dosyasını güvenli bir yere kaydet.
2. Format sonrası veya yeni bilgisayarda Kovan'ı kurduktan sonra **İçe aktar** düğmesiyle bu dosyayı seç.
3. Kovan kurulacak uygulamaların önizlemesini gösterir; tek onayla hepsi sırayla kurulur.

> **Önemli:** `.kovan.json` dosyası yalnızca kurulu uygulamaların listesini, kök bilgilerini ve ortam ayarlarını içerir; uygulama dosyalarının, ayarlarının veya kişisel verilerinin kendisini yedeklemez.

---

## 8. Kaldırma yedekleri

- Her uygulama kaldırma işleminden önce, silinecek kayıt defteri (registry) girdileri otomatik olarak yedeklenir ve **30 gün** saklanır (`C:\Kovan\_Kovan\yedekler`).
- **Ayarlar → Kaldırma yedekleri** bölümünden geçmiş yedekleri görebilir, **Klasörü aç** ile yedek klasörüne ulaşabilir veya bir yedeği seçip **Geri al...** diyebilirsin.
- **Geri al...** yalnızca şu an sistemde eksik olan kayıt defteri girdilerini geri koyar; var olan kayıtların üstüne yazmaz ve hiçbir şey silmez.
- Dosyalar yedeklenmediği için bu işlem kaldırılmış bir uygulamayı çalışır hâle getirmez; yanlışlıkla silinen bir kayıt defteri girdisini kurtarmak içindir. (Yedek klasöründeki `.reg` dosyasına doğrudan çift tıklamak var olan kayıtların üstüne yazabileceği için mümkünse Kovan içindeki **Geri al...** düğmesini kullan.)

---

## 9. Kovan'ı kaldırma

- Kovan, Windows'un **Uygulamalar ve özellikler** listesinde görünür ve oradan kaldırılabilir.
- Kovan'ı kaldırdığında, Kovan aracılığıyla kurduğun uygulamalar diskte yerinde kalır.
- Kovan ile kurduğun uygulamaları da silmek istiyorsan, Kovan'ı kaldırmadan önce onları Kovan içinden kaldırman gerekir.

---

## 10. Sorun giderme

- **Günlükler (loglar) nerede?**  
  Kurulum, MSI kaldırma ve arayüz hata günlükleri `C:\Kovan\_Kovan\logs` klasöründe tutulur. Bir hata aldığında en güncel tarihli dosyayı açıp ayrıntıları görebilirsin.
- **Yarım kalmış kurulum veya eksik dosya:**  
  Bir kurulum elektrik kesintisi veya hata nedeniyle yarım kaldıysa uygulama listede **yarım kalmış** olarak görünür. Uygulama sayfasından kaldırmayı tekrar çalıştırarak kalan kayıtları temizleyebilir ya da onarımı deneyebilirsin.
- **Kurulu uygulamaları topluca kontrol etme:**  
  **Ayarlar → Kaldırma ve denetim → Hepsini denetle** düğmesi, kurulu tüm uygulamaların klasörlerini, kaldırma kayıtlarını ve bağlantılarını yalnızca okuyarak denetler; eksik dosya varsa bildirir.
- **Önbellek temizliği:**  
  **Ayarlar → Önbellek → Önbelleği temizle** düğmesi indirilen kurulum dosyalarını, snapshot'ları ve 30 günden eski günlük ile kayıt defteri yedeklerini temizler. Kurulu uygulamaları etkilemez.
- **Kovan klasörü neden değiştirilemiyor?**  
  `C:\Kovan\_Kovan` klasörü güvenlik nedeniyle kilitlidir (yalnızca yöneticiler yazabilir). Bu normal bir davranıştır ve Kovan'ın veritabanını (`kovan.db`) ve program dosyalarını korur.

---

## English

This guide walks through installing and using Kovan on Windows 10 and 11 (64-bit). Run `Kovan.exe` as administrator to complete the 4-step setup wizard, choose an NTFS root folder (such as `C:\Kovan`), and install apps individually or in batches into category folders. When uninstalling, choose between safe default **Uninstall** (keeps low-confidence items and optional user data) and **Full uninstall** (removes low-confidence items and user data as well); both always show a preview before deleting anything, and apps outside Kovan (**Other programs**) are read-only. You can check for app updates manually, receive cryptographically signed Kovan self-updates, export/import app lists via `.kovan.json`, and restore missing registry entries from 30-day uninstall backups in Settings. For troubleshooting, check logs in `C:\Kovan\_Kovan\logs`, run **Check all** in Settings, or uninstall Kovan itself from Windows **Apps & features** (apps installed via Kovan remain intact unless uninstalled first).
