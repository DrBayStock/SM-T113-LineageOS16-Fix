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
| `C-BEYAZ-EKRAN-FIX(WHITE-SCREEN-FIX)-T113-LOS16-20261216.zip` | **Beyaz ekran yaması (16.12.2026, Çarşamba):** A'nın veya B1+B2'nin üzerine en son kurulur (3 KB). |

A ile "B1 + B2" aynı sonucu verir.

### Kurulum (TWRP)

Önce: **Wipe > Advanced Wipe** → System, Data, Cache, Dalvik

- **Seçenek A:** `A-TEMIZ` → `C-BEYAZ-EKRAN-FIX` → (isteğe bağlı GApps) → Reboot
- **Seçenek B:** `B1-ORIJINAL-BOZUK` → `B2-DUZELTME` → `C-BEYAZ-EKRAN-FIX` → (isteğe bağlı GApps) → Reboot

Zaten kurulu bir sisteme `C-BEYAZ-EKRAN-FIX` silme yapmadan, tek başına da kurulabilir.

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

v1.0 paketlerinde (**A-TEMIZ** ve **B1 + B2**) sonradan ortaya çıkan **tek bir sorun** var: tablet ekranı kapalı olarak uzun süre (yaklaşık 1 saat) boşta kalınca ekran kendiliğinden bembeyaz oluyor ve yeniden başlatmak gerekiyor. Bu sorun ilk testlerde görülmedi, daha uzun kullanımda ortaya çıktı.

Bu sorun dışında yukarıda listelenen **her şey tam olarak çalışıyor**; tabletin bilinen tek sorunu budur.

**Çözüm:** A'yı veya B1 + B2'yi kurduktan sonra TWRP'den `C-BEYAZ-EKRAN-FIX(WHITE-SCREEN-FIX)-T113-LOS16-20261216.zip` dosyasını kurun. Zaten kurulu bir sisteme silme yapmadan da kurulabilir. Bu yama kurulunca sorun çözülür.

---

## English

This repository contains fixes for the `lineage-16.0-20260901-UNOFFICIAL-goyavewifi` ROM. The original ROM has problems on this tablet on its own; the files here fix them.

### Files (in Releases)

| File | Description |
|---|---|
| `A-TEMIZ(CLEAN)-...-T113FIX-20261117.zip` | **Clean:** full ROM with all fixes built in. Install it on its own. |
| `B1-ORIJINAL-BOZUK(ORIGINAL-BROKEN)-...zip` | **Broken:** the original, unmodified ROM. |
| `B2-DUZELTME(FIX)-T113-LOS16-FixPack-20261117.zip` | **Fix:** patch flashed on top of B1 (10 MB). |
| `C-BEYAZ-EKRAN-FIX(WHITE-SCREEN-FIX)-T113-LOS16-20261216.zip` | **White-screen patch (2026-12-16, Wednesday):** flash last, on top of A or B1+B2 (3 KB). |

A and "B1 + B2" give the same result.

### Installation (TWRP)

First: **Wipe > Advanced Wipe** → System, Data, Cache, Dalvik

- **Option A:** `A-TEMIZ` → `C-BEYAZ-EKRAN-FIX` → (optional GApps) → Reboot
- **Option B:** `B1-ORIJINAL-BOZUK` → `B2-DUZELTME` → `C-BEYAZ-EKRAN-FIX` → (optional GApps) → Reboot

`C-BEYAZ-EKRAN-FIX` can also be flashed on its own over an existing install, without wiping.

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

The v1.0 packages (**A-TEMIZ** and **B1 + B2**) have **one issue** that showed up later: after the tablet sits idle with the screen off for a long time (about 1 hour), the screen turns completely white by itself and needs a reboot. It did not appear in the first tests; it only showed up with longer use.

Apart from this, **everything listed above works fully**; this is the tablet's only known issue.

**Fix:** after installing A or B1 + B2, flash `C-BEYAZ-EKRAN-FIX(WHITE-SCREEN-FIX)-T113-LOS16-20261216.zip` in TWRP. It can also be flashed over an existing install without wiping. Once this patch is installed, the issue is solved.
