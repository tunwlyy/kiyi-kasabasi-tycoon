# Kıyı Kasabası Tycoon — 3D

Tarayıcıda çalışan, Türkçe ve ücretsiz mini tycoon oyunu. Sahil kasabana 3D dükkânlar kur, gelirini büyüt ve kasabanı geliştir. Modeller kodla üretilen özgün geometrilerden oluşur; ayrıca model dosyası indirmek gerekmez.

## Gereksinimler

- WebGL destekli güncel bir masaüstü veya mobil tarayıcı.
- Three.js kütüphanesi, CDN üzerinden yüklenir; ilk açılışta internet bağlantısı gerekir.
- Derleme aracı, paket yöneticisi veya sunucu tarafı kod gerekmez. `index.html` tek başına oyunun çalışması için yeterlidir.

## Yerelde çalıştır

`index.html` dosyasını güncel bir tarayıcıda aç. Tarayıcı/WebGL izinleri nedeniyle sorun yaşarsan bu klasörde terminal açıp `python -m http.server 8000` komutunu çalıştır ve `http://localhost:8000` adresini ziyaret et.

## Oynanış

- Sağdaki dükkânlardan birini seç, sonra 3D adadaki boş parsele tıklayarak inşa et.
- Sahneyi fareyle sürükleyerek döndür; tekerlek veya `+`/`−` düğmeleriyle yakınlaştır.
- Dükkân modeline tıklayarak yükselt; yükseltmeler günlük kazancı artırır.
- Kilitli parsellere tıklayarak genişletme alanını görüntüle; 480 ve 1.100 ₺ karşılığında iki aşamada 11 yeni kullanılabilir parsel aç.
- Kasaban her 12 saniyede bir oyun günü geçirir. Üç işletme kurarak hedefi tamamla ve ödül kazan.
- İlerlemen tarayıcındaki `localStorage` alanına otomatik kaydedilir; sıfırlama düğmesi mevcut kaydı siler.

## GitHub deposuna yükleme ve Pages yayını

1. Bu klasördeki tüm dosyaları (`.github/workflows/pages.yml` dâhil) `kiyi-kasabasi-tycoon` adlı GitHub deposuna yükle.
2. Depoda **Settings → Pages → Build and deployment → Source** alanını **GitHub Actions** olarak ayarla.
3. `main` dalına yapılan yüklemeden sonra **Actions** sekmesindeki yayın işinin tamamlanmasını bekle.
4. Oyun adresin `https://<GitHub-kullanıcı-adın>.github.io/kiyi-kasabasi-tycoon/` olur.

`.github/workflows/pages.yml`, her `main` güncellemesinde siteyi otomatik yayınlar.

Tamamı istemci tarafında çalışır. Oyun kaydı hiçbir sunucuya gönderilmez. Three.js, CDN'den `three@0.128.0` sürümüyle yüklenir.
