# Nöbet ve Puantaj PRO — açık güncelleme kanalı

Bu depo yalnızca program dağıtım dosyalarıdır. Personel bilgileri, kurum kayıtları, puantaj, SQLite veya JSON yedekleri, erişim anahtarları yayınlanmaz.

**V1.0.79 ve sonrası:** Programdaki Yenile düğmesi bu depodan anahtarsız güncelleme alır. Bir kez tam kurulum ZIP'ini indirip ayıklayın. KUTUPHANE_KUR.cmd gerekirse çalışma ortamını kurar; BASLAT.cmd programı açar. Mevcut kayıtlar Windows kullanıcı veri klasöründe korunur.

- [En güncel tam paket](https://github.com/ferdiisik16-droid/Nobet-Puantaj-PRO-Guncelleme/raw/refs/heads/main/Nobet_Puantaj_PRO_V1.0.90.zip)
- update.json ve LATEST.txt otomatik güncelleme bilgisidir.

## Sürüm yayınlama kuralı

Her yeni sürüm için standart `Nobet_Puantaj_PRO_Vx.y.z.zip` adıyla **tam** paket hazırlayın. İçinde `KUTUPHANE_KUR.cmd`, `BASLAT.cmd`, `MASAUSTU_SIMGE_OLUSTUR.cmd` ve uygulama dosyaları mutlaka bulunsun. ZIP bütünlüğünü, sürümü ve SHA256 özetini doğrulayın; yalnız izinli program dosyalarını ekleyin. Ardından ZIP, `update.json`, `LATEST.txt` dosyalarını aynı Git commit'inde yayınlayın. Eski özel depo ve yerel personel verileri gizli kalır.

## Korunacak geliştirme kuralları — V1.0.86

Son kullanıcı testi (17.12.2026): V1.0.85 → V1.0.86 Yenile ile başarılı. Yeniden Yenile yapıldığında GitHub Raw ve API ayrı ayrı V1.0.86 döndürdü; iki kaynak sürümü doğruladı. Yeni geliştirmelerde V1.0.86 veya daha yeni doğrulanmış paket temel alınmalıdır.

### Güncelleme ve güvenlik
- Yenile, sabit açık GitHub Raw ve API kanallarını bağımsız, önbellek atlatan isteklerle kontrol eder. Python TLS hatasında güvenli Windows yerleşik HTTPS (curl) alternatifini dener. TLS sertifika doğrulaması devre dışı bırakılmaz; erişim anahtarı istenmez.
- İki kaynak aynı sürümü ve paket SHA-256 özetini doğrularsa **Güncel**; yalnız bir kaynak mevcut sürümü gösterirse **Kontrol tamamlandı · Raw/API** yazılır. Tek kaynak, iki kaynaklı kesin güncellik onayı sayılmaz. Teknik bağlantı ayrıntıları isteğe bağlı açılır. Eski/çelişkili sürüm ve her iki kaynağın başarısızlığı gerçek uyarı olarak gösterilir.
- Yeni sürüm önceden doğrulanmış ZIP olarak kullanıcı onayıyla yüklenir; SQLite ve program dosyaları yedeklenir. Başarıyla açıldığında **Vx.y.z yüklendi** gösterilir. Veri, personel ve geçmiş ay arşivi korunur.
- Yalnız program dosyaları yayınlanır; kişisel kayıtlar, SQLite, JSON yedekleri ve erişim anahtarları GitHub'a gönderilmez.

### Kıst nöbet
- Takvim & Ayarlar ekranındaki minimum başlama saati varsayılanı **08:00**, maksimum başlama saati varsayılanı **24:00**. Her iki alan elle değiştirilebilir, ayarlar kalıcı saklanır.
- Otomatik kıst nöbet başlangıcı iki sınır dahil bu aralıkta olmalıdır. Bitiş aynı gün veya ertesi gün olabilir. 24:00 ertesi günün 00:00 saatidir. Bu ayar yalnız başlangıcı sınırlar; bitiş için zorunlu gece yarısı şartı yoktur.
- Tam nöbet süreleri, iki zorunlu nöbet yeri, dinlenme ve çakışma kontrolleri, izin ve fazla mesai kuralları, geçmiş ay ve personel kayıtları korunur. İzin veya başka bir kural nedeniyle çözüm mümkün değilse kural gevşetilmez; kalan eksik/açık süre bildirilir.

Yeni sohbet veya geliştirme oturumunda önce `LATEST.txt` ve güncel ZIP'i kontrol edin, bu kuralları koruyarak değişiklik yapın. Test sonuçlarını gerçek yapılan testler ile benzetimler ayrılmış halde raporlayın.

### Ardışık nöbet kuralı — V1.0.89 (otomatik kısıt, manuel onay)
- Otomatik planlamada aynı kişi iki ardışık takvim gününe yazılmaz; 3 ve 5 Aralık gibi arada en az bir boş takvim günü bulunuyorsa nöbet uygundur. Gün aşırı nöbet için uyarı verilmez.
- Önceki ayın son günü/sonraki ayın ilk günü, Aralık–Ocak ve artık yıl Şubat–Mart sınırları dahil ardışık gün sayılır. Otomatik tam/kıst nöbet ve otomatik izin planında ardışık atama engellenir. Manuel personel seçimi ve kıst devir tarihli uyarı + Tamam/İptal ile istisna yapılabilir. Excel nöbet aktarımı önizlemesinde uyarıların kabul edilmesi gerekir. Ay/yıl sınırlarına ilişkin manuel uyarılar da aynı şekilde onaylanabilir. Kullanıcı, çoğu işlevde manuel seçim ve uyarı/onay opsiyonunun korunmasını ister. Mevcut kayıtlar kendiliğinden silinmez.
- Aynı gün çift nöbet, gerçek saat çakışması ve 24 saatten uzun kesintisiz nöbet engellenmeye devam eder. V1.0.86 başarılı Yenile/TLS mekanizması değiştirilmedi.

### Geçmiş ay uyarısı — V1.0.88
Önceden liste oluşturulmuş ayın uyarısı büyük, kalın ve ünlem simgeli, yavaşça yanıp sönen çerçeveyle belirgin gösterilir. Yazı sabit ve okunabilir kalır; azaltılmış hareket tercihinde animasyon kapalıdır. Önceki Aylar yönlendirmesi ve kayıt koruması korunur.

### Bağımsız izin dönemi — V1.0.90
- Personel > İzin, Mazeret Ve Nöbet Yazılmayacak Günler ekranı cihazın güncel takvim yılı ve ayıyla başlar. Yıl, ay ve Güncel dönem düğmesi bulunur; ana nöbet/puantaj dönemi değiştirilmez.
- Geriye dönük izin kaydı, silme, özel izin türü, gün sayısı ve istatistikler seçilen dönemi kullanır; artık yıllar ve varsa kayıtlı gün türleri korunur. Yeni boş dönemlerde mevcut resmî tatil takvimi uygulanır. Geçmiş yıllık izin girişi mevcut net kalan bakiyeyi varsayılan olarak azaltmaz; kullanıcı ayrıca kutuyu işaretlerse yeni günler bakiyeden düşülür. Aylık mesaiden düşme seçeneği ayrıca korunur. Arşivlenmiş rapor kopyaları kendiliğinden değiştirilmez.
- Otomatik yıllık izin planı Personel ekranında seçili izin döneminde, nöbet ekranında ana planlama döneminde çalışır. Arşiv koruması ve kullanıcı onayı korunur.
