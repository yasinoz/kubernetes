---
title: Admission
lang: tr
slug: admission
section: advanced
order: 2
duration: 55
requires: [kubernetes]
status: needs-review
upstream: labs/admission
---
# Admission Kontrolü

Admission kontrolü, iş yüklerinin kümede çalışmasına izin verme - ya da engelleme - sürecidir. Bunu kendi kurallarınızı uygulamak için kullanabilirsiniz. Onaylı bir registry'den imaj kullanmadıkça tüm container'ları engellemek ya da spec'inde kaynak limitleri içermeyen Pod'ları engellemek isteyebilirsiniz.

Bunu admission controller webhook'larıyla yapabilirsiniz - kümenin içinde çalışan ve nesneler oluşturulduğunda kuralları uygulamak için API tarafından çağrılan HTTP sunucuları. Admission controller'lar kendi mantığınızı kullanabilir ya da [Open Policy Agent](https://www.openpolicyagent.org) gibi standart bir araç kullanabilir.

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

Süre: yaklaşık 55 dakika.

Bir **Kubernetes kümesi** çalışıyor olmalı. Docker Desktop bir tane sunar:
*Settings -> Kubernetes -> Enable Kubernetes*. Kontrol edin:

```
kubectl get nodes
```

`STATUS` değeri `Ready` olan en az bir node görmelisiniz. Komut takılıyor ya da
hata veriyorsa küme hâlâ başlıyordur - bir dakika verip tekrar deneyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## Kaynaklar

- [Admission controller'ları kullanmak](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [Webhook sunucuları için kendinden imzalı SSL sertifikaları oluşturmak](https://cert-manager.io/docs/concepts/ca-injector/)
- [OPA Gatekeeper](https://open-policy-agent.github.io/gatekeeper/website/docs/)
- [Gatekeeper politika kütüphanesi](https://github.com/open-policy-agent/gatekeeper-library)

## HTTPS üzerinden küme-içi webhook sunucuları

Admission controller webhook'ları size en fazla esnekliği verir, çünkü istediğiniz herhangi bir kodu çalıştırabilirsiniz. Onları genellikle kümenin içinde standart Deployment ve Service nesneleri kullanarak çalıştırırsınız.

**Ama** Kubernetes API sunucusu webhook'ları yalnızca güvenilir bir sertifika kullanarak HTTPS üzerinden sunuluyorlarsa çağırır. Bunu yapmanın güzel bir yolu, TLS sertifikaları üreten ve onları Secret olarak oluşturan bir CNCF projesi olan [cert-manager](https://cert-manager.io) iledir.

- [cert-manager/v1.21.2.yaml](./specs/cert-manager/v1.21.2.yaml) - cert-manager dökümanlarından, Certificate'ler oluşturmak için özel kaynakları ve yöneticiyi çalıştırmak için tüm RBAC, Service ve Deployment'ları içerir. Karmaşık - ama sertifikaları kendiniz yönetmekten kesinlikle daha iyi

_cert-manager'ı dağıtın:_

```
kubectl apply -f labs/admission/specs/cert-manager
```

cert-manager, sertifikaların nasıl oluşturulacağını tanımlamak için _Issuer_'lar kullanır. Bunu gerçek bir sertifika sağlayıcısı - örneğin Let's Encrypt - kullanacak şekilde yapılandırabilirsiniz, ama biz kendinden imzalı bir issuer kullanacağız:

- [issuers/self-signed.yaml](./specs/cert-manager/issuers/self-signed.yaml) - issuer'ı oluşturur; bu özel bir kaynak ama bu spec özel bir yapılandırma gerektirmez

📋 Issuer'ı oluşturun ve ayrıntıları yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

Özel bir kaynak, ama Kubernetes'e göre hepsi YAML:

```
kubectl apply -f labs/admission/specs/cert-manager/issuers
```

Ve onunla olağan şekilde çalışırsınız:

```
kubectl get issuers

kubectl describe issuer selfsigned
```

Issuer'ın kullanıma hazır olduğunu gösteren durum dahil bol çıktı göreceksiniz.

</details><br/>

Admission controller'ımız, webhook API spec'iyle eşleşecek şekilde oluşturulmuş bir NodeJS web uygulaması ([GitHub'da kaynak kod](https://github.com/sixeyed/kiamol/tree/master/ch16/docker-images/admission-webhook/src)):

- [webhook-server/admission-webhook.yaml](./specs/webhook-server/admission-webhook.yaml) - bir Deployment ve Service tanımlar. RBAC ya da özel izin yok, bu bağımsız bir web sunucusu - ama HTTPS altında çalışır, TLS sertifikasını bir Secret'te bulmayı bekler

- [webhook-server/certificate.yaml](./specs/webhook-server/certificate.yaml) - sertifikayı kendinden imzalı issuer kullanarak oluşturur ve onu Pod'un kullanmayı beklediği Secret'te saklar. cert-manager bu sertifikayı oluşturup döndürmekle ilgilenecek.

📋 Webhook sunucusunu dağıtın ve sertifika Secret'inin oluşturulduğunu doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

Spec'ler `webhook-server` klasöründe:

```
kubectl apply -f labs/admission/specs/webhook-server
```

Sertifika nesnelerini kontrol edin:

```
kubectl get certificates
```

Sertifikanın _Ready_ olduğunu ve çıktının saklandığı Secret adını gösterdiğini görmelisiniz:

```
kubectl describe secret admission-webhook-cert
```

Secret, TLS sertifikasını ve anahtarını ve issuer için CA sertifikasını içerir.

</details><br/>

Bu yalnızca standart bir web sunucusu, dolayısıyla HTTPS kurulumunu bir sleep Pod'u çalıştırarak test edebiliriz:

```
kubectl apply -f labs/admission/specs/sleep

# burada bir güvenlik hatası alacaksınız:
kubectl exec sleep -- curl https://admission-webhook.default.svc
```

> Hata, sertifikanın uygulandığı ama curl'ün issuer'a güvenmediği anlamına gelir

## Doğrulayıcı (Validating) Webhook'lar

Admission controller çalışıyor, ama henüz bir şey yapmıyor. Kubernetes API sunucusunun çağırması için bir webhook olarak yapılandırılması gerekiyor:

- [validatingWebhookConfiguration.yaml](./specs/validating-webhook/validatingWebhookConfiguration.yaml) - Pod'lar oluşturulduğunda ya da güncellendiğinde Kubernetes'i webhook'u `/validate` yolunda çağıracak şekilde yapılandırır; annotation, kendinden imzalı sertifikayı güvenilir olarak yapılandırmak için orada.

Bu bir doğrulayıcı webhook - sunucudaki mantık, spec'in `automountServiceAccountToken` alanını `false` olarak ayarlamadığı herhangi bir Pod'un oluşturulmasını engelleyecek.

Doğrulayıcı webhook'u uygulayın:

```
kubectl apply -f labs/admission/specs/validating-webhook
```

Ayrıntıları kontrol edin, cert-manager'ın oluşturduğu sertifikadan CA sertifikasını uyguladığını göreceksiniz:

```
kubectl describe validatingwebhookconfiguration servicetokenpolicy
```

Artık webhook çalışıyor, Kubernetes kuralları karşılamayan hiçbir Pod'u çalıştırmayacak - şu [whoami uygulaması Deployment'ındaki](./specs/whoami/deployment.yaml) gibi.

Uygulama nesnelerini oluşturun:

```
kubectl apply -f labs/admission/specs/whoami
```

📋 Uygulama çalışmayacak. Admission controller'ın ürettiği hata mesajını bulmak için hatayı ayıklayın.

<details>
  <summary>Nasıl yapılır?</summary>

Deployment'ı kontrol edin:

```
kubectl get deploy whoami

kubectl describe deploy whoami
```

İki Pod olmalı, ama hiçbiri hazır değil. Olaylar ReplicaSet'in oluşturulduğunu ve ölçeklendiğini gösterir, dolayısıyla burada hata yok.

RS'i kontrol edin:

```
kubectl describe rs -l app=whoami
```

Burada admission controller'dan gelen mesajı görürsünüz: _Error creating: admission webhook "servicetokenpolicy.courselabs.co" denied the request: automountServiceAccountToken must be set to false_

</details><br/>


Bu uygulama kendini düzeltmeyecek - ReplicaSet Pod oluşturmayı denemeye devam edecek ve onlar admission controller tarafından reddedilmeye devam edecek.

Çalıştırmak için Pod spec'ini değiştirmeniz gerekir - Deployment'ı düzenleyebilir ya da doğrulama kurallarını karşılayan [yeni bir spec](./specs/whoami/fix/deployment.yaml) uygulayabilirsiniz:

```
kubectl apply -f labs/admission/specs/whoami/fix

kubectl get po -l app=whoami --watch
```

> Artık Pod'lar oluşturuluyor.

Doğrulayıcı webhook'lar uygulamalarınızın politikalarınızı karşılamasını sağlamanın güçlü bir yoludur - herhangi bir nesne hedeflenebilir ve tüm spec webhook'a gönderilir, dolayısıyla onu güvenlik, performans ya da güvenilirlik kuralları için kullanabilirsiniz.

## Değiştirici (Mutating) Webhook'lar

Doğrulayıcı webhook'lar ya bir nesnenin oluşturulmasına izin verir ya da onu engeller. Admission kontrolünün diğer tipi, gelen nesne spec'ini bir değiştirici webhook kullanarak sessizce düzenlemektir.

Çalıştırdığımız webhook sunucusunun değiştirme mantığı da var:

- [mutatingWebhookConfiguration.yaml](./specs/mutating-webhook/mutatingWebhookConfiguration.yaml) - Pod'lar oluşturulduğunda ya da güncellendiğinde çalışır ve sunucudaki `/mutate` uç noktasını çağırır.

Yeni webhook'u dağıtın:

```
kubectl apply -f labs/admission/specs/mutating-webhook

kubectl describe mutatingwebhookconfiguration nonrootpolicy
```

> Bu politikanın gerçekte ne yaptığına dair bilgi yok...

Şu [Pi web sitesi spec'ini](./specs/pi/pi.yaml) kullanarak başka bir uygulama çalıştırmayı deneyin:

```
kubectl apply -f labs/admission/specs/pi
```

📋 Bu uygulama da çalışmayacak. Neyin yanlış gittiğini bulmaya çalışmak için nesneleri ve spec'i kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

Pod'lara bakın:

```
kubectl get po -l app=pi-web
```

Durumun _CreateContainerConfigError_ olduğunu göreceksiniz. Pod ayrıntılarını kontrol edin:

```
kubectl describe po -l app=pi-web
```

Olaylarda bir hata mesajı göreceksiniz: _Error: container has runAsNonRoot and image will run as root_.

Bu, container imajının varsayılan olarak root kullanıcısını kullandığı, ama Pod spec'inin container'ları root olarak çalıştırmayacağı bir security context ile ayarlandığı anlamına gelir.

</details><br/>

Deployment'taki Pod spec'i root-olmayan kullanıcılar hakkında bir şey söylemiyor, bu değiştirici webhook tarafından uygulandı.

Şu [güncellenmiş spec'i](./specs/pi/fix/pi-nonroot.yaml) uygulayarak uygulamayı çalıştırabilirsiniz:

```
kubectl apply -f labs/admission/specs/pi/fix
```

## OPA Gatekeeper

Özel webhook'ların iki dezavantajı var: kodu kendiniz yazmanız gerekir, ki bu bakım yükünüze ekler; ve kuralları küme üzerinden keşfedilemez, dolayısıyla harici dökümantasyona ihtiyaç duyarsınız.

OPA Gatekeeper, admission kontrolünü genel kural tanımları kullanarak ([Rego](https://www.openpolicyagent.org/docs/latest/policy-language/) adlı bir dilde) uygulayan bir alternatiftir.

Admission kurallarını Gatekeeper ile dağıtacağız - önce tüm özel webhook'ları (bizimki ve cert-manager'ınki) silin:

```
kubectl delete ns,all,ValidatingWebhookConfiguration,MutatingWebhookConfiguration -l kubernetes.courselabs.co=admission

kubectl delete crd,ValidatingWebhookConfiguration,MutatingWebhookConfiguration -l app.kubernetes.io/instance=cert-manager
```

OPA Gatekeeper başka bir karmaşık bileşen, onu yönetmenin yükünü kendi controller'larınızı çalıştırmanın sorunlarıyla takas edersiniz:

- [opa-gatekeeper/v3.23.1.yaml](./specs/opa-gatekeeper/v3.23.1.yaml) - admission kurallarını tanımlamak için özel kaynaklar, controller için RBAC ve onu çalıştırmak için bir Service ve Deployment dağıtır

_OPA'yı dağıtın:_

```
kubectl apply -f labs/admission/specs/opa-gatekeeper
```

📋 Gatekeeper hangi özel kaynak tiplerini kurar?

<details>
  <summary>Emin değil misiniz?</summary>

CustomResourceDefinition'ları kontrol edin:

```
kubectl get crd
```

Birkaç tane göreceksiniz - çalıştığımız ana olan ConstraintTemplate.

</details><br/>

Gatekeeper ile kural uygulamanın iki parçası var:

1. Genel bir kısıtlama tanımlayan bir _ConstraintTemplate_ oluşturun (örneğin belirli bir namespace'teki container'lar yalnızca belirli bir imaj registry'si kullanabilir)

2. Template'ten bir _Constraint_ oluşturun (örneğin `apod` namespace'indeki container'lar yalnızca Docker Hub'daki `courselabs` repolarından imaj kullanabilir)

Kural tanımı Rego genel politika diliyle yapılır:

- [requiredLabels-template.yaml](./specs/opa-gatekeeper/templates/requiredLabels-template.yaml) - bir nesnede etiket gerektiren basit (!) bir template tanımlar

- [resourceLimits-template.yaml](./specs/opa-gatekeeper/templates/resourceLimits-template.yaml) - container nesnelerinin kaynak ayarlamasını gerektiren daha karmaşık bir template tanımlar

Template'leri oluşturun:

```
kubectl apply -f labs/admission/specs/opa-gatekeeper/templates
```

📋 Özel kaynakları tekrar kontrol edin; sizce Gatekeeper kısıtlamaları Kubernetes'te nasıl saklıyor?

<details>
  <summary>Emin değil misiniz?</summary>

```  
kubectl get crd
```

Constraint template'leri için yeni CRD'ler görürsünüz:

```
policyresourcelimits.constraints.gatekeeper.sh

requiredlabels.constraints.gatekeeper.sh
```

Gatekeeper her constraint template için bir CRD oluşturur, dolayısıyla her kısıtlama bir Kubernetes kaynağı olur.

</details><br/>

İşte template'leri kullanan kısıtlamalar:

- [requiredLabels.yaml](./specs/opa-gatekeeper/constraints/requiredLabels.yaml) - Pod'larda `app` ve `version` etiketlerini ve namespace'lerde bir `kubernetes.courselabs.co` etiketini gerektirir

- [resourceLimits.yaml](./specs/opa-gatekeeper/constraints/resourceLimits.yaml) - `apod` namespace'indeki herhangi bir Pod için kaynak belirtilmesini gerektirir

Kısıtlamaları dağıtın:

```
kubectl apply -f labs/admission/specs/opa-gatekeeper/constraints
```

📋 Gerekli etiketler namespace kısıtlamasının ayrıntılarını yazdırın. Neyi zorladığı açık mı?

<details>
  <summary>Emin değil misiniz?</summary>

Kısıtlama tipi bir CRD, dolayısıyla nesneleri olağan şekilde listeleyebilirsiniz:

```  
kubectl get requiredlabels

kubectl describe requiredlabels requiredlabels-ns
```

Kuralın tüm mevcut ihlallerini göreceksiniz ve neyin gerekli olduğu açık olmalı - her namespace'teki etiket.

</details><br/>

## Lab

Artık OPA Gatekeeper yerinde, nasıl çalıştığını görebiliriz.

Bu lab için spec'lerden APOD uygulamasını dağıtmayı deneyin:

```
kubectl apply -f labs/admission/specs/apod
```

Kaynaklar yerindeki kısıtlamaları karşılamadığı için başarısız olacak. İşiniz spec'leri düzeltip uygulamayı çalıştırmak - politikalarda herhangi bir değişiklik yapmadan :)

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

Lab'ın tüm namespace'lerini kaldırın:

```
kubectl delete ns -l kubernetes.courselabs.co=admission
```

Ve CRD'leri:

```
kubectl delete crd -l gatekeeper.sh/system

kubectl delete crd -l gatekeeper.sh/constraint
```

Ve - **bu önemli** - webhook yapılandırmalarını:

```
kubectl delete validatingwebhookconfiguration servicetokenpolicy gatekeeper-validating-webhook-configuration cert-manager-webhook --ignore-not-found

kubectl delete mutatingwebhookconfiguration nonrootpolicy gatekeeper-mutating-webhook-configuration cert-manager-webhook --ignore-not-found
```

> Webhook yapılandırmaları **küme kapsamlıdır** - namespace'leri silmek onları
> kaldırmaz. Onları geride bırakırsanız, API sunucusu artık var olmayan bir
> webhook servisini çağırmaya devam eder ve **sonraki her lab**, *"failed
> calling webhook ... service not found"* gibi hatalarla **başarısız olur** -
> bir namespace bile oluşturamazsınız. Buna takılırsanız, kurtarmak için
> yukarıdaki iki komutu çalıştırın.

