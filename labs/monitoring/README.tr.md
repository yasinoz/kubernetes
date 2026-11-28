---
title: İzleme
lang: tr
slug: monitoring
section: operating
order: 2
duration: 45
requires: [kubernetes]
status: updated
upstream: labs/monitoring
---
# Prometheus ve Grafana ile İzleme

Kubernetes onlarca sunucu genelinde yüzlerce container çalıştırabilir. Onları takip etmek için, tüm container'larınızdan metrik toplayan [Prometheus](https://prometheus.io) gibi bir izleme sunucusu çalıştırırsınız. Prometheus veriyi saklar ve onu sorgulamanıza izin verir - ve [Grafana](https://grafana.com) kullanarak dashboard'ları görselleştirebilirsiniz.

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

- [Prometheus kurmak için Helm chart'ı](https://github.com/prometheus-community/helm-charts)
- [Kubernetes servis keşfini yapılandırmak](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config)
- [Prometheus istemci kütüphaneleri](https://prometheus.io/docs/instrumenting/clientlibs/) ve [exporter'lar](https://prometheus.io/docs/instrumenting/exporters/)

<details>
  <summary>Prometheus yapılandırması</summary>

Prometheus sunucusu bir Pod'da çalışır ve diğer Pod'ları bulmak için Kubernetes API'sine bağlanır. Servis keşfini opt-in (varsayılan olarak hiçbir Pod izlenmez) ya da opt-out (varsayılan olarak tüm Pod'lar izlenir) olacak şekilde yapılandırabilirsiniz. Uygulama Pod'ları nasıl izlenmeleri gerektiğini yapılandırmak için annotation kullanır.

Prometheus YAML yapılandırması şöyle görünür:

```
scrape_configs:
  - job_name: 'app'
    kubernetes_sd_configs:
      - role: pod 

    relabel_configs:
      - source_labels: 
          - __meta_kubernetes_namespace
        regex: my-app
        action: keep

      - source_labels: 
          - __meta_kubernetes_pod_annotationpresent_prometheus_io_scrape
          - __meta_kubernetes_pod_annotation_prometheus_io_scrape
        regex: true;true
        action: keep
```

- `kubernetes_sd_configs` Prometheus'u tüm Pod'ları aramaya ayarlar

- `relabel_configs` Pod meta verisine bakar ve yalnızca my-app namespace'inde olup annotation uygulanmış Pod'ları scrape etmeye dahil eder

Bu Pod spec'i scrape yapılandırmasına dahil edilirdi:

```apiVersion: v1
kind: Pod
metadata:
  name: whoami
  namespace: my-app
  annotations:        
    prometheus.io/scrape: 'true'

spec:
  containers:
    - name: app
      image: ghcr.io/yasinoz/sixeyed/whoami:24.07
```

Prometheus'un metrik toplamak için kullanması gereken portu ve HTTP yolunu yapılandırmak için başka annotation'lar kullanılabilir.

</details><br/>

## Metrik yayınlayan bir uygulama dağıtmak

Bu, Prometheus desteğiyle oluşturulmuş bir arka plan işleme uygulaması:

- [fulfilment-processor/deployment.yaml](specs/fulfilment-processor/deployment.yaml) - Prometheus annotation'larını içerir

_Uygulamayı dağıtın:_

```
kubectl apply -f labs/monitoring/specs/fulfilment-processor

kubectl get all -l kubernetes.courselabs.co=monitoring
```

> Pod hazır olduğunda, http://localhost:9110/metrics ya da http://localhost:30910/metrics adresindeki metrik uç noktasına göz atın

Bu bir web uygulaması değil - yalnızca metrikleri sağlamak için bir HTTP sunucusu çalıştırır. Sayfayı yenileyin, bazı sayıların değiştiğini göreceksiniz:

- `fulfilment_in_flight_total` bir ölçerdir (gauge), sayı artabilir ya da azalabilir
- `process_cpu_seconds_total` bir sayaçtır (counter), sayı yalnızca artar (ya da aynı kalır)

Bu, Prometheus'un toplayacağı ham izleme verisidir.

## İzleme yığınını dağıtmak

İzleme için ayrı bir namespace kullanacağız:

- [prometheus.yaml](./specs/monitoring/prometheus.yaml) - Prometheus'u bir Deployment'ta çalışacak şekilde, web arayüzüne erişmek için Service'ler ve Kubernetes API'sine erişim vermek için RBAC kurallarıyla belirtir

- [prometheus-config.yaml](./specs/monitoring/prometheus-config.yaml) Pod'ları keşfetmek için Prometheus yapılandırmasına sahip

📋 Prometheus keşfine dahil edilmeleri için Pod'ların hangi kuruluma ihtiyacı var?

<details>
  <summary>Emin değil misiniz?</summary>

Bu bir opt-in yapılandırmadır. Pod'ların:

- `default` namespace'inde çalışması
- `prometheus.io/scrape: 'true'` annotation'ına sahip olması gerekir
  
</details><br/>

fulfilment processor Pod'u keşif yapılandırmasıyla eşleşir, dolayısıyla Prometheus Pod'u bulduğunda metrik scrape etmeye başlar.


📋 İzleme bileşenlerini dağıtın ve Prometheus Service'i için `/targets` yoluna göz atın.

<details>
  <summary>Nasıl yapılır?</summary>

Spec'leri dağıtın:

```
kubectl apply -f labs/monitoring/specs/monitoring
```

Service kurulumunu kontrol edin:

```
kubectl get svc -n monitoring
```

http://localhost:9090/targets ya da http://localhost:30990/targets adresine göz atın
 
</details><br/>

fulfilment processor Pod'unu listelenmiş göreceksiniz - _Up_ durumunda olmalı.

_Graph_ sayfasına geçin ve bazı metriklere bakın:

- güncel veriyi görmek için _Expression_ panelinde `fulfilment_requests_total` girin; sonra zaman içinde değişen veriyi görmek için _Graph_ görünümüne geçin

- `fulfilment_in_flight_total` için aynısını yapın

Bir grafik çizgi setinin her zaman arttığını, diğerinin inip çıktığını göreceksiniz.

İfadeler PromQL adlı özel bir sorgu dili kullanır. Sorgularınızı Prometheus arayüzünde denemek kullanışlıdır, ama tam bir görselleştirme aracı değildir - dashboard'lar için Grafana kullanacaksınız.

# Uygulama dashboard'unu Grafana'ya yüklemek

Grafana Prometheus'a bağlanır - deployment ConfigMap'ler ve Secret'ler kullanır, böylece arayüz zaten yapılandırılmıştır:

- [monitoring/grafana-config.yaml](./specs/monitoring/grafana-config.yaml) - Prometheus'u Grafana'nın sorgulayabileceği bir veri kaynağı olarak kurar

- [monitoring/grafana.yml](./specs/monitoring/grafana.yml) - admin kullanıcı kimlik bilgileri için bir Secret içerir.

📋 Grafana arayüzüne göz atın ve admin kullanıcısı olarak giriş yapın.

<details>
  <summary>Nasıl yapılır?</summary>

Portu bulmak için Service'i kontrol edin:

```
kubectl get svc -n monitoring 
```

Secret'in düz metin ayrıntılarını yazdırın:

```
# değişken adlarını bul:
kubectl describe secret -n monitoring grafana-creds

# admin kullanıcı adını yazdır:
kubectl get secret -n monitoring grafana-creds -o jsonpath="{.data.GF_SECURITY_ADMIN_USER}" | base64 -d

# admin parolasını yazdır:
kubectl get secret -n monitoring grafana-creds -o jsonpath="{.data.GF_SECURITY_ADMIN_PASSWORD}" | base64 -d
```

http://localhost:3000 ya da http://localhost:30300 adresine göz atın ve kullanıcı adı `admin`, parola `labs` ile giriş yapın.

</details><br/>

Artık uygulama dashboard'unu yüklemeye hazırız - içe aktarabileceğimiz hazır bir tane var. Sol gezinmede + ikonuna tıklayın ve _Import_ seçin.

_Upload JSON file_ tıklayın ve `labs/monitoring/dashboards/fulfilment-processor.json` dosyasını yüklemek için eğitim deponuza göz atın.

_Import_ tıklayın, dashboard yüklenecek. Şöyle bir şeye benzer:

![Grafana'da Fulfilment dashboard'u](../../img/grafana-fulfilment.png)

Tüm o grafikler, Pod'dan gelen basit sayısal metriklerle besleniyor. Grafana çok kullanıcı dostu değil. Herhangi bir grafiğin başlık çubuğuna tıklayıp _Edit_ seçerek PromQL sorgusunu görebilirsiniz.

# Lab

Uygulama metrikleri izlemenin yalnızca bir parçasıdır - kümenin nasıl performans gösterdiğini size göstermek için daha düşük bir ayrıntı seviyesini de görmeniz gerekecek.

[cAdvisor](https://github.com/google/cadvisor) ve [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics), Prometheus için container ve küme metriklerini dışa aktaran açık kaynak araçlardır. Bu metrik bileşenlerini çalıştırıp veriyi Grafana'da görmek istiyoruz.

Metrik sunucularını dağıtarak başlayın:

```
kubectl apply -f labs/monitoring/specs/cluster-metrics
```

Metrik Pod'larını kontrol edin:

```
kubectl get pods -l kubernetes.courselabs.co=monitoring -A
```

Keşif kurallarıyla eşleşmedikleri için henüz Prometheus tarafından scrape edilmiyorlar. Pod tanımını değiştirmek istemiyoruz çünkü standart, bunun yerine Prometheus kurulumumuzu genişleteceğiz. Veriyi yüklemek için:

1. Prometheus servis keşfi yapılandırmasını bu yeni Pod'ları içerecek şekilde güncelleyin.

2. Yeni yapılandırmayı almak için Prometheus sunucusunu yeniden yükleyin.

3. `labs/monitoring/dashboards/cluster.json` dosyasından küme dashboard'unu Grafana'ya içe aktarın

Prometheus'ta şöyle hedefler görmelisiniz:

![Prometheus'ta metrik hedefleri](../../img/monitoring-lab-targets.png)

Ve sonra Grafana'da şöyle bir şey göreceksiniz:

![Grafana'da küme dashboard'u](../../img/monitoring-lab-dashboard.png)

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
kubectl delete ns,deploy,svc -l kubernetes.courselabs.co=monitoring

kubectl delete ds,deploy -n kube-system -l kubernetes.courselabs.co=monitoring

kubectl delete clusterrole,clusterrolebinding -l kubernetes.courselabs.co=monitoring
```
