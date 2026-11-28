---
title: DaemonSet'ler
lang: tr
slug: daemonsets
section: advanced-modelling
order: 2
duration: 35
requires: [kubernetes]
status: updated
upstream: labs/daemonsets
---

# DaemonSet'lerle Her Node'da Replika Çalıştırmak

Çoğu Pod controller'ı, hangi node'un bir Pod çalıştıracağına Kubernetes zamanlayıcısının karar vermesine izin verir. DaemonSet'ler farklıdır - her node'da tam olarak bir Pod çalıştırırlar.

Birden fazla node genelinde yüksek erişilebilirlik istediğiniz ama yüksek seviyede ölçeğe ihtiyacınız olmadığı iş yükleri içindirler. Ya da uygulamanın her node ile çalışması gerektiği, örneğin log toplamak için.

Deployment'lar çoğu uygulama için daha uygundur ve DaemonSet'ler daha az yaygındır, ama kullanıldıklarını göreceksiniz ve onlarla çalışmak karmaşık değildir.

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

Süre: yaklaşık 35 dakika.

Bir **Kubernetes kümesi** çalışıyor olmalı. Docker Desktop bir tane sunar:
*Settings -> Kubernetes -> Enable Kubernetes*. Kontrol edin:

```
kubectl get nodes
```

`STATUS` değeri `Ready` olan en az bir node görmelisiniz. Komut takılıyor ya da
hata veriyorsa küme hâlâ başlıyordur - bir dakika verip tekrar deneyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## API spesifikasyonları

- [DaemonSet (apps/v1)](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#daemonset-v1-apps)

<details>
  <summary>YAML'a genel bakış</summary>

DaemonSet bir Pod controller'ıdır, dolayısıyla tüm önemli ayrıntılar Pod spec'ine girer - ki bu, Deployment'larla kullandığınız tam olarak aynı Pod API'sidir:

```
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nginx
spec:
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      # Pod spec 
```

- `selector` - DaemonSet'in sahip olduğu Pod'ları belirlemek için kullanılan etiketler
- `template.metadata` - Pod etiketleri, seçiciyle eşleşmeli ya da onun üst kümesi olmalı
- `template.spec` - standart Pod spec'i

</details><br/>

## HostPath'li bir DaemonSet dağıtmak

DaemonSet'ler için geçerli bir kullanım durumu, uygulamanın node'a özgü kaynakları kullanması gerektiği yerdir. Node'da çalışan birden fazla Pod kaynaklar üzerinde çakışabilir, dolayısıyla bir DaemonSet bunu önler.

- [daemonset.yaml](specs/nginx/daemonset.yaml) - logların bir HostPath volume'una, doğrudan node'un diskini kullanarak yazıldığı bir Nginx uygulaması tanımlar
- [services.yaml](specs/nginx/services.yaml) - Nginx Pod'una yönlendiren Service'leri tanımlar; etiket seçici mekanizması Deployment'larla aynıdır

```
kubectl apply -f labs/daemonsets/specs/nginx

kubectl get daemonset
```

> `desired` sayısı kümenizdeki node sayısıyla eşleşir. Tek node'lu bir kümede bir Pod; 10 node ile 10 Pod alırsınız

Service'ler Pod'lara aynı şekilde yönlendirir, ister bir DaemonSet ister bir ReplicaSet tarafından yönetiliyor olsunlar.

📋 Pod IP adresinin Service'e kaydedildiğini doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get po -l app=nginx -o wide

kubectl get endpoints nginx-np
```

</details><br />

> Uygulamaya http://localhost:30010 ya da http://localhost:8010 adresinden göz atın, standart Nginx sayfasını göreceksiniz

## DaemonSet'leri güncellemek

DaemonSet'ler her node'da tam olarak bir Pod çalıştırır, dolayısıyla güncelleme davranışı, yedekleri başlatmadan önce Pod'ları kaldırmaktır.

Bu, varsayılan olarak yeni Pod'ları başlatıp eskileri kaldırmadan önce sağlıklı olduklarını kontrol eden Deployment'lardan farklıdır. DaemonSet güncellemeleri uygulamanızı bozabilir:

- [update-bad/daemonset-bad-command.yaml](specs/nginx/update-bad/daemonset-bad-command.yaml) Pod container'ında yanlış yapılandırılmış bir komuta sahip - container çalıştığında Nginx'i çalıştırmak yerine çıkacak

```
kubectl apply -f labs/daemonsets/specs/nginx/update-bad

kubectl get pods -l app=nginx --watch
```

> Önce eski Pod'un sonlandığını, sonra yeni Pod'un başlayıp başarısız olduğunu göreceksiniz

Uygulamayı deneyin - bozuk. Bir Deployment ile eski Pod, yeni Pod hazır olana kadar kaldırılmazdı, dolayısıyla uygulama çevrimiçi kalırdı.

## init container'lı Pod'lar

Son alıştırmadaki kötü güncelleme, Nginx'in sunması için yeni bir HTML sayfası yazmaya çalıştı, ama uygulama container'ındaki komutu değiştirmek bunu yapmanın yolu değil.

Tüm Pod'lar, başlangıç görevleri için kullanabileceğiniz [init container'ları](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) destekler. Bir init container, uygulama container'ıyla volume paylaşabilir ve uygulama container'ı başlamadan önce çalışır:

- [daemonset-init-container.yaml](specs/nginx/update-good/daemonset-init-container.yaml) - Nginx uygulama container'ının sunması için yeni bir HTML sayfası yazmak üzere bir init container kullanır

Yeni güncellemeyi dağıtın:

```
kubectl apply -f labs/daemonsets/specs/nginx/update-good

kubectl get pods -l app=nginx --watch
```

> Çıktıda Init ve PodInitializing gibi bazı yeni durumlar göreceksiniz

init container çalışır ve tamamlanır, sonra uygulama container'ı başlar. Pod Ready durumundayken yalnızca uygulama container'ı çalışıyordur.

```
kubectl logs -l app=nginx

kubectl exec daemonset/nginx -- cat /usr/share/nginx/html/index.html
```

> HTML'nin içeriği, paylaşılan EmptyDir volume'una init container tarafından yazıldı

Uygulamayı deneyin, tekrar çalışıyor ve yeni bir ana sayfası var.

## Node'ların bir alt kümesine dağıtmak

DaemonSet'ler her node'da bir Pod çalıştırır - controller, arzu edilen replika sayısının doğru olduğundan emin olmak için Pod durumunun yanı sıra node durumunu da izler.

Pod'ları yalnızca bazı node'larda isteyebilirsiniz ve DaemonSet bunu bir node seçicisiyle destekler:

- [daemonset-node-selector.yaml](specs/nginx/update-subset/daemonset-node-selector.yaml) - DaemonSet'e bir node seçicisi ekler, böylece Pod'lar yalnızca eşleşen bir etikete sahip node'larda çalışır

Değişikliği uygulayın - sizce mevcut Nginx Pod'una ne olacak?

```
kubectl apply -f labs/daemonsets/specs/nginx/update-subset

kubectl get pods -l app=nginx --watch
```

> Silindi. DaemonSet kriterleriyle eşleşen node olmadığı için arzu edilen sayı 0. Arzu edilen sayıya ulaşmak için Pod kaldırılır.

Bir node seçiciyle eşleşir eşleşmez, onun için bir Pod zamanlanır.

📋 Node'unuza eksik etiketi ekleyin ve bir Pod'un başladığını doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl label node $(kubectl get nodes -o jsonpath='{.items[0].metadata.name}') kubernetes.courselabs.co.ip=public

kubectl get pods -l app=nginx --watch
```

> Yeni bir Pod oluşturulur ve uygulama tekrar çalışır.

</details><br/>

## Lab

DaemonSet'lerin yalnızca birkaç özelliği daha var - nadiren kullanılırlar ama ihtiyaç duyduğunuzda çok kullanışlıdırlar.

Önce, Pod'ların ne zaman değiştirileceğini elle kontrol etmek için bir yol istiyoruz, böylece DaemonSet'i güncelleyebilelim ama yeni Pod eskisini silene kadar oluşturulmasın.

İkinci olarak tersini yapmak istiyoruz - DaemonSet'i silip Pod'u olduğu gibi bırakmak.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___

## **EKSTRA** Bir DaemonSet node'una debug Pod'u dağıtmak

<details>
  <summary>Affinity kurallarıyla Pod'ları takip etmek</summary>

Nginx Pod'u logları bir HostPath volume'una yazar:

```
kubectl exec daemonset/nginx -- ls /var/log/nginx
```

Aynı HostPath volume spec'iyle başka bir Pod dağıtabilirsiniz ve Nginx Pod'uyla paylaşılan depolamaya sahip olacak.

Çok node'lu bir kümede, yeni Pod'un Nginx Pod'uyla aynı node'a inmesini sağlamanız gerekir ve bunu [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity) ile yapabilirsiniz:

- [sleep-with-hostPath.yaml](specs/sleep-with-hostPath.yaml) - bir HostPath volume'u ve bir affinity kuralı olan bir sleep Pod'u tanımlar, ki bu Pod'un Nginx Pod'uyla aynı node'a zamanlanacağı anlamına gelir

📋 Yeni Pod'u dağıtın ve aynı node'a indiğini doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/daemonsets/specs/sleep-with-hostPath.yaml

kubectl get po -l app -o wide
```

</details><br/>

> Tek node'lu bir kümede her Pod o node'da olacak - ama bu örnek çok node'lu bir kümede de aynı şekilde çalışır

Artık iki Pod, host node'un dosya sisteminin bir kısmını paylaşıyor:

```
kubectl exec daemonset/nginx -- ls -l /var/log/nginx

kubectl exec pod/sleep -- ls -l /node-root/volumes/nginx-logs
```

Bazı container imajları `FROM scratch` ile derlenmiştir, bu da işletim sistemi ve `exec` yapılacak bir kabuk olmadığı anlamına gelir. Bu, uygulama Pod'larındaki sorunları ayıklamaya yardım edebilecek ikinci bir Pod başlatmanın bir yaklaşımıdır.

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
kubectl delete svc,ds,po -l kubernetes.courselabs.co=daemonsets
```
