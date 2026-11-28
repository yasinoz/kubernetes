---
title: Service'ler
lang: tr
slug: services
section: core
order: 3
duration: 45
requires: [kubernetes]
status: updated
upstream: labs/services
---
# Pod'ları Service'lerle Ağa Bağlamak

Her Pod, kümedeki diğer Pod'ların ulaşabileceği bir IP adresine sahiptir, ama o IP adresi yalnızca Pod'un ömrü boyunca geçerlidir - Pod'u değiştirin, yenisi farklı bir IP adresine sahip olacak.

[Service'ler](https://kubernetes.io/docs/concepts/services-networking/service/) bir DNS adına bağlı tutarlı bir IP adresi sağlar, böylece bir IP adresine değil bir ada trafik gönderebilirsiniz. Pod'lara iç ve dış trafiği yönlendirmek için her zaman Service kullanırsınız.

Service'ler ve Pod'lar gevşek bağlıdır: trafik Service'e gelir ve Service, onu göndereceği bir Pod'u bir [etiket seçicisi](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) kullanarak bulur.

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

- [Service](https://kubernetes.io/docs/reference/kubernetes-api/service-resources/service-v1/)

<details>
  <summary>YAML'a genel bakış</summary>

Service tanımları olağan meta veriye sahiptir. Spec'in ağ portlarını ve etiket seçicisini içermesi gerekir:

```
apiVersion: v1
kind: Service
metadata:
  name: whoami
spec:
  selector:
    app: whoami
  ports:
    - name: http
      port: 80
      targetPort: 80
```

Portlar, Service'in dinlediği yerdir ve etiket seçicisi sıfırdan çok sayıda Pod'a kadar eşleşebilir.

* `selector` - hedef Pod'ları bulmak için etiket listesi
* `ports` - dinlenecek port listesi
* `name` - Kubernetes içinde port adı
* `port` - Service'in dinlediği port
* `targetPort` - trafiğin gönderildiği Pod'daki port

## Pod YAML

Pod'ların, Service'ten trafik almak için eşleşen etiketleri içermesi gerekir.

Etiketler nesne meta verisinde belirtilir:

```
apiVersion: v1
kind: Pod
metadata:
  name: whoami
  labels:
    app: whoami
spec:
  # ...
```

> Etiketler, küçük kullanışlı veri parçalarını saklamak için kullanılan isteğe bağlı anahtar-değer çiftleridir. İstediğiniz anahtarları kullanabilirsiniz - uygulama Pod'ları için genellikle `app`, `component` ve `version` kullanılır.

</details><br/>

## Örnek Pod'lar çalıştırmak

Etiketler içeren tanımlardan bazı basit Pod'lar oluşturarak başlayın:

* [whoami.yaml](specs/pods/whoami.yaml)
* [sleep.yaml](specs/pods/sleep.yaml)

```
kubectl apply -f labs/services/specs/pods
```

> Kubectl ile birden fazla nesneyle çalışabilir ve birden fazla YAML manifesti dağıtabilirsiniz

📋 Tüm Pod'lar için durumu kontrol edin, tüm IP adreslerini ve etiketleri yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get pods -o wide --show-labels
```

</details><br/>

Pod adının ağ üzerinde etkisi yoktur, Pod'lar birbirini ada göre bulamaz. whoami Pod'unu bulmak için sleep Pod'unun içinde bir DNS araması çalıştırmayı deneyin:

```
kubectl exec sleep -- nslookup whoami
```

## İç Service dağıtmak

Kubernetes, Pod'lara iç ve dış erişim için farklı Service tipleri sağlar.

[ClusterIP](https://kubernetes.io/docs/concepts/services-networking/service/#type-clusterip) varsayılandır ve Service'in yalnızca küme içinde erişilebilen bir IP adresi aldığı anlamına gelir - bileşenlerin dahili iletişimi içindir.

* [whoami-clusterip.yaml](specs/services/whoami-clusterip.yaml) trafiği whoami Pod'una yönlendiren bir ClusterIP service tanımlar

📋 `labs/services/specs/services/whoami-clusterip.yaml`'den Service'i dağıtın ve ayrıntılarını yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/services/specs/services/whoami-clusterip.yaml
```

Ayrıntıları yazdırın:

```
kubectl get service whoami

kubectl describe svc whoami
```

> `get` ve `describe` komutları tüm nesneler için aynıdır; Service'lerin `svc` takma adı vardır

</details><br/>

Service'in kendi IP adresi vardır ve bu, Service'in ömrü boyunca statiktir.

## Service'i bulmak için DNS kullanmak

Kubernetes küme içinde bir DNS sunucusu çalıştırır ve her Service, IP adresini Service adına bağlayan bir girdi alır. Artık aynı DNS aramasını yaparsanız bir yanıt alırsınız:

```
kubectl exec sleep -- nslookup whoami
```

> Bu, Service'in IP adresini DNS adından alır. İlk satır, Kubernetes DNS sunucusunun kendi IP adresidir.

Artık Pod'lar DNS adlarını kullanarak iletişim kurabilir:

```
kubectl exec sleep -- curl -s http://whoami
```

📋 whoami Pod'unu yeniden oluşturun, yenisinin yeni bir IP adresi olacak - ama cURL komutunu deneyin, DNS ile service çözümlemesinin hâlâ çalıştığını göreceksiniz.

<details>
  <summary>Nasıl yapılır?</summary>

Güncel IP adresini kontrol edin, sonra Pod'u silin:

```
kubectl get pods -o wide -l app=whoami

kubectl delete pods -l app=whoami
```

> Kubectl'de de etiket seçicileri kullanabilirsiniz - etiketler güçlü bir yönetim aracıdır

Bir yedek Pod oluşturun ve IP adresini kontrol edin:

```
kubectl apply -f labs/services/specs/pods

kubectl get pods -o wide -l app=whoami
```

</details><br/>

Service IP adresi değişmez, dolayısıyla istemciler o IP'yi önbelleğe alırsa yine çalışacaklardır. Artık Service trafiği yeni Pod'a yönlendirir:

```
kubectl exec sleep -- nslookup whoami

kubectl exec sleep -- curl -s http://whoami
```

## Dış Service'leri anlamak

Kümenin dışından erişilebilen iki Service tipi var: [LoadBalancer](https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer) ve [NodePort](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport).

İkisi de kümeye gelen trafiği dinler ve Pod'lara yönlendirir, ama farklı şekillerde çalışırlar. LoadBalancer'larla çalışmak daha kolaydır, ama her Kubernetes kümesi onları desteklemez.

> Bu eğitimde, hangi Kubernetes dağıtımını kullanırsanız kullanın takip edebilmeniz için tüm örnek uygulamalarımız için hem LoadBalancer hem NodePort dağıtacağız.

<details>
  <summary>ℹ Bazı kümelerin neden LoadBalancer'ı desteklemediği</summary>

- LoadBalancer Service'leri gerçek bir IP adresi almak için üzerinde çalıştıkları platformla entegre olur. Buluttaki yönetilen bir Kubernetes servisinde her Service için benzersiz bir genel IP adresi alırsınız, trafiği node'larınıza yönlendirmek için bir bulut load balancer'ıyla entegre. Docker Desktop'ta IP adresi `localhost` olacak; k3d'de yerel bir ağ adresi olacak.

- NodePort'lar hiç harici kuruluma ihtiyaç duymaz, dolayısıyla tüm Kubernetes kümelerinde aynı şekilde çalışırlar. Kümedeki her node belirtilen portu dinler ve trafiği Pod'lara iletir. Harici port numarası >= 30000 olmalıdır - Kubernetes bileşenlerinin node'da yükseltilmiş ayrıcalıklarla çalışmasına gerek kalmaması için bir güvenlik özelliği.

Platform | LoadBalancer | NodePort 
--- | --- | --- |
Docker Desktop | ✔ | ✔
K3s  | ✔ | ✔
K3d  | 🌓 | ✔
AKS, EKS, GKE vb.  | ✔ | ✔
Kind | ❌ | ✔
Minikube | ❌  |  ✔
Microk8s | ❌  |  ✔
Bare-metal | ❌  |  ✔

> Kendi kümenizi çalıştırıyorsanız ve LoadBalancer desteğiniz yoksa onu [MetalLB](https://metallb.universe.tf/) ile ekleyebilirsiniz, ama bu, bu eğitimin kapsamında değil :)

</details><br/>

## Dış Service dağıtmak

İşte whoami uygulamasını kümenin dışında erişilebilir yapmak için iki Service tanımı:

* [whoami-nodeport.yaml](specs/services/whoami-nodeport.yaml) - LoadBalancer Service'leri desteklemeyen kümeler için
* [whoami-loadbalancer.yaml](specs/services/whoami-loadbalancer.yaml) - destekleyenler için

İkisini de dağıtabilirsiniz:

```
kubectl apply -f labs/services/specs/services/whoami-nodeport.yaml -f labs/services/specs/services/whoami-loadbalancer.yaml
```

📋 Service'lerin ayrıntılarını yazdırın - ikisinin de `app=whoami` etiketi var.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get svc -l app=whoami
```

</details><br/>

> Kümenizin LoadBalancer desteği yoksa, `EXTERNAL-IP` alanı sonsuza kadar `<pending>` kalacak

Dış Service'ler **ayrıca** bir ClusterIP oluşturur, dolayısıyla onlara Pod'lardan dahili olarak erişebilirsiniz.

İletişim için her zaman Service portunu kullanmanız gerekir:

```
kubectl exec sleep -- curl -s http://whoami-lb:8080

kubectl exec sleep -- curl -s http://whoami-np:8010
```

> Service'lerin hepsi aynı etiket seçicisine sahip, dolayısıyla hepsi trafiği aynı Pod'a yönlendirir

Artık whoami uygulamasını yerel makinenizden çağırabilirsiniz:

```
# ya
curl http://localhost:8080

# ya da
curl http://localhost:30010
```

> Kubernetes'i yerel makinenizde çalıştırmıyorsanız farklı bir adres kullanmanız gerekecek - NodePort erişimi için node'un IP adresini ya da LoadBalancer için EXTERNAL-IP adresi alanını kullanın

## Lab

Service'ler bir ağ soyutlamasıdır - gelen trafiği dinleyen ve onu Pod'lara yönlendiren router'lar gibidirler.

Hedef Pod'lar bir etiket seçicisiyle belirlenir ve sıfır ya da daha fazla eşleşme olabilir.

Bu senaryoları test etmek için yeni Service'ler ve whoami Pod'ları oluşturun:

* etiket spec'iyle sıfır Pod eşleşir
* etiket spec'iyle birden fazla Pod eşleşir

Ne oluyor? Bir Service'in hedef olarak kullanacağı eşleşen Pod bulup bulmadığını nasıl kontrol edebilirsiniz?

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

Bu lab için her YAML spec'i bir `kubernetes.courselabs.co=services` etiketi ekler.

Bu, o kaynakların hepsini silerek temizlemeyi çok kolaylaştırır:

```
kubectl delete pod,svc -l kubernetes.courselabs.co=services
```
