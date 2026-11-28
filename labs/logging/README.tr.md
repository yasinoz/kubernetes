---
title: Loglama
lang: tr
slug: logging
section: operating
order: 3
duration: 45
requires: [kubernetes]
status: updated
upstream: labs/logging
---
# Elasticsearch, Fluentd ve Kibana (EFK) ile Merkezi Loglama

Pod loglarıyla ölçekte çalışmak zordur - Kubectl log girdilerini aramanıza ya da filtrelemenize izin vermez. Üretime hazır seçenek, tüm Pod loglarını toplayıp merkezi bir veritabanında saklayan merkezi bir loglama alt sistemi çalıştırmaktır. EFK, Kubernetes'te bunu yapmak için olağan sistemdir.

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

## Kaynaklar

- [Kubernetes loglama mimarisi](https://kubernetes.io/docs/concepts/cluster-administration/logging/#logging-at-the-node-level)
- [Kubernetes için Fluent Bit yapılandırması](https://docs.fluentbit.io/manual/installation/kubernetes) 

<details>
  <summary>Fluent Bit yapılandırması</summary>

Fluent Bit, Fluentd'den evrilen sadeleştirilmiş bir log toplayıcısıdır. Her node'da bir Pod olarak çalışır, o node'un container loglarını toplar. Fluent Bit logları işlemek için bir pipeline kullanır. Bu input bloğu node'lardan container log dosyalarını okur:

```
[INPUT]
  Name              tail
  Tag               kube.<namespace_name>.<container_name>.<pod_name>.<container_id>-
  Tag_Regex         (?<pod_name>[a-z0-9](?:[-a-z0-9]*[a-z0-9])?(?://.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*)_(?<namespace_name>[^_]+)_(?<container_name>.+)-(?<container_id>[a-z0-9]{64})/.log$
  Path              /var/log/containers/*.log
```

- `tail` dosyaları okur, yeni içerik için onları izler
- `path` container çalışma ortamının log dosyalarını sakladığı yerdir
- `Tag_Regex` log dosyası adından meta veri çıkarır

Bu output bloğu her log satırını Elasticsearch'te bir döküman olarak saklar:

```
[OUTPUT]
  Name            es
  Match           kube.default.*
  Host            elasticsearch
  Index           app-logs
  Generate_ID     On
```

- `Match` default namespace'indeki Pod'lardan logları seçer
- `Host` Elasticsearch sunucusunun DNS adıdır
- `Index` dökümanların oluşturulduğu index'in adıdır

</details><br/>

## Pod loglarını bulmak

Kubernetes'in Pod'un çalıştığı node'da container loglarını nasıl sakladığını görerek başlayacağız.

fulfilment API, log girdileri yazan basit bir REST API'sidir - manifestte özel bir şey yoktur:

- [fulfilment-api/deployment.yaml](./specs/fulfilment-api/deployment.yaml) - ekstra loglama yapılandırması olmayan tek bir Pod çalıştırır

📋 Uygulamayı dağıtın ve başlangıçta yazdırdığı logları kontrol edin

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/logging/specs/fulfilment-api

kubectl logs -l app=fulfilment,component=api
```

Bu bir Java Spring Boot uygulaması - bir dizi başlangıç logu göreceksiniz.

</details><br/>

Log girdileri, Pod'u çalıştıran node'un dosya sisteminde saklanır. Dosya sistemine doğrudan erişiminiz olmayabilir, ama onu bir volume kullanarak alabilirsiniz:

- [jumpbox/pod.yaml](./specs/jumpbox/pod.yaml) - node'daki log yollarını container dosya sistemine mount eder

_Pod'u çalıştırın ve onu node'daki log dosyalarını incelemek için kullanın:_

```
kubectl apply -f labs/logging/specs/jumpbox

kubectl exec -it jumpbox -- sh

ls /var/log/containers

# API logunun içeriğini okumak için cat kullan

exit
```

> Node'daki her container'ın bir .log dosyası var

Dosyalar bir desenle adlandırılır:

- `fulfilment-processor-7695b895d7-h878q_default_app-260923b9ceb2c8223ebff38c2c3d81c2cd6301edfb3ae88ddebb1d1a6a19ad2c.log`

- `[pod-adı]_[namespace]_[container_adı]_[container-id]`

Bu, Fluent Bit'in her log girdisine meta veri eklemek için kullanacağı desendir.

## EFK yığınını çalıştırmak

Loglama küme çapında bir konudur ve onu ayrı bir namespace'te çalıştıracağız:

- [logging/fluentbit.yaml](./specs/logging/fluentbit.yaml) - Fluent Bit'i bir DaemonSet'te çalıştırır, böylece her node'da bir Pod olur, log yolu volume'larını mount eder

- [logging/fluentbit-config.yaml](./specs/logging/fluentbit-config.yaml) - Fluent Bit pipeline'ını bir ConfigMap'te ayarlar; loglar iki namespace'ten toplanır

- [logging/elasticsearch.yaml](./specs/logging/elasticsearch.yaml) - Elasticsearch'ün en son OSS sürümünü çalıştırır

- [logging/kibana.yaml](./specs/logging/kibana.yml) - Kibana'nın en son OSS sürümünü çalıştırır

📋 Hangi namespace'lerin logları toplanacak ve log dökümanları hangi index'lerde saklanacak?

<details>
  <summary>Emin değil misiniz?</summary>

ConfigMap'te iki output bloğu var:

```
    [OUTPUT]
        Name            es
        Match           kube.default.*
        Host            elasticsearch
        Index           app-logs
        Generate_ID     On

    [OUTPUT]
        Name            es
        Match           kube.kube-system.*
        Host            elasticsearch
        Index           sys-logs
        Generate_ID     On
```

`Match`, namespace'i içeren tag meta verisini kullanır. `default` namespace'inden gelen loglar `app-logs` index'inde, `kube-system`'den gelenler `sys-logs` index'inde saklanacak.

</details><br/>

_Uygulamayı dağıtın ve Pod'ların hazır olmasını bekleyin:_

```
kubectl apply -f labs/logging/specs/logging

kubectl get all -n logging
```

Elasticsearch veri eklemek ve sorgulamak için 9200 portunda bir REST API kullanır. Onu jumpbox Pod'undan kullanabiliriz.

fulfilment REST API'sine bir çağrı yaparak bazı uygulama logları üretin:

```
# NodePort adresini kullanabilirsiniz:
curl http://localhost:30018/documents

# ya da LoadBalancer
curl http://localhost:8011/documents
```

📋 jumpbox Pod'una bağlanın ve Elasticsearch Pod'undaki `/_cat/indices` yoluna curl ile bir HTTP isteği yapın.

<details>
  <summary>Nasıl yapılır?</summary>

Önce Pod'da bir kabuk oturumuna exec yapın:

```
kubectl exec -it jumpbox -- sh
```

Container imajında curl kurulu - Elasticsearch Service'i için tam nitelikli alan adını ve portu kullanmanız gerekir:

```
curl http://elasticsearch.logging.svc.cluster.local:9200/_cat/indices

exit
```

</details><br/>

> Çıktı, logların saklandığı yeri içeren bir index listesi gösterir:

```
yellow open app-logs  85auSZIAQ2SYpflMN7NYGQ 5 1 12984 0   3.4mb   3.4mb
yellow open sys-logs  aKQAl5XvQWaC30upiwo71Q 5 1   106 0 658.9kb 658.9kb
green  open .kibana_1 bEezIodMQ_6FoJ8cQ5mP5A 1 0     0 0    230b    230b
```

REST API ile her şeyi yapabilirsiniz, ama Kibana arayüzünün kullanımı çok daha kolay.

## Uygulama loglarını Kibana'da görüntülemek

Kibana'ya http://localhost:5601 ya da http://localhost:30016 adresinden göz atın 

Sol menüden:

- _Stack Management_ tıklayın
- Sonra _Index Patterns_
- _Create index pattern_ tıklayın
  - `app-logs` adını kullanın
  - Ve zaman alanı olarak `@timestamp` seçin

Şimdi sol menüden

- _Discover_ tıklayın

> Tüm container loglarını, artı meta veriyi (namespace, pod, imaj vb.) görebilirsiniz

Spring Boot API'sine başka bir çağrı yapın:

```
curl localhost:30018/documents
```

Kibana'da _Refresh_ tıklayın, az önce yaptığınız HTTP isteğini kaydeden bir log girdisi göreceksiniz.

## Kibana'ya sistem loglarını eklemek

Kibana'daki index pattern'leri, Elasticsearch'teki veriyi sorgulamak için kullanılır. Sistem bileşeni logları farklı bir index'te saklanıyor, dolayısıyla yeni bir index pattern'e ihtiyacınız var.

Sol menüden:

- _Stack Management_ tıklayın
- Sonra _Index Patterns_
- _Create index pattern_ tıklayın
  - `sys-logs` adını kullanın
  - Ve zaman alanı olarak `@timestamp` seçin

Discover sekmesine geçin ve yeni index pattern'i seçin. Kibana oldukça kullanıcı dostu ve bu, loglarınızı keşfetmek için iyi bir yer.

📋 Girdileri Kubernetes API sunucusundan gelen logları gösterecek şekilde filtreleyin.

<details>
  <summary>Nasıl yapılır?</summary>

`kubernetes.labels.component` alanına tıklayın, tüm değerleri göreceksiniz.

API loglarını görmek için `kube-apiserver`in yanındaki + işaretine tıklayın

</details><br/>

Çekirdek sistem süreçleri hakkında log girdileri göreceksiniz.

## Lab 

Bu, her Pod'dan log getiren genel bir log toplama sistemidir - ama tüm Pod'lar log üretmez:

- [fulfilment-processor/deployment.yaml](./specs/fulfilment-processor/deployment.yaml) - hiç log üretmeyen bir arka plan işleyicisi çalıştırır

Uygulamayı çalıştırarak başlayın:

```
kubectl apply -f labs/logging/specs/fulfilment-processor
```

Logları Kubectl ve Kibana ile kontrol edin - bu yeni bileşen için hiç yok:

```
kubectl logs -l app=fulfilment,component=processor
```

Uygulama logları yazıyor, container dosya sistemindeki bir dosyaya:

```
kubectl exec deploy/fulfilment-processor -- cat /app/logs/fulfilment-processor.log
```

Göreviniz, o logların çekilip Pod logları olarak yayınlanması için Pod spec'ini genişletmek.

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


```
kubectl delete ns,deploy,svc,po -l kubernetes.courselabs.co=logging
```
