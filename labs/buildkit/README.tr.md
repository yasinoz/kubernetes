---
title: BuildKit
lang: tr
slug: buildkit
section: cicd
order: 2
duration: 40
requires: [kubernetes]
status: updated
upstream: labs/buildkit
---
# BuildKit ile Docker İmajları Build Etmek

BuildKit, Docker içindeki imaj build etme motorudur. Diğer container çalışma ortamlarının - containerd gibi - parçası değildir, ama bir BuildKit sunucusunu bir container'da çalıştırabilirsiniz.

Bu, Kubernetes'te çalışan bir CI/CD pipeline'ına güç verir; burada kaynaktan imaj build eden bir BuildKit Pod'una sahip olabilirsiniz. Build'ler bir otomasyon sunucusu tarafından - Jenkins gibi - yönetilir, ki BuildKit sunucusuna komutlar gönderir.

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

## Kaynaklar

- [GitHub'da BuildKit](https://github.com/moby/buildkit)

- [Kubernetes'te BuildKit çalıştırmak](https://github.com/moby/buildkit/tree/master/examples/kubernetes)

- [Registry kimlik bilgilerini Kubernetes Secret'lerinde saklamak](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/#create-a-secret-by-providing-credentials-on-the-command-line)

## BuildKit sunucusunu çalıştırmak

BuildKit bir sunucu uygulaması olarak çalışabilir:

- [buildkitd.yaml](./specs/buildkitd/buildkitd.yaml) - bir Service ve bir Deployment belirtir. Bu basit örnek privileged bir container kullanır; rootless alternatif daha güvenlidir.

```
kubectl apply -f labs/buildkit/specs/buildkitd

kubectl logs -l app=buildkitd
```

> Sunucu `1234` portunu dinliyor. Bir Dockerfile'dan container imajları build etmek için uzak bir `buildctl` CLI'dan komut gönderebiliriz.

## BuildKit ile bir imaj build etmek

`buildctl` CLI ayrı bir kurulumdur. Onu genellikle makinenizde bulundurmanız gerekmez, dolayısıyla onu bir Pod'un içine kuracağız.

📋 Bağlanabileceğimiz basit bir sleep Pod'u çalıştırın ve bir kabuk oturumuna exec yapın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/buildkit/specs/sleep

kubectl exec -it sleep -- sh
```

</details><br/>

Pod oturumunun içinde, BuildKit sürümünü kurun:

```
wget https://github.com/moby/buildkit/releases/download/v0.9.0/buildkit-v0.9.0.linux-amd64.tar.gz

tar xvf buildkit-v0.9.0.linux-amd64.tar.gz
```

> Sürüm, BuildKit sunucusunu, CLI'ı ve farklı CPU mimarileri için imaj build etmeye yarayan emülatörleri içerir.

Hâlâ Pod oturumunun içinde, bir Dockerfile indirin:

```
cd bin

wget --no-check-certificate https://raw.githubusercontent.com/courselabs/kubernetes/main/labs/docker/simple/Dockerfile

cat Dockerfile
```

Uzak BuildKit sunucusunu kullanarak bir imaj build edin:

```
./buildctl --addr tcp://buildkitd:1234 build --frontend=dockerfile.v0 --local context=. --local dockerfile=. --output type=image,name=simple
```

> Docker build komutlarından tanıdık bir çıktı göreceksiniz, ama imaj BuildKit Pod'unda build ediliyor; loglar build'den önce Dockerfile ve bağlamın (context) aktarıldığını gösterir.

## İmaj build'lerini bir registry'ye push etmek

BuildKit imajları otomatik olarak bir registry'ye push edebilir, ama kimlik doğrulaması yapması gerekir.

📋 Aynı buildctl komutunu deneyin, ama imajı `courselabs/simple` olarak adlandırıp output parametresine `push=true` bayrağını ekleyerek Docker Hub'a push edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
./buildctl --addr tcp://buildkitd:1234 build --frontend=dockerfile.v0 --local context=. --local dockerfile=. --output type=image,name=docker.io/courselabs/simple,push=true
```

</details><br/>

> Build çalışacak, ama push'ta bir 401 authorization failed hatası alacaksınız. Başkasının reposuna imaj push edemezsiniz.

İmaj push etmeye yetkili bir Pod ile tekrar deneyeceğiz. Kabuk oturumundan çıkarak başlayın:

```
exit
```

Kubernetes'in, imaj registry kimlik bilgilerini saklamak için kullanılabilen `docker-registry` adlı özel bir secret tipi vardır. Kendi Docker Hub kimlik bilgileriniz için bir Secret oluşturacağız - bu, kullanıcı adı/parola kimlik doğrulaması olan herhangi bir registry için de çalışır.

> Docker Hub kullanıyorsanız, kendi parolanızı kullanmak yerine geçici bir [erişim jetonu](https://docs.docker.com/docker-hub/access-tokens/) oluşturabilirsiniz.


Bu hassas bir şey, dolayısıyla ayrıntıları ekranda görmeyeceğiniz değişkenlerde saklayacağız.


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

📋 Şimdi sakladığınız değişkenleri kullanarak Kubernetes'te `registry-creds` adında bir registry Secret'i oluşturun.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl create secret docker-registry registry-creds --docker-server=$REGISTRY_SERVER --docker-username=$REGISTRY_USER --docker-password=$REGISTRY_PASSWORD
```

</details><br/>

O Secret'i registry ile kimlik doğrulaması için kullanan bir Pod çalıştıracağız. Bir kurulum adımı daha gerekiyor - kullanılacak registry ve repository adı, ki ortam değişkenleri olarak açığa çıkacak.

📋 `build-config` adında bir ConfigMap oluşturun, `REGISTRY` adlı bir değişken registry alan adınıza ve `REPOSITORY` adlı bir değişken registry kullanıcı adınıza ayarlı olsun.

<details>
  <summary>Nasıl yapılır?</summary>

Docker Hub registry alan adı `docker.io` ve ben `courselabs` grubuna push edeceğim, dolayısıyla şunu kullanıyorum:

```
kubectl create configmap build-config --from-literal=REGISTRY=docker.io  --from-literal=REPOSITORY=courselabs
```

</details><br/>

Artık BuildKit CLI'ı zaten kurulu bir imajdan, oluşturduğumuz registry ayrıntılarını açığa çıkararak bir Pod çalıştırabiliriz:

- [buildkit-cli.yaml](./specs/buildkit-cli/buildkit-cli.yaml) - registry kimlik bilgilerini Docker ve buildctl'in kullandığı varsayılan yola mount eder


📋 BuildKit CLI Pod'unu çalıştırın ve bir kabuk oturumuna exec yapın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/buildkit/specs/buildkit-cli

kubectl exec -it buildkit-cli -- sh
```

</details><br/>

Pod oturumunun içinde, ortam değişkenlerini listeleyin ve registry kimlik bilgilerinin yüklendiğini kontrol edin:

```
printenv | grep RE

ls -l /root/.docker
```

> config.json dosyasını cat ederseniz kimlik bilgilerinizi düz metin olarak görürsünüz...

Son olarak bir Dockerfile indirip imajı build edip push etmek için BuildKit kullanabiliriz. Registry kimlik bilgilerinin buildctl istemcisinde ayarlanması gerekir, ama push'u yapan BuildKit sunucusudur.

```
cd ~

wget --no-check-certificate https://raw.githubusercontent.com/courselabs/kubernetes/main/labs/docker/simple/Dockerfile

# ConfigMap'ten repository bilgisini kullanarak build et:
buildctl --addr tcp://buildkitd:1234 build --frontend=dockerfile.v0 --local context=. --local dockerfile=. --output type=image,name=${REGISTRY}/${REPOSITORY}/simple,push=true
```

> Docker Hub'da sayfanızı kontrol edebilirsiniz, örneğin https://hub.docker.com/r/courselabs/simple/tags; ya da diğer registry'lerde `docker pull ...` çalıştırın

## Lab

CI/CD pipeline'ınızda kaynak kontrolüne her push'ta çalışan bir buildctl komutu olacak. İmaj etiketinde bir sürüm numarası isteyeceksiniz, böylece her build'den push edilen imajları belirleyebilirsiniz.

Bunu bu labda simüle edin - simple Docker imajının yeni bir sürümünü build edip yeni bir etiketle push edin. Sürüm numarası için bir ortam değişkeni kullanın, böylece build komutunuz her seferinde aynı olsun; ortam değişkenini güncelleyin ve imajları `0.1.0` ve `0.2.0` etiketleriyle push edin.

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

Bu lab'ın etiketine sahip nesneleri kaldırarak temizleyin:

```
kubectl delete deploy,svc,pod -l kubernetes.courselabs.co=buildkit
```
