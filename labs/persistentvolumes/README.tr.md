---
title: PersistentVolume'lar
lang: tr
slug: persistentvolumes
section: modelling
order: 3
duration: 45
requires: [kubernetes]
status: updated
upstream: labs/persistentvolumes
---
# Uygulama Verisini PersistentVolume'larla Saklamak

Kubernetes container dosya sistemini oluşturur ve birden fazla kaynak mount edebilir. Genellikle salt okunur mount'lar olan ConfigMap'leri ve Secret'leri gördük, şimdi yazılabilir [volume'lar](https://kubernetes.io/docs/concepts/storage/volumes/) kullanacağız.

Kubernetes'te depolama takılabilirdir (pluggable), dolayısıyla farklı tipleri destekler - node'lardaki yerel disklerden paylaşılan ağ dosya sistemlerine kadar.

Bu ayrıntılar, bir uygulamanın depolama istemek için kullandığı bir soyutlama - [PersistentVolumeClaim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#introduction) - kullanılarak uygulama modelinden uzak tutulur.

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

- [PersistentVolumeClaim](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#persistentvolumeclaim-v1-core)

<details>
  <summary>YAML'a genel bakış</summary>


En basit PersistentVolumeClaim (PVC) şöyle görünür:

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: small-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Mi
```

ConfigMap'ler ve Secret'lerde olduğu gibi, Pod spec'inizde bir volume'a referans vermek için PVC adını kullanırsınız. PVC spec'i gereksinimlerini tanımlar:

* `accessModes` - depolamanın salt okunur mu okuma-yazma mı olduğunu ve tek bir node'a mı özel yoksa birçoğu tarafından mı erişilebilir olduğunu açıklar
* `resources` - PVC'nin ihtiyaç duyduğu depolama miktarı

Pod spec'inde container dosya sisteminde mount etmek için bir PVC volume'u ekleyebilirsiniz:

```
volumes:
  - name: cache-volume
    persistentVolumeClaim:
      claimName: small-pvc
```

</details><br />

## Container'ın yazılabilir katmanındaki veri

PVC'lere geçmeden önce, Kubernetes'te uygulama verisi yazmak için diğer seçeneklere bakacağız.

Her container'ın, dosya oluşturup güncellemek için kullanılabilen yazılabilir bir katmanı vardır.

Bu lab için demo uygulaması, önünde bir Nginx proxy'si olan bir Pi hesaplayan web sitesidir. Proxy, performansı artırmak için web sitesinden gelen yanıtları önbelleğe alır.

Uygulamayı dağıtıp deneyin:

```
kubectl apply -f labs/persistentvolumes/specs/pi
```

> http://localhost:30010/pi?dp=30000 ya da http://localhost:8010/pi?dp=30000 adresine göz atın, yanıtı hesaplayıp göndermenin bir saniyeden fazla sürdüğünü göreceksiniz

📋 Yenileyin, yanıt anında olacak - Nginx'teki yanıt önbelleğini kontrol edin, onu `/tmp` klasöründe görebilirsiniz.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl exec deploy/pi-proxy -- ls /tmp
```

</details><br />

Şimdi container sürecini durdurun, bu bir Pod yeniden başlatmayı zorlar:

```
kubectl exec deploy/pi-proxy -- kill 1

kubectl get po -l app=pi-proxy
```

Yeni container'daki `/tmp` klasörünü kontrol edin, boş olduğunu göreceksiniz. Pi uygulamanızı yenileyin, yüklenmesi bir saniye daha sürecek, çünkü önbellek boş olduğu için tekrar hesaplanacak.

> ℹ Container yazılabilir katmanındaki veri, container ile aynı yaşam döngüsüne sahiptir. Container değiştirildiğinde veri kaybolur.

## EmptyDir volume'larında Pod depolaması

Volume'lar dış bir kaynaktan container dosya sistemine depolama mount eder. En basit volume tipi `EmptyDir` olarak adlandırılır - Pod seviyesinde boş bir dizin oluşturur, ki Pod container'ları onu mount edebilir.

Onu kalıcı olmayan ama bir yeniden başlatmadan sağ çıkmasını istediğiniz veri için kullanabilirsiniz. Verinin yerel bir önbelleğini tutmak için mükemmeldir.

- [caching-proxy-emptydir/nginx.yaml](specs/caching-proxy-emptydir/nginx.yaml) - bir EmptyDir volume'u kullanır, onu `/tmp` dizinine mount eder

Bu, Pod spec'inde bir değişikliktir, dolayısıyla yeni bir boş dizin volume'u olan yeni bir Pod alacaksınız:

```
kubectl apply -f labs/persistentvolumes/specs/caching-proxy-emptydir

kubectl wait --for=condition=Ready pod -l app=pi-proxy,storage=emptydir
```

Pi hesaplamasının tekrar gerçekleştiğini görmek için sayfanızı yenileyin - sonuç önbelleğe alınır ve `/tmp` klasörünün dolduğunu göreceksiniz.

> Container aynı dosya sistemi yapısını görür, ama artık /tmp klasörü EmptyDir volume'undan mount edilmiştir

📋 Nginx sürecini durdurun, Pod yeniden başlayacak. Eski verinin hâlâ mevcut olup olmadığını görmek için yeni container'daki `tmp` klasörünü kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl exec deploy/pi-proxy -- kill 1

kubectl get pods -l app=pi-proxy,storage=emptydir 

kubectl exec deploy/pi-proxy -- ls /tmp
```

</details><br />

Siteyi yeni container'la yenileyin, anında yüklenir.

Pod'u silerseniz Deployment bir yedek oluşturur - boş olacak yeni bir EmptyDir volume'uyla.

> ℹ EmptyDir volume'larındaki veri, Pod ile aynı yaşam döngüsüne sahiptir. Pod değiştirildiğinde veri kaybolur.

## PersistentVolumeClaim'lerle dış depolama

Kalıcı depolama, uygulamadan ayrı bir yaşam döngüsüne sahip volume'lar kullanmakla ilgilidir - böylece container'lar ve Pod'lar değiştirildiğinde veri kalıcı olur.

Kubernetes'te depolama takılabilirdir ve üretim kümeleri genellikle [Storage Class'lar](https://kubernetes.io/docs/concepts/storage/storage-classes/) olarak tanımlanmış birden fazla tip sunar:

```
kubectl get storageclass
```

Docker Desktop ve k3d'de tek bir StorageClass göreceksiniz, ama AKS gibi bir bulut servisinde her biri farklı özelliklere sahip birçoğunu görürsünüz (örneğin bir node'a bağlanabilen hızlı bir SSD ya da birçok node tarafından kullanılabilen paylaşılan bir ağ depolama konumu).

Adlandırılmış bir StorageClass ile bir PersistentVolumeClaim oluşturabilir ya da varsayılanı kullanmak için class'ı atlayabilirsiniz.

- [caching-proxy-pvc/pvc.yaml](specs/caching-proxy-pvc/pvc.yaml) tek bir node'un okuma-yazma erişimi için mount edebileceği 100MB depolama ister

```
kubectl apply -f labs/persistentvolumes/specs/caching-proxy-pvc/pvc.yaml
```

Her StorageClass'ın, depolama birimini talep üzerine oluşturabilen bir provizyoncusu (provisioner) vardır.


📋 persistent volume'ları ve claim'leri listeleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get pvc

kubectl get persistentvolumes
```

> Bazı provizyoncular PVC oluşturulur oluşturulmaz depolama oluşturur - diğerleri PVC'nin bir Pod tarafından talep edilmesini bekler

</details><br />


Bu [Deployment spec'i](specs/caching-proxy-pvc/nginx.yaml) Nginx proxy'sini PVC'yi kullanacak şekilde günceller:

```
kubectl apply -f labs/persistentvolumes/specs/caching-proxy-pvc/

kubectl wait --for=condition=Ready pod -l app=pi-proxy,storage=pvc

kubectl get pvc,pv
```

> Artık PVC bağlı (bound) ve PersistentVolume, PVC'deki istenen boyut ve erişim moduyla var

PVC boş başlar. Uygulamayı yenileyin, `/tmp` klasörünün dolduğunu göreceksiniz.

📋 Pod'u yeniden başlatın, sonra değiştirin ve PVC'deki verinin ikisinden de sağ çıktığını doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

```
# container'ı çıkmaya zorla
kubectl exec deploy/pi-proxy -- kill 1

kubectl get pods -l app=pi-proxy,storage=pvc

kubectl exec deploy/pi-proxy -- ls /tmp
```

```
# Pod'u değiştirmek için bir rollout zorla
kubectl rollout restart deploy/pi-proxy

kubectl get pods -l app=pi-proxy,storage=pvc

kubectl exec deploy/pi-proxy -- ls /tmp
```

Uygulamayı tekrar deneyin, yeni Pod hâlâ yanıtı önbellekten sunar, dolayısıyla çok hızlı olacak.

</details><br />

> ℹ PersistentVolume'lardaki verinin kendi yaşam döngüsü vardır. PV kaldırılana kadar sağ kalır.


## Lab

Kalıcı depolama almanın daha kolay bir yolu var, ama PVC kullanmak kadar esnek değil ve bazı güvenlik endişeleriyle gelir.

Pod'un çalıştığı host node'daki kök sürücüye erişim veren farklı bir volume tipiyle basit bir sleep Pod'u çalıştırın.

Nginx Pod'undan önbellek dosyalarını bulmak için sleep Pod'unu kullanabilir misiniz?

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___


## **EKSTRA** PV'lerle elle PVC yönetimi

<details>
  <summary>PersistentVolume yaşam döngüsünün sahipliğini alın</summary>

Bazı provizyoncular, onu kullanan PVC silindiğinde bir PV'yi siler:

```
kubectl delete -f labs/persistentvolumes/specs/caching-proxy-pvc/

kubectl get pods -l app=pi-proxy

kubectl get pvc

kubectl get pv
```

> Depolama provizyoncunuza bağlı olarak, PV hâlâ verisiyle var olabilir, böylece başka bir PVC'de kullanılabilir. Ya da silinmiş olabilir.

Daha fazla kontrole ihtiyaç duyduğunuzda PV yaşam döngüsünü elle yönetebilirsiniz:

- [persistentVolume.yaml](specs/caching-proxy-pv/persistentVolume.yaml) `local` depolama kullanan ve `labs-pvc` etiketine sahip bir node'a bağlanan bir PV tanımlar
- [caching-proxy-pv/pvc.yaml](specs/caching-proxy-pv/pvc.yaml) bir Storage Class kullanmak yerine adına göre bir volume ister
- [caching-proxy-pv/nginx.yaml](specs/caching-proxy-pv/nginx.yaml) proxy deployment'ını yeni PVC'yi kullanacak şekilde günceller

PV, `local` volume tipini kullanır, ki bu node'un diskinde bir dizin olarak oluşturulduğu anlamına gelir. Kullanması gereken node'u belirtmek için bir `NodeSelector` kullanır.

```
kubectl apply -f labs/persistentvolumes/specs/caching-proxy-pv

kubectl get pvc,pv -l app=pi-proxy

kubectl get pod -l app=pi-proxy,storage=local
```

PV ve PVC var - kopyala yapıştır hızınıza bağlı olarak Bound ya da Pending olabilirler, ama Pod Pending durumunda kalacak.

Olaylar bize nedenini söyler:

```
kubectl describe pod -l app=pi-proxy,storage=local
```

PV, etiket seçicisiyle eşleşen bir node bulamaz ve yardımsız Pod mesajı bize Pod'un zamanlanamadığını söyler çünkü PV'yi takip edebileceği bir node yok.

Bir node'a etiket ekleyin, her şey akacak:

```
kubectl label node $(kubectl get nodes -o jsonpath='{.items[0].metadata.name}') labs-pvc=1

kubectl get nodes --show-labels

kubectl describe pod -l app=pi-proxy,storage=local
```

Artık Pod zamanlandı - ama başka bir hata var... Bu sizin düşünmeniz için (lab'da yaptığınız şey yardımcı olmuş olacak) :)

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
kubectl delete all,cm,pvc,pv -l kubernetes.courselabs.co=persistentvolumes
```
