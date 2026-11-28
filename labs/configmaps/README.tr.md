---
title: ConfigMap'ler
lang: tr
slug: configmaps
section: modelling
order: 1
duration: 40
requires: [kubernetes]
status: updated
upstream: labs/configmaps
---
# Uygulamaları ConfigMap'lerle Yapılandırmak

[ConfigMap'lerde](https://kubernetes.io/docs/concepts/configuration/configmap/) yapılandırma ayarlarını saklamanın iki yolu vardır - ya ortam değişkenleri olarak açığa çıkaracağınız anahtar-değer çiftleri olarak ya da container dosya sisteminde dosyalar olarak açığa çıkaracağınız metin verisi olarak.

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

- [ConfigMap](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#configmap-v1-core)

<details>
  <summary>YAML'a genel bakış</summary>

## ConfigMap ve Pod YAML - ortam değişkenleri kullanmak

Anahtar-değer çiftleri YAML'da şöyle tanımlanır:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: configurable-env
data:
  Configurable__Environment: uat
```

Meta veri standarttır - ayarları yüklemek için ConfigMap'in adını Pod spec'inde referans vereceksiniz.

* `data` - iki nokta üst üste ile ayrılmış, anahtar-değer çiftleri olarak ayar listesi

Pod spec'inde bir referans eklersiniz:

```
spec:
  containers:
    - name: app
      image: ghcr.io/yasinoz/sixeyed/configurable:21.04
      envFrom:
        - configMapRef:
            name: configurable-env
```

* `envFrom` - kaynaktaki tüm değerleri ortam değişkenleri olarak yükle

## ConfigMap ve Pod YAML - container dosya sistemini kullanmak

Metin dosyaları aynı YAML yapısında, her dosya için bir girdiyle tanımlanır:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: configurable-override
data:
  override.json: |-
    {
      "Configurable": {
        "Release": "21.04.01"
      }
    }
```

> Boşluklara dikkat - dosya verisinin dosya adından bir durak daha fazla girintili olması gerekir

API spec'i aynıdır, ama bu biçimde:

* `data` - dosya listesi, dosya adı ayarlı ve içerik `|-` ayırıcısının ardından

Pod spec'inde tüm değerleri container dosya sistemine volume mount olarak yükleyebilirsiniz:

```
spec:
  containers:
    - name: app
      image: ghcr.io/yasinoz/sixeyed/configurable:21.04
      volumeMounts:
        - name: config-override
          mountPath: "/app/config"
          readOnly: true
  volumes:
    - name: config-override
      configMap:
        name: configurable-override
```

Volume'lar Pod seviyesinde tanımlanır - Pod ortamının parçası olan depolama birimleridir. Depolama birimini bir mount kullanarak container dosya sistemine yüklersiniz.

* `volumes` - yüklenecek depolama birimleri listesi, ConfigMap, Secret ya da başka tipler olabilir
* `volumeMounts` - container dosya sistemine mount edilecek volume listesi
* `volumeMounts.name` - volume'un adıyla eşleşir
* `volumeMounts.mountPath` - volume'un açığa çıktığı dizin yolu
* `volumeMounts.readOnly` - volume'un salt okunur mu düzenlenebilir mi olduğu bayrağı

</details><br/>

## Yapılandırılabilir demo uygulamasını çalıştırmak

Bu lab için demo uygulaması, birden fazla kaynaktan gelen yapılandırmayı birleştirme mantığına sahiptir.

Varsayılanlar Docker imajı içindeki `appsettings.json` dosyasına gömülüdür - varsayılanları görmek için hiç yapılandırma uygulanmamış bir Pod çalıştırın:

```
kubectl run configurable --image=ghcr.io/yasinoz/sixeyed/configurable:21.04 --labels='kubernetes.courselabs.co=configmaps'

kubectl wait --for=condition=Ready pod configurable

kubectl port-forward pod/configurable 8080:80
```

> Bunlar hızlı test ya da hata ayıklama için kullanışlı komutlar, ama gerçek hayatta hepsi YAML'dır

Uygulamayı http://localhost:8080 adresinde (ya da uzak bir kümeniz varsa node'unuzun IP adresinde) kontrol edin.

Container imajındaki JSON dosyasından gelen varsayılan yapılandırma ayarlarını görürsünüz. Ortam değişkenleri Dockerfile'dan, artı container işletim sistemi ve bazıları Kubernetes tarafından ayarlanmış olarak gelir.

📋 port-forward'dan çıkın ve Pod'u kaldırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
# komuttan çıkmak için Ctrl-C

kubectl delete pod configurable
```

</details><br />

## Pod spec'inde ortam değişkenleriyle yapılandırma ayarlamak

Pod spec'i, yapılandırmayı uyguladığınız yerdir:

- [deployment.yaml](specs/configurable/deployment.yaml) şablon Pod spec'ine bir ortam değişkeniyle bir yapılandırma ayarı ekler.

📋 Uygulamayı `labs/configmaps/specs/configurable/` klasöründen dağıtın

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/configmaps/specs/configurable/
```

</details><br />

Ortam değişkeninin ayarlandığını Pod container'ının içinde `printenv` çalıştırarak kontrol edebilirsiniz:

```
kubectl exec deploy/configurable -- printenv | grep __
```

> `Configurable__Release=24.01.1` görmelisiniz

📋 Bunu Service'inizden uygulamaya göz atarak doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

```
# Service ayrıntılarını yazdırın:
kubectl get svc -l app=configurable
```

</details><br />

## ConfigMap'lerde ortam değişkenleriyle yapılandırma ayarlamak

Pod spec'lerindeki ortam değişkenleri, özellik bayrakları gibi tekil ayarlar için iyidir. Genellikle çok sayıda ayarınız olacak ve bir ConfigMap kullanacaksınız:

- [configmap-env.yaml](specs/configurable/config-env/configmap-env.yaml) - birden fazla ortam değişkenine sahip bir ConfigMap
- [deployment-env.yaml](specs/configurable/config-env/deployment-env.yaml) - ConfigMap'i ortam değişkenlerine yükleyen bir Deployment

```
kubectl apply -f labs/configmaps/specs/configurable/config-env/
```

> Bu, yeni bir ConfigMap oluşturur ve Deployment'ı günceller. Deployment'ın Pod'ları yönetmek için hangi nesneyi kullandığını hatırlıyor musunuz?

📋 Güncellenen Pod'da ayarlanan ortam değişkenlerini yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl exec deploy/configurable -- printenv | grep __
```

</details><br />

> Sürümün artık `24.01.2` olduğunu ve yeni bir ayar `Configurable__Environment=uat` olduğunu görmelisiniz

## ConfigMap'lerde dosyalarla yapılandırma ayarlamak

Ortam değişkenleri de sınırlıdır. Tüm süreçlere görünürler, dolayısıyla hassas bilgi sızdırma potansiyeli vardır. Aynı anahtarlar farklı süreçler tarafından kullanılırsa çakışmalar da olabilir.

Dosya sistemi, yapılandırma için daha güvenilir bir depodur; dosyalar için izinler ayarlanabilir ve iç içe ayarlarla daha karmaşık yapılandırmaya olanak tanır.

Demo uygulaması, ortam değişkenlerinin yanı sıra JSON yapılandırması da kullanabilir ve bir override dosyasından ek ayarlar yüklemeyi destekler:

- [configmap-json.yaml](specs/configurable/config-json/configmap-json.yaml) - yapılandırma ayarlarını bir JSON veri öğesi olarak saklar
- [deployment-json.yaml](specs/configurable/config-json/deployment-json.yaml) JSON'u bir volume mount olarak **ve** ortam değişkenlerini yükler

```
kubectl apply -f labs/configmaps/specs/configurable/config-json/
```

> Web uygulamasını yenileyin, `config/override.json` dosyasından gelen yeni ayarları göreceksiniz

📋 ConfigMap'ten `/app/config` yoluna yüklenen dosyayı görmek için container'ın içindeki dosya sistemini kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

Container dosya sistemini `exec` komutlarıyla keşfedin:

```
kubectl exec deploy/configurable -- ls /app/

kubectl exec deploy/configurable -- ls /app/config/

kubectl exec deploy/configurable -- cat /app/config/override.json
```

> İlk JSON dosyası container imajından, ikincisi ConfigMap volume mount'undan.

</details><br />

Yine de bir şey tam doğru değil - sürüm ayarı hâlâ ortam değişkeninden geliyor:

```
kubectl exec deploy/configurable -- cat /app/config/override.json

kubectl exec deploy/configurable -- printenv | grep __
```

> Bu uygulamadaki yapılandırma hiyerarşisi ortam değişkenlerini dosyalardaki ayarların önüne koyar, dolayısıyla üzerine yazılırlar. Yapılandırmayı doğru modellemek için uygulamalarınızın hiyerarşisini anlamanız gerekecek.

## Lab

Yapılandırmayı ConfigMap YAML'ında eşlemek iyi çalışır ve tüm uygulamanızı `kubectl apply` ile dağıtabileceğiniz anlamına gelir. Ama her kuruma uymaz ve Kubernetes, ConfigMap'leri değerlerden ve yapılandırma dosyalarından doğrudan - hiç YAML olmadan - oluşturmayı da destekler.

[deployment-lab.yaml](specs/configurable/lab/deployment-lab.yaml)'deki Deployment'ı desteklemek için iki yeni ConfigMap oluşturun ve şu değerleri ayarlayın:

- Ortam değişkeni `Configuration__Release=21.04-lab`
- JSON ayarı `Features.DarkMode=true`

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___
## **EKSTRA** Volume mount'lara dikkat edin

<details>
  <summary>Volume mount'lar mevcut dizinlerin üzerine yazabilir </summary>

ConfigMap'leri volume mount'lara yüklemek çok güçlüdür, ama dikkat edilmesi gereken birkaç tuzak vardır:

1. ConfigMap'i güncellemek bir Pod değişimini tetiklemez; yeni dosya içeriği volume mount'a yüklenir, ama container'daki uygulama yalnızca başlangıçta yapılandırma dosyalarını okuyorsa bunu göz ardı edebilir;

2. Volume'lar bir volume mount'un hedef yoluna birleştirilmez - dizin zaten varsa, volume mount onu volume'un içeriğiyle **değiştirir**.

Volume mount'ları yanlış yaparsanız uygulamanızı kolayca bozabilirsiniz:

- [deployment-broken.yaml](specs/configurable/config-broken/deployment-broken.yaml) - bir ConfigMap'i, imajdaki asıl uygulama klasörünün üzerine yazan `/app` dizinine mount eder

```
kubectl apply -f labs/configmaps/specs/configurable/config-broken/

kubectl get pods -l app=configurable --watch
```

> Yeni bir Pod oluşturulur, hata verir ve CrashLoopBackoff'a girer.

```
# Ctrl-C

kubectl logs -l app=configurable,broken=bad-mount
```

> Mount tüm uygulama klasörünü değiştirir, dolayısıyla çalıştırılacak uygulama yoktur :)

Ama orijinal Pod değiştirilmez:

```
kubectl get replicaset -l app=configurable 
```

> Deployment nesnesi, yenisi arzu edilen kapasiteye ulaşana kadar eski ReplicaSet'in ölçeğini düşürmez. Bir Deployment kullanmak, uygulamanızı bunun gibi sorunlardan korur.

</details>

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
kubectl delete configmap,deploy,svc,pod -l kubernetes.courselabs.co=configmaps
```
