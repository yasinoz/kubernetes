# Lab İpuçları

Alıştırmalarda kullandığımız aynı buildctl Pod'unu kullanabilirsiniz.

Build komutunun imaj adına etiketi eklemesi gerekir - biçim `docker build -t` komutuyla aynıdır.

Jenkins ya da GitHub Actions gibi bir otomasyon sunucusu, bir build numarasını ortam değişkeni olarak dolduracak, ama sürüm numarasının scriptlerinizde ayarlanması gerekecek. Bunu burada Linux `export` komutuyla elle yapabilirsiniz.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
