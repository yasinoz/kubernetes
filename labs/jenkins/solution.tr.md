# Lab Çözümü

Burada yapmanız gereken tek değişiklik Dockerfile'daki `FROM` satırlarıdır.

[Örnek çözümümde](./solution/Dockerfile) her iki satırı da değiştirdim:

```
FROM ghcr.io/yasinoz/library/golang:1.27.2-alpine AS builder
# ...
FROM scratch
```

Bu, builder aşaması için en son Alpine sürümünü kullanan en son [resmi Go imajı](https://hub.docker.com/_/golang?tab=tags&page=1&ordering=last_updated) sürümüdür.

Son aşama [scratch](https://hub.docker.com/_/scratch/) kullanır, ki bu taban imaj olmadığı anlamına gelir.

Çözümü proje Dockerfile'ının üzerine kopyalayıp yeni bir build başlatmak için değişiklikleri push edebilirsiniz:

```
cp labs/jenkins/solution/Dockerfile labs/jenkins/project/src/

git add labs/jenkins/project/src/Dockerfile

git commit -m 'Jenkins lab solution'

git push labs-jenkins
```

Build'i http://localhost:30008/job/kiamol/ adresinde kontrol edin

> Yeni build bir güncellemeyi tetiklemeli ve Helm upgrade bittiğinde uygulama aynı şekilde çalışmalı 

Uygulamayı `curl localhost:30028` ile test edin. Sonra en son iki imajınızı çekip karşılaştırın. Optimize edilmiş imajım bir öncekinden 1/3 daha küçük:

```
> docker image ls courselabs/whoami-lab
REPOSITORY              TAG       IMAGE ID       CREATED   
           SIZE

courselabs/whoami-lab   21.09-4   061235acbb98   About a minute ago   8.22MB

courselabs/whoami-lab   21.09-3   4deca9963c2a   5 hours ago          12.7MB
```

> [Alıştırmalara](README.md) geri dön
