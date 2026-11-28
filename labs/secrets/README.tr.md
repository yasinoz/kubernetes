---
title: Secret'ler
lang: tr
slug: secrets
section: modelling
order: 2
duration: 40
requires: [kubernetes]
status: updated
upstream: labs/secrets
---
# Uygulamaları Secret'lerle Yapılandırmak

ConfigMap'ler hemen hemen her uygulama yapılandırma sistemi için esnektir, ama hassas veri için uygun değildirler. ConfigMap içeriği, kümenize erişimi olan herkese düz metin olarak görünür.

Hassas bilgi için Kubernetes'in [Secret'leri](https://kubernetes.io/docs/concepts/configuration/secret/) vardır. API çok benzerdir - içeriği Pod container'ında ortam değişkenleri ya da dosyalar olarak açığa çıkarabilirsiniz - ama Secret'lerin etrafında ek koruma önlemleri vardır.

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

- [Secrets](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#secret-v1-core)

<details>
  <summary>YAML'a genel bakış</summary>

## Secret'ler ve Pod YAML - ortam değişkenleri

Secret değerleri base-64 ile kodlanıp YAML verisinde ayarlanabilir:

```
apiVersion: v1
kind: Secret
metadata:
  name: configurable-secret-env
data:
  Configurable__Environment: cHJlLXByb2QK
```

Meta veri standarttır - ayarları yüklemek için Secret'in adını Pod spec'inde referans vereceksiniz.

* `data` - iki nokta üst üste ile ayrılmış ve değerleri base-64 kodlanmış, anahtar-değer çiftleri olarak ayar listesi

Pod spec'inde bir referans eklersiniz:

```
spec:
  containers:
    - name: app
      image: ghcr.io/yasinoz/sixeyed/configurable:21.04
      envFrom:
        - secretRef:
            name: configurable-secret-env
```

* `envFrom` - kaynaktaki tüm değerleri ortam değişkenleri olarak yükle

</details><br />

## Kodlanmış YAML'dan Secret oluşturmak

Uygulamanızı Secret kullanacak şekilde modellemek ConfigMap'lerle aynıdır - ortam değişkenleri yüklemek ya da volume mount etmek.

Container ortamında Secret değerleri düz metin olarak sunulur.

Yapılandırılabilir uygulamayı ConfigMap kullanarak dağıtarak başlayın:

```
kubectl apply -f labs/secrets/specs/configurable
```

📋 Bir ConfigMap'in ayrıntılarını kontrol edin, tüm değerleri düz metin olarak görebilirsiniz.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get configmaps

kubectl describe cm configurable-env
```

> Hassas veriyi orada istememenizin sebebi bu.

</details><br />

Bu YAML, kodlanmış bir değerden bir Secret oluşturur ve onu bir Deployment'taki ortam değişkenlerine yükler:

- [secret-encoded.yaml](specs/configurable/secrets-encoded/secret-encoded.yaml) - kodlanmış değerlerle `data` kullanır
- [deployment-env.yaml](specs/configurable/secrets-encoded/deployment-env.yaml) - Secret'i ortam değişkenlerine yükler

```
kubectl apply -f labs/secrets/specs/configurable/secrets-encoded
```

> Web sitesine göz atın, `Configurable:Environment` için düz metin değeri görebilirsiniz

## Düz metin YAML'dan Secret oluşturmak

base-64'e kodlamak zahmetlidir ve size verinizin güvende olduğu yanılsamasını verir. Kodlama şifreleme değildir ve base-64'ü kolayca çözebilirsiniz.

Hassas veriyi düz metin YAML'da saklamak isterseniz bunu da yapabilirsiniz. Bunu yalnızca YAML'ınız kilitliyken yaparsınız:

- [secret-plain.yaml](specs/configurable/secrets-plain/secret-plain.yaml) - düz metin değerlerle `stringData` kullanır
- [deployment-env.yaml](specs/configurable/secrets-plain/deployment-env.yaml) - Secret'i ortam değişkenlerine yükler

```
kubectl apply -f labs/secrets/specs/configurable/secrets-plain
```

> Siteyi yenileyin, güncellenen yapılandırma değerini göreceksiniz

## base-64 Secret değerleriyle çalışmak

Secret'ler container ortamının içinde her zaman düz metin olarak sunulur.

<details>
  <summary>Kubernetes veritabanında şifrelenmiş **olabilirler**</summary>

Ama bu varsayılan kurulum değildir. Kubernetes'i Hashicorp Vault ve Azure KeyVault gibi üçüncü taraf güvenli depolarla da entegre edebilirsiniz ([Secrets CSI driver](https://secrets-store-csi-driver.sigs.k8s.io) ve [external-secrets](https://github.com/external-secrets/kubernetes-external-secrets) projeleri popüler seçeneklerdir).

</details><br/>

Kubectl her zaman Secret'leri base-64 kodlanmış gösterir, ama bu yalnızca temel bir güvenlik önlemidir.

_Windows'ta base64 komutu yoktur, dolayısıyla **Windows'taysanız** şu PowerShell scriptini çalıştırın:_

```
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope Process -Force

. ./scripts/windows-tools.ps1
```

> Bu yalnızca mevcut PowerShell oturumunuzu etkiler, sisteminizde kalıcı bir değişiklik yapmaz.

Bir Secret'ten veri öğesini alıp düz metne çözebilirsiniz:

```
kubectl describe secret configurable-env-plain

kubectl get secret configurable-env-plain -o jsonpath="{.data.Configurable__Environment}"

kubectl get secret configurable-env-plain -o jsonpath="{.data.Configurable__Environment}" | base64 -d
```

> Üretimde kümenizin Secret'leri durağan halde (at rest) nasıl güvenceye aldığını anlamanız gerekecek. Ayrıca Kubectl'de kimin Secret'lerle çalışabileceğini sınırlamak için Rol Tabanlı Erişim Kontrolü'nü ([RBAC lab'ında](../rbac/README.md) öğrenebilirsiniz) kullanacaksınız.

## Dosyalardan Secret oluşturmak

Bazı kurumların ayrı yapılandırma yönetimi ekipleri vardır. Ham hassas veriye erişimleri vardır ve Kubernetes'te Secret'lerin yönetimine sahip olurlar.

Ürün ekibi, Secret'lere ve ConfigMap'lere referans veren Deployment YAML'ına sahip olur. İş akışı ayrıştırılır, dolayısıyla DevOps ekibi hassas veriye erişimi olmadan uygulamayı dağıtıp yönetebilir.

Yerel diskinizde secret'lere erişimi olan yapılandırma yönetimi ekibini oynayın:

- [configurable.env](secrets/configurable.env ) - ortam değişkenleri yüklemek için bir .env dosyası
- [secret.json](secrets/secret.json) - bir volume mount olarak yüklemek için bir JSON dosyası

📋 `labs/secrets/secrets`'teki dosyalardan secret'ler oluşturun.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl create secret generic configurable-env-file --from-env-file ./labs/secrets/secrets/configurable.env 

kubectl create secret generic configurable-secret-file --from-file ./labs/secrets/secrets/secret.json
```

</details><br/>

Şimdi DevOps ekibini oynayın, zaten var olan secret'leri kullanarak uygulamayı dağıtın:

- [deployment.yaml](specs/configurable/secrets-file/deployment.yaml) - o Secret'lere referans verir

```
kubectl apply -f ./labs/secrets/specs/configurable/secrets-file
```

> Uygulamaya göz atın, artık başka bir yapılandırma kaynağını görebilirsiniz - `secret.json` dosyası

## Lab

Volume mount'lara yüklenen yapılandırma Kubernetes tarafından yönetilir. Kaynak ConfigMap ya da Secret değişirse, Kubernetes değişikliği container dosya sistemine iter.

Ama Pod'un içindeki uygulama mount'u dosya güncellemeleri için kontrol etmeyebilir, dolayısıyla bir yapılandırma değişikliğinin parçası olarak, Pod'ları yeniden oluşturup yeni yapılandırmayı yüklemek için Deployment'ın bir rollout'unu zorlamanız gerekir.

Bu pek iyi bir seçenek değil - adımların unutulması riskiyle çok aşamalı bir güncelleme süreci oluşturur. Bir Secret'e YAML'da değişiklik uyguladığınızda Deployment rollout'unun aynı güncellemenin parçası olarak gerçekleşmesi için alternatif bir yaklaşım bulun.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___
## **EKSTRA** Ortam değişkeni geçersiz kılmaları

<details>
  <summary>env ve envFrom hiyerarşisini anlamak</summary>

Pod spec'inizde genellikle birden fazla yapılandırma kaynağınız olacak. Yapılandırma hızla yayılır ve onu mümkün olduğunca merkezileştirmek mantıklıdır - tüm uygulamalarınız aynı loglama yapılandırmasını kullanıyorsa, bunu tek bir ConfigMap'te saklayın ve tüm Deployment'larda kullanın.

Yapılandırmayı parçalara ayırmak yönetimi kolaylaştırır, ama öncelik sırasını bilmek için farklı kaynakların nasıl birleştirildiğini anlamanız gerekir. Farklı kaynakların önceliğine uygulama mantığınız karar verir, ama çakışan ortam değişkenlerinin önceliğine Kubernetes karar verir.

Aynı anahtar `env` ve `envFrom`'da belirirse, öncelik sırası şudur:

- Pod spec'indeki `env` > `envFrom` Secret'ler > `envFrom` ConfigMap'ler

- [configmap-env.yaml](specs/configurable/secrets-overlapping/configmap-env.yaml) iki ayara sahip, biri şunla değiştirilecek:
- [secret-plain.yaml](specs/configurable/secrets-overlapping/secret-plain.yaml) o da iki ayara sahip, biri şunla değiştirilecek:
- [deployment-env.yaml](specs/configurable/secrets-overlapping/deployment-env.yaml)

```
kubectl apply -f ./labs/secrets/specs/configurable/secrets-overlapping
```

Göz atın, öncelik sırasını iş başında göreceksiniz.

</details><br/>

___

## **EKSTRA** Yapılandırma güncellemelerini yönetmek

<details>
  <summary>Değişiklikleri elle rollout etmek</summary>

Bazı uygulamalar yapılandırmanın **sıcak yeniden yüklemesini (hot reload)** destekler - yapılandırma dosyalarını izlerler ve içerik değişirse ayarları otomatik yeniden yüklerler.

Diğerleri ayarları yalnızca başlangıçta yükler ve bir ConfigMap ya da Secret'teki dosya içeriğini değiştirirseniz uygulama yeniden yüklemez.

> Bu yalnızca volume mount ile yüklediğiniz yapılandırma içindir - ortam değişkenleri Pod'un ömrü boyunca statiktir

Uygulamanızın sıcak yeniden yükleme yaptığını biliyorsanız güncelleme süreciniz basittir, yalnızca değişen ConfigMap ya da Secret'i uygulayın ve bekleyin.

Kubernetes içeriği önbelleğe alır, dolayısıyla tüm node'ların en son içeriği alması ve uygulamanın değişikliği dosya sisteminde görmesi birkaç dakika sürer.

Web uygulamasını yeni bir ayarla dağıtın:

```
kubectl apply -f labs/secrets/specs/configurable/secrets-update
```

> Web uygulamanızdaki değeri kontrol edin - secrets.json bölümünde `Configurable__ConfigVersion=v1` görmelisiniz

Şimdi [v1-update](specs/configurable/secrets-update/v1-update/secret-plain.yaml)'teki güncellenen yapılandırmayı dağıtın:

```
kubectl apply -f labs/secrets/specs/configurable/secrets-update/v1-update
```

Uygulamayı yenileyin, hâlâ eski değeri gösterecek. Güncelleme için geçen süre, Kubernetes [Secret önbellek politikasına](https://kubernetes.io/docs/concepts/configuration/secret/#mounted-secrets-are-updated-automatically) **ve** uygulamanın yaptığı her türlü önbelleklemeye bağlıdır.

Dosya içeriğinin Pod'da güncellenip güncellenmediğini kontrol edin:

```
kubectl exec deploy/configurable -- cat /app/secrets/secret.json
```

Dosya içeriği güncelleniyor ama uygulama değişmiyorsa, sıcak yeniden yüklemeyi desteklemiyor ya da çok agresif önbellekliyor olabilir. Bir Deployment'taki tüm Pod'lara `rollout restart` komutuyla bir güncellemeyi zorlayabilirsiniz:

```
kubectl rollout restart deploy/configurable 
```

> Artık site en son sürümü gösterecek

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
kubectl delete all,cm,secret -l kubernetes.courselabs.co=secrets
```
