---
title: Üretime Hazırlık
lang: tr
slug: productionizing
section: operating
order: 1
duration: 50
requires: [kubernetes]
status: needs-review
upstream: labs/productionizing
---
# Üretime Hazırlanmak

Uygulamalarınızı Kubernetes'te modellemek ve çalıştırmak basittir, ama üretime ulaşmadan önce yapacak daha çok iş var.

Kubernetes geçici hataları olan uygulamaları düzeltebilir, yük altındaki uygulamaları otomatik olarak ölçekleyebilir ve container'ların etrafına güvenlik kontrolleri ekleyebilir.

Bunlar, üretime hazır olmak için uygulama modellerinize ekleyeceğiniz şeyler.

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

- [ContainerProbe](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#probe-v1-core)
- [HorizontalPodAutoscaler (autoscaling/v1)](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#horizontalpodautoscaler-v1-autoscaling)

<details>
  <summary>YAML'a genel bakış</summary>

Container probe'ları Pod spec'inin içindeki container spec'inin parçasıdır:

```
spec:
  containers:
    - # normal container spec
      readinessProbe:
        httpGet:
          path: /health
          port: 80
        periodSeconds: 5
```

- `readinessProbe` - farklı probe tipleri var, bu uygulamanın ağ isteklerini almaya hazır olduğunu kontrol eder
- `httpGet` - Kubernetes'in uygulamayı test etmek için yaptığı HTTP çağrısının ayrıntıları - OK olmayan yanıt kodları uygulamanın hazır olmadığı anlamına gelir
- `periodSeconds` - probe'un ne sıklıkta çalıştırılacağı

HorizontalPodAutoscaler'lar (HPA'lar) bir Pod controller'ıyla etkileşen ve CPU kullanımına göre ölçekleme olayları tetikleyen ayrı nesnelerdir:

```
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: whoami-cpu
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: whoami
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 50
```

- `scaleTargetRef` - çalışılacak Pod controller'ı nesnesi
- `minReplicas` - minimum replika sayısı
- `maxReplicas` - maksimum replika sayısı
- `targetCPUUtilizationPercentage` - ortalama CPU kullanım hedefi - bunun altında HPA ölçeği düşürür, üstünde HPA ölçeği artırır

</details><br/>

## Readiness probe'larıyla kendini iyileştiren uygulamalar

Container çıktığında Kubernetes'in Pod'ları yeniden başlattığını biliyoruz, ama container'ın içindeki uygulama çalışıyor ama yanıt vermiyor olabilir - `503` döndüren bir web uygulaması gibi - ve Kubernetes bunu bilmez.

whoami uygulamasının bunun gibi bir hatayı tetiklemek için kullanabileceğimiz güzel bir özelliği var.

📋 `labs/productionizing/specs/whoami`'den uygulamayı dağıtarak başlayın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/productionizing/specs/whoami
```

</details><br/>

Artık iki whoami Pod'unuz var - bir POST komutu yapın, biri başarısız duruma geçecek:

```
# Windows'taysanız doğru curl'ü kullanmak için bunu çalıştırın:
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope Process -Force; . ./scripts/windows-tools.ps1

curl http://localhost:8010

curl --data '503' http://localhost:8010/health

curl -i http://localhost:8010
```

> Son curl komutunu tekrarlayın, bazı OK yanıtları ve bazı 503'ler alacaksınız - bozuk uygulamalı Pod kendini düzeltmez.

Kubernetes'e uygulamanızın sağlıklı olduğunu nasıl test edeceğini [container probe'larıyla](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) söyleyebilirsiniz. Probe için eylemi siz tanımlarsınız ve Kubernetes uygulamanın sağlıklı olduğundan emin olmak için onu tekrar tekrar çalıştırır:

- [whoami/update/deployment-with-readiness.yaml](specs/whoami/update/deployment-with-readiness.yaml) - uygulamanın /health uç noktasına her 5 saniyede bir HTTP çağrısı yapan bir readiness probe'u ekler

📋 `labs/productionizing/specs/whoami/update`'teki güncellemeyi dağıtın ve `update=readiness` etiketli Pod'ların hazır olmasını bekleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/productionizing/specs/whoami/update

kubectl wait --for=condition=Ready pod -l app=whoami,update=readiness
```

</details><br/>

> Bir Pod'u describe edin, çıktıda readiness kontrolünün listelendiğini göreceksiniz

Bunlar yeni Pod'lar, dolayısıyla uygulama ikisinde de sağlıklı; bir Pod'u sağlıksız duruma düşürün, durumun değiştiğini göreceksiniz:

```
curl --data '503' http://localhost:8010/health

kubectl get po -l app=whoami --watch
```

> Bir Pod Ready sütununda değişir - artık 0/1 container hazır.

Bir readiness kontrolü başarısız olursa, Pod Service'ten kaldırılır ve hiç trafik almaz.

📋 Service'in yalnızca bir Pod IP'si olduğunu doğrulayın ve uygulamayı test edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
# watch'tan çıkmak için Ctrl-C

kubectl get endpoints whoami-np

curl http://localhost:8010
```

</details><br/>

> Service'te yalnızca sağlıklı Pod kayıtlı, dolayısıyla her zaman bir OK yanıtı alacaksınız.

Bu gerçek bir uygulama olsaydı `503`, uygulama aşırı yüklendiğinde oluyor olabilirdi. Onu Service'ten kaldırmak ona kurtulması için zaman verebilir.

## Liveness probe'larıyla kendini onaran uygulamalar

Readiness probe'ları başarısız Pod'ları Service yük dengeleyicisinden izole eder, ama uygulamayı onarmak için harekete geçmezler.

Bunun için, probe başarısız olursa Pod'u yeni bir container'la yeniden başlatacak bir liveness probe'u kullanabilirsiniz:

- [deployment-with-liveness.yaml](specs/whoami/update2/deployment-with-liveness.yaml) - bir liveness kontrolü ekler; bu, readiness probe'uyla aynı testi kullanır

Readiness ve liveness için genellikle aynı testlere sahip olursunuz, ama liveness kontrolünün daha önemli sonuçları vardır, dolayısıyla onun daha seyrek çalışmasını ve daha yüksek bir başarısızlık eşiğine sahip olmasını isteyebilirsiniz.

📋 `labs/productionizing/specs/whoami/update2`'deki güncellemeyi dağıtın ve `update=liveness` etiketli Pod'ların hazır olmasını bekleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/productionizing/specs/whoami/update2

kubectl wait --for=condition=Ready pod -l app=whoami,update=liveness
```

</details><br/>

📋 Şimdi bir Pod'da bir hata tetikleyin ve yeniden başlatıldığından emin olmak için izleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
curl --data '503' http://localhost:8010/health

kubectl get po -l app=whoami --watch
```

</details><br/>

> Bir Pod 0/1 hazır olacak - sonra yeniden başlayacak ve sonra tekrar 1/1 hazır olacak.

Endpoint'i kontrol edin, her iki Pod IP'sinin de Service listesinde olduğunu göreceksiniz. Yeniden başlatılan Pod readiness kontrolünü geçtiğinde tekrar eklendi.

Başka probe tipleri de var, dolayısıyla bu yalnızca HTTP uygulamaları için değil. Bu Postgres Pod spec'i bir TCP probe'u ve bir komut probe'u kullanır:

- [products-db.yaml](specs/products-db/products-db.yaml) - Postgres'in dinlediğini test etmek için bir readiness probe'u ve veritabanının kullanılabilir olduğunu test etmek için bir liveness probe'u var

## Hesaplama-yoğun iş yüklerini otomatik ölçeklemek

Bir Kubernetes kümesi bir CPU ve bellek kaynakları havuzudur. Farklı talep zirveleri olan iş yükleriniz varsa, kümenizin kapasitesi olduğu sürece Pod'ları otomatik olarak yukarı ve aşağı ölçeklemek için bir [HorizontalPodAutoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) kullanabilirsiniz.

Temel autoscaler, [metrics-server](https://github.com/kubernetes-sigs/metrics-server) projesiyle güçlendirilen CPU metriklerini kullanır. Tüm kümelerde kurulu değildir, ama kurulumu kolaydır:

```
kubectl top nodes

# "error: Metrics API not available" görürseniz bunu çalıştırın:
kubectl apply -f labs/productionizing/specs/metrics-server

kubectl top nodes
```

Pi uygulaması hesaplama-yoğun, dolayısıyla bir HPA için iyi bir hedef:

- [pi/deployment.yaml](specs/pi/deployment.yaml) - CPU kaynakları içeren Deployment
- [pi/hpa-cpu.yaml](specs/pi/hpa-cpu.yaml) - istenen CPU'nun %75 kullanımını eşik olarak kullanarak Deployment'ı ölçekleyecek HPA

📋 `labs/productionizing/specs/pi`'den uygulamayı dağıtın, Pod için metrikleri kontrol edin ve HPA için ayrıntıları yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/productionizing/specs/pi

kubectl top pod -l app=pi-web 

kubectl get hpa pi-cpu --watch
```

</details><br/>

> Başlangıçta Pod %0 CPU'da. http://localhost:8020/pi?dp=100000 adresini gösteren 2 tarayıcı sekmesi açın - bu, Pod'u sonuna kadar zorlamak ve HPA'yı tetiklemek için yeterli iş

**Kümeniz CPU limitlerine uyuyorsa** HPA daha fazla Pod başlatacak. İstekler işlendikten sonra iş yükü düşer, böylece Pod'lar genelindeki ortalama CPU eşiğin altına iner ve sonra HPA ölçeği düşürür.

> Docker Desktop'ın şu an Pod'lar için metrik raporlama konusunda bir sorunu var. `kubectl top pod` çalıştırıp _error: Metrics not available for pod..._ görürseniz HPA tetiklenmeyecek. [İşte sorun](https://github.com/kubernetes-sigs/metrics-server/issues/1061#issuecomment-1200287201
) - ama onu düzeltmek için prosedürü izlemeyi önermiyorum.

Varsayılan ayarlar ölçeklemeden önce birkaç dakika ve ölçeği düşürmeden önce birkaç dakika daha bekler. İşte benim çıktım:

```
NAME     REFERENCE           TARGETS    MINPODS   MAXPODS   REPLICAS   AGE
pi-cpu   Deployment/pi-web   0%/75%     1         5         1          2m52s
pi-cpu   Deployment/pi-web   198%/75%   1         5         1          4m2s
pi-cpu   Deployment/pi-web   66%/75%    1         5         3          5m2s
pi-cpu   Deployment/pi-web   0%/75%     1         5         3          6m2s
pi-cpu   Deployment/pi-web   0%/75%     1         5         1          11m
```

___
## Lab

Üretim kaygılarını eklemek, genellikle ilk modellemeyi yapıp uygulamanızı çalıştırdıktan sonra yapacağınız bir şeydir.

Dolayısıyla göreviniz, yapılandırılabilir uygulamaya container probe'ları ve güvenlik ayarları eklemek. Onu temel bir spec ile çalıştırarak başlayın:

```
kubectl apply -f labs/productionizing/specs/configurable
```

Uygulamayı deneyin, 3 yenilemeden sonra başarısız olduğunu ve asla tekrar çevrimiçi olmadığını göreceksiniz. Bunu kontrol etmek için kullanabileceğiniz bir `/healthz` uç noktası var. Hedefleriniz:

- 5 replika çalıştırın ve trafiğin yalnızca sağlıklı Pod'lara gönderildiğinden emin olun
- container'daki uygulama başarısız olursa Pod'ları yeniden başlatın
- yedek olarak bir HPA ekleyin, Pod'lar %50'den fazla CPU kullanırsa 10'a kadar ölçekleyin.

Bu uygulama CPU-yoğun değil, dolayısıyla HTTP çağrıları yaparak HPA'yı tetikleyemeyeceksiniz. HPA'nın doğru yukarı ve aşağı ölçeklendiğini başka nasıl test edebilirsiniz? 

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___
## **EKSTRA** Pod güvenliği 

<details>
  <summary>Pod container'larının yapabileceklerini kısıtlamak</summary>

Container kaynak limitleri HPA'lar için gereklidir, ama bir güvenlik katmanı sağladıkları için onları tüm Pod spec'lerinizde bulundurmalısınız. CPU ve bellek limitleri uygulamak node'ları korur ve iş yüklerinin kaynakları sonuna kadar kullanıp diğer Pod'ları aç bırakamayacağı anlamına gelir.

Güvenlik container'larda çok büyük bir konu, ama tüm spec'lerinize dahil etmeyi hedeflemeniz gereken birkaç özellik var:

- container sürecinin `root` olarak çalışmamasını sağlamak için kullanıcıyı değiştirmek
- uygulamanızın ihtiyacı yoksa Service Account API jetonunu mount etmemek
- uygulamanın kullanabileceği işletim sistemi yeteneklerini sınırlamak için bir [Security Context](https://kubernetes.io/docs/concepts/security/pod-security-standards/) eklemek

Kubernetes bunları varsayılan olarak uygulamaz, çünkü uygulamanızda bozucu değişikliklere neden olabilirler.

```
kubectl exec deploy/pi-web -- whoami

kubectl exec deploy/pi-web -- cat /var/run/secrets/kubernetes.io/serviceaccount/token

kubectl exec deploy/pi-web -- chown root:root /app/Pi.Web.dll
```

> Uygulama root olarak çalışıyor, Kubernetes API sunucusunu kullanmak için bir jetonu var ve güçlü işletim sistemi izinlerine sahip

Bu alternatif spec o güvenlik sorunlarını düzeltir:

- [pi-secure/deployment.yaml](specs/pi-secure/deployment.yaml) - root-olmayan bir kullanıcı ayarlar, SA jetonunu mount etmez ve Linux yeteneklerini düşürür

```
kubectl apply -f labs/productionizing/specs/pi-secure/

kubectl get pod -l app=pi-secure-web --watch
```

> Spec daha güvenli, ama uygulama başarısız oluyor. Logları kontrol edin, portu dinleme izni olmadığını göreceksiniz.

Port 80 container'ın içinde ayrıcalıklıdır, dolayısıyla uygulamalar onu hiç Linux yeteneği olmayan en az ayrıcalıklı bir kullanıcı olarak dinleyemez. Bu, özel bir port kullanabilen bir .NET uygulaması:

- [deployment-custom-port.yaml](specs/pi-secure/update/deployment-custom-port.yaml) - uygulamayı ayrıcalıksız port 5001'i dinleyecek şekilde yapılandırır

📋 Güncellemeyi dağıtın ve o güvenlik açıklarını düzelttiğini kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/productionizing/specs/pi-secure/update

kubectl wait --for=condition=Ready pod -l app=pi-secure-web,update=ports
```

Pod container'ı çalışıyor, dolayısıyla uygulama dinliyor ve artık daha güvenli:

```
kubectl exec deploy/pi-secure-web -- whoami

kubectl exec deploy/pi-secure-web -- cat /var/run/secrets/kubernetes.io/serviceaccount/token

kubectl exec deploy/pi-secure-web -- chown root:root /app/Pi.Web.dll
```

</details><br/>

Bu güvenliğin sonu değil - yalnızca başlangıcı. Container'ları güvenceye almak, imajlarınızı güvenceye almakla başlayan çok katmanlı bir yaklaşımdır, ama bu varsayılan Pod güvenliğinden iyi bir adım ileridir.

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
kubectl delete all,hpa -l kubernetes.courselabs.co=productionizing
```
