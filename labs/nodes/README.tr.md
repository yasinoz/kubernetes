---
title: Node'lar
lang: tr
slug: nodes
section: core
order: 1
duration: 30
requires: [kubernetes]
status: updated
upstream: labs/nodes
---
# Node'ları Kubectl ile İncelemek

Node'lar, kümenizde container'ları gerçekten çalıştıran makinelerdir. Kubernetes node'lar hakkındaki bilgiyi veritabanında saklar ve onu komut satırıyla sorgulayabilirsiniz.

[Kubectl](https://kubectl.docs.kubernetes.io/references/kubectl/), bir Kubernetes kümesiyle çalışmak için komut satırıdır. Uygulama dağıtmak ve nesnelerle çalışmak için komutları vardır.

Bu, Kubectl ile çalışmaya alışmanız ve Kubernetes'in kümedeki makineler hakkında bildiği bazı ilginç şeyleri görmeniz için basit bir lab.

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

Süre: yaklaşık 30 dakika.

Bir **Kubernetes kümesi** çalışıyor olmalı. Docker Desktop bir tane sunar:
*Settings -> Kubernetes -> Enable Kubernetes*. Kontrol edin:

```
kubectl get nodes
```

`STATUS` değeri `Ready` olan en az bir node görmelisiniz. Komut takılıyor ya da
hata veriyorsa küme hâlâ başlıyordur - bir dakika verip tekrar deneyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## Node'larla çalışmak

En yaygın Kubectl komutlarından ikisi `get` ve `describe`'dır.

Onları, komuta nesne tipini ekleyerek farklı nesnelerle kullanabilirsiniz:

```
kubectl get nodes
```

> Bu, kümedeki tüm sunucuları gösterir.

`get` komutu temel bilgiyle bir tablo yazdırır. Onu hangi nesnelerin var olduğunu bulmak için kullanırsınız.

Bir nesne için bir sonraki ayrıntı seviyesini görmek için `describe` komutunu kullanın:

``` 
kubectl describe nodes
```

> Görülecek çok daha fazla bilgi var ve `describe` onu size okunur bir biçimde verir.

Kümenizde birkaç node varsa (tüm üretim Kubernetes dağıtımları için olacaktır), `describe` komutuna adını ekleyerek bir node için ayrıntıları yazdırabilirsiniz:

```
# <node-name>'i node'larınızdan birinin adıyla değiştirin:
kubectl describe node <node-name>

# örneğin Docker Desktop'ta:
# kubectl describe node docker-desktop
```

📋 Node'unuzun ne kadar yoğun çalıştığını görmek için çıktıyı kullanabilir misiniz?

<details>
  <summary>Nasıl yapılır?</summary>

Kubernetes her node'un işlem kapasitesini bilir - kaç CPU çekirdeği ve ne kadar belleği olduğunu. Bu, çıktıda, node'da şu an çalışan iş yükleri ve tahsis edilmiş CPU ve bellek miktarıyla birlikte gösterilir.

</details><br/>

## Kubectl ile çalışmak

Kubectl'in yerleşik yardımı vardır, onu tüm komutları listelemek ya da bir komutun ayrıntılarını listelemek için kullanabilirsiniz:

```
kubectl --help

kubectl get --help
```

Ve Kubectl'den kaynakları açıklamasını isteyerek onlar hakkında bilgi edinebilirsiniz:

```
kubectl explain node
```

> Bu size pek bir şey söylemez, ama kaynağın kısa bir açıklamasını verir. Node'lar Kubernetes'teki diğer kaynaklar gibidir, durumları sabit bir veri şeması kullanılarak izlenir ve kaydedilir.

## Sorgulama ve biçimlendirme

Kubectl ile **çok fazla** zaman geçireceksiniz. Sorgulama gibi bazı özelliklere erkenden alışmak isteyeceksiniz.

Kubectl bilgiyi farklı biçimlerde yazdırabilir, node ayrıntılarınızı JSON'da göstermeyi deneyin:

```
kubectl get node <node-name> -o json

# örneğin Docker Desktop'ta
# kubectl get node docker-desktop -o json
```

📋 Hangi başka çıktı biçimlerini kullanabileceğinizi görmek için yardımı kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

`kubectl --help` size üst seviye bilgiyi verir, çalıştırabileceğiniz komutları gösterir.

`get` komutunun seçeneklerini almak için şunu çalıştırın:

```
kubectl get --help
```

Bu, `-o` (ya da `--output`) ile mevcut çıktı biçimlerini gösterir, şöyle bir şey:

```
-o, --output='': Output format. One of:
json|yaml|name|go-template|go-template-file|template|templatefile|jsonpath|jsonpath-as-json|jsonpath-file|custom-columns-file|custom-columns|wide
```

</details><br/>

Çıktı seçeneklerinden biri [JSON Path](https://kubernetes.io/docs/reference/kubectl/jsonpath/)'tir, belirli alanları yazdırmak için kullanabileceğiniz bir sorgu dili. Bir scriptte bazı ayrıntıları sorgulamak istediğinizde, otomasyon için harikadır:

```
kubectl get node <your-node> -o jsonpath='{.status.capacity.cpu}'

# örneğin
# kubectl get node docker-desktop -o jsonpath='{.status.capacity.cpu}'
```

> Bu size Kubernetes'in o node için gördüğü CPU çekirdeği sayısını söyler.

📋 Node'unuzun hangi container çalışma ortamını (runtime) kullandığını göstermek için benzer bir komut çalıştırabilir misiniz?

<details>
  <summary>Emin değil misiniz?</summary>

Tüm alanları `-o json` kullanarak gösterebilir, sonra istediğiniz ayrıntıları görmek için sorguyu çıkarabilirsiniz:

```
kubectl get node <node-name> -o jsonpath='{.status.nodeInfo.containerRuntimeVersion}'
```

Çıktı, node'unuzun hangi Docker ya da containerd sürümünü çalıştırdığını gösterecek.

</details><br/>

## Lab

Kubernetes'teki her nesnenin **etiketleri** olabilir - bunlar, nesne hakkında ek bilgi kaydetmek için kullanılan anahtar-değer çiftleridir.

Node'ların, tüm Kubernetes platformlarının sağladığı bazı standart olanlar dahil, ortam tarafından sağlanan bir dizi etiketi vardır.

Node'unuz için etiketleri bulmak üzere Kubectl kullanın, bu size (diğer şeylerin yanı sıra) kullandığı CPU mimarisini ve işletim sistemini gösterecek.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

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


