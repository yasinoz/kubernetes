---
title: ArgoCD
lang: tr
slug: argo
section: cicd
order: 6
duration: 55
requires: [kubernetes]
status: needs-review
upstream: labs/argo
---
# ArgoCD ile GitOps

GitOps, CI/CD yaklaşımını tersine çevirir - harici bir otomasyon sunucusunun değişiklikleri kümeye itmesi yerine, kümenin içindeki bir araç bir Git reposunu izler ve herhangi bir değişikliği çeker.

Bu, kümenizin daha temiz güvenceye alınabileceği anlamına gelir, çünkü otomasyon sunucusu için bir küme admin kullanıcısına ihtiyacınız yoktur. Ayrıca uygulama tanımlarınızın - ve hatta bulut servisleri için altyapı kurulumunun - kesin olarak Git repolarında saklanabileceği anlamına gelir. Tüm dağıtımınızı sıfırdan yeniden oluşturabilirsiniz.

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

- [GitOps](https://www.gitops.tech) - yaklaşımı ve benimsenmesini anlatır

- [ArgoCD](https://argo-cd.readthedocs.io/en/stable/) - CNCF'teki GitOps projesi

- [ArgoCD komut satırı](https://argoproj.github.io/argo-cd/user-guide/commands/argocd/)

- [Application CRD spec'i](https://argoproj.github.io/argo-cd/operator-manual/application.yaml)

- [Kubernetes ve Argo ile GitOps](https://eltons.show/episodes/ecs-c3/) - YouTube anlatımım

## ArgoCD'yi kurmak

ArgoCD'nin kümede çalışan ve projeleriniz için yapılandırılmış Git repolarını izleyen bir sunucu tarafı bileşeni vardır. Ayrıca projeleri kurmak ve yönetmek için kullanabileceğiniz bir komut satırı aracı da var.

CLI'ı kurarak başlayın - [tam kurulum dökümanlarını](https://argo-cd.readthedocs.io/en/stable/cli_installation/) ya da şu hızlı seçeneklerden birini kullanın:

```
# Windows:
choco install argocd-cli

# Mac:
brew install argocd

# Linux:
curl -sSL -o /usr/local/bin/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x /usr/local/bin/argocd
```

Kurulumunuzu şununla kontrol edin:

```
argocd version
```

> İstemci sürümünü, sonra bir sunucu hatası göreceksiniz - CLI ArgoCD sunucusuna bağlanamaz, çünkü onu henüz dağıtmadık.

Argo CD spec'inin yerel bir kopyası burada:

- [argocd/v3.5.5.yaml](./specs/argocd/v3.5.5.yaml) - Kubernetes'in işlevselliğini genişleten CustomResourceDefinition'lar - CRD'ler - dahil çok sayıda kaynak kurar. ArgoCD kümeye bir `Application` kaynağı ekler.

Sunucu bileşenlerini dağıtın:

```
kubectl apply --server-side -n argocd -f labs/argo/specs/argocd
```
> Burada `--server-side` gereklidir. Düz bir `kubectl apply` tüm manifesti bir
> annotation'a kaydeder ve ArgoCD'nin `applicationsets` CRD'si Kubernetes'in
> annotation'lar için izin verdiği 262KB limitinden büyüktür - kurulum
> *"metadata.annotations: Too long"* ile başarısız olur. Server-side apply o
> annotation'ı yazmaz.


CustomResourceDefinition tıpkı Kubernetes'teki herhangi bir nesne gibidir - tanımla Kubectl'de çalışabilirsiniz:

```
kubectl get customresourcedefinitions -n argocd 

kubectl describe crd applications.argoproj.io -n argocd
```

> Çıktıda bol ayrıntı var - CRD nesne şemasını içerir - ama kaynağın adı olan kind ile biter.

📋 default namespace'indeki tüm application nesnelerini listeleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get applications -n default
```

</details><br/>

Bu ArgoCD kurulumu bir web arayüzü içerir. İlk admin parolası bir Secret'te saklanır - parolayı düz metin olarak görmek için bunu çalıştırın:

```
kubectl -n argocd get secret argocd-initial-admin-secret -o go-template="{{.data.password | base64decode}}"
```

Arayüzü http://localhost:30018 adresinde açın, kullanıcı adı `admin` ve Secret'inizdeki parolayla giriş yapın.

> Kendinden imzalı bir sertifikayla HTTPS'e yönlendirileceksiniz, dolayısıyla tarayıcınızdaki güvenlik uyarısını kabul etmeniz gerekecek.

https://localhost:30018/settings/clusters adresini açın - ArgoCD uygulamaları yönetebilmek için yerel kümeye kayıtlı, ama henüz uygulama yok.

## Bir application oluşturmak

ArgoCD uygulamaları, izlenecek bir kaynak kod reposuyla yapılandırılan birimler olarak dağıtır. Reponun içeriği standart Kubernetes YAML'ı, Helm chart'ları ya da Kustomize olabilir.

ArgoCD repoyu izler ve ne zaman bir değişiklik olursa - böylece çalışan uygulama kaynak repodaki spesifikasyonlarla senkronize olmadığında - değişiklikleri getirir ve uygulamayı günceller.

Dağıtımı basitleştirmek için yerel bir Git sunucusu çalıştıracağız:

- [gogs/gogs.yaml](./specs/gogs/gogs.yaml) [Jenkins lab'ında](../../labs/jenkins/README.md) kullandığımız aynı Gogs sunucusu

Git sunucusunu dağıtın:

```
kubectl apply -f labs/argo/specs/gogs
```

Pod hazır olduğunda, yeni sunucuyu bir remote olarak ekleyin ve bu reponun bir kopyasını push edin:

```
# yerel Git sunucusunu ekle:
git remote add labs-argo http://localhost:30030/kiamol/kiamol.git

# beklenen branch adına push et:
git push labs-argo main:master

# kullanıcı adı kiamol ve parola kiamol ile giriş yap
```

> Bu ArgoCD sürümü Git reposunda `master` adlı bir branch bulmayı bekler. Bu repo branch adı olarak `main` kullanır, dolayısıyla push komutu Git sunucusunda beklenen adı kullanır.

Şimdi ArgoCD CLI'ını, Secret'inizdeki parolanızı kullanarak ArgoCD sunucusuna bağlayın:

```
argocd login localhost:30018 --insecure --username admin --password <your-password>

argocd cluster list
```

> Uzak bir Kubernetes kümesine dağıtmak için yeni kümeler ekleyebilirsiniz. Uygulamalar CLI ile ya da arayüzle yönetilebilir.

`labs/argo/project/helm/whoami` klasöründeki whoami uygulaması için bir application oluşturun - o klasör uygulama için basit bir Helm chart'ı içerir:

```
argocd app create whoami --repo http://gogs.infra.svc.cluster.local:3000/kiamol/kiamol.git --path labs/argo/project/helm/whoami --dest-server https://kubernetes.default.svc --dest-namespace whoami
```

> Application'ı oluşturmak onu dağıtmaz.

📋 Yeni application'ın ayrıntılarını Argo CLI ile ve Kubectl ile kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

Application yalnızca bir Kubernetes nesnesidir - ama Argo namespace'inde oluşturulur:

```
kubectl get applications -A

kubectl describe application whoami -n argocd
```

Anahtar bilgiyi Argo CLI'dan daha okunur bir biçimde alırsınız:

```
argocd app list

argocd app get whoami
```

</details><br/>


Yeni application'ı arayüzde https://localhost:30018/applications adresinde kontrol edin. Durumun _OutOfSync_ olduğunu göreceksiniz, ki bu kümedeki uygulamanın kaynaktaki tanımla senkronize olmadığı anlamına gelir.

whoami uygulamasını seçin, çalışmıyor olsa bile tanımladığı kaynakları görebilirsiniz. _App Details_ sonra _Paramaters_ tıklayın - bunların hepsi Helm chart'ından okunur ve burada düzenlenebilir (ki bu gerçekten GitOps'un amacına ters...)
 
## Uygulamayı dağıtmak

ArgoCD uygulamaları senkronize ettiğinizde dağıtır.

whoami uygulamasını dağıtmak için bunu deneyin - başarısız olacak:

```
argocd app sync whoami
```

📋 Dağıtım neden başarısız oluyor?

<details>
  <summary>Emin değil misiniz?</summary>

Uygulama whoami adlı bir namespace'e dağıtılacak şekilde ayarlı, ama o namespace mevcut değil.

</details><br/>

Application'lar CLI ya da arayüzle oluşturulabilir - ama yalnızca Kubernetes nesneleridir ve bunun yerine YAML'da belirtilebilirler:

- [whoami/app.yaml](./specs/whoami/app.yaml) - uygulama spec'ini namespace'i oluşturacak ve [kendini-iyileştirme (self-healing)](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/#automatic-self-healing) kullanacak şekilde günceller, böylece bir admin kümede bir şeyi değiştirse bile uygulama otomatik olarak repoyla senkronize kalacak

Uygulama spec'ini güncelleyin:

```
kubectl apply -f labs/argo/specs/whoami
```

> Kaynak başlangıçta Kubectl ile oluşturulmadığı için bir uyarı göreceksiniz, ama güncelleme yine de gerçekleşir.

📋 Uygulamanın ReplicaSet'lerini izlemek için ikinci bir terminal açın, sonra Argo CLI ile onu tekrar senkronize etmeyi deneyin.

<details>
  <summary>Nasıl yapılır?</summary>

Başlangıçta hiç ReplicaSet olmayacak:

```
kubectl get rs -o wide -n whoami --watch
```

sync komutunu tekrarlayın, ReplicaSet'in oluşturulduğunu ve iki Pod'un çevrimiçi olduğunu göreceksiniz:

```
argocd app sync whoami
```

</details><br/>

ArgoCD uygulamayı repodaki Helm chart'ından dağıttı - bakılacak hiçbir pipeline ya da script olmadan. Uygulamayı http://localhost:30028 adresinde test edebilirsiniz.


## Uygulamayı güncellemek

Şimdi GitOps'u iş başında görelim, uygulamanın imaj etiketine bir değişiklik yaparak

Helm [values.yaml](./project/helm/whoami/values.yaml) dosyasını düzenleyin ve iki değişiklik yapın:

- imaj etiketini `docker.io/courselabs/whoami-lab:21.09-4` olarak ayarlayın
- replika sayısını 3'e ayarlayın

📋 Değişikliklerinizi yerel Git sunucusuna push ederek güncellemeyi tetikleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
git add labs/argo/project/helm/whoami/values.yaml

git commit -m 'Bump to build -4'

git push labs-argo main:master
```

</details><br/>

Güncellemenin gerçekleştiğini arayüzde https://localhost:30018/applications/whoami adresinde izleyebilirsiniz

> ArgoCD Deployment'ı günceller - bir dakika kadar içinde 3 Pod'lu yeni bir ReplicaSet'in oluşturulduğunu ve eskisinin ölçeğinin düştüğünü göreceksiniz

self-heal modlu otomatik senkronizasyon, ArgoCD'nin ortamdaki her türlü sapmayı (drift) onaracağı anlamına gelir. Git reposundaki spec altın kaynaktır ve küme dağıtımı farklıysa güncellenir.

📋 Bunu, Kubernetes'in kendi başına onarmayacağı bir kaynağı silerek kanıtlayın ve ArgoCD'nin onu düzelttiğini izleyin.

<details>
  <summary>Nasıl yapılır?</summary>

Pod'ları silebilirsiniz - ama ReplicaSet onları yeniden oluşturur, ya da ReplicaSet'i silebilirsiniz - ama Deployment onu yeniden oluşturur.

Pod controller'ını silin, normalde değiştirilmezdi:

```
kubectl delete deploy whoami-server -n whoami
```

</details><br/>

> values dosyasında ayarlanan 3 Pod'a ölçeklenmiş yeni bir Deployment ve yeni bir ReplicaSet'in oluşturulduğunu göreceksiniz

## Lab

ArgoCD'nin harika özelliklerinden biri, araç kurmanıza ya da dağıtım scriptleri yazmanıza gerek kalmadan tüm ana Kubernetes paket tiplerini dağıtabilmesidir.

Bu eğitimde [Kustomize](https://kustomize.io/) kullanmadık, ama karmaşık şablonlama gereksinimleriniz yoksa Helm'e güzel bir alternatif.

Bu labda Kustomize'in ne yaptığını ya da onu nasıl kullanacağınızı anlamanıza gerek kalmadan bir Kustomize uygulaması dağıtmak için ArgoCD kullanacaksınız.

`labs/argo/project/kustomize/base`'teki proje için bir ArgoCD uygulaması oluşturun:

- whoami uygulamasıyla aynı repoda, dolayısıyla Git URL'si aynı olabilir
- uygulamayı default namespace'e dağıtacak şekilde ayarlayın
- otomatik senkronizasyon için yapılandırın

Uygulamanın dağıtımını tetikleyin ve ona göz atın.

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

ArgoCD'de uygulamaları silmek çalışan uygulamayı kaldırmaz - cascade bayrağını kullanmadıkça:

```
argocd app delete lab whoami --cascade
```

> ArgoCD bunu gerçekten yapmak istediğinizi onaylamanızı ister :)

Sonra lab namespace'lerini silin:

```
kubectl delete ns -l kubernetes.courselabs.co=argo

kubectl delete ns whoami
```

Ve Git remote'unuzu kaldırın:

```
git remote rm labs-argo
```
