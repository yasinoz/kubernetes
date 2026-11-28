---
title: Jenkins
lang: tr
slug: jenkins
section: cicd
order: 5
duration: 55
requires: [kubernetes, helm]
status: updated
upstream: labs/jenkins
---
# Jenkins ile CI/CD

Jenkins popüler ve güçlü bir otomasyon sunucusudur. Jenkins'i, Docker imajları build edip push etmek ve kümenizdeki çalışan uygulamaları güncellemek için bir dağıtım altyapısının parçası olarak Kubernetes kümenizde çalıştırabilirsiniz.

Bu alıştırmalar Kubernetes'te tam bir yerel build kurulumu çalıştırır:

- [Gogs](https://gogs.io/) - proje kaynak kodunuzu ve spec'lerinizi barındıran bir Git sunucusu
- [BuildKit](https://github.com/moby/buildkit) - Dockerfile'lardan container imajları build etmek için
- [Jenkins](https://www.jenkins.io) - Gogs'tan kod çekip BuildKit ile imaj build etmek için

Genellikle tüm bunları kendiniz çalıştırmazsınız, ama her şeyin nasıl bir araya geldiğini görmek ve diğer servisleriniz çökerse bir yedek seçenek olarak elde tutmak çok kullanışlıdır.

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

- [Pod'larda özel registry'den imaj kullanmak](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)

- [Jenkins pipeline'larına başlangıç](https://www.jenkins.io/doc/book/pipeline/getting-started/)

- [Bildirimsel (Declarative) Jenkins Pipeline'ları kullanmak](https://app.pluralsight.com/library/courses/using-declarative-jenkins-pipelines/table-of-contents) - Jenkins hakkında daha fazlasını öğrenmek için Pluralsight kursu

## Build yığınını dağıtmak

Build bileşenlerinin hepsi özel bir namespace'te Deployment olarak çalışacak:

- [infrastructure/gogs.yaml](./specs/infrastructure/gogs.yaml) - Git sunucusunu ve ona erişmek için bir NodePort'u tanımlar

- [infrastructure/buildkitd.yaml](./specs/infrastructure/buildkitd.yaml) - dahili erişim için bir ClusterIP Service'iyle bir BuildKit sunucusu çalıştırır

- [infrastructure/jenkins.yaml](./specs/infrastructure/jenkins.yaml) - 30008 portunda erişmek için bir NodePort, artı bir ConfigMap'teki kurulum scriptleri ve Jenkins'in Kubernetes API sunucusunu kullanması için RBAC kurallarıyla Jenkins'i çalıştırır

Tüm altyapı bileşenlerini dağıtarak başlayın:

```
kubectl apply -f labs/jenkins/specs/infrastructure
```

📋 Deployment'ları kontrol edin. Tüm Pod'lar çalışmıyor - sorun ne?

<details>
  <summary>Emin değil misiniz?</summary>

Deployment'ları kontrol edin:

```
kubectl get deploy -n infra
```

Gogs ve BuildKit Deployment'ları ölçeğe ulaşır, ama Jenkins Deployment'ı 0/1 Ready'de kalır.

Pod'u kontrol edin:

```
kubectl get po -n infra -l app=jenkins
```

`ContainerCreating` durumunda takılı. Pod'u describe edin, bir Secret'e ihtiyaç duyduğunu göreceksiniz: _secret "registry-creds" not found_.

</details><br/>

Jenkins, BuildKit kullanarak Docker imajları build edip push etmek için bir pipeline çalıştıracak. Bunun için Docker Hub'a - ya da hangi imaj registry'sini kullanıyorsanız ona - kimlik doğrulamasına ihtiyaç duyar.

Tıpkı [BuildKit lab'ı](../../labs/buildkit/README.md) gibi, bu hassas bir şey, dolayısıyla parolanızı gizlemek için değişkenler kullanacağız.

> **Secret'ler namespace kapsamlıdır ve bir namespace'teki bir Secret'i başka bir namespace'teki bir Pod'a mount edemezsiniz**.

_Windows'ta kimlik bilgilerinizi saklamak için PowerShell kullanın:_

```
$REGISTRY_SERVER='https://index.docker.io/v1/'
$REGISTRY_USER=Read-Host -Prompt 'Username'
$password = Read-Host -Prompt 'Password'-AsSecureString
$REGISTRY_PASSWORD = [System.Net.NetworkCredential]::new("", $password).Password
```

_YA DA MacOS veya Linux'ta_:

```
REGISTRY_SERVER='https://index.docker.io/v1/'
read REGISTRY_USER
read -s REGISTRY_PASSWORD
```

📋 Şimdi sakladığınız değişkenleri kullanarak `infra` namespace'inde `registry-creds` adında bir registry Secret'i oluşturun.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl create secret docker-registry -n infra registry-creds --docker-server=$REGISTRY_SERVER --docker-username=$REGISTRY_USER --docker-password=$REGISTRY_PASSWORD
```

</details><br/>

Jenkins Pod'unuz şimdiye kadar bir backoff durumunda olabilir, dolayısıyla onu yeni bir rollout ile değiştirin:

```
kubectl rollout restart -n infra deploy/jenkins
```

Yeni Pod yine başlamayacak :)

📋 Pod'da şimdi ne yanlış?

<details>
  <summary>Emin değil misiniz?</summary>

Pod'ları kontrol edin, `CreateContainerConfigError` durumunda olduklarını göreceksiniz:

```
kubectl get po -n infra -l app=jenkins
```

En son Pod'u describe edin, gereken bir bağımlılık daha olduğunu göreceksiniz: _Error: configmap "build-config" not found_

</details><br/>

Build için kullanılacak imaj adının ayrıntılarını saklamak için bir ConfigMap'e ihtiyacımız var - ad, registry alan adını ve kullanıcı (ya da grup) adınızı içerir.

Registry alan adınızı ve repository adınızı bir ConfigMap'te ayarlayın, **kendi registry ID'nizi kullandığınızdan emin olun**:

```
kubectl create configmap -n infra build-config --from-literal=RELEASE_VERSION=21.09 --from-literal=REGISTRY_DOMAIN=docker.io  --from-literal=REGISTRY_REPOSITORY=<your-registry-id>
```

Artık Jenkins Deployment'ının ölçeğe geldiğini göreceksiniz:

```
kubectl get deploy -n infra 
```

## Kaynak kodunu yerel Git sunucunuza push etmek

Yerel build altyapısının hepsi çalışıyor ve Jenkins, Gogs sunucusundan bir Git reposu çeken bir projeyle yapılandırılmış.

Bir build çalıştırmak için yerel kodumuzu Gogs'a push etmemiz gerekiyor. Bunu Git CLI ile yapabilirsiniz - bu komutlar yerel sunucuyu yeni bir remote olarak ekler ve reponun bir kopyasını oraya push eder:

```
# yerel Git sunucusunu ekle:
git remote add labs-jenkins http://localhost:30030/kiamol/kiamol.git

# ve push et:
git push labs-jenkins main
```

> Sunucuyla kimlik doğrulaması yapmanız gerekecek, kullanıcı adı ve parola olarak `kiamol` kullanın.

Artık bu repodaki tüm kod yerel Git sunucunuzda. Buraya göz atıp build pipeline'ını görebilirsiniz: http://localhost:30030/kiamol/kiamol/src/main/labs/jenkins/project/Jenkinsfile.

Bu bir Jenkins pipeline tanımı. Sözdizimine aşina değilseniz, çoğunlukla BuildKit CLI kullanarak imaj build edip push eden kabuk scriptleri çalıştırdığımızı görebilirsiniz.

## Pipeline'ı Jenkins'te çalıştırmak

Jenkins'e http://localhost:30008 adresinden göz atın. Ekranın sağ üstündeki _log in_'e tıklayın ve kullanıcı adı ve parola olarak `kiamol` kullanın.

Şimdi http://localhost:30008/job/kiamol/ adresindeki projeye göz atın (proje, [jenkins.yaml](./specs/infrastructure/jenkins.yaml)'deki kurulum scriptlerinde oluşturulur).

_Enable_ tıklayın, sonra _Build Now_ tıklayın.

Build başarıyla tamamlanmalı:

- Jenkins kaynak kodunu Gogs'tan çeker
- kullandığı araçların sürümünü yazdırır
- BuildKit sunucusuyla bir imaj build etmek için `buildctl` çalıştırır
- imaj [whoami Dockerfile](./project/src/Dockerfile)'ından build edilir
- imaj etiketi registry yapılandırmanızı kullanır ve Jenkins build numarasını ekler
- imaj registry'nize push edilir

Her şey yolunda giderse, loglarda push bilgisini görmelisiniz ve Docker Hub'a göz atıp imajınızı görebilirsiniz - örneğin https://hub.docker.com/r/courselabs/whoami-lab/tags.

> Değilse Jenkins proje loglarını kontrol edin - sorunlar muhtemelen Secret kullanarak kimlik doğrulaması ya da ConfigMap'ten derlenen imaj adıdır.


## Dağıtım aşamasını eklemek

İşte CI kısmı bitti - projenin birim testleri olsaydı onları Dockerfile'da başka bir aşama olarak çalıştırıp build edilen imajın işlevsel olarak doğru olduğundan emin olabilirdik.

Şimdi Sürekli Dağıtım (Continuous Deployment) eklemek istiyoruz. Sürümü test etmek için elle çalıştırabileceğimiz proje için bir Helm chart'ı var:

- [whoami/templates/service.yaml](./project/helm/whoami/templates/service.yaml) - Service tip ve port için değişkenler kullanır
- [whoami/templates/deployment.yaml](./project/helm/whoami/templates/deployment.yaml) - imaj adı için değişkenler ve özel bir imaj registry'si kullanmak için bir bayrak kullanır
- [whoami/values.yaml](./project/helm/whoami/values.yaml) - chart için varsayılan değerleri ayarlar
- [integration-test.yaml](./project/helm/integration-test.yaml) - bir test ortamı çalıştırmak için alternatif değerler sağlar

Chart'ı doğrulamak için yerel bir sürüm kurun - açık (public) bir imaj kullanarak:

```
helm upgrade --install whoami-dev --set serverImage=docker.io/courselabs/whoami-lab:21.09-1 labs/jenkins/project/helm/whoami
```

Uygulama çalıştığında, onu http://localhost:30028 adresinde test edin

CD aşamasını build'e ekleyeceğiz, yeni bir namespace'e dağıtarak.

📋 `integration-test` adında bir namespace oluşturun ve sonunda kolayca temizleyebilmek için onu `kubernetes.courselabs.co=jenkins` ile etiketleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl create ns integration-test 

kubectl label ns integration-test kubernetes.courselabs.co=jenkins
```

</details><br/>

Jenkins'in push ettiği imajları uygulamayı test namespace'inde çalıştırmak için kullanmak istiyoruz - dolayısıyla o namespace'in de imaj çekmek için bir registry kimlik doğrulama Secret'ine ihtiyacı olacak.

Aynı registry kimlik bilgilerini kullanarak bir Secret oluşturun:

```
kubectl create secret docker-registry -n integration-test registry-creds --docker-server=$REGISTRY_SERVER --docker-username=$REGISTRY_USER --docker-password=$REGISTRY_PASSWORD
```

Şimdi [Jenkinsfile](./project/Jenkinsfile)'ı açın, sonuna kaydırın ve _Deploy to test namespace_ adlı aşamanın yorumunu kaldırın: aşamanın başındaki `/*` satırını ve sonundaki `*/` satırını silin.

Değişikliklerinizi Gogs'a push edin, pipeline Jenkins'te güncellenecek:

```
# Jenkinsfile'dan /* ve */ yorum satırlarını kaldır

git add labs/jenkins/project/Jenkinsfile

git commit -m 'Enable CD'

git push labs-jenkins
```

http://localhost:30008/job/kiamol/ adresindeki build'inize geri dönün - farklı sürüm numaralarıyla imaj push etmek için birkaç kez _Build Now_ tıklayın.

CI/CD dağıtımının çalıştığını ve en son sürümü çalıştırdığını kontrol edin:

```
helm ls -n integration-test

curl localhost:30029

kubectl get rs -n integration-test -o wide
```

> İmaj etiketlerinde güncellenmiş build sürümlerini görmelisiniz.

## Lab

Bu lab, whoami uygulamasını güncellemek için CI/CD pipeline'ından yararlanmanızı sağlar. Uygulamanın [Dockerfile](./project/src/Dockerfile)'ı güncellenmeye ve optimize edilmeye ihtiyaç duyuyor:

- build aşaması, Alpine işletim sisteminin en son sürümünde en son Go SDK'sını kullanmalı
- son imajın hiç işletim sistemi aracına ihtiyacı yok, dolayısıyla minimal bir imajdan `FROM` olabilir

Dockerfile'da değişikliklerinizi yapın ve imajın yerel olarak build edildiğini kontrol edin. Sonra değişikliklerinizi Gogs'a push edin ve uygulamanın yeni imaj sürümünüze güncellendiğini ve doğru çalıştığını doğrulayın.

En son imajınızı ve ondan öncekini çekin - bir boyut farkı var mı?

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

Helm sürümlerini kaldırın:

```
helm uninstall whoami-dev

helm uninstall whoami-int -n integration-test
```

Ve diğer tüm bileşenleri:

```
kubectl delete ns -l kubernetes.courselabs.co=jenkins
```

Sonra Git remote'unuzu kaldırın:

```
git remote rm labs-jenkins
```

👩‍🏫 **Eğitmen için** - bir sonraki sınıf için Dockerfile ve Jenkinsfile'ı sıfırlamayı unutmayın :)

```
cp labs/jenkins/project/src/Dockerfile.original labs/jenkins/project/src/Dockerfile
cp labs/jenkins/project/Jenkinsfile.original labs/jenkins/project/Jenkinsfile

git add labs/jenkins/project/src/Dockerfile
git add labs/jenkins/project/Jenkinsfile

git commit -m 'Reset Jenkins lab'
git push origin
```
