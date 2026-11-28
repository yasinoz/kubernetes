---
title: Job'lar ve CronJob'lar
lang: tr
slug: jobs
section: advanced-modelling
order: 4
duration: 40
requires: [kubernetes]
status: updated
upstream: labs/jobs
---
# Job'larla Tek Seferlik Pod'lar ve CronJob'larla Tekrarlayan Pod'lar Çalıştırmak

Bazen bir Pod'un biraz iş yürütüp sonra durmasını istersiniz. Bir Pod spec'i dağıtabilirsiniz, ama bu iş başarısız olursa sınırlı yeniden deneme desteğine sahiptir, ama bir Deployment da kullanamazsınız çünkü Pod başarıyla çıkarsa onu değiştirir.

[Job'lar](https://kubernetes.io/docs/concepts/workloads/controllers/job/) bu kullanım durumu içindir - bir Pod oluşturup onun tamamlanana kadar çalışmasını sağlayan bir Pod controller'ıdır. Pod başarısız olursa Job bir yedek başlatır, ama Pod başarılı olduğunda Job biter.

Job'ların, bir Job spec'i ve bir zamanlama içeren bir [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) ile kendi controller'ı olabilir. Zamanlamaya göre bir Job oluşturur, o da bir Pod oluşturup izler.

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

## API spesifikasyonları

- [Job (batch/v1)](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#job-v1-batch)
- [CronJob (batch/v1beta1)](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#cronjob-v1beta1-batch)

<details>
  <summary>YAML'a genel bakış</summary>

En basit Job spec'i yalnızca meta veriye ve standart bir Pod spec'i olan bir şablona sahiptir:

```
apiVersion: batch/v1
kind: Job
metadata:
  name: pi-job  
spec:
  template:
    spec:
      containers:
        - # container spec
      restartPolicy: Never
```

- `template.spec` - volume'ları, yapılandırmayı ve normal bir Pod'daki her şeyi içerebilen bir Pod spec'i
- `restartPolicy` - varsayılan Pod yeniden başlatma politikası `Always`'dir, ki bu Job'lar için izin verilmez; `Never` ya da `OnFailure` belirtmelisiniz

CronJob'lar Job spec'ini sarar, *nix [cron ifadesi](https://www.baeldung.com/cron-expressions) biçiminde bir zamanlama ekler:

```
apiVersion: batch/v1beta1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 9 * * *"
  concurrencyPolicy: Forbid
  jobTemplate:
    # job spec
```

- `apiVersion` - Kubernetes, API'nin nihai olmadığını belirtmek için beta sürümleri kullanır; [CronJob'lar Kubernetes 1.21'de stable'a yükselecek](https://kubernetes.io/blog/2021/04/08/kubernetes-1-21-release-announcement/#cronjobs-graduate-to-stable)
- `schedule` - Job'ların ne zaman oluşturulacağına dair cron ifadesi
- `concurrencyPolicy` - önceki zamanlanmış Job hâlâ çalışırken yeni Job(lar) oluşturulmasına `Allow` (izin ver), `Forbid` (yasakla) ya da eski Job'u yenisiyle `Replace` (değiştir)

</details><br/>

## Bir Job'da tek seferlik görev çalıştırmak

Pi hesaplamak için kullanabileceğimiz bir web sitemiz var, ama uygulama tek seferlik bir hesaplama da çalıştırabilir:

- [pi-job-50dp.yaml](specs/pi/one/pi-job-50dp.yaml) - tek seferlik bir hesaplama çalıştırmak için yeni bir komutla aynı Pi imajını kullanan Job spec'i

Job'u oluşturun:

```
kubectl apply -f labs/jobs/specs/pi/one

kubectl get jobs
```

Job'lar oluşturdukları Pod'lara bir etiket uygular (şablon Pod spec'indeki etiketlere ek olarak).

📋 Pod ayrıntılarını almak ve loglarını göstermek için Job'un etiketini kullanın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get pods --show-labels 

kubectl get pods -l job-name=pi-job-one

kubectl logs -l job-name=pi-job-one
```

</details><br/>

> Pi'nin hesaplandığını göreceksiniz. Bu Pod'dan gelen tek çıktı bu.

Job'lar tamamlandığında otomatik olarak temizlenmezler:

```
kubectl get jobs
```

> Job 1/1 tamamlanma gösterir - ki bu 1 Pod'un başarıyla çalıştığı anlamına gelir

Mevcut bir Job için Pod spec'ini güncelleyemezsiniz, Job'lar Deployment'ların yaptığı gibi Pod yükseltmelerini yönetmez.

- [pi-job-500dp.yaml](specs/pi/one/update/pi-job-500dp.yaml) - Pi'yi daha fazla ondalık basamağa hesaplamak için Pod spec'ini değiştirir

Mevcut Job'u değiştirmeyi deneyin, bir hata alacaksınız:

```
kubectl apply -f labs/jobs/specs/pi/one/update
```

> Bir Job'u değiştirmek için önce eskisini silmeniz gerekir

## Birden fazla eşzamanlı görevle bir Job çalıştırmak

Job'lar yalnızca tek bir görev için değildir, bazı senaryolarda aynı Pod'un sabit bir sayıda çalışmasını istersiniz.

İşlenecek sabit bir iş kümeniz olduğunda, tüm parçaları paralel çalıştırmak için bir Job kullanabilirsiniz:

- [pi-job-random.yaml](specs/pi/many/pi-job-random.yaml) - her biri Pi'yi rastgele bir ondalık basamak sayısına hesaplayan 3 Pod'u eşzamanlı çalıştıracak bir Job tanımlar

Rastgele Pi Job'unu çalıştırın:

```
kubectl apply -f labs/jobs/specs/pi/many

kubectl get jobs -l app=pi-many
```

> 3 beklenen tamamlanmaya sahip bir Job göreceksiniz

📋 Bu Job için Pod durumunu ve loglarını kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get pods -l job-name=pi-job-many

kubectl logs -l job-name=pi-job-many
```

</details><br />

> Tüm Pod'lar için loglar alacaksınız - sayfalarca Pi :)

Job, oluşturduğu tüm Pod'ların ayrıntılarına sahiptir:

```
kubectl describe job pi-job-many
```

> Pod oluşturma olaylarını ve Pod durumlarını gösterir

## CronJob'larla görevleri zamanlamak

Job'lar otomatik olarak temizlenmez, böylece Pod'larla çalışıp logları görebilirsiniz.

Periyodik olarak bir temizlik görevi çalıştırmak, bir CronJob kullandığınız bir senaryodur:

- [cleanup/cronjob.yaml](specs/cleanup/cronjob.yaml) - bir Pod içinde Kubectl çalıştırarak Job'ları silen bir kabuk scripti çalıştıran bir CronJob
- [cleanup/rbac.yaml](specs/cleanup/rbac.yaml) - Pod için Service Account ve Job'ları sorgulayıp silmesine izin veren RBAC kuralları
- [cleanup/configmap.yaml](specs/cleanup/configmap.yaml) - kabuk scriptini içeren ConfigMap - bu, özel bir Docker imajı oluşturmak zorunda kalmadan script çalıştırmanın güzel bir yolu

CronJob her dakika çalışacak şekilde ayarlanmış, dolayısıyla yakında işe koyulduğunu göreceksiniz.

📋 CronJob'u dağıtın ve kaldırıldıklarını görmek için tüm Job'ları izleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/jobs/specs/cleanup

kubectl get cronjob

kubectl get jobs --watch
```

</details><br/>

> Temizlik Job'unun oluşturulduğunu göreceksiniz, sonra liste her dakika yeni bir temizlik Job'uyla güncellenecek

Tamamlanan Pi Job'larının ve Pod'larının kaldırıldığını doğrulayın:

```
# watch'tan çıkmak için Ctrl-C

kubectl get jobs 

kubectl get pods -l job-name --show-labels
```

> En son temizlik job'u hâlâ orada çünkü CronJob'lar tamamlandıklarında Job'ları silmez

Temizlik scriptinin ne yaptığını görmek için logları kontrol edebilirsiniz:

```
kubectl logs -l app=job-cleanup
```

## Lab

Gerçek CronJob'lar her dakika çalışmaz - bakım görevleri için kullanılır ve saatlik, günlük ya da haftalık gibi çok daha seyrek çalışırlar.

Genellikle bir sonrakinin zamanlamaya göre oluşturulmasını beklemeden bir CronJob'dan tek seferlik bir Job çalıştırmak istersiniz.

Bu lab için ilk görev, `job-cleanup` CronJob'unu düzenleyip askıya almak (suspend), böylece daha fazla Job çalıştırmayacak ve yeni Job'unuzu oluşturduğunuzda kafanızı karıştırmayacak. **Bunu `kubectl apply` kullanmadan yapabilir misiniz, bir bakın**.

Sonra bu yeni CronJob'u dağıtın:

```
kubectl apply -f labs/jobs/specs/backup
```

Ve sıradaki görev, bu CronJob'un spec'inden bir Job çalıştırmak. **Bunu da `kubectl apply` kullanmadan yapabilir misiniz, bir bakın**.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___


## **EKSTRA** Job'lardaki başarısızlıkları yönetmek

<details>
  <summary>Başarısız Job'lar için yeniden deneme seçenekleri</summary>

Job'lardaki arka plan görevleri uzun süre çalışabilir ve başarısızlıkları nasıl ele alacağınız konusunda biraz kontrole ihtiyacınız var.

İlk seçenek Pod yeniden başlatmalarına izin vermektir, böylece container başarısız olursa aynı Pod'da yeni bir container başlatılır:

- [one-failing/pi-job.yaml](specs/pi/one-failing/pi-job.yaml) - container komutunda bir hata olan bir Job spec'i; yeniden başlatma politikası, container başarısız olduğunda Pod'un yeniden başlayacağı şekilde ayarlanmış

Bu Job'u deneyin:

```
kubectl apply -f labs/jobs/specs/pi/one-failing

kubectl get jobs pi-job-one-failing
```

Pod oluşturulur ama container hemen çıkar, bu da Pod'un yeniden başlamasına neden olur:

```
kubectl get pods -l job-name=pi-job-one-failing --watch
```

> Pod CrashLoopBackoff'a girene kadar RunContainerError durumları ve birden fazla yeniden başlatma göreceksiniz

Başarısız bir Pod'un yeniden başlamasını istemeyebilirsiniz ve Job, bunun yerine yedek Pod'lar oluşturacak şekilde ayarlanabilir. Bir başarısızlık bir node'daki bir problemden kaynaklandıysa bu iyidir, çünkü yedek Pod farklı bir node'da çalışabilir:

- [pi-job-restart.yaml](specs/pi/one-failing/update/pi-job-restart.yaml) - yeniden başlatma politikasını Pod'un asla yeniden başlamayacağı şekilde ayarlar ve Job'da bir backoff limiti ayarlar, böylece Pod başarısız olursa Job yeni Pod'larla 4 kez deneyecek

Mevcut Job'u güncelleyemezsiniz, dolayısıyla önce onu silmeniz gerekecek:

```
kubectl delete jobs pi-job-one-failing

kubectl apply -f labs/jobs/specs/pi/one-failing/update
```

Artık Pod'ları izlediğinizde aynı Pod'un yeniden başladığını değil, yeni Pod'ların oluşturulduğunu göreceksiniz:

```
kubectl get pods -l job-name=pi-job-one-failing --watch
```

> ContainerCannotRun durumu, 0 yeniden başlatma ve sonunda toplam 4 Pod göreceksiniz

Bir Pod'un `ContainerCannotRun` durumuna girmesinin bir yan etkisi, hiç log görmeyeceğinizdir ve nedenini bulmak için Pod'u describe etmeniz gerekecek:

```
kubectl logs -l job-name=pi-job-one-failing

kubectl describe pods -l job-name=pi-job-one-failing
```

> Yalnızca komut satırında bir yazım hatası...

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
kubectl delete job,cronjob,cm,sa,clusterrole,clusterrolebinding -l kubernetes.courselabs.co=jobs
```
