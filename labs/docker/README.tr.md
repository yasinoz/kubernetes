---
title: İmaj Optimizasyonu
lang: tr
slug: docker
section: cicd
order: 1
duration: 40
requires: [kubernetes]
status: updated
upstream: labs/docker
---
# Docker İmaj Optimizasyonu

Docker build'lerini optimize etmenin anahtarı doğru taban imajları kullanmak ve çok aşamalı (multi-stage) build'lerle uygulama imajlarınızı küçük tutmaktır. Çok aşamalı build'ler, `FROM` komutlarıyla ayrılmış birden fazla aşamayla standart Dockerfile sözdizimini kullanır. Size minimal bağımlılıklarla tekrarlanabilir bir build verirler.

Çok aşamalı build'ler araç setinizi merkezileştirmenin harika bir yoludur - geliştiricilerin ve build sunucularının yalnızca Docker ve kaynak koduna ihtiyacı var, tüm araçlar Docker imajlarında paketlenir, böylece herkes aynı sürümleri kullanır.

<!-- orientation:auto -->
## Bu lab nasıl işliyor

Bunu bir kez okuyun - bu eğitimdeki her lab aynı kurallarla yazıldı.

**Komutları nereye yazacaksınız.** Bir terminal açın ve bu depoyu kopyaladığınız
klasöre gidin. Windows'ta **PowerShell** kullanın (Başlat menüsünde aratın),
macOS veya Linux'ta **Terminal**. Labdaki bütün yollar depo kökünden yazıldı,
yani bir adım aksini söylemedikçe orada kalın.

**`>` ile başlayan satırlar açıklamadır, komut değildir.** Onları yapıştırmayın.
Yalnızca gri kod kutularının içindeki metin yazılır.

**📋 işareti "sıra sizde" demektir.** Onu gördüğünüzde adımı önce kendiniz
deneyin. Hemen altında cevabı saklayan kapalı bir **"Nasıl yapılır?"** oku var;
onu denedikten *sonra* açın, önce değil. Lablar bilerek böyle yazıldı: kendi
çözdüğünüz şeyi hatırlarsınız, yapıştırdığınızı değil.

**Bir komut hata verirse bu normal olabilir.** Bazı adımlar hatanın nasıl
göründüğünü göstermek için bilerek başarısız olur. Bir şeyin bozuk olduğuna
karar vermeden önce komutun üstündeki cümleyi okuyun.

**Takılırsanız** şu sırayla:

1. Komutun üstündeki paragrafı tekrar okuyun - cevap genelde oradadır.
2. **"Nasıl yapılır?"** okunu açın.
3. `hints.md` dosyasını açın, küçük bir yönlendirme verir.
4. `solution.md` dosyasını açın, tam cevap orada. Kullanmak serbest; okumadan
   kopyalamak değil.

**Bitirdiğinizde** en alttaki **Temizlik** bölümünü çalıştırın. Lablar aynı
portları ve container adlarını paylaşıyor; birinden kalan artık diğerini bozar.
<!-- /orientation:auto -->

<!-- prereqs:auto -->
## Başlamadan önce

Süre: yaklaşık 40 dakika.

Bir **Kubernetes kümesi** çalışıyor olmalı. Docker Desktop bir tane sunar:
*Settings -> Kubernetes -> Enable Kubernetes*. Kontrol edin:

```
kubectl get nodes
```

`STATUS` değeri `Ready` olan en az bir node görmelisiniz. Komut takılıyor ya da
hata veriyorsa küme hâlâ başlıyordur - bir dakika verip tekrar deneyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## Kaynaklar

- [Çok aşamalı build dökümanları](https://docs.docker.com/develop/develop-images/multistage-build/)

- [Docker Hub'daki resmi SDK imajları](https://hub.docker.com/search?type=image&image_filter=official&category=languages)

<details>
  <summary>Örnek Dockerfile'lar</summary>

Çok aşamalı build'ler için standart `docker build` komutudur. Dockerfile sözdizimi birden fazla `FROM` talimatı kullanır; desenler tüm diller için aynıdır, ama tek tek ayrıntılar özeldir.

Bunlar başlıca dillerdeki örnekler:

- [Maven build kullanan Java uygulaması](https://github.com/sixeyed/widgetario/blob/main/src/products-api/java/Dockerfile)
- [Go modülleri kullanan Go uygulaması](https://github.com/sixeyed/widgetario/blob/main/src/stock-api/golang/Dockerfile)
- [Alpine imajları kullanan .NET Core uygulaması](https://github.com/sixeyed/widgetario/blob/main/src/web/dotnet/Dockerfile)

</details><br/>

## Çok Aşamalı Dockerfile'lar

Docker'da iki build motoru var - eski builder ve [BuildKit](https://docs.docker.com/build/buildkit/). İkisi de uyumlu imajlar üretir, ama BuildKit optimize edilmiştir ve Docker 23'ten beri varsayılandır; eski builder kullanımdan kaldırılmıştır.

Build'de ne olduğunun net olması için orijinal build motorunu kullanarak başlayacağız - sonra daha iyi performansa sahip BuildKit'e geçeceğiz:

```
# macOS ya da Linux'ta:
export DOCKER_BUILDKIT=0

# YA DA PowerShell ile:
$env:DOCKER_BUILDKIT=0
```

İşte [basit bir çok aşamalı Dockerfile](./simple/Dockerfile):

- `base` aşaması Alpine kullanır ve bazı bağımlılıklar eklemeyi simüle eder
- `build` aşaması base üzerine inşa eder ve bir uygulama build'ini simüle eder
- `test` aşaması base'ten başlar, build çıktısını kopyalar ve otomatik testi simüle eder
- son aşama base'ten başlar ve build çıktısını kopyalar

📋 `labs/docker/simple` Dockerfile'ından `simple` adında bir imaj build edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
# yalnızca normal bir build:
docker build -t simple ./labs/docker/simple/
```

</details><br/>

> Tüm aşamalar çalışır, ama son uygulama imajı yalnızca önceki aşamalardan açıkça eklenen içeriğe sahiptir.

İmajdan bir container çalıştırın, base ve build aşamalarından içerik yazdırır:

```
docker run simple
```

> Son imaj, test aşamasındaki ek içeriğe sahip değildir.

# BuildKit ve build hedefleri

BuildKit, Docker'da alternatif bir build motorudur. Çok aşamalı build'ler için ağır biçimde optimize edilmiştir, aşamaları paralel çalıştırır ve çıktısı kullanılmayan aşamaları atlar.

Bir ortam değişkeni ayarlayarak BuildKit'e geçin:

```
# macOS ya da Linux'ta:
export DOCKER_BUILDKIT=1

# YA DA PowerShell ile: 
$env:DOCKER_BUILDKIT=1
```

Şimdi simple Dockerfile için build'i tekrarlayın - bu sefer Docker BuildKit kullanacak:

```
docker build -t simple:buildkit ./labs/docker/simple/
```

> Farklı aşamalardan çıktıyı aynı anda göreceksiniz - ve yakından bakarsanız test aşamasının atlandığını göreceksiniz.

📋 Yeni imajdan bir container çalıştırın. Çıktı aynı mı? İmaj ayrıntılarını karşılaştırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
# bir container çalıştır - çıktı aynı:
docker run simple:buildkit

# imajları listele - aynı boyuttalar ama aynı imaj değiller:
docker image ls simple
```

</details><br/>

BuildKit test aşamasını atlar çünkü çıktısının hiçbiri sonraki aşamalarda kullanılmaz. `target` bayrağıyla bir imajı belirli bir aşamaya kadar açıkça build edebilirsiniz:

```
docker build -t simple:test --target test ./labs/docker/simple/
```

- `--target` hedef aşamayı belirtir, Docker adlandırılan aşama dahil ona kadar tüm aşamaları build eder

> Bu imaj, son aşamanın *değil* test aşamasının çıktısıdır.

📋 Test build'inden bir container çalıştırın, build.txt dosyasının içeriğini yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
# burada çıktı yok - test aşamasının CMD talimatı yok
docker run simple:test

# çıktıyı görmek için cat komutunu çalıştır
docker run simple:test cat /build.txt
```

</details><br/>

> Çıktı, build aşaması artı test aşamasından.


## Basit Go uygulaması

Gerçek çok aşamalı build'ler, uygulamayı build aşamasında derlemek için bir SDK (Software Development Kit) imajı ve derlenmiş uygulamayı paketlemek için daha küçük bir çalışma ortamı imajı (build araçları olmadan) kullanır.

Kullandığınız imajlar ve çalıştırdığınız komutlar her dil için farklıdır, ama şunlar dahil [Docker Hub'da tüm başlıca platformlar için resmi imajlar](https://hub.docker.com/search?q=&type=image&image_filter=official&category=languages) bulacaksınız:

- Java uygulamaları build etmek için [maven](https://hub.docker.com/_/maven) ve [gradle](https://hub.docker.com/_/gradle) - çalışma ortamı imajı için [eclipse-temurin](https://hub.docker.com/_/eclipse-temurin) kullanarak (Docker Hub'ın `openjdk` imajı kullanımdan kaldırılmıştır)
- [python](https://hub.docker.com/_/python) - bağımlılıklar için Pip kurulu
- Node.js uygulamaları için [node](https://hub.docker.com/_/node) - bunda NPM var, böylece build aşamasında paket kurabilirsiniz
- Go uygulamaları için [golang](https://hub.docker.com/_/golang) - çalışma ortamına ihtiyaç duymazlar, dolayısıyla son imaj [scratch](https://hub.docker.com/_/scratch)'ten başlayabilir
- .NET Core/5 uygulamaları için [dotnet/sdk](https://hub.docker.com/_/microsoft-dotnet-sdk/), son uygulama imajı için [dotnet/runtime](https://hub.docker.com/_/microsoft-dotnet-runtime/) ya da [dotnet/aspnet](https://hub.docker.com/_/microsoft-dotnet-aspnet/) kullanarak

Farklı dilleri ayrıntılı ele almayacağız. [whoami Dockerfile](./whoami/Dockerfile) desenin nasıl işlediğini, bir Go uygulaması kullanarak gösterir:

- builder aşaması Go SDK imajından başlar
- uygulamayı build etmek için gereken işletim sistemi paketlerini kurar
- sonra kütüphane listesini kopyalar ve uygulamanın bağımlılıklarını kurmak için `go mod download` çalıştırır
- sonra kaynak kodunu kopyalar ve uygulamayı derler
- son uygulama imajı container ortamını kurar
- sonra derlenmiş çıktıyı builder'dan kopyalar

📋 `labs/docker/whoami` klasöründen `whoami` adında bir imaj build edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
docker build -t whoami ./labs/docker/whoami/
```

</details><br/>

> BuildKit'ten tüm aşama çıktısını göreceksiniz.

SDK imajları tüm build araç setine sahip olduğundan genellikle çok büyüktür. Son aşamanızda bir SDK imajı kullanmak istemezsiniz, yoksa tüm o şeyler uygulama imajınızda olur.

📋 `whoami` ve `golang` imajlarının boyutlarını karşılaştırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
docker pull ghcr.io/yasinoz/library/golang:1.27.2-alpine

docker image ls -f reference=whoami -f reference=golang
```

</details><br/>

> Vay! SDK imajı 300MB'ın üzerinde; uygulama imajı 10MB'ın altında.


Uygulama basit bir web sunucusu. Rastgele bir port yayınlayan bir container çalıştırın ve portu bulun:

```
docker run -d -P --name whoami1 whoami

docker port whoami1
```

> `EXPOSE` talimatı Docker'a container için hedef portu söyler; `-P` bayrağını kullandığınızda Docker açığa çıkan (exposed) tüm portları yayınlar.

Artık uygulamayı kullanabilirsiniz:

```
curl http://localhost:<port>
```

> Sunucu yalnızca ortam ve istek hakkında bazı ayrıntılar yazdırır.

## Lab

Uygulamaların standart HTTP portlarını dinlemek için özel Linux izinlerine ihtiyacı var - bir container'ın içinde bile.

whoami uygulaması, dinlediği portu yapılandırmak için bir seçeneği destekler, böylece standart olmayan bir port kullanabilir ve potansiyel olarak daha sıkı güvenlikle çalışabilirsiniz.

Bu lab için hedefiniz, whoami uygulamasını bir container'da çalıştırmak - belirli bir portu dinlemek için `-port` uygulama argümanını kullanarak. Container'ı `-P` (`--publish-all`) seçeneğiyle çalıştırdığınızda ne oluyor? Docker yeni portu doğru eşliyor mu?

Çalışan bir container çalıştırmak için ne yapmanız gerekiyor?

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___
<!-- troubleshooting:auto -->
## Takılırsanız

**`The connection to the server ... was refused`** - küme çalışmıyor.
Docker Desktop'ta Kubernetes'i etkinleştirin ve başlamasını bekleyin.

**`provided port is already allocated`** - önceki bir labdan kalan bir Service
o NodePort'u hâlâ tutuyor. `kubectl get svc -A` ile bulun ve o lab'ın
oluşturduğu namespace'i silin.

**`failed calling webhook ... service not found`** - **admission** lab'ından
kalanlar API sunucusunu engelliyor ve hiçbir şey oluşturamayacaksınız, bir
namespace bile. O lab'ın Cleanup bölümünde webhook yapılandırmalarını kaldıran
iki komut var.

**Pod `ContainerCreating` ya da `Pending`de takılı** - genellikle imaj hâlâ
indiriliyordur, ki bu ilk seferde birkaç dakika sürebilir.
`kubectl describe pod <ad>` ile kontrol edin ve alttaki **Events**'i okuyun:
Pod'un tam olarak neyi beklediğini söylerler.

**Pod `CrashLoopBackOff`de** - container başlıyor ve çıkıyor. Sebep
loglarında: `kubectl logs <ad>`. Son yeniden başlatmadan önceki çalışmayı
görmek için `--previous` ekleyin.

Hâlâ takılıysanız: aşağıdaki **Cleanup** bölümü her şeyi sıfırlıyor, labı
temiz bir kümeyle baştan yapabilirsiniz.


## Temizlik

Tüm whoami container'larını kaldırarak temizleyin:

```
docker rm -f $(docker ps -q --filter="name=whoami")
```
