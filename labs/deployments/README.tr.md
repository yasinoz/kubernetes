---
title: Deployment'lar
lang: tr
slug: deployments
section: core
order: 4
duration: 45
requires: [kubernetes]
status: updated
upstream: labs/deployments
---
# Deployment'larla Pod'ları Ölçeklemek ve Yönetmek

Genellikle Pod'ları doğrudan oluşturmazsınız çünkü bu esnek değildir - uygulama güncellemeleri yayınlamak için bir Pod'u değiştiremezsiniz ve onları yalnızca elle yeni Pod'lar dağıtarak ölçekleyebilirsiniz. Bunu yapmayın.

Bunun yerine bir [controller](https://kubernetes.io/docs/concepts/architecture/controller/) kullanırsınız - başka nesneleri yöneten bir Kubernetes nesnesi. Pod'lar için en çok kullanacağınız controller, yükseltme ve ölçeklemeyi destekleyen özelliklere sahip [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)'tır.

Deployment'lar Pod oluşturmak için bir şablon ve sahip oldukları Pod'ları belirlemek için bir etiket seçicisi kullanır.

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

Süre: yaklaşık 45 dakika.

Bir **Kubernetes kümesi** çalışıyor olmalı. Docker Desktop bir tane sunar:
*Settings -> Kubernetes -> Enable Kubernetes*. Kontrol edin:

```
kubectl get nodes
```

`STATUS` değeri `Ready` olan en az bir node görmelisiniz. Komut takılıyor ya da
hata veriyorsa küme hâlâ başlıyordur - bir dakika verip tekrar deneyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## API spesifikasyonları

- [Deployment](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/deployment-v1/)

<details>
  <summary>YAML'a genel bakış</summary>

Deployment tanımları olağan meta veriye sahiptir.

Spec daha ilginç - bir etiket seçicisi ama bir de Pod spec'i içerir. Pod spec'i, bir ad eklemediğiniz dışında, bir Pod'u YAML'da tanımlamak için kullanacağınız aynı biçimdir.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: whoami
spec:
  selector:
    matchLabels:
      app: whoami
  template:
    metadata:
      labels:
        app: whoami
    spec:
      containers:
        - name: app
          image: sixeyed/whoami:21.04.01
```

Pod meta verisindeki etiketler, Deployment'ın seçicisindeki etiketleri içermelidir, yoksa YAML'ı uygulamaya çalıştığınızda hata alırsınız.

* `spec.selector` - Pod'ları bulmak için etiket listesi
* `spec.template` - Pod'ları oluşturmak için kullanılacak şablon
* `spec.template.metadata` - Pod'lar için meta veri - `name` alanı yok
* `spec.template.metadata.labels` - Pod'lara uygulanacak etiketler, seçicidekileri içermelidir
* `spec.template.spec` - tam Pod spec'i

</details><br/>

## whoami uygulaması için bir Deployment oluşturmak

Son lab'ı temizlediyseniz kümeniz boş olmalı. Bu spec, bir whoami Pod'u oluşturmak için bir Deployment tanımlar:

- [whoami-v1.yaml](specs/deployments/whoami-v1.yaml) - gördüğünüz aynı Pod spec'i, bir Deployment'a sarılmış

Deployment'ı oluşturun, o da Pod'u oluşturacak:

```
kubectl apply -f labs/deployments/specs/deployments/whoami-v1.yaml

kubectl get pods -l app=whoami 
```

> Deployment'lar Pod oluşturduğunda kendi adlandırma sistemlerini uygular, rastgele bir dizeyle biterler

Deployment'lar birinci sınıf nesnelerdir, onlarla Kubectl'de olağan şekilde çalışırsınız.

📋 Deployment'ın ayrıntılarını yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get deployments

kubectl get deployments -o wide

kubectl describe deploy whoami
```

</details><br/>

> Olaylar, ReplicaSet adında başka bir nesneden bahseder - ona birazdan geleceğiz

## Deployment'ları ölçeklemek

Deployment, spec'teki şablondan Pod oluşturmayı bilir. Kümenizin kaldırabileceği kadar çok replika - aynı Pod spec'inden oluşturulan farklı Pod'lar - oluşturabilirsiniz.

Kubectl ile **buyurgan (imperative)** olarak ölçekleyebilirsiniz:

```
kubectl scale deploy whoami --replicas 3

kubectl get pods -l app=whoami
```

Ama artık çalışan Deployment nesneniz, kaynak kontrolündeki spec'inizden farklı. Bu kötü.

<details>
  <summary>Neden?</summary>
Kaynak kontrolü, uygulamanın gerçek tanımı olmalı - üretim ortamında tüm deployment'larınız kaynak kontrolündeki YAML'dan otomatikleştirilecek ve birinin Kubectl ile elle yaptığı değişikliklerin üzerine yazılacak.

</details><br />

Değişiklikleri YAML'da **bildirimsel (declarative)** yapmak daha iyidir.

- [whoami-v1-scale.yaml](specs/deployments/whoami-v1-scale.yaml) 2 replika seviyesi ayarlar

📋 Deployment'ı o spec'i kullanarak güncelleyin ve Pod'ları tekrar kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/deployments/specs/deployments/whoami-v1-scale.yaml

kubectl get pods -l app=whoami
```

</details><br/>

> Deployment bir Pod'u kaldırır, çünkü güncel durum (3 replika) YAML'daki arzu edilen durumla (2 replika) eşleşmiyor

## Yönetilen Pod'larla çalışmak

Pod adları rastgele olduğu için, onları Kubectl ile yönetmenin en kolay yolu etiketleri kullanmaktır. Bunu `get` ile yaptık ve `logs` için de çalışır:

```
kubectl logs -l app=whoami 
```

Ve Pod'da komut çalıştırmanız gerekirse `exec`'i Deployment seviyesinde kullanabilirsiniz:

```
# bu başarısız olacak
kubectl exec deploy/whoami -- /app/whoami
```

> Kubernetes komutu çalıştırır, ama hata verir. Bu uygulamanın iki kopyasını tek bir container'da çalıştıramazsınız, çünkü ikisi de aynı uygulamaya bağlanmaya çalışır

Deployment şablonundaki Pod spec'i bir etiket uygular.

📋 `app=whoami` etiketine sahip tüm Pod'lar için ayrıntıları - IP adresi ve etiketler dahil - yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>
 app=whoami etiketi:

```
kubectl get pods -o wide --show-labels -l app=whoami
```

</details><br/>

Bu Service'lerdeki etiket seçicisi de o etiketle eşleşir:

- [whoami-loadbalancer.yaml](specs/services/whoami-loadbalancer.yaml)
- [whoami-nodeport.yaml](specs/services/whoami-nodeport.yaml)

Service'leri dağıtın ve Pod IP uç noktalarını kontrol edin:

```
kubectl apply -f labs/deployments/specs/services/

kubectl get endpoints whoami-np whoami-lb
```

Böylece uygulamaya hâlâ makinenizden erişebilirsiniz:

```
# ya
curl http://localhost:8080

# ya da
curl http://localhost:30010
```

## Uygulamayı güncellemek

Uygulama güncellemeleri genellikle Pod spec'inde bir değişiklik demektir - yeni bir container imajı ya da bir yapılandırma değişikliği. Çalışan bir Pod'un spec'ini değiştiremezsiniz, ama bir Deployment'taki Pod spec'ini değiştirebilirsiniz. Değişikliği, yeni Pod'lar başlatıp eskilerini sonlandırarak yapar.

- [whoami-v2.yaml](specs/deployments/whoami-v2.yaml) uygulama için bir yapılandırma ayarını değiştirir. Bu bir ortam değişkeni güncellemesidir, ama bunlar bir Pod container'ının ömrü boyunca sabittir, dolayısıyla bu değişiklik yeni Pod'lar demektir.

```
# Pod'ları izlemek için yeni bir terminal açın:
kubectl get po -l app=whoami --watch

# değişikliği uygulayın:
kubectl apply -f labs/deployments/specs/deployments/whoami-v2.yaml
```

Yeni Pod'ların oluşturulduğunu göreceksiniz ve çalıştıklarında eski Pod'lar sonlandırılır. Uygulamayı tekrar deneyin - daha küçük bir çıktı göreceksiniz ve isteklerinizi tekrarlarsanız yük dengelenir:

```
# ya
curl http://localhost:8080

# ya da
curl http://localhost:30010
```

Deployment'lar önceki spesifikasyonları Kubernetes veritabanında saklar ve sürümünüz bozuksa kolayca geri alabilirsiniz:

```
kubectl rollout history deploy/whoami

kubectl rollout undo deploy/whoami

kubectl get po -l app=whoami
```

> Uygulamayı tekrar deneyin, tam çıktıya geri döndüğümüzü göreceksiniz

## Lab

Yuvarlanan güncellemeler (rolling update) her zaman istediğiniz şey değildir - uygulamanızın eski ve yeni sürümlerinin aynı anda çalıştığı, ikisinin de istek işlediği anlamına gelirler.

Bunun yerine, her iki sürümün de çalıştığı ama yalnızca birinin trafik aldığı bir mavi-yeşil (blue-green) dağıtım isteyebilirsiniz.

whoami uygulaması için mavi-yeşil bir güncelleme oluşturmak üzere kendi Deployment ve Service YAML'larınızı yazın. v1 için iki replika ve v2 için iki replika çalıştırarak başlayın, ama yalnızca v1 Pod'ları trafik almalı.

Sonra Deployment'larda herhangi bir değişiklik olmadan trafiği v2 Pod'larına geçirmek için güncellemenizi yapın.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___
## **EKSTRA** ReplicaSet'leri anlamak

<details>
  <summary>Deployment'lar Pod'ları yönetmek için başka bir nesne kullanır :) </summary>

Geri alma alıştırmasındaki Pod adlarında bir desen fark ettiniz mi? Güncellemenizi geri aldığınızda, yeni Pod'ların önceki Pod setiyle aynı önek taşıdığını görmüş olabilirsiniz.

Deployment'lar Pod adlarını oluşturur ama bunlar tamamen rastgele değildir - desen `[deployment-adı]-[şablon-hash'i]-[rastgele-son-ek]`. Pod spec'ini değiştirmeden bir Deployment spec'ini güncelleyebilirsiniz (örneğin replika ayarlamak için) ve bu Pod değişimine neden olmaz.

Şablondaki Pod spec'ini değiştirdiğinizde, bu yeni Pod'lar demektir - ve Deployment, Pod oluşturma sorumluluğunu bir [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)'e devreder:

```
kubectl get replicaset
```

> Ad, Deployment adı artı şablon hash'idir

Deployment'lar güncellemeleri, ReplicaSet'ler oluşturarak ve ReplicaSet için arzu edilen Pod sayısını yöneterek yönetir. Değiştirilen spec'ler 0'a ölçeklenir, ama yeni bir güncelleme eski bir spec'le eşleşirse, orijinal ReplicaSet yeniden kullanılır.

```
# yeni bir terminalde:
kubectl get rs --watch

kubectl apply -f labs/deployments/specs/deployments/whoami-v2.yaml
```

> Yuvarlanan güncellemeyi iş başında göreceksiniz - yeni ReplicaSet kademeli olarak ölçeklenir, eskisi ise ölçeği düşürülür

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

Bu lab'ın etiketine sahip nesneleri kaldırarak temizleyin:

```
kubectl delete deploy,svc -l kubernetes.courselabs.co=deployments
```
