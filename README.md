# Nöbet ve Puantaj PRO — açık güncelleme kanalı

Bu depo yalnızca program dağıtım dosyalarıdır. Personel bilgileri, kurum kayıtları, puantaj, SQLite veya JSON yedekleri, erişim anahtarları yayınlanmaz.

**V1.0.79 ve sonrası:** Programdaki Yenile düğmesi bu depodan anahtarsız güncelleme alır. Bir kez tam kurulum ZIP'ini indirip ayıklayın. KUTUPHANE_KUR.cmd gerekirse çalışma ortamını kurar; BASLAT.cmd programı açar. Mevcut kayıtlar Windows kullanıcı veri klasöründe korunur.

- [En güncel tam paket](https://github.com/ferdiisik16-droid/Nobet-Puantaj-PRO-Guncelleme/raw/refs/heads/main/Nobet_Puantaj_PRO_V1.0.79.zip)
- update.json ve LATEST.txt otomatik güncelleme bilgisidir.

## Sürüm yayınlama kuralı

Her yeni sürüm için standart `Nobet_Puantaj_PRO_Vx.y.z.zip` adıyla **tam** paket hazırlayın. İçinde `KUTUPHANE_KUR.cmd`, `BASLAT.cmd`, `MASAUSTU_SIMGE_OLUSTUR.cmd` ve uygulama dosyaları mutlaka bulunsun. ZIP bütünlüğünü, sürümü ve SHA256 özetini doğrulayın; yalnız izinli program dosyalarını ekleyin. Ardından ZIP, `update.json`, `LATEST.txt` dosyalarını aynı Git commit'inde yayınlayın. Eski özel depo ve yerel personel verileri gizli kalır.
