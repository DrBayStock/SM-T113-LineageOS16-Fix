# SM-T113 LineageOS 16 Fix

Samsung Galaxy Tab 3 Lite / Tab E 7.0 — **SM-T113 (goyavewifi)**

**[🇹🇷 Türkçe](#türkçe)** | **[🇬🇧 English](#english)**

**İndir / Download:** [Releases](https://github.com/DrBayStock/SM-T113-LineageOS16-Fix/releases)

---

## Türkçe

Bu depo, `lineage-16.0-20260901-UNOFFICIAL-goyavewifi` ROM'u için düzeltmeler içerir. Orijinal ROM bu tablette kendi başına sorunlu çalışır; buradaki dosyalar o sorunları giderir.

### Dosyalar (Releases bölümünde)

| Dosya | Açıklama |
|---|---|
| `A-TEMIZ(CLEAN)-...-T113FIX-20261117.zip` | **Temiz:** bütün düzeltmeleri hazır eklenmiş tam ROM. Tek başına kurulur. |
| `B1-ORIJINAL-BOZUK(ORIGINAL-BROKEN)-...zip` | **Bozuk:** orijinal, değiştirilmemiş ROM. |
| `B2-DUZELTME(FIX)-T113-LOS16-FixPack-20261117.zip` | **Düzeltme:** B1'in üzerine kurulan yama (10 MB). |
| `C-BEYAZ-EKRAN-FIX(WHITE-SCREEN-FIX)-T113-LOS16-20261216.zip` | **Beyaz ekran yaması (16.12.2026, Çarşamba):** A'nın veya B1+B2'nin üzerine kurulur (3 KB). |
| `D-UYKU-DONGUSU-FIX(SLEEP-LOOP-FIX)-T113-LOS16-20261216.zip` | **Uyku döngüsü yaması (16.12.2026, Çarşamba):** C'den sonra kurulur (6 KB). |
| `D-UYKU-DONGUSU-FIX-KALDIR(UNINSTALL)-T113-LOS16-20261216.zip` | İsteğe bağlı: D yamasını kaldırmak isteyenler için (orijinal dosyayı geri yükler). |

A ile "B1 + B2" aynı sonucu verir.

### Kurulum (TWRP)

Önce: **Wipe > Advanced Wipe** → System, Data, Cache, Dalvik

- **Seçenek A:** `A-TEMIZ` → `C-BEYAZ-EKRAN-FIX` → `D-UYKU-DONGUSU-FIX` → (isteğe bağlı GApps) → Reboot
- **Seçenek B:** `B1-ORIJINAL-BOZUK` → `B2-DUZELTME` → `C-BEYAZ-EKRAN-FIX` → `D-UYKU-DONGUSU-FIX` → (isteğe bağlı GApps) → Reboot

Zaten kurulu bir sisteme `C-BEYAZ-EKRAN-FIX` ve `D-UYKU-DONGUSU-FIX` silme yapmadan da kurulabilir.

GApps: ARM, Android 9.0, pico/nano önerilir. TWRP'de "Zip signature verification" kapalı olmalı. İlk açılış ~25 sn uzun sürer.

### Düzeltilenler

- **Kamera:** arka kamera çalışır, doğru yönde, video kaydı çalışır. *Kamera uygulaması devre dışı/görünmüyorsa: Ayarlar > Uygulamalar > Kamera > Etkinleştir, ya da Snap / Open Camera kurun.*
- **Wi-Fi:** temiz kurulumda açılmama sorunu giderildi; TV'ye ekran yansıtma (Miracast) etkin — görüntü ve ses TV'ye gider.
- **Dokunmatik:** doğru yere basar; ekran kapanıp açılınca kilit ekranında donması giderildi.
- **Ekran:** donma ve grafik çökmesi giderildi; kilit ekranı da döner; ortam ekranı (pil harcıyordu) kapatıldı.
- **Beyaz ekran (yeni, 16.12.2026, Çarşamba):** tablet ekranı kapalı olarak uzun süre (yaklaşık 1 saat) boşta kalınca ekranın kendiliğinden bembeyaz olması ve yeniden başlatmak gerekmesi giderildi. Sebep: v1.0 ortam ekranının yalnızca bir ayarını kapatıyordu; diğerleri açık kaldığı için ekran kapanınca panel açık tutuluyor, görüntü gelmeyen panel de beyazlıyordu. `C-BEYAZ-EKRAN-FIX` bütün ortam ekranı ayarlarını her açılışta kapatır.
- **Geliştiriciler için:** adb / USB hata ayıklama düzgün çalışır; tablet **Android Studio** ile uygulama geliştirme ve test cihazı olarak sorunsuz kullanılabilir.
- **Diğer:** otomatik döndürme, Bluetooth, derin uyku/pil, 384 MB takas, ortak depolamaya yazma, kapalı şarj ekranı.

Ayrıntılar: [BENIOKU.txt](BENIOKU.txt)

> Not: Kamera için boot bölümüne LineageOS 15.1 kerneli yazılır. TV'ye yansıtmada görüntü ve ses çalışır (Arçelik TV ile test edildi). Kullanım riski size aittir.

### ⚠️ Önemli not (16.12.2026, Çarşamba)

v1.0 paketlerinde (**A-TEMIZ** ve **B1 + B2**) sonradan ortaya çıkan **iki konu** var. İkisi de ilk testlerde görülmedi, daha uzun kullanımda fark edildi:

1. **Beyaz ekran:** Tablet ekranı kapalı olarak uzun süre (yaklaşık 1 saat) boşta kalınca ekran kendiliğinden bembeyaz oluyor ve yeniden başlatmak gerekiyor. → Çözüm: `C-BEYAZ-EKRAN-FIX(WHITE-SCREEN-FIX)-T113-LOS16-20261216.zip`
2. **Uyku döngüsü:** Ekran kapalıyken Android arka planda saniyede 10 kez gereksiz uyku isteği gönderiyor; bu, işlemciyi boşa çalıştırıyor ve ekranın açılmasını geciktiriyor. → Çözüm: `D-UYKU-DONGUSU-FIX(SLEEP-LOOP-FIX)-T113-LOS16-20261216.zip`. Bu yama ile uyku isteği ekran kapanırken yalnızca bir kez gönderilir ve ekran daha hızlı açılır. Ölçümde (ekran kapalı, Wi-Fi açık, şarjsız ~2 saat) işlemcinin uyanık kaldığı süre %32'den %28'e düştü; pil tüketiminde ölçülebilir bir fark görülmedi. İsteğe bağlı olarak, yamayı kaldırmak isteyenler `D-UYKU-DONGUSU-FIX-KALDIR(UNINSTALL)-T113-LOS16-20261216.zip` dosyasını kurabilir.

Bu iki konu dışında yukarıda listelenen **her şey tam olarak çalışıyor**.

**Kurulum:** A'yı veya B1 + B2'yi kurduktan sonra TWRP'den önce C'yi, sonra D'yi kurun. Zaten kurulu bir sisteme silme yapmadan da kurulabilir.

---

## English

This repository contains fixes for the `lineage-16.0-20260901-UNOFFICIAL-goyavewifi` ROM. The original ROM has problems on this tablet on its own; the files here fix them.

### Files (in Releases)

| File | Description |
|---|---|
| `A-TEMIZ(CLEAN)-...-T113FIX-20261117.zip` | **Clean:** full ROM with all fixes built in. Install it on its own. |
| `B1-ORIJINAL-BOZUK(ORIGINAL-BROKEN)-...zip` | **Broken:** the original, unmodified ROM. |
| `B2-DUZELTME(FIX)-T113-LOS16-FixPack-20261117.zip` | **Fix:** patch flashed on top of B1 (10 MB). |
| `C-BEYAZ-EKRAN-FIX(WHITE-SCREEN-FIX)-T113-LOS16-20261216.zip` | **White-screen patch (2026-12-16, Wednesday):** flash on top of A or B1+B2 (3 KB). |
| `D-UYKU-DONGUSU-FIX(SLEEP-LOOP-FIX)-T113-LOS16-20261216.zip` | **Sleep-loop patch (2026-12-16, Wednesday):** flash after C (6 KB). |
| `D-UYKU-DONGUSU-FIX-KALDIR(UNINSTALL)-T113-LOS16-20261216.zip` | Optional: for anyone who wants to remove the D patch (restores the original file). |

A and "B1 + B2" give the same result.

### Installation (TWRP)

First: **Wipe > Advanced Wipe** → System, Data, Cache, Dalvik

- **Option A:** `A-TEMIZ` → `C-BEYAZ-EKRAN-FIX` → `D-UYKU-DONGUSU-FIX` → (optional GApps) → Reboot
- **Option B:** `B1-ORIJINAL-BOZUK` → `B2-DUZELTME` → `C-BEYAZ-EKRAN-FIX` → `D-UYKU-DONGUSU-FIX` → (optional GApps) → Reboot

`C-BEYAZ-EKRAN-FIX` and `D-UYKU-DONGUSU-FIX` can also be flashed over an existing install, without wiping.

GApps: ARM, Android 9.0, pico/nano recommended. "Zip signature verification" must be off in TWRP. First boot takes ~25 s longer.

### Fixed

- **Camera:** rear camera works, correct orientation, video recording works. *If the Camera app is disabled/hidden: Settings > Apps > Camera > Enable, or install Snap / Open Camera.*
- **Wi-Fi:** fixed Wi-Fi not turning on after a clean install; screen casting to a TV (Miracast) enabled — both video and audio go to the TV.
- **Touchscreen:** touches land in the right place; fixed freezing on the lock screen after screen off/on.
- **Display:** fixed freezes and graphics crash; lock screen rotates; ambient display (was draining battery) turned off.
- **White screen (new, 2026-12-16, Wednesday):** fixed the screen turning completely white by itself after the tablet sat idle with the screen off for a long time (about 1 hour), which needed a reboot. Cause: v1.0 turned off only one ambient display setting; the others stayed on, so the panel was kept powered when the screen went off and, receiving no image, faded to white. `C-BEYAZ-EKRAN-FIX` turns off every ambient display setting on each boot.
- **For developers:** adb / USB debugging works properly; the tablet can be used without problems as a development and test device with **Android Studio**.
- **Other:** auto-rotate, Bluetooth, deep sleep/battery, 384 MB swap, shared storage write access, off-mode charging screen.

Details: [README.txt](README.txt)

> Note: For the camera, the LineageOS 15.1 kernel is written to the boot partition. Screen casting to a TV works with both video and audio (tested with an Arcelik TV). Use at your own risk.

### ⚠️ Important note (2026-12-16, Wednesday)

The v1.0 packages (**A-TEMIZ** and **B1 + B2**) have **two issues** that showed up later. Neither appeared in the first tests; both were noticed with longer use:

1. **White screen:** after the tablet sits idle with the screen off for a long time (about 1 hour), the screen turns completely white by itself and needs a reboot. → Fix: `C-BEYAZ-EKRAN-FIX(WHITE-SCREEN-FIX)-T113-LOS16-20261216.zip`
2. **Sleep loop:** while the screen is off, Android sends an unnecessary sleep request 10 times per second in the background; this keeps the CPU busy for nothing and delays the screen turning on. → Fix: `D-UYKU-DONGUSU-FIX(SLEEP-LOOP-FIX)-T113-LOS16-20261216.zip`. With this patch the sleep request is sent only once when the screen turns off, and the screen turns on faster. In a measurement (screen off, Wi-Fi on, unplugged, ~2 hours) the time the CPU stayed awake dropped from 32% to 28%; no measurable difference in battery drain was seen. Optionally, anyone who wants to remove the patch can flash `D-UYKU-DONGUSU-FIX-KALDIR(UNINSTALL)-T113-LOS16-20261216.zip`.

Apart from these two issues, **everything listed above works fully**.

**Installation:** after installing A or B1 + B2, flash C and then D in TWRP. They can also be flashed over an existing install without wiping.
