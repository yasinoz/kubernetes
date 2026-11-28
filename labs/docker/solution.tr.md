# Lab Çözümü

Uygulamayı özel bir portla çalıştırmak yalnızca argümanları uygulamaya geçirmenizi gerektirir:

```
# uygulamayı container içinde 5000 portunu dinleyerek çalıştır:
docker run -d -P --name whoami2 whoami -port 5000
```

## Sorun giderme

Uygulamanın kullandığı portu kontrol edebilirsiniz - ama onu çağırmayı denerseniz yanıt almazsınız:

```
docker port whoami2

curl localhost:<port>
```

Logları kontrol edin, nedenini göreceksiniz - Docker trafiği imajın açığa çıkardığı port olan 80'e yönlendiriyor. Ama uygulama o portu dinlemiyor:

```
docker logs whoami2
```

## Düzeltme

Uygulamayı imajda açığa çıkmayan bir port kullanacak şekilde yapılandırıyorsanız portu açıkça eşlemeniz gerekir:

```
docker run -d -p 8050:5000 --name whoami3 whoami -port 5000

curl localhost:8050
```

Ya da Docker'ın rastgele bir host portu ayarlamasını istiyorsanız yalnızca hedef portu belirtin:

```
docker run -d -p :5000 --name whoami4 whoami -port 5000

docker port whoami4

curl localhost:<port>
```

> [Alıştırmalara](README.md) geri dön
