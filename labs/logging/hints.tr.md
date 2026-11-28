# Lab İpuçları

İşte sidecar deseninin devreye girdiği yer - Pod'da, uygulama container'ıyla dosya sisteminin bir kısmını paylaşabilen başka bir container çalıştırmak.

Yeni container'ınız, imaj olarak minimal bir Linux işletim sistemi kullanabilir ve `tail` komutu uygulama log dosyasını okur. Tüm log girdileri bu container tarafından yazdırılacak ve Pod logları olarak açığa çıkacak.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
