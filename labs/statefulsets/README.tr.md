---
title: StatefulSet'ler
lang: tr
slug: statefulsets
section: advanced-modelling
order: 5
duration: 50
requires: [kubernetes]
status: updated
upstream: labs/statefulsets
---
# StatefulSet'lerle Kararlılığı Modellemek

Kubernetes, nesnelerin genellikle paralel olarak ve rastgele adlarla oluşturulduğu dinamik bir platformdur. Bir Deployment oluşturduğunuzda Pod'larla olan budur ve iyi ölçeklenen bir desendir.

Ama bazı uygulamalar, nesnelerin bilinen bir sırada sabit adlarla oluşturulduğu kararlı bir ortama ihtiyaç duyar. Bir mesaj kuyruğu ya da veritabanı gibi çoğaltılmış bir sistem düşünün - genellikle bir birincil (primary) node ve birden fazla ikincil (secondary) vardır. İkincilller birincilin önce başlamasına bağlıdır ve verileri senkronize edebilmek için onu nasıl bulacaklarını bilmeleri gerekir. İşte bir [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) kullandığınız yer burasıdır.

StatefulSet'ler, kararlı bir ortamda birden fazla replika oluşturabilen Pod controller'larıdır. Replikaların bilinen adları vardır, art arda başlarlar ve küme içinde tek tek adreslenebilirler.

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

Süre: yaklaşık 50 dakika.

Bir **Kubernetes kümesi** çalışıyor olmalı. Docker Desktop bir tane sunar:
*Settings -> Kubernetes -> Enable Kubernetes*. Kontrol edin:

```
kubectl get nodes
```

`STATUS` değeri `Ready` olan en az bir node görmelisiniz. Komut takılıyor ya da
hata veriyorsa küme hâlâ başlıyordur - bir dakika verip tekrar deneyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## API spesifikasyonları

- [StatefulSet (apps/v1)](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/stateful-set-v1/)

<details>
  <summary>YAML'a genel bakış</summary>

Spec Deployment'lara benzer - meta veri, bir seçici ve Pod spec'i için bir şablon - ama bir önemli ekleme ile:

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: simple-statefulset
spec:
  selector:
    matchLabels:
      app: simple-statefulset
  serviceName: simple-statefulset
  replicas: 3
  template:
    # Pod spec
```

* `selector` - StatefulSet'in sahip olduğu Pod'ları belirlemek için etiketler
* `replicas` - sırayla yönetilecek Pod sayısı
* `serviceName` - Pod'lara ağ erişimi sağlayan bir Service'in adı

Service'ler diğer Pod controller'larından ayrıştırılır, ama her StatefulSet için bir Service **gereklidir**. Service, ClusterIP'siz özel bir kurulum kullanır:

```
apiVersion: v1
kind: Service
metadata:
  name: simple-statefulset
spec:
  ports:
    - port: 8010
      targetPort: 80
  selector:
    app: simple-statefulset
  clusterIP: None
```

* `selector` - Pod etiketleriyle eşleşir
* `clusterIP` - StatefulSet'ler için `None` kullanmak gereklidir

StatefulSet'in Service'e bir bağlantısı vardır çünkü Service endpoint'lerini yönetir. Her Pod'un IP adresi Service'e eklenir **ve** her Pod için ayrı bir DNS adı oluşturulur.

</details><br/>

## Basit bir StatefulSet dağıtmak

Birden fazla Nginx Pod'u çalıştıran basit(çe) bir örnekle başlayacağız. Bu uygulamanın bir StatefulSet kullanmasına gerek yok, ama deseni çok karmaşıklaşmadan gösteriyor:

- [simple/services.yaml](specs/simple/services.yaml) - headless Service ve uygulamaya erişmek için harici Service'ler
- [simple/configmap-scripts.yaml](specs/simple/configmap-scripts.yaml) - uygulamanın başlatma için kullandığı kabuk scriptlerini içeren ConfigMap
- [simple/statefulset.yaml](specs/simple/statefulset.yaml) - headless Service'i ve scriptleri kullanan StatefulSet; init container'lar ikincilllerin birincil hazır olana kadar başlamamasını sağlar, sonra sunulacak HTML'yi oluşturur

<details>
  <summary>ℹ Kararlı bir başlangıç iş akışı modelliyoruz.</summary>

* Pod 0 başlar, ilk script çalışır bu Pod'un birincil olduğunu onaylar, sonra ikinci script çalışır ve HTML'yi oluşturur; sonra uygulama container'ı çalışır, sayfayı sunmaya hazır
* Pod 1 başlar, ilk script çalışır ve Pod 0 için DNS girdisini kontrol eder - yoksa, birincil hazır değildir, dolayısıyla script bekler. Birincil çevrimiçi olduğunda, sonraki script HTML yazar ve uygulama başlar.
* Pod 2 başlar - Pod 1 ile aynı süreç.

</details><br/>

İş başında görelim:

```
kubectl apply -f labs/statefulsets/specs/simple

kubectl get po -l app=simple-statefulset --watch
```

> Deployment'tan iki fark göreceksiniz - Pod'ların rastgele adları yok ve her Pod yalnızca önceki Pod başladığında oluşturulur

📋 Pod'ların her birindeki `wait-service` container'ının loglarını kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

Birden fazla container'ı olan Pod'larda, belirli container'ların loglarını `-c` bayrağıyla görebilirsiniz. Bu loglar başlangıç iş akışını gösterecek:

```
kubectl logs simple-statefulset-0 -c wait-service

kubectl logs simple-statefulset-1 -c wait-service
```

> Pod-0 birincil olduğunu bilir, çünkü beklenen `-0` host adına sahiptir; Pod 1 ikincil olduğunu bilir çünkü o host adına sahip değildir

</details><br/>

Çalıştıklarında bunlar normal Pod'lardır, StatefulSet yalnızca onları Deployment'tan farklı oluşturmayı yönetir.

## StatefulSet Pod'larıyla iletişim

StatefulSet'ler Pod IP adreslerini Service'e ekler.

📋 Tüm Pod'ların Service'e kayıtlı olduğunu kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get endpoints simple-statefulset
```

</details><br/>

3 Pod IP adresli bir Service var, ama o Pod'lara tek tek alan adlarıyla da ulaşılabilir.

📋 `labs/statefulsets/specs/sleep-pod.yaml`'den bir sleep Pod'u çalıştırın ve `simple-statefulset` ile `simple-statefulset-2.simple-statefulset.default.svc.cluster.local` için bir DNS araması yapın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/statefulsets/specs/sleep-pod.yaml

kubectl exec sleep -- nslookup simple-statefulset

kubectl exec sleep -- nslookup simple-statefulset-2.simple-statefulset.default.svc.cluster.local
```

</details><br/>

> Dahili Service tüm Pod IP'lerini döndürür, ama her Pod'un ayrıca `-0`, `-1` vb. Pod adını kullanan kendi DNS girdisi vardır

Bu uygulamanın aynı Pod seçicisiyle LoadBalancer ve NodePort Service'leri var. Bunlar uygulamayı dışarıdan erişilebilir yapar ve istekleri olağan şekilde yük dengeler.

> http://localhost:8010 / http://localhost:30010 adresine göz atın ve sonra Ctrl-yenileyin, farklı Pod'lardan yanıtlar göreceksiniz

StatefulSet Pod'larının adı bir etikette ayarlanır, dolayısıyla yük dengelemeden kaçınmak isterseniz (örneğin tüm trafiği bir ikincile göndermek için) harici Service'i belirli bir Pod'a sabitleyebilirsiniz:

- [update/services.yaml](specs/simple/update/services.yaml) harici Service'ler için seçiciye ekleme yapar, böylece yalnızca Pod-1'e istek gönderecekler

Service değişikliğini dağıtın:

```
kubectl apply -f labs/statefulsets/specs/simple/update
```

> Şimdi uygulamaya göz atın, yanıtlar her zaman aynı Pod'dan gelecek

## Çoğaltılmış bir SQL veritabanı dağıtmak

StatefulSet'ler fikrini anladık, dolayısıyla artık onlara gerçekten ihtiyaç duyan bir uygulama dağıtabiliriz - birincil ve ikincil node'lara sahip, her biri veri saklamak için bir PersistentVolumeClaim (PVC) gerektiren bir Postgres veritabanı.

Tüm başlatma scriptlerine sahip bir Postgres Docker imajı kullanacağız, dolayısıyla bununla uğraşmamıza gerek yok (ilgileniyorsanız onu [sixeyed/widgetario](https://github.com/sixeyed/widgetario/tree/main/src/db/postgres-replicated) reposunda bulacaksınız).

StatefulSet'lerin PersistentVolumeClaim'lerle özel bir ilişkisi vardır, dolayısıyla Pod'a bağlı kalan her Pod için bir PVC isteyebilirsiniz. Pod-1'in kendi PVC'si olacak ve bir güncelleme dağıttığınızda yeni Pod-1 önceki Pod-1 ile aynı PVC'ye bağlanacak:

- [products-db/service.yaml](specs/products-db/service.yaml) - headless Service, bu Pod'lar için harici Service gerekmez
- [products-db/secret.yaml](specs/products-db/secret.yaml) - Postgres kullanıcısı için parolayı içeren Secret
- [statefulset-with-pvc.yaml](specs/products-db/statefulset-with-pvc.yaml) - iki replika çalıştıran StatefulSet, Pod-0 birincil ve Pod-1 ikincil olacak; her biri volume claim şablonundan oluşturulmuş kendi PVC'sine sahip olacak

Veritabanını dağıtın ve PVC'lerin oluşturulmasını izleyin:

```
kubectl apply -f labs/statefulsets/specs/products-db

kubectl get pvc -l app=products-db --watch
```

> Pod-0 için bir PVC'nin oluşturulduğunu, sonra Pod-0 çalışırken Pod-1 için başka bir PVC'nin oluşturulduğunu göreceksiniz

📋 Pod-0'ın loglarını kontrol edin, kendini birincil olarak kurduğunu göreceksiniz.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl logs products-db-0
```

</details><br/>

📋 Pod-1'i kontrol edin, Postgres veritabanı birincilde çalışmaya başladıktan sonra kendini ikincil olarak ayarlar:

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl logs products-db-1
```

</details><br/>

Her iki Pod da veritabanının bağlantıları kabul etmeye hazır olduğunu söyleyen bir logla bitmeli:

```
kubectl logs -l app=products-db --tail 3
```

## Lab

StatefulSet'ler karmaşıktır ve diğer controller'lar kadar yaygın değildir, ama Deployment'lara göre büyük bir avantajları vardır - her Pod için dinamik olarak bir PVC sağlayabilirler.

Deployment'lar bunu [geçici volume'larla](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/#generic-ephemeral-volumes) yapmanıza izin verir, ama StatefulSet'ler bunu volume claim şablonlarıyla kolaylaştırır.

[simple-proxy/deployment.yaml](specs/simple-proxy/deployment.yaml), çalışan StatefulSet web sitemizin üzerinde bir Nginx proxy'si çalıştırmak için bir spec.

Proxy'yi dağıtın:

```
kubectl apply -f labs/statefulsets/specs/simple-proxy
```

http://localhost:8040 / http://localhost:30040 adresinde çalıştığını test edin.

Göreviniz, önbellek dosyaları için emptyDir volume'u kullanan Deployment'ı, her Pod için önbellek için bir PVC kullanan bir StatefulSet ile değiştirmek.

Proxy'nin Pod'ların art arda yönetilmesine ihtiyacı yok, dolayısıyla spec onları paralel oluşturacak şekilde ayarlanmalı.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___


## **EKSTRA** Çoğaltılmış veritabanını test etmek

<details>
  <summary>Kümede bir SQL istemcisi dağıtmak</summary>

Test kümelerinizde bir SQL veritabanı çalıştırabilirsiniz. Onun herkese açık olmasını istemezsiniz ama bağlanıp sorgu çalıştırabilmek istersiniz. [Kubernetes'te bir SQL İstemcisi Çalıştırmak](statefulsets-sql-client.md) sizi bundan geçirir.

</details><br/>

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

```
kubectl delete svc,cm,secret,statefulset,deployment,pod -l kubernetes.courselabs.co=statefulsets
```
