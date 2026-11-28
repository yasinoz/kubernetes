---
title: Sorun Giderme 3
lang: tr
slug: troubleshooting-3
section: real-world
order: 3
duration: 60
requires: [kubernetes, helm]
status: needs-review
upstream: labs/troubleshooting-3
---
# İleri Düzey Kubernetes Bileşenlerinde Sorun Giderme

Daha ileri düzey uygulama modelleri paket yönetimi için Helm'i, HTTP yönlendirmesi için Ingress ve durum bilgili (stateful) uygulamalar için StatefulSet gibi karmaşık kaynaklarla birlikte kullanır.

Bu bileşenler bir Helm chart'ı içinde yanlış yapılandırıldığında, hata ayıklamak hem Helm şablonlamasını hem de altındaki Kubernetes kaynaklarını anlamayı gerektirir.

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

Süre: yaklaşık 60 dakika.

Bir **Kubernetes kümesi** çalışıyor olmalı. Docker Desktop bir tane sunar:
*Settings -> Kubernetes -> Enable Kubernetes*. Kontrol edin:

```
kubectl get nodes
```

`STATUS` değeri `Ready` olan en az bir node görmelisiniz. Komut takılıyor ya da
hata veriyorsa küme hâlâ başlıyordur - bir dakika verip tekrar deneyin.

**Helm** kurulu olmalı - ayrı bir komut satırı aracıdır, Docker Desktop ile
gelmez. Kontrol edin:

```
helm version --short
```

`v3.x.x` gibi bir sürüm numarası hazır olduğunuz anlamına gelir. `command not
found` alıyorsanız önce onu kurun: Windows'ta `winget install Helm.Helm`,
macOS'ta `brew install helm` ya da
[helm.sh/docs/intro/install](https://helm.sh/docs/intro/install/) adresini izleyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## Lab

Bu lab, bir Helm chart'ı olarak paketlenmiş bozuk bir uygulama sunar. Chart, Ingress yönlendirmesi olan bir web ön ucunu ve StatefulSet kullanan bir PostgreSQL veritabanını dağıtır.

Ingress Controller'ı dağıtın:

```
kubectl apply -f labs/ingress/specs/ingress-controller
```

Helm chart'ını kurun:

```
helm upgrade --install broken-app labs/troubleshooting-3/specs/app-chart/ --create-namespace --namespace troubleshooting-3
```

Hedefleriniz:

1. Helm dağıtımını başarıyla kurulacak şekilde düzeltin

2. http://whoami.local:8000/ adresine göz atın ve web uygulamasının Ingress üzerinden sunulduğunu görün

Doğrudan çözüme gitmeyin! Helm kurulumunun neden başarısız olduğunu araştırarak başlayın, sonra keşfedeceğiniz sonraki sorunlar üzerinde çalışın.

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

İşiniz bittiğinde tüm nesneleri kaldırabilirsiniz:

```
helm uninstall broken-app -n troubleshooting-app
kubectl delete pvc --all -n troubleshooting-app
kubectl delete ns troubleshooting-app
```
