---
title: Araçlar
lang: tr
slug: tools
section: production
order: 3
duration: 40
requires: [kubernetes, helm]
status: updated
upstream: labs/tools
---
# Araçlar

Kubectl harikadır ama bazen kümenizde gezinmenize yardım edecek başka bir şeye ihtiyaç duyarsınız.

Bu alıştırmalar sizi daha popüler araçlardan bazılarından geçirecek.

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

- [Dashboard - web arayüzü](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)
- [K9s - konsol arayüzü](https://github.com/derailed/k9s)
- [Kubectl eklentileri - Krew](https://krew.sigs.k8s.io/plugins/)
- [Kubewatch - sohbet bildirimi](https://github.com/bitnami-labs/kubewatch)
___

## * **Docker Desktop kullanıyorsanız önce bunu yapın** *

Docker Desktop'ta [varsayılan RBAC kurulumunda bir hata](https://github.com/docker/for-mac/issues/4774) var, ki bu izinlerin doğru uygulanmaması anlamına gelir. Docker Desktop'ta Kubernetes kullanıyorsanız, hatayı düzeltmek için bunu çalıştırın:

```
# Docker Desktop for Mac'te (ya da Windows'ta WSL2):
sudo chmod +x ./scripts/fix-rbac-docker-desktop.sh
./scripts/fix-rbac-docker-desktop.sh

# YA DA Docker Desktop for Windows'ta (PowerShell):
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope Process -Force
./scripts/fix-rbac-docker-desktop.ps1
```
___

## Dashboard

Bu, Kubernetes projesi için standart web arayüzüdür:

![](../../img/tools-dashboard-pods.png)

metrics server'ı dağıtın:

```
kubectl top nodes

# yanıt alamazsanız, bileşenleri kurun:

kubectl apply -f labs/tools/specs/metrics-server
```

Görecek bir şeyimiz olsun diye bazı kaynakları dağıtın:

```
kubectl apply -f labs/tools/specs/rng
```

> Uygulamanın http://localhost:30080 adresinde çalıştığını kontrol edin - Go'ya tıklayın, rastgele bir sayı görmelisiniz


Şimdi dashboard'u dağıtın:

```
kubectl apply -f labs/tools/specs/dashboard
```

Bu kurulum, web arayüzüyle kimlik doğrulamak için kullanabileceğimiz bir ServiceAccount içerir:

```
kubectl describe sa rng-admin-user -n kubernetes-dashboard

kubectl get secret -n kubernetes-dashboard rng-admin-user-token
```

> SA kimlik doğrulama jetonları `kubernetes.io/service-account-token` özel tipindeki Secret'lerde saklanır. O Secret'leri oluşturduğunuzda Kubernetes jetonu üretir

Kimlik doğrulama jetonunu yazdırın:

```
kubectl -n kubernetes-dashboard get secret rng-admin-user-token -o go-template="{{.data.token | base64decode}}"
```

> Değeri panoya kopyalayın ve https://localhost:30043 adresinde giriş yapmak için kullanın

- Güvenlik riskini kabul edin - bu dağıtım kendinden imzalı bir SSL sertifikası kullanır
- Jetonu yapıştırın - bunlar admin kimlik bilgileriniz
- Boş ekranlar, gezinin - ns değiştirin
- Tüm ns'lerde Pod vb. görüntüleyebilir - secret'leri değil
- Pod'lar - logları kontrol edin, exec yapın
- rng ns'inde her şeyi görüntüleyebilir
- yalnızca rng ns'inde düzenleyebilir

Bu SA tam izinlere sahip değil, dolayısıyla yalnızca `rng` namespace'inde düzenleyebilirsiniz.

![](../../img/tools-dashboard-edit.png)

## K9s

K9s, Kubernetes kümelerinde gezinmek için terminal tabanlı bir GUI'dir: https://github.com/derailed/k9s#installation

![](../../img/tools-k9s-pods.png)


```
# Windows - admin kullanıcı olmanız gerekir
choco install k9s

# Mac
brew install k9s

# Linux
curl -sS https://webinstall.dev/k9s | bash
```

Salt okunur modda çalıştırın - bu, varsayılan küme admin context'inizi kullanır:

```
k9s --readonly
```

Klavye navigasyonu 

- ns değiştirmek için sayılar
- hepsi için 0
- bir pod seçmek için yukarı/aşağı
- loglar için l
- geri gitmek için esc

Kaynakları değiştirin:

- :svc
- :cm
- :secrets - çözmek için x


![](../../img/tools-k9s-secret.png)

Çıkmak için Ctrl-C

RNG admin kullanıcısı için bir context oluşturun

```
kubectl -n kubernetes-dashboard get secret rng-admin-user-token -o go-template="{{.data.token | base64decode}}"

kubectl config set-credentials rng-admin --token=<your-sa-token>

kubectl config get-contexts  

kubectl config set-context rng --user=rng-admin --cluster=<your-cluster-name>
```

k9s'i rng kullanıcısı olarak başlatın:

```
k9s -n rng --context rng
```

- gezinin, pod'ları görebilir ama yalnızca rng pod'larına shell yapabilirsiniz
- :secrets - hata
- :pods'a geri dönün, rng ns 1'i seçin
- :secrets - kullanımı kontrol etmek için u


## Kubectl eklentileri - Krew

Kubectl'in işlevselliğini genişletmek için eklentiler ekleyebilirsiniz - Krew bir eklenti yöneticisidir.

Krew'i kurarak başlayın - kurulum farklı işletim sistemleri için farklıdır: https://krew.sigs.k8s.io/docs/user-guide/setup/install/

> Yola ekleyin ve kabuğu yeniden başlatın (ya da Code'u yeniden başlatın)

```
kubectl krew 

kubectl krew search rbac
```

> Muhtemelen admin izinlerine ihtiyaç duyacaksınız 

```
kubectl krew install rbac-view

kubectl rbac-view
```

> URL'ye göz atın; kapsamlı ama hantal

```
kubectl krew install who-can

kubectl who-can get secrets -n rng
```

> Tam değil

```
kubectl auth can-i get secrets -n rng --as system:serviceaccount:kubernetes-dashboard:rng-admin-user
```

```
kubectl krew install access-matrix

kubectl access-matrix --sa kubernetes-dashboard:rng-admin-user

kubectl access-matrix --sa kubernetes-dashboard:rng-admin-user -n rng
```

## Kubewatch (Slack entegrasyonu)

Bu, ortamınızdaki değişiklikler hakkında sizi bilgilendirmek için harika bir araç. Onu kurmak için bir Slack çalışma alanına admin erişimine ihtiyacınız var.

![](../../img/tools-kubewatch-slack.png)

Slack - yeni bir çalışma alanı oluşturun, ilk kanala lab-tools adını verin

- https://slack.com/intl/en-gb/get-started#/createnew

Bir API jetonu almak için bot uygulamasını ekleyin, ona kubewatch adını verin:

- https://courselabsworkspace.slack.com/apps/A0F7YS25R-bots?utm_source=in-prod&utm_medium=inprod-btn_app_install-index-click&tab=more_info

- kanalda - `/invite @kubewatch`

Sunucu bileşenlerini Helm ile kurun:

```
helm repo add bitnami https://charts.bitnami.com/bitnami

helm install kubewatch -n default --values=labs/tools/kubewatch/values.yaml --set='slack.channel=#lab-tools,slack.token=<YOUR-TOKEN>' bitnami/kubewatch
```

Kurulumu kontrol edin:

```
kubectl logs -n default -l app.kubernetes.io/name=kubewatch
```

> Bir RBAC sorunu görürseniz göz ardı edilebilir

Bir Pod silmeyi deneyin ve bildirimleri Slack'te görün:

```
kubectl delete po -n rng -l app=numbers-api
```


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

RNG uygulaması ve Dashboard için kullanılan namespace'leri ve RBAC'ı silin:

```
kubectl delete ns,clusterrolebinding -l kubernetes.courselabs.co=tools
```

Dağıttıysanız metrics server'ı silin:

```
kubectl delete -f labs/tools/specs/metrics-server
```

Ve dağıttıysanız Kubewatch'ı kaldırın:

```
helm uninstall kubewatch
```
