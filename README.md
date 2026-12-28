# Nöbet & Puantaj PRO — açık güncelleme kanalı

Bu depo yalnızca program dağıtım dosyalarıdır. Personel bilgileri, kurum kayıtları, puantaj, SQLite veya JSON yedekleri, erişim anahtarları yayınlanmaz.

**V1.0.79 ve sonrası:** Programdaki Yenile düğmesi bu depodan anahtarsız güncelleme alır. Bir kez tam kurulum ZIP'ini indirip ayıklayın. KUTUPHANE_KUR.cmd gerekirse çalışma ortamını kurar; BASLAT.cmd programı açar. Mevcut kayıtlar Windows kullanıcı veri klasöründe korunur.

- [En güncel tam paket](https://github.com/ferdiisik16-droid/Nobet-Puantaj-PRO-Guncelleme/raw/refs/heads/main/Nobet_Puantaj_PRO_V1.0.214.zip)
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

### Bağımsız izin dönemi — V1.0.91
- Personel > İzin, Mazeret Ve Nöbet Yazılmayacak Günler ekranı cihazın içinde bulunduğu ayın bir sonrasıyla başlar. Aralıkta sonraki yılın Ocak ayı açılır. Yıl, ay ve aynı bir sonraki aya döndüren Güncel dönem düğmesi bulunur; ana nöbet/puantaj dönemi değiştirilmez.
- Geriye dönük izin kaydı, silme, özel izin türü, gün sayısı ve istatistikler seçilen dönemi kullanır; artık yıllar ve varsa kayıtlı gün türleri korunur. Yeni boş dönemlerde mevcut resmî tatil takvimi uygulanır. Geçmiş yıllık izin girişi mevcut net kalan bakiyeyi varsayılan olarak azaltmaz; kullanıcı ayrıca kutuyu işaretlerse yeni günler bakiyeden düşülür. Aylık mesaiden düşme seçeneği ayrıca korunur. Arşivlenmiş rapor kopyaları kendiliğinden değiştirilmez.
- Otomatik yıllık izin planı Personel ekranında seçili izin döneminde, nöbet ekranında ana planlama döneminde çalışır. Arşiv koruması ve kullanıcı onayı korunur.

### Manuel ek kişi sütunları — V1.0.91
- Ana iki nöbet yeri korunur. Sağdaki + Kişi düğmesiyle seçili aya manuel ek sütunlar açılır; her satırda personel, başlangıç ve süre (0,5–24 saat) girilir. Boş satırda saatleri kişiden önce seçebilirsiniz. Ek sütunlar ay bazında saklanır; sütun silme açık onay gerektirir. Eski tek ek nöbet sütunu da düzenlenebilir.
- Ek çalışma puantaj, fazla mesai, istatistikler, arşiv ve yazdırma/Excel raporunda hesaplanır. Gerçek saat çakışması, aynı gün çift görev ve kesintisiz 24 saati aşma engelleri devam eder; ardışık gün ve diğer manuel uyarılar onayla aşılabilir. Otomatik ana dağıtım yeni manuel sütun açmaz, mevcut ek kayıtları korur; otomatik kıstın üçüncü nöbetçi onayı aynen korunur. Geçmiş arşivlerin otomatik değişimi yoktur.
- Excel içe aktarma iki ana tam nöbet şablonuyla sınırlı kalır; ek kayıtlar ek sütun ekranından veya tam yerel yedekten alınır. Mevcut ek nöbetli liste otomatik yıllık izin planında kendiliğinden yeniden kurulmaz. Çok sütunlu yazdırma için geniş sayfa düzeni, çok fazla sütun için Excel tercih edilir.

### İzin tablosunda tarih aralığı — V1.0.92
- Aynı personel ve aynı izin türü için kesintisiz takvim günleri tek satırda, başlangıç/bitiş tarihi ve toplam gün sayısıyla gösterilir. Farklı türler ve arada boş tarih bulunan dönemler ayrı satırlardır. Örneğin 7–11 Aralık yıllık izin tek satırda 5 gün, toplam 40 saat (iş günleri 8 saat ise).
- Mesaiden düşülen saatlerin toplamı gösterilir; aynı aralık içinde farklı düşüm tercihleri varsa kısmi düşüm belirtilir. Satırın Sil düğmesi tüm gösterilen aralığı açık onayla siler; üstteki Aralığı sil alanından kısmi silme yapılabilir. Günlük kaynak verisi ve mevcut bakiye/istatistik/puantaj hesaplamaları değişmez.

### İzin tablosu düzenleme ve sıra numaraları — V1.0.93
- İzin tablosunda yalnızca kayıtlı izin aralıkları gösterilir. Sütun sırası: Sıra No, Ad Soyad, İzin Türü, İzindeki Tarih Aralığı, İzinli Gün Sayısı, Aylık Mesaiden Düşülsün, İşlem (Düzenle/Sil). Aynı personelin ayrı kayıtları ayrı satır numarası alır.
- Düzenle penceresinde personel, başlangıç ve bitiş günü, izin türü, aylık mesaiden düşme ve geçmiş yeni yıllık izinlerin bakiyeden düşme tercihi değiştirilebilir. İşlem eski ve yeni aralığı tek kayıtla günceller; başka izinle çakışırsa onay sorulur. Aynı kişi için zaten net bakiyeye dahil edilmiş yıllık izin günlerinin tarih düzeltmesi yeniden bakiye düşürmez. V92 günlük kayıt/gruplama ve onaylı silme kuralları korunur; mesaiden düşüm özeti ayrı tablo sütununda, türün üzerine gelince ve Düzenle penceresinde görünür.
- Personel Yönetimi sürükle-bırak tutamacının yanında gerçek sıra numarası, Puantaj, İstatistikler ve mesai özetlerinde görünen sıraya göre numara bulunur. Resmî puantaj/istatistik çıktı biçimleri değiştirilmez.

### İzin tablosunda düşüm tercihi — V1.0.94
Aylık Mesaiden Düşülsün sütunu, izin aralığının kayıtlı tercihini Evet / Hayır / Kısmen ve düşülen toplam saat olarak doğrudan gösterir. Ekle ve Düzenle ile değişen tercihler anında satıra yansır. Günlük kaynak verisi, gruplama, bakiye ve hesaplar aynen korunur.

### Aylık normal mesai — V1.0.95
Aylık Normal Mesai kartı saat toplamının yanında normal mesai saati sıfırdan büyük takvim günlerini gösterir. Örnek: Aralık 2026, 184 saat · 23 gün. Yarım ve özel süreler kendi gerçek saatiyle hesaplanır; kısa gün sayısı ve gerekiyorsa tam gün karşılığı ayrı belirtilir. Mevcut takvim ve mesai hesapları korunur.

### Uzun dönem istatistik ve yerel arşiv — V1.0.96
- Ana plan, bağımsız izin dönemi ve istatistik tarih seçimleri 1900–2199 arasındadır. Kayıtlı ayların tamamı seçilen aralığa dahil edilir; Önceki Aylar gerçek arşiv yıllarını listeler. Tarih nedeniyle otomatik ay/izin/nöbet/puantaj silinmez.
- Tüm durum kaydı 256 MB, JSON yedek dosyası 512 MB, SQLite yedeği 1024 MB teknik güvenlik sınırları; otomatik kurtarma listesi yalnız özetleri bellekte tutar. 600 aylık 7 personelli, yaklaşık 47 MB temsili arşivle istatistik, gerçek HTTP/SQLite kayıt, yedek ve geri yükleme doğrulandı. Yoğun kayıtlar ve disk/bellek kapasitesi toplam saklama kapasitesini etkiler; Windows üzerinde ayrıca test edilmelidir. Mevcut kayıt yapısı ve GitHub güncelleme kuralları korunur.

### Normal mesai kartının gösterimi — V1.0.97
Gün sayısı önce, eşittir işareti ve saat toplamı sonra gösterilir: 23 gün = 184 saat. Yarım/özel gün bilgisi, hesaplama mantığı ve tüm kayıtlar korunur.

### Sabit Takvim / Ajanda — V1.0.98
- Ekranın sağ altındaki Takvim / Ajanda düğmesi tüm sekmelerde ve dikey kaydırmada sabittir; yazdırma/PDF çıktısında gizlenir. Bağımsız yıl/ay seçimi (1900–2199), önceki/sonraki ay, Bugün ve günlük seçim; ana nöbet ya da izin dönemi değişmez.
- Mevcut program tatil verisine göre resmî tatil, yarım gün, hafta sonu, idari izin ve not kayıtlı tarihler işaretlenir. Günün üzerine gelince açıklama, seçilince tatil bilgisi ve düzenlenebilir not gösterilir. Dinî tatil ön tanımı 2026–2035 ile sınırlıdır; dışındaki yıllarda manuel kayıtlar gösterilir, nöbet hesaplarına müdahale edilmez.
- Günlük notlar bağımsız YYYY-MM-DD anahtarıyla SQLite durumunda saklanır (gün başına 10.000 karakter); JSON/SQLite yedek ve kurtarmaya dahildir. Kayıt, geçmiş ay düzenleme taslağını yayımlamaz; taslak iptalinde kaydedilmiş ajanda notu korunur. Silme onayı ve ön yedek, kaydedilmemiş not uyarısı ve revizyon denetimi vardır. Mevcut nöbet, puantaj, izin, arşiv ve güvenli Yenile korunur.

### Kompakt geçmiş ay uyarısı — V1.0.99
Nöbet Listesi ve Puantajda arşiv uyarısı metin uzunluğuna göre genişleyen, ekranı boydan boya kaplamayan kompakt kutudur. Ünlem simgesi, okunaklı yazı, yavaş kenarlık animasyonu ve Önceki Aylar yönlendirmesi korunur; arşiv ve diğer işlevler değişmez.

### Sürüklenebilir ajanda ve canlı saat — V1.0.100
- Takvim / Ajanda düğmesi ana fare düğmesiyle sürüklenir; bırakınca yeni konum `AjandaKonumu.json` kullanıcı veri klasöründe kayıtlı kalır. Konum pencere sınırlarına göre oransal saklanır, yeniden açma ve pencere boyutu değişiminde erişilebilir kalır. Tıklama ajandayı açar, sürükleme ajandayı açmaz; açılır kutu taşıdığınız düğmenin yakınına yerleşir. Konum tercihi nöbet/puantaj verisi ve taslak revizyonlarından bağımsızdır.
- Başlıkta güncel Türkçe tarih, hafta günü ve saat:dakika:saniye bilgisayarın yerel saatine göre her saniye güncellenir; yazdırma çıktısında gösterilmez. Önceki aylar koruması, ajanda notları ve tüm kayıtlar korunur.

### Personel bilgileri — V1.0.102
- Personel Yönetimi'nde TC No ve Kurum Sicil alanları yerel veritabanına kaydedilir.
- Ünvan, Mezuniyet, TC No ve Kurum Sicil için bağımsız puantaj yazdırma ve Excel/CSV seçenekleri. TC No ve Kurum Sicil varsayılan gizli; geçmiş arşivler değişmez.

### Personel bilgileri ve gece çalışması — V1.0.103
- Personel Yönetimi'nde TC No, Kurum Sicil, Emekli Sicil, Statü, Göreve Başlama Tarihi, Doğum Tarihi, Gece Çalışabilir ve Çocuk Sayısı alanları yerel saklanır.
- Ünvân ve Mezuniyet ayrı; diğer personel bilgileri ve + Sütun Ekle ile oluşturulan tüm özel alanlar kendi bağımsız puantaj raporu onay kutusuna sahiptir. Yeni alanlar başlangıçta gizli. Arşivler değiştirilmez.
- Gece Çalışabilir işareti kaldırıldığında 20.00–06.00 aralığına otomatik çalışma atanmaz. Manuel giriş uyarı ve onay gerektirir. Mevcut kayıtlar korunur ve uyarılar gösterilir.

### Doğrudan düzenlenebilir özel personel sütunları — V1.0.104
- + Sütun Ekle, personel tablosunda başlık giriş penceresini açar; her özel sütunun başlığı doğrudan tabloda düzenlenebilir. Her kişiye ait bilgi ilgili hücreden girilir. Başlık değişse de veriler ve rapor onay kutusu korunur.

## V1.0.105

- Personel Yönetimi: özel sütun ekle, düzenle ve sil; bağımsız rapor onayları, önceki ay raporları korunur, silme öncesi yerel yedek.
- TAT: sağ gri sütunda daha büyük simge ve ayrı Alarm sekmesi. Alarm kurma, düzenleme, silme, sesli/ekran bildirimi, 5 dakika erteleme. Tarayıcı sayfası açık olmalıdır.

## V1.0.106

- + Sütun Ekle düğmesi Sıra No başlığının üstünde; özel sütunlar düzenlenebilir ve silinebilir.
- Yalnız T.C. No sabit ek alanı kalır; eski bilgiler ve önceden kaydedilmiş gece kısıtları korunur. T.C. No puantajda adın altında TC: biçiminde, ayrı sütun olmadan gösterilir. Ünvan, Mezuniyet ve özel sütun rapor onayları bağımsızdır.

## V1.0.107

- TAT simgesi büyütüldü, sağ gri alanın yatay merkezine ekran genişliğine göre hizalanır. Takvim, Ajanda ve Alarm işlevleri değişmedi.

## V1.0.108

- Yerel loopback adresi yeniden açılışlarda korunur. Bildirim izni engelliyse Alarm paneli Edge/Chrome izin ayarını ve gerçek yerel adresi gösterir. Bildirim izni yalnız tarayıcı kullanıcı onayıyla açılabilir.

## V1.0.109

- TAT paneli: bilgi simgesine tıklayınca güncel yılın ayları gün sayılarına göre gruplanır, toplam yıl günü ve artık yıl bilgisi gösterilir.

## V1.0.110

- TAT yıl bilgi notundaki ay adetleri büyütüldü, kalın ve koyu lacivert yapıldı.

## V1.0.111

- TAT yıl bilgi notundaki ay adetlerinin yazı boyutu 14 piksele ayarlandı, kalın ve koyu lacivert rengi korundu.

## V1.0.112

- Personel izin yönetiminde seçilen ay ve kişi için haftanın günleri çoklu seçilebilir; ilgili tarihlere yeni nöbet yazılmaz. Mevcut izinler ve nöbetler korunur, çakışmalar uyarılır. Aylık mesai düşümü kutusu yeni manuel izin girişlerinde varsayılan boş.
- İstatistiklerde Yedekle, Yazdır / PDF, Excel İndir ve CSV dışa aktar aynı başlık satırında.

## V1.0.113

- Nöbet Listesi ve Puantaj: önceki ay düzenleme modunda Yazdır / PDF ve Excel İndir, KAYDET düğmesinin solunda. Normal modda önceki konumları korunur.
- Personel Yönetimi: iki düğme + Personel ekle yanına taşındı. Yedekle ve İstatistikler düzeni korunur.

## V1.0.114

- Gün Bazında Düzenleme: Ayı sıfırla, onayla yalnız seçili ayın manuel gün türlerini, tatil kategorilerini ve normal saatlerini varsayılana döndürür; resmî tatiller tekrar tanımlanır. Diğer kayıtlar silinmez. Arşivlenmiş aylar ve yeni nöbet çakışması veya uyumsuz özel nöbet süresi bulunan durumlar korunur.

## V1.0.115

- Şartlar ve Çalışma Mantığı başlığında Yazdır / PDF (A4 dikey) ve gerçek düzenlenebilir DOCX Word İndir.
- Raw/API sürüm farkı veya Raw erişim sorunu olduğunda alternatif açık Raw ana dal yolu denenir. İki kaynak aynı sürüm ve SHA-256 doğrulamadan Güncel gösterilmez; eşitleme gecikmesi ayrı bir mesajla belirtilir.

## V1.0.116

- Şartlar Word belgesinde her sayfanın sağ alt köşesine otomatik PAGE alanıyla sayfa numarası eklendi.

## V1.0.117

- İzin tablosunda tek günlük kayıtlarda tarihin yanında haftanın Türkçe günü gösterilir; çok günlük aralıklar değişmez.

## V1.0.118

- Nöbet yazılmasın kaydı olan tarihte manuel ana veya ek nöbet seçilirse tarihli uyarının altında “Yine de manuel eklensin mi?” sorusu ve Evet/Hayır düğmeleri gösterilir. Evet seçilirse diğer mevcut kontrollerden geçerek nöbet yazılır; Hayır veya Escape ile önceki kayıt korunur.
- Otomatik nöbet engelleri, izin kayıtları, gerçek saat çakışması ve 24 saati aşan kesintisiz çalışma kontrolleri değişmedi.

## V1.0.119

- Nöbet yazılmasın kaydı, nöbetin yazıldığı veya fiilen başladığı tarihe uygulanır; bir önceki gün başlayıp ertesi sabah biten nöbeti engellemez. Örneğin 27 Ocak kısıtı 26 Ocak 16.30–27 Ocak 08.30 normal nöbetini engellemez.
- Manuel Evet/Hayır onayı kısıtlı başlangıç gününde devam eder; otomatik dağıtımda kısıtlı başlangıç günleri dışlanır. Yıllık izin, mazeret, rapor, çakışma ve 24 saat denetimleri korunur.


## V1.0.120 — 18.12.2026
- Personel bölümüne Özellikle Nöbet İstediği Günler paneli eklendi: Ayın Günleri (1–31), Özel Günler (33 seçenek), tekrarlı veya belirli ay, kaydet/düzenle/sil. Otomatik nöbet/kıst nöbet dağıtımında tercih önceliği uygulanır; izin, dinlenme, saat sınırları ve denge kuralları korunur.
- İzin, Mazeret Ve Nöbet Yazılmayacak Günler bölümünde Tür yanında aynı Özel Günler açılır çoklu seçim kutusu: seçili ayda eşleşen tarihler bulunur, mevcut izin türü uygulanır. Tarih aralığı/hafta günü seçimiyle birlikte kullanılmaz; silme yalnızca seçili türü kaldırır.
- Dinî özel günler 2026–2035 Diyanet takvimine göre, kandiller ilk akşam tarihiyle eşleştirilir. Özel günler mevcut takvim ve mesai saatlerini değiştirmez.


## V1.0.121 — 18.12.2026
- Personel > Özellikle Nöbet İstediği Günler: Tercih Yılı ve Tercih Ayı, izin panelindeki gibi başlığın sağ üst köşesine taşındı. Güncel dönem düğmesi eklendi; izin paneli ile aynı planlama dönemine gider.
- Başlangıç Günü ve Bitiş Günü açılır listeleri, Ayın Günleri öncesine ve kayıt tablosuna eklendi. Aralık, belirli ay veya tekrarlı seçimde dahilî olarak uygulanır; aralık, tekil gün ve özel gün seçimleri birleşir. Önceki tercih kayıtları, izin/çakışma ve otomatik nöbet kuralları korunur.


## V1.0.122 — 18.12.2026
- Şartlar ve Çalışma Mantığı: Özellikle Nöbet İstediği Günler bölümünün tercih kapsamı, sağ üst dönem seçimi, Güncel dönem, başlangıç/bitiş aralığı, tekil günler, 33 Özel Günler seçeneği ve otomatik dağıtımdaki öncelik kuralları açıklandı.
- İzin/Mazeret bölümündeki özel gün kayıtları ve nöbet yazılmasın kuralının nöbet başlangıç gününe uygulanması, manuel Evet/Hayır istisnası ve gerçek izinlerin tüm nöbet boyunca kontrol edilmesi güncellendi. Şartlar ekranı, Yazdır/PDF ve Word çıktısı aynı güncel maddeleri kullanır.


## V1.0.123 — 18.12.2026
- Takvim / Ajanda / Alarm: Tarihe tıklanınca o güne ait kurulu, süresi geçmiş, kapatılmış, ertelenmiş, düzenlenmiş veya silinmiş geçmiş alarmlar saat ve açıklamalarıyla listelenir. Takvimde alarm sayısı gösterilir. Geçmiş alarm olayları SQLite alarm_history tablosunda saklanır, tekrar çalmaz ve 1.000 aktif alarm sınırına dahil değildir.
- 100 yıllık saklama hedefi: yerel veriler ve geçmiş alarmlar yaşa bağlı otomatik silinmez. Takvim 1900–2199 arasıdır. Program açılışında yılda bir kez tüm SQLite tablolarını kapsayan Yillik_Arsivler/veri_YIL.sqlite3 yedeği oluşturulur. Önceki yıllık arşivler ve mevcut yedekler korunur. Açık kullanıcı silme işlemleri devam eder; ajanda notu değişmeden önce önceki kayıt yedeklenir.
- Büyüyen kayıtlar için yerel teknik boyut sınırları artırıldı (state 768 MB, JSON geri yükleme 896 MB, SQLite 2 GB). 100 yıllık kayıt süresi fiziksel disk sağlığı, kapasite ve bağımsız yedeklerin korunmasına bağlıdır. Önceden kapatılıp veri tabanından silinmiş alarmlar bu sürümle kendiliğinden geri gelmez. Tam SQLite arşivleri alarm tablolarını içerir; mevcut JSON/SQLite personel ve puantaj geri yükleme ekranı alarm tablolarını aktarmamaktadır. Tam veritabanı yedeğini ayrıca koruyun.


## V1.0.124 — 20.12.2026
- Personel > Özellikle Nöbet İstediği Günler: Düzenle ile kapsam, yıl veya ay değiştirildiğinde eski tercih yeni kapsama taşınır. Ayın günleri, tarih aralığı ve özel gün seçimleri korunur; eski kapsamda mükerrer kayıt kalmaz.
- Düzenleme sırasında Değişiklikleri Kaydet ve İptal düğmeleri gösterilir. Hedef kapsamda ayrı tercih varsa üzerine yazmadan önce onay istenir; kısa aylarda bulunmayan günler için uyarı gösterilir. Kayıt başarısız olursa eski tercih korunur.
- Şartlar ve Çalışma Mantığı güncellendi. Mevcut personel, izin, nöbet, puantaj, istatistik, ajanda ve alarm verileri ile otomatik dağıtım kuralları değiştirilmedi.


## V1.0.125 — 20.12.2026
- Personel > Özellikle Nöbet İstediği Günler: Kapsam seçim kutusu artık program açılışında varsayılan olarak Belirli ay seçili gelir. Tercih yılı ve ayı mevcut kurala göre bir sonraki planlama dönemidir.
- Her ay (tekrarlı) seçeneği, Düzenle ve İptal işlemleri ve önceden kaydedilmiş tercihler aynen korunur. Şartlar bölümü güncellendi.


## V1.0.126 — 20.12.2026
- Personel ekranının en altına Birlikte Nöbet Tutamayacak Personeller tablosu eklendi. Yıl ve ay seçilebilir; bir personel için aynı anda birden fazla başka personel seçilip kaydedilebilir. Kısıtlar karşılıklıdır, yalnız seçilen ayda uygulanır. Düzenle/Sil ve Güncel dönem düğmeleri vardır.
- Otomatik nöbet, yeniden dağıtma, kıst/devir ve ek nöbet ile otomatik izin planlaması aynı gün eşleştirme kısıtını dikkate alır. Manuel ana, devir ve ek nöbet atamalarında Evet/Hayır onayı istenir. Uygun kişi yoksa otomatik atama boş kalabilir; kural ihlal edilmez.
- Mevcut nöbetler kısıt eklenince kendiliğinden değişmez. Aykırı eşleşmeler Nöbet Uyarıları alanında gösterilir. Excel nöbet aktarımında onay önizlemesinde uyarı verilir. Kısıtlar SQLite ve yedeklerde saklanır, mevcut veriler korunur. Şartlar bölümü güncellendi.


## V1.0.127 — 20.12.2026
- Takvim & Ayarlar > Gün Bazında Düzenleme paneline KAYDET, Yıl, Ay ve Güncel dönem kontrolleri eklendi. Panelin yıl/ay seçimi ana nöbet listesinin yıl ve ayını değiştirmez.
- Seçilen dönemin gün türleri, bayram/tatil türleri ve normal saatleri görüntülenir ve mevcut otomatik kayıt davranışıyla saklanır. KAYDET ayrıca açık kayıt işlemini yapar; Ayı sıfırla yalnız paneldeki seçili aya uygulanır. Arşivlenmiş aylar salt okunur gösterilir.
- Mevcut nöbet, puantaj, izin, personel, birlikte nöbet kısıtları, ajanda ve alarm verileri ile diğer aylar korunur. Şartlar bölümü güncellendi.


## V1.0.128 — 20.12.2026
- Fazla Mesai İstiyor işareti olmayan personele manuel nöbet/fazla çalışma eklenirken mevcut ve işlem sonrası fazla mesai saatleri ile Evet/Hayır onayı gösterilir. Evet yalnız sınır dahilinde ekler; Hayır mevcut kayıtları korur. Otomatik fazla mesai yasağı değişmedi.
- Aylık normal mesai hedefi üzerindeki manuel fazla mesai en fazla 130 saat; varsa daha düşük kişisel veya etkin genel sınır uygulanır. Ana nöbet, saat/süre düzenleme, devir, ek çalışma ve Excel aktarımı kontrol edilir.
- Geçmişteki ilgisiz nöbet çakışmaları yeni ve bağımsız manuel atamayı engellemez. Gerçek çakışma ve kesintisiz 24 saat sınırı korunur. Personel sütunu ve Şartlar açıklaması güncellendi; mevcut veriler silinmez.


## V1.0.129 — 20.12.2026
- Yenile düğmesine basıldığında GitHub ve yerel güncelleme kaynakları kontrol edilir; yeni sürüm otomatik yüklenir, arayüz kendiliğinden yenilenir ve etkin sürümün değişiklikleri Tamam düğmesiyle kapatılır. Açılış kontrolü varsa önce onay ister.
- V1.0.129 ve sonrasında güncel sunucu kodu mevcut yerel dinleme bağlantısı korunarak etkinleştirilir. Geçici bağlantı hatalarında otomatik yeniden deneme yapılır. Yükleme yanıtı kaybolursa tekrar kurmak yerine etkin sürüm doğrulanır.
- Yeni sunucu kodu etkinleşemezse önceki program dosyaları geri alınır. SQLite yedeği ve mevcut kayıtlar korunur; sürüm etiketi yalnız doğrulanmış yeni sürüm yüklendiğinde değişir. Şartlar bölümü güncellendi.


## V1.0.130 — 20.12.2026
- Personel > Birlikte Nöbet Tutamayacak Personeller tablosunda ana personel artık seçildiği sırayla sol sütunda, birlikte nöbet tutamayacağı kişi sağ sütunda gösterilir; personel kimliğine göre ters çevirme kaldırıldı.
- Önceden ters görünen bir çift, doğru ana personel ve diğer kişi yeniden seçilip kaydedildiğinde mevcut satırda düzeltilir. Düzenle sırasında iki kişi yer değiştirebilir; aynı çift için mükerrer kısıt oluşmaz.
- Kısıtın iki yönlü uygulanması, yıl/ay seçimi, otomatik nöbet/kıst kuralları, manuel Evet/Hayır ve mevcut nöbet/puantaj kayıtları korunur. Şartlar bölümü güncellendi.


## V1.0.131 — 20.12.2026
- Personel Yönetimi tablosuna Ünvan ile Çalışma Tipi arasına sabit Kurum Sicil sütunu eklendi. Alan boş bırakılabilir; baştaki sıfırlar, harfler ve diğer sicil karakterleri korunur. Önceki sürümlerde kaydedilmiş Kurum Sicil bilgileri tekrar görünür.
- Personel Yönetimi Yazdır/PDF ve Excel İndir düğmeleri personel tablosunun raporunu oluşturur; Kurum Sicil sütunu raporlara da eklenir. Takvim & Ayarlar'da Kurum Sicil bilgisini puantaj raporunda göstermek için ayrı seçenek bulunur (varsayılan kapalı).
- Mevcut personel, izin, nöbet, puantaj ve birlikte nöbet kısıtları korunur; sicil bilgisi nöbet hesaplamasını etkilemez. Şartlar bölümü güncellendi.


## V1.0.132 — 20.12.2026
- Personel > Birlikte Nöbet Tutamayacak Personeller alanına Kapsam seçimi ve tablo sütunu eklendi. Varsayılan Belirli ay seçili gelir; Her ay (tekrarlı) tüm yıl ve aylarda geçerli olur.
- Düzenle ile bir kısıt belirli ay ile tekrarlı kapsam arasında veya farklı yıl/aya taşınabilir. Tekrarlı kayıtlar seçili ayın kayıtlarıyla birlikte gösterilir; aynı çiftin iki kapsama denk gelmesi yalnız bir nöbet uyarısı/engeli oluşturur.
- Otomatik nöbet, yeniden dağıtma, kıst/devir ve ek nöbetlerde karşılıklı kısıt uygulanır. Manuel atamada Evet/Hayır onayı korunur. Önceki aylık kayıtlar ve mevcut nöbetler değişmez. Şartlar bölümü güncellendi.

### V1.0.133 — Gün Bazında Manuel Mesai
- Takvim & Ayarlar > Gün Bazında Düzenleme tablosu genişletildi. Bayram / Tatil Türü sonrasında Manuel Mesai (saat) alanı görünür; 0–24 saat girilebilir, boş bırakılırsa varsayılan değer geri gelir.
- Manuel mesai seçilen yıl ve ayın normal mesai hedefi ve kişisel puantaj hesabına yansır. Aylık normal mesai toplamı panelde gösterilir; nöbet süresi değişmez.
- Arşivlenmiş dönemlerin salt okunur koruması, kayıt, sıfırlama ve diğer veriler korunur. Şartlar bölümü güncellendi.

### V1.0.134 — 31 Aralık nöbet saati
- 31 Aralık günü her yıl varsayılan olarak 13.30–ertesi gün 08.30 (19 saat) nöbet süresiyle gelir; Takvim & Ayarlar ekranında 31 Aralık (19 saat) gün türü bulunur.
- 19 saatlik süre nöbet listesi, puantaj, otomatik dağıtım ve çakışma kontrolünde kullanılır. 31 Aralık resmî tatil olarak işaretlenmez; normal mesai hesabı değiştirilmemiştir ve Manuel Mesai alanında düzenlenebilir.
- Mevcut manuel gün türleri, özel çalışma süreleri, izin ve arşiv korumaları korunur. Ayı sıfırla varsayılan 31 Aralık ayarını geri getirir. Şartlar bölümü güncellendi.

### V1.0.135 — İzin türüne göre mesai düşümü varsayılanı
- Personel > İzin, Mazeret ve Nöbet Yazılmayacak Günler alanında Nöbet yazılmasın seçildiğinde Aylık mesaiden düşülsün kutusu boş ve pasif gelir; yıllık, mazeret, sağlık raporu, diğer ve özel izinlerde varsayılan işaretlidir.
- Diğer izin türlerinde işareti elle kaldırabilirsiniz. Aynı türde seçim işlemleri manuel tercihi bozmaz; tür değişince varsayılan durum uygulanır. Düzenle aynı izin türünde mevcut tercihi korur.
- Mevcut izin, puantaj, bakiye ve arşiv kayıtları kendiliğinden değiştirilmez. Şartlar bölümü güncellendi.

### V1.0.136 — Puantaj izin gün sayısı ve gri takvim sütunları
- Puantaj İzin & Notlar: izin, mazeret ve rapor açıklamalarında aralığın başlangıç ve bitiş dahil takvim günü sayısı (örneğin 5 gün) gösterilir. Mesaiden düşülen saat bilgisi korunur.
- Hafta sonu, tatil, idari izin ve yarım gün sütunlarının başlık ve personel hücreleri ekran, yazdırma/PDF ve Excel çıktısında açık gri renklendirilir; izin hücrelerinde mevcut koyu gri ayrım korunur.
- Önceki Aylar puantaj kopyalarında da görünüm iyileştirildi; eski sayısal değerler ve arşiv dosyaları değiştirilmez. Şartlar bölümü güncellendi.

### V1.0.137 — Manuel puantaj farkı
- Puantaj Fark sütununa manuel saat giriş alanı eklendi. Pozitif, negatif ve sıfır değer girilebilir; alan temizlenince fiilî mesai eksi aylık normal mesai olan otomatik hesap geri gelir.
- Manuel fark yalnızca seçili ay ve kişi için saklanır; puantaj farkı, Durum, Gündüz/Gece fazla mesai toplamı ve yazdırma/PDF, Excel, CSV çıktıları güncellenir. Manuel fark ve hesaplanan fark rapor notlarında belirtilir; fiilî mesai, aylık hedef, çalışma istatistikleri ve nöbet kuralları korunur.
- Excel'den açıkça belirtilen Fark değeri önizleme/onay ile alınabilir. Mevcut arşiv ve SQLite verileri korunur, Şartlar bölümü güncellendi.

### V1.0.138 — Nöbet Listesi ve Puantaj tek sayfa Yazdır/PDF
- Nöbet Listesi ve Puantaj Yazdır / PDF çıktısı tek A4 sayfaya sığdırılacak şekilde yeniden düzenlendi. Başlık, tablo, notlar ve tüm imzalar birlikte ölçülerek gerektiğinde yazdırma kopyası orantılı küçültülür.
- Puantaj yatay, normal nöbet listesi dikey, geniş nöbet listesi yatay A4 düzenini korur. Personel/satır ve not miktarına göre satır yükseklikleri düzenlenir; imza alanındaki gereksiz boşluk azaltıldı.
- Önceki Aylar arşivinden Yazdır / PDF için aynı tek sayfa yöntemi uygulanır. Ekran, Excel, puantaj ve arşiv verileri değişmez; Şartlar bölümü güncellendi.

### V1.0.139 — Nöbet Listesi ve Puantaj Excel tek sayfa
- Nöbet Listesi ve Puantaj Excel (.xlsx) çıktılarının A4 yazdırma alanı başlıktan son imzaya kadar tanımlandı; genişlik ve yükseklik 1 sayfa olarak ayarlanır.
- Puantaj ve geniş nöbet listesi yatay, normal nöbet listesi dikey yazdırılır. Satır, sütun, kenar boşluğu ve imza alanı tek sayfada okunabilirliği artıracak şekilde düzenlendi; uzun notlar gerektiğinde devam satırlarına bölünür.
- Önceki Aylar arşivinden Excel indirme de aynı ayarları kullanır. Hesaplamalar, kayıtlar, Yazdır/PDF düzeni, diğer Excel raporları ve Şartlar dışındaki ekranlar korunur. Şartlar bölümü güncellendi.

### V1.0.140 — İmza boşluğu (25 mm)
- Nöbet Listesi ve Puantaj Yazdır/PDF çıktılarında isimlerin üstünde 25 mm (2,5 cm) imza atma alanı ayrıldı. Rapor gövdesi imza bölümünden bağımsız sığdırılır; imza alanı gövdenin küçülmesiyle küçülmez.
- Excel çıktılarında da imza boşluğu sayfanın tahminî yazdırma ölçeğine göre büyütülür; uzun raporlarda birden çok boş satır ile oluşturulur. A4 tek sayfa ayarı, imza isim ve unvanları korunur.
- Önceki Aylar raporlarına da uygulanır. Kayıtlar, hesaplamalar ve diğer raporlar korunur; Şartlar bölümü güncellendi.

### V1.0.141 — PDF yazı boyutu, mesai vurguları ve imza boşluğu
- Nöbet Listesi ve Puantaj Yazdır/PDF çıktılarında imza isim ve unvanları aynı 11 piksel boyutuna yükseltildi; imza alanı 30 mm (3 cm) yapıldı. Tek A4 sayfaya sığdırma korunur.
- Puantaj PDF İzin & Notlar başlığı ve açıklama içeriği 9 piksele büyütüldü. Fiilî ve Aylık Mesai sayıları normal, Gündüz ve Gece fazla mesai sütunlarında yalnız sıfırdan büyük sayılar kalın gösterilir.
- Önceki Aylar PDF çıktıları da güncellendi. Ekran, Excel, mevcut hesaplamalar, kayıtlar ve diğer raporlar değişmedi; Şartlar bölümü güncellendi.

### V1.0.142 — Minimum fazla mesai uyarısı
- Nöbet Listesi > Nöbet Uyarıları bölümüne aylık minimum fazla mesai uyarısı eklendi. Ayarlanan alt sınırın altında kalan pozitif gerçek fazla mesai, personel adı, gerçekleşen saat, alt sınır ve aradaki fark ile gösterilir.
- Örneğin 6 saatlik sınırda +3 saat fazla mesai uyarılır; fazla mesai istemeyen personel de dahildir. Sıfır, negatif veya sınırı karşılayan fazla mesai minimum uyarısı oluşturmaz. Ayar kapalıysa minimum uyarısı gösterilmez.
- Günlük nöbet uyarıları korunur, aylık uyarılar aynı listede bir kez gösterilir. Otomatik nöbet/kıst dağıtım algoritmaları, kayıtlar, Excel ve PDF çıktıları değişmedi; Şartlar bölümü güncellendi.

### V1.0.143 — Puantaj Notları, ekran ve çıktı ayrımı
- Puantaj Yazdır/PDF ve Excel çıktılarındaki otomatik Manuel fark açıklamaları kaldırıldı. Manuel girilen mesai/fark değerleri, kullanıcı açıklamaları ve izin/mazeret notları çıktıda korunur.
- Puantaj ekranının sağındaki boşluğa Puantaj Notları paneli eklendi. Manuel fark açıklamaları burada gösterilir; ekran dar ise panel tablonun altında görünür. Panel hiçbir PDF/Excel çıktısına eklenmez.
- Önceki Aylar ekranında da otomatik eski manuel fark satırları çıktıdan ayrılır; yeni arşiv kopyalarında manuel notlar ayrı saklanır. Tek A4 sayfa, veri ve hesaplamalar korunur; Şartlar bölümü güncellendi.

### V1.0.144 — Birlikte nöbet eşleşmeleri
- Personel bölümündeki mevcut tablo Birlikte Nöbet Tutmak İstemeyen Personeller olarak adlandırıldı. Altına Birlikte Nöbet Tutmak İsteyen Personeller tablosu eklendi: çoklu personel seçimi, varsayılan Belirli ay, Her ay (tekrarlı), yıl/ay, Güncel dönem, Ekle/Kaydet, Düzenle ve Sil.
- Zorunlu eşleşme karşılıklıdır. Bir personel nöbete yazıldığında seçilmiş eşlerinden en az biri aynı gün görevde olmalıdır. Otomatik nöbet, kıst/devir, ek nöbet, yeniden dağıtma ve otomatik izin planında uygulanır; diğer nöbet kuralları korunur. Uygun eşleşme yoksa atama boş bırakılabilir veya kurala aykırı plan kaydedilmez.
- Manuel atama/değiştirme/kaldırmada yeni eşleşme ihlali için Evet/Hayır onayı verilir. Nöbet Uyarıları alanı ve Excel aktarım önizlemesi eksik eşleşmeleri gösterir. Aynı çift çakışan dönemde iki tabloda birden kaydedilemez. Mevcut nöbetler kendiliğinden değişmez; Şartlar bölümü güncellendi.

### V1.0.145 — Koşullu Kıst Süre sütunları
- Nöbet Listesi Yazdır/PDF çıktısında, seçilen ayın iki ana Kıst Süre sütunu tamamen boşsa ikisi de kaldırılır. Ayın herhangi bir gününde tek bir kıst süre bilgisi bile varsa iki sütun da gösterilir.
- Önceki Aylar arşivinden yazdırılan nöbet listelerinde de aynı kural uygulanır. Kıst/devir satırları, ek personelin Çalışma Saati sütunu, notlar, imzalar ve tek sayfa A4 düzeni korunur. Değişiklik yalnız yazdırma kopyasına uygulanır; Excel, Puantaj, mevcut kayıtlar ve hesaplamalar değişmez. Şartlar bölümü güncellendi.

### V1.0.146 — Puantaj PDF personel adı
- Puantaj Yazdır/PDF çıktısındaki personel Ad Soyad yazıları 8 pikselden 9 piksele yükseltildi. Önceki Aylar puantaj kopyalarına da uygulanır. T.C. numarası, sayılar, diğer yazı boyutları, imza alanı ve tek A4 sayfaya sığdırma yöntemi korunur. Excel ve ekran görünümü değişmez; Şartlar bölümü güncellendi.

### V1.0.147 — 31 Aralık özel varsayılanını kaldır
- 31 Aralık için 13.30–ertesi gün 08.30 (19 saat) özel varsayılan nöbet kuralı kaldırıldı. 31 Aralık artık normal hafta içi ise 16 saat (16.30–08.30), hafta sonu veya tam gün tatil ise 24 saat (08.30–08.30), yarım gün olarak tanımlanmışsa 19 saat uygulanır.
- Önceki sürümden kalan kullanılmamış 31 Aralık varsayılan ayarları normal takvime döndürülür. Nöbet yazılmış, manuel puantaj girilmiş, özel/ek nöbetli veya arşivlenmiş günlerin eski 19 saatlik kayıtları geriye dönük saatleri değiştirmemek için korunur. Gerekirse gün türü Takvim & Ayarlar bölümünde (arşivli ayda Önceki Aylar > Düzenle) elle değiştirilebilir. Diğer günler ve veriler korunur; Şartlar bölümü güncellendi.

### V1.0.148 — Kayıtlı 31.12.2026 gününü düzelt
- 31.12.2026 Perşembe gününün önceki sürümden kalan kayıtlı özel 19 saatlik takvim türü, ay arşivlenmiş olsa bile Normal olarak düzeltildi. Nöbet Listesi tarih satırında standart süre 16 saat ve saat aralığı 16.30–08.30 olarak görünür.
- Önceden 16.30–08.30 / 16 saat olarak elle ayarlanan ve artık varsayılanla aynı olan gereksiz özel süre işareti temizlenir. Manuel puantaj, gerçek özel/kıst/devir/ek çalışma saatleri, personel atamaları, izinler ve diğer tarihler korunur. Önceki Aylar'daki eski arşiv kopyasını yenilemek için Düzenle > KAYDET kullanılabilir; eski arşiv raporları sessizce değiştirilmez. Şartlar bölümü güncellendi.

### V1.0.149 — 21.12.2026
- Mesai başlangıcı 08.30 olduğundan bütün izin türleri (yıllık izin, mazeret, sağlık raporu, diğer ve özel izinler) 08.30–ertesi gün 08.30 aralığına göre kontrol edilir. Önceki gün başlayıp izin başlangıcında tam 08.30’da biten nöbet artık yanlış izin çakışması uyarısı üretmez. İzin aralığına taşan nöbetler uyarılmaya devam eder. Ay/yıl geçişleri dahil.
- Nöbet yazılmasın başlangıç günü kuralı, ardışık nöbet ve diğer çalışma kısıtları korunur. Otomatik nöbet, kıst/devir ve otomatik yıllık izin planı ile manuel nöbet kontrolleri aynı izin sınırını kullanır. Mevcut kayıtlar ve puantaj saatleri değiştirilmez. Şartlar ve izin ekranı açıklamaları güncellendi. Nöbet listesinde eski 31 Aralık 19 saat etiketi de kaldırıldı.

### V1.0.187 — Haftanın günlerine göre birlikte nöbet kuralları
- Günler alanı her iki personel eşleşme tablosunda Tüm Günler veya haftanın birden fazla günü olarak seçilebilir. Haftanın günü nöbet listesi tarihine göre uygulanır. Önceki kayıtlar tüm günler geçerlidir; mevcut atamalar değişmez.

### V1.0.188 — Sabit Ad Soyad sütunları
- Otomatik Nöbet Oluştur, Otomatik Kıst Nöbet Oluştur ve Yeniden dağıt her personeli ay boyunca aynı ana sütunda tutar. Kıst/devir aynı sütundadır. Mevcut kayıtlar kendiliğinden değişmez; koşullar sağlanamazsa eksik süre veya çakışma bildirilir.

### V1.0.189 — Aşamalı nöbet çözüm seçenekleri
- Uygun plan yoksa işaretsiz gerçek izin mesai düşümleri, özellikle istenen günler, birlikte isteyenler, diğer seçenekler (kıst/devir, sütun esnekliği, onaylı ek nöbet), en son birlikte istemeyenler sırayla sorulur. Evet deneme, Hayır geç, İptal tüm denemeleri geri alır. Son Kaydet ile yalnız onaylı plan/düşüm uygulanır; asıl tercihler, eşleşmeler ve diğer aylar korunur.

### V1.0.190 — Sabit sütun seçeneği kaldırıldı
- Ad Soyad sütun esnekliği aşamalı çözüm seçeneklerinden çıkarıldı; üç otomatik planlama işleminde aynı sütun kuralı kesin olarak korunur. Diğer aşamalar ve onaylar değişmez.

### V1.0.191 — Excel baskı düzenleri
- Puantaj Excel: sayfa genişliği, okunaklı yazılar, başlıklar, not alanı ve imzalar düzenlendi; yatay A4 tek sayfa korunur. Nöbet Listesi Excel: gerçek siyah kenarlıklar ve standart iki ana sütunda gereksiz hücre bölmeleri kaldırıldı; üç eşit imza alanı, kıst/ek nöbet görünümü ve tek A4 korunur. Programın Yazdır/PDF çıktısı ve mevcut kayıtlar değişmez.

### V1.0.192 — Arşiv puantajı ekran kenarlıkları
- Önceki Aylar > Puantaj > Görüntüle ekranında üst ve sol dış çizgiler dahil tüm kenarlar koyu ve kesintisiz gösterilir. Arşiv kayıtları, Excel ve Yazdır/PDF çıktıları değişmez.

### V1.0.193 — Arşiv nöbet listesi ekran kenarlıkları
- Önceki Aylar > Nöbet Listesi > Görüntüle ekranında dört dış kenar aynı şekilde koyu ve kesintisiz gösterilir. Puantaj düzeltmesi korunur; arşiv kayıtları, Excel ve Yazdır/PDF çıktıları değişmez.

### V1.0.194 — Arşivde boş Kıst Süre sütunlarını gizle
- Önceki Aylar > Nöbet Listesi > Görüntüle ekranında iki ana Kıst Süre sütunu tamamen boşsa gizlenir; kıst/devir varsa ikisi korunur. Ek Nöbetçi/Çalışma Saati, notlar, arşiv kayıtları ve Excel/Yazdır-PDF çıktıları değişmez.

### V1.0.195 — Excel dosya adları
- Güncel ve arşiv Nöbet Listesi/Puantaj Excel indirmeleri rapor başlığıyla aynı adlandırılır: OCAK 2027 NÖBET LİSTESİ.xlsx ve ARALIK 2026 NÖBET PUANTAJI.xlsx. İçerik, PDF ve kayıtlar değişmez.

### V1.0.196 — Arşiv Nöbet Listesi ekranı ortalandı
- Görüntüle ekranında standart nöbet listesi daraltılıp ortalandı. Kıst/ek nöbetli raporlar ihtiyaca göre daha geniş gösterilir. Arşiv, Excel ve PDF çıktıları değişmez.

### V1.0.197 — Görsel nöbet listesi içe aktarımı
- Eğik, renkli/gri tablolar için hücre bazlı OCR; Tarih/Günler/Sütun1/Sütun2 tanıma. Belirsiz hücrelerde kullanıcı personel seçer; kaynak görüntü büyütülebilir. Önizleme ve onay korunur.

### V1.0.198 — Nöbet planı arayışında Geri düğmesi
- Üç otomatik planlama işleminin soru akışına Geri eklendi; önceki sorudan itibaren denemeler geri alınır. Son onay ve sonuç bulunamadı ekranlarında da geri dönülebilir. Kaydet onayı ve sabit sütun kuralları korunur.

### V1.0.199 — Renkli nöbet listesi görselleri
- Renkli hücrelerin OCR kontrastı ve başlık tanıma güçlendirildi. OCR başarısızsa kullanıcı boş ay tablosunu açıp personel kutularını kaynakla karşılaştırarak doldurabilir. Önizleme ve açık kullanıcı onayı zorunludur; kayıtlar kendiliğinden değişmez.

### V1.0.200 — Excel ile kesinleşmiş nöbet listesi
- Excel’den Nöbet Listesi Ekle penceresine açık kullanıcı tercihiyle kesinleşmiş iki sütunlu tam ay listesi aktarımı eklendi. Çakışmalar önizlemede gösterilir; izin ve personel şartları değişmez. Manuel puantaj varsayılan olarak korunur; NOT ve imza satırları personel olarak işlenmez.

### V1.0.201 — Dosya okuma ve Türkçe OCR desteği
- Kullanılan Python ve okuyucular yerelde kontrol edilir. Kurulum penceresinde kullanıcının E seçmesi üzerine isteğe bağlı Tesseract ve resmi, SHA256 doğrulanmış Türkçe/İngilizce dil dosyaları kurulabilir. Kurulum internet ve gerektiğinde Windows yetkisi gerektirir. Kayıtlar ve arşivler korunur.

### V1.0.202 — OCR son satır ve manuel tamamlama
- Görselin alt kenarında atlanan satır düzeltildi. Her iki dış aktarım ekranında manuel satır ekleme; nöbet için eksik tarihleri ekleme, puantaj için eksik personel ve saat düzenleme. OCR tahmini yapılmaz; önizleme, açık onay ve kayıt koruması sürer.

### V1.0.203 — Görüntüle ve PDF personel renkleri
- İsim hücreleri kayıtlı personel renklerini korur; eski nöbet arşivleri aynı ayın kayıtlı puantaj renklerinden yararlanır. Arşiv, Excel ve tek sayfa düzeni korunur.

### V1.0.204 — Nöbet Listesi Yazdır/PDF satır rengi
- Normal günler beyaz, hafta sonu ve tatil günleri açık gri, isim yazıları siyah. Görüntüleme ekranındaki personel renkleri, Puantaj PDF, Excel ve arşiv verileri korunur.

## V1.0.205
- Program adı ve alt başlıkta Ve yerine & kullanıldı. Chromium arayüz ve güncelleme testi başarılı; veri ve işlevler korundu.

## V1.0.206
- Puantaj Yazdır / PDF: Ad Soyad hücreleri beyaz, isim ve T.C. yazıları siyah. Ekran, Excel ve diğer rapor biçimleri korunuyor. Chromium PDF testi başarılı.

## V1.0.207
- Nöbet Listesi: Toplam Fazla Mesai Dengesi (Saat) ve Fazla Mesai Özeti (… Kişi) başlıkları güncellendi; hesaplamalar değişmedi.

## V1.0.209
- İşaretli Nöbet Listesi işlem düğmeleri ve durum metinleri büyük baş harflerle düzenlendi.

## V1.0.210
- Mesai Sınırı Uyarısı kutusuna mevcut ! simgesiyle aynı bilgi düğmesi eklendi; personel bazlı saatli açıklamalar, mevcut uyarı kurallarını değiştirmeden gösterilir.

## V1.0.211
- Üç otomatik nöbet işleminde gerektiğinde fazla mesai istemeyen personel bazında geçici onay; dış nöbet listesi aktarımında ayrı kişi onayı. 130 saat ve daha düşük kişisel/genel sınırlar, mevcut tercihler ve diğer aylar korunur.

## V1.0.212
- Puantajda personel, birim, tarih ve süre ile farklı birim çalışma kayıtları; toplamlar ve açıklamalar, PDF/Excel; İstatistikte Farklı Birim Çalışma Süresi (Saat) sütunu. Çifte sayım önlenir, mevcut nöbet ve kayıtlar korunur.

## V1.0.213
- Kendi biriminde yapılan ek çalışma farklı birim sütunundan ayrılır; ilgili nöbet saatleri ve takvim kategorilerine dahil edilir. Fiilî mesaiye yalnız bir kez dahil edilir; atama sayıları ve kayıtlar korunur.

### V1.0.214
- Fazla mesai onayları ve önizlemelerde yalnızca gerçekleşecek saat gösterilir; üst sınır, sınır aşımı uyarıları ve onay akışı korunur. Chromium testi başarılı.
