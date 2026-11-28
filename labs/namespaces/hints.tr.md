# Lab İpuçları

Bu, yeni nesnelerinizin doğru namespace'te oluşturulduğundan ve Nginx yapılandırmasının Pi web uygulamasını bulmak için doğru URL'yi kullandığından emin olmakla ilgilidir.

Mevcut Nginx yapılandırması yerel bir DNS adı kullanıyor:

```
proxy_pass  http://pi-web-internal;
```

Bu yanlış Service adı ve Nginx, proxy'lediği uygulamadan farklı bir namespace'teyken yerel bir DNS adı işe yaramaz. Ve portu unutmayın...

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
