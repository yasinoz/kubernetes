---
title: Helm
lang: tr
slug: helm
section: cicd
order: 3
duration: 50
requires: [kubernetes, helm]
status: updated
upstream: labs/helm
---
# Uygulamaları Helm ile Paketlemek ve Dağıtmak

Helm, standart Kubernetes YAML'ının üzerine bir şablonlama dili ekler. Nesne spec'lerinizi, sürümler ya da ortamlar arasında değişmesi gereken değerler için değişkenlerle şablonlara dönüştürürsünüz - kullanılacak imaj etiketi ya da replika sayısı gibi. Helm'in uygulamaları kurmak ve yükseltmek için kullandığınız kendi CLI'ı vardır, ama dağıtılan nesneler Kubectl ile yönetebileceğiniz standart Kubernetes kaynaklarıdır.

Helm'deki uygulama paketlerine chart denir ve bir chart'ı yerel bir klasörden, sıkıştırılmış bir arşivden ya da uzak bir chart repository'sinden (Docker Hub'a benzer, ama uygulamalar için) kurabilirsiniz. Chart'lar yalnızca YAML şablonları içerir, dolayısıyla küçük indirmelerdir - container imajları hâlâ imaj registry'sinden çekilir.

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

**Helm** kurulu olmalı - ayrı bir komut satırı aracıdır, Docker Desktop ile
gelmez. Kontrol edin:

```
helm version --short
```

`v3.x.x` gibi bir sürüm numarası hazır olduğunuz anlamına gelir. `command not
found` alıyorsanız önce onu kurun: Windows'ta `winget install Helm.Helm`,
macOS'ta `brew install helm` ya da
[helm.sh/docs/intro/install](https://helm.sh/docs/intro/install/) adresini izleyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## Kaynaklar

- [Helm dökümantasyonu](https://helm.sh/docs/)

- [Helm CLI komutları](https://helm.sh/docs/helm/helm/)

- [Chart yapısı ve içeriği](https://helm.sh/docs/topics/charts/)

- [Şablon fonksiyonları ve pipeline'lar](https://helm.sh/docs/chart_template_guide/functions_and_pipelines/)

## Helm CLI'ı kurmak

Helm, Kubernetes kümelerinize bağlanmak için Kubectl ile aynı context yapılandırmasını kullanır. Başlamak için Helm CLI'ı kurmanız gerekir:

- Kurulum talimatlarını kullanın https://helm.sh/docs/intro/install/ **YA DA**

Kurulu bir paket yöneticiniz varsa basit yol:

```
# Chocolatey kullanarak Windows'ta:
choco install kubernetes-helm

# brew kullanarak MacOS'ta:
brew install helm

# Linux'ta:
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
```

CLI'ın çalıştığını test edin:

```
helm version --short
```

> Bir sürüm numarası görmelisiniz.

_v3'ten önceki Helm sürümlerini kullanmamalısınız. Eski sürümler Kubernetes'te çalışan bir sunucu bileşenine ihtiyaç duyuyordu, ki bu bir güvenlik sorunuydu. v3'ten itibaren Helm, yalnızca CLI'a ihtiyaç duyan tamamen istemci tarafı bir araçtır._

## Varsayılan değerlerle bir chart dağıtmak

İşte whoami uygulaması için basit bir Helm chart'ı. Sürüm adı nesne adlarında kullanılır, dolayısıyla aynı uygulama birden fazla kez dağıtılabilir.

- [Chart.yaml](./charts/whoami/Chart.yaml) - uygulamayı tanımlar; bunlar standart Helm alanlarıdır
- [values.yaml](./charts/whoami/values.yaml) - şablonlarda kullanılan özel alanlar için varsayılan değerleri tanımlar
- [templates/deployment.yaml](./charts/whoami/templates/deployment.yaml) - özel değerler için değişkenler (örneğin `.Values.imageTag`) ve standart nesneler (örneğin `.Release.Name`) kullanan şablonlanmış Deployment nesnesi
- [templates/service.yaml](./charts/whoami/templates/service.yaml) - şablonlanmış Service

📋 `labs/helm/charts/whoami` klasöründen chart'ı kurmak için Helm kullanın, sürüme `whoami-default` adını verin.

<details>
  <summary>Nasıl yapılır?</summary>

Varsayılan değerlerle bir chart kurmak için yalnızca ona bir ad ve chart'ın konumunu verin:

```
helm install whoami-default labs/helm/charts/whoami
```

</details><br/>

Helm sürümlerinizi listeleyin ve Kubernetes nesnelerini kontrol edin:

```
helm ls

kubectl get all -l app.kubernetes.io/managed-by=Helm
```

> Kurulu bir sürümünüz var, ki Kubernetes Service ve Deployment'ı oluşturdu. Nesne adları Helm sürüm adına dayanır.

📋 Bu chart'ın yeni bir sürüm adıyla tekrar dağıtılabileceğini doğrulayın - Pod'a uygulanan etiketleri ve Service'in kullandığı etiket seçicisini kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get po -o wide --show-labels

kubectl describe svc whoami-default-server 
```

</details><br/>

> İki Pod Service endpoint'lerinde. Seçici etiketi sürüm adından gelir, dolayısıyla ikinci bir sürüm bununla çakışmaz.

Uygulamayı deneyin:

```
curl localhost:30028
```

Çağrıyı tekrarlarsanız Pod'lar arasında yük dengeli yanıtlar göreceksiniz. Replika sayısı ve sunucu modu değişkendir, şu an values dosyasındaki varsayılan ayarları kullanıyor.

## Özel değerlerle bir sürüm kurmak

Values dosyasındaki herhangi bir alan, Helm CLI'daki `set` bayrağı kullanılarak bir sürümü kurduğunuzda ya da yükselttiğinizde geçersiz kılınabilir.

- [values.yaml](./charts/whoami/values.yaml) - whoami uygulaması için tüm değişken adlarını, varsayılan değerlerle birlikte içerir

📋 Aynı whoami chart'ından `whoami-custom` adında yeni bir sürüm kurun. Replika sayısını 1'e ve Service portunu `30038`'e ayarlayın.

<details>
  <summary>Nasıl yapılır?</summary>

Değişken adını ve değerini sağlayarak birden fazla `set` bayrağı kullanabilirsiniz:

```
helm install whoami-custom --set replicaCount=1 --set serviceNodePort=30038 labs/helm/charts/whoami
```

</details><br/>

Uygulamanın yeni sürümünün dağıtıldığını doğrulayın:

```
helm ls

kubectl get pods -l component=server -L app
```

> `whoami-custom` uygulama etiketine sahip bir Pod ve `whoami-default` etiketine sahip iki Pod görmelisiniz.

Yeni Service'iniz belirtilen portta dinliyor olmalı:

```
curl localhost:30038
```

## Özel değerlerle bir sürümü yükseltmek

Helm CLI ile bir sürümü yükseltebilirsiniz. Bunu yeni bir chart sürümüne güncellemek ya da aynı chart'ı kullanıp dağıtılan değerleri değiştirmek için yaparsınız.

custom sürümü güncellemeyi deneyin, sunucu modu için yeni bir değer ayarlayarak:

```
# bu başarısız olacak:
helm upgrade whoami-custom --set serverMode=V labs/helm/charts/whoami
```

> Kurulumdaki özel değerler yeniden kullanılmaz. Yükseltme, port değerini özel olandan varsayılana değiştirmeye çalışır, ki o zaten diğer sürümden kullanımda.

📋 Yükseltme komutunu tekrarlayın, ama Helm'in orijinal kurulum komutundaki değerleri yeniden kullanması için bir bayrak ekleyin.

<details>
  <summary>Nasıl yapılır?</summary>

[Helm upgrade seçenekleri](https://helm.sh/docs/helm/helm_upgrade/#options) `reuse-values` bayrağını sağlar:

```
helm upgrade whoami-custom --reuse-values --set serverMode=V labs/helm/charts/whoami
```

</details><br/>

> Artık kurulumdaki özel port yeniden kullanılır ve yalnızca sunucu modu değişir.

Uygulamayı şimdi deneyin:

```
curl localhost:30038
```

custom kurulumu için ReplicaSet'leri kontrol edin, Helm'in yalnızca Kubernetes nesnelerinde değişiklik yaptığını görebilirsiniz - Deployment güncellendi ve değişikliği olağan şekilde rollout etti:

```
kubectl get rs -l app=whoami-custom
```


📋 Helm'i sürümleri geri almak için de kullanabilirsiniz. custom uygulamanın geçmişini kontrol edin ve ilk revizyona geri alın.

<details>
  <summary>Nasıl yapılır?</summary>

[history](https://helm.sh/docs/helm/helm_history/) komutu sürümün tüm revizyonlarını listeler ve [rollback](https://helm.sh/docs/helm/helm_rollback/) komutu önceki bir revizyona geri döner.

```
helm history whoami-custom

helm rollback whoami-custom 1
```

</details><br/>

Geri almadan sonra ReplicaSet'leri kontrol edin, orijinalin tekrar ölçeklendiğini göreceksiniz:

```
kubectl get rs -l app=whoami-custom
```

Ve uygulama "sessiz" sunucu moduyla çalışıyor:

```
curl localhost:30038
```

## Chart repository'leri kullanmak

Bazı ekipler kendi uygulamalarını paketlemek için Helm kullanır - diğerleri YAML dosyalarına bağlı kalır ve Helm'i yalnızca üçüncü taraf uygulamaları dağıtmak için kullanır.

[Prometheus](https://prometheus-community.github.io/helm-charts/) ve [Nginx Ingress Controller](https://kubernetes.github.io/ingress-nginx/deploy/#using-helm) gibi projeler paketleri Helm chart'ı olarak yayınlar, ki bu üretim kalitesinde bir sürümü kurmanızı kolaylaştırır.

Chart'lar repository'lerde yayınlanır, ki açık (public) ya da özel olabilir. Basit bir repo ekleyerek başlayın:

```
helm repo ls

helm repo add kiamol https://kiamol.net

helm repo update
```

> Chart repository'leri eklemek ve güncellemek, Linux'taki APT ve APK gibi paket yöneticilerine benzer.

📋 Repository'lerde `vweb` adlı bir chart arayın ve `2.0.0` sürümü chart'ının varsayılan değerlerini listeleyin.

<details>
  <summary>Nasıl yapılır?</summary>

search komutu tüm repolara bakar:

```
helm search repo vweb --versions
```

> Her satır için iki sürüm numarası var - uygulama sürümü ve chart sürümü. Chart'lar bağımsız evrilebilir, dolayısıyla aynı uygulama sürümünün birden fazla chart'ı olabilir.

Varsayılan değerler chart'ta paketlenir ve repo adı ile chart ayrıntılarını kullanarak CLI'dan yazdırabilirsiniz:

```
helm show values kiamol/vweb --version 2.0.0
```

</details><br/>

Values dosyası YAML'dır, dolayısıyla yorum içerebilir - kullanıcılar için çok yararlı.

📋 `kiamol/vweb` chart'ından `2.0.0` sürümünde `vweb` adında bir sürüm kurun, 30039 portunu dinleyen bir NodePort service kullanarak.

<details>
  <summary>Nasıl yapılır?</summary>

Aynı install komutu, chart sürümünü belirterek ve konum repo adını içerir:

```
helm install --set replicaCount=1 --set serviceType=NodePort --set servicePort=30039 vweb kiamol/vweb --version 2.0.0
```

</details><br/>

Dağıtımı doğrulamak için Service'leri listeleyin:

```
kubectl get svc -l app.kubernetes.io/instance=vweb
```

> Uygulamaya http://localhost:30039 adresinden göz atabilmelisiniz. Pek heyecan verici değil.

Yükseltmeler daha yeni bir sürüm kullanmak zorunda değildir. Bu uygulamanın `1.0.0` sürümü chart'ına düşürebilirsiniz, ama düşündüğünüzü yapmayabilir.

📋 `1.0.0` sürümü için varsayılan değerleri kontrol edin ve o sürüme yükseltin. Siteye şimdi nasıl erişiyorsunuz?

<details>
  <summary>Nasıl yapılır?</summary>

```
helm show values kiamol/vweb --version 1.0.0

# v1 chart'ı service tipini seçmenize izin vermez, yalnızca portu

helm upgrade --reuse-values vweb kiamol/vweb --version 1.0.0
```

</details><br/>

> "Yükseltme" çalışır, ama v1 chart'ının Service tipi için bir değişkeni yoktur, LoadBalancer olarak sabittir. Uygulama hâlâ http://localhost:30039 adresinde mevcut, ama yalnızca kümeniz LoadBalancer service'lerini destekliyorsa.

## Lab

Bir chart'taki varsayılanları geçersiz kılmak için, çok sayıda `set` argümanı kullanmak yerine yerel bir values dosyası kullanabilirsiniz.

Bu values dosyası, yerel bir ortamda Nginx ingress controller chart'ı için uygundur:

- [labs/helm/ingress-nginx/dev.yaml](./ingress-nginx/dev.yaml)

Nginx Ingress controller'ı açık (public) Helm chart'ından, uygulamanın en az `1.3.0` sürümünü kullanarak kurun. `ingress` adında yeni bir namespace kullanın. HTTP uç noktasına göz atın ve Nginx'ten bir yanıt aldığınızı doğrulayın.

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

Tüm Helm sürümlerini kaldırın:

```
helm uninstall vweb whoami-custom whoami-default

helm uninstall ingress-nginx -n ingress

kubectl delete ns ingress
```
