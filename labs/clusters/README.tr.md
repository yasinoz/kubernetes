---
title: Kümeler
lang: tr
slug: clusters
section: production
order: 1
duration: 45
requires: [kubernetes]
status: needs-review
upstream: labs/clusters
---
# Kubernetes Kümeleri

Tek node'lu bir küme yerel bir ortam için iyidir, ama gerçek bir küme yüksek erişilebilirlik ve ölçek için her zaman çok node'lu olacaktır.

Üretim kümesinde çekirdek Kubernetes bileşenleri - control plane denir - özel node'larda çalışır. Kendi uygulama bileşenlerinizin hiçbirini o node'larda çalıştırmazsınız, dolayısıyla Kubernetes'e ayrılmışlardır. Control plane genellikle üç node'a çoğaltılır. Sonra uygulamalarınızı çalıştırmak için ihtiyaç duyduğunuz kadar worker node'unuz olur, ki onlarca ya da yüzlerce olabilir.

Kubernetes'i sunuculara ya da VM'lere [Kubeadm](https://kubernetes.io/docs/reference/setup-tools/kubeadm/) aracını kullanarak kurabilirsiniz. Bulutta platformunuzun komut satırını ya da web arayüzünü kullanırsınız (örneğin Azure için [az aks create](https://docs.microsoft.com/en-us/cli/azure/aks?view=azure-cli-latest#az_aks_create), AWS için [eksctl create cluster](https://eksctl.io/usage/creating-and-managing-clusters/) ve GCP için [gcloud container clusters create](https://cloud.google.com/kubernetes-engine/docs/quickstart#create_cluster)). Biz çok node'lu yerel ortamlar oluşturmak için k3d kullanacağız.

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

- [kubeadm init](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-init/) - yeni bir küme başlatmak için
- [kubeadm join](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-join/) - yeni bir node'u mevcut bir kümeye katmak için
- [k3d cluster create](https://k3d.io/v5.0.0/usage/commands/k3d_cluster_create/) - k3d ile yerel kümeler oluşturmak
- [Taint'ler ve toleration'lar](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) - node'ları işaretlemek
- [Kullanımdan Kaldırılan API Geçiş Rehberi](https://kubernetes.io/docs/reference/using-api/deprecation-guide/) - API sürüm yükseltmelerini yönetmek

## Küme sürümleri ve API desteği

Kubernetes hızlı ilerler - yılda üç sürüm var ve bir sürüm kaynak spesifikasyonları ekleyebilir ya da değiştirebilir. YAML spec'inizdeki API sürümü hangi kaynak sürümünü kullandığınızı tanımlar ve tüm kümeler tüm API sürümlerini desteklemez.

k3d belirli Kubernetes sürümlerini hızlıca ayağa kaldırmak için harikadır, böylece üretim ortamınızdaki tam sürümü çalıştırabilirsiniz.

- k3d'yi kurulum talimatlarından kurun https://k3d.io/v5.4.4/#installation **YA DA**

Kurulu bir paket yöneticiniz varsa basit yol:

```
# Chocolatey kullanarak Windows'ta:
choco install k3d

# brew kullanarak MacOS'ta:
brew install k3d

# Linux'ta:
curl -s https://raw.githubusercontent.com/rancher/k3d/main/install.sh | bash
```

CLI'ın çalıştığını test edin:

```
k3d version
```

> Alıştırmalar k3d **v5** kullanır. Seçenekler eski sürümlerden bu yana çok değişti, dolayısıyla v4 ya da öncesindeyseniz yükseltmeniz gerekecek.

Biri yakın bir Kubernetes sürümü, biri eski bir sürüm kullanan iki küme oluşturun:

```
k3d cluster create labs-clusters-116 --image rancher/k3s:v1.16.15-k3s1

k3d cluster create labs-clusters-122 --image rancher/k3s:v1.22.2-k3s2
```

Eski kümeye geçin ve API sürümlerini kontrol edin:

```
kubectl config use-context k3d-labs-clusters-116

kubectl get nodes

kubectl api-versions
```

> Ingress spec'inin beta sürümünü içeren `networking.k8s.io/v1beta1`'i göreceksiniz

Bu kümede bir [beta Ingress spec'i](./specs/ingress/v1beta1/whoami.yaml) oluşturabilirsiniz:

```
kubectl apply -f labs/clusters/specs/ingress/v1beta1
```

Yeni kümeye geçin ve API sürümlerini karşılaştırın:

```
kubectl config use-context k3d-labs-clusters-122

kubectl api-versions
```

> `networking.k8s.io/v1beta1` artık listelenmiyor

```
# aynı YAML spec'i bu kümede başarısız olur:
kubectl apply -f labs/clusters/specs/ingress/v1beta1
```

Şunu göreceksiniz:

 _error: unable to recognize "labs//clusters//specs//ingress//v1beta1//whoami.yaml": no matches for kind "Ingress" in version "networking.k8s.io/v1beta1"_
 
Bunun bir düzeltmesi yok - YAML'ınızı farklı bir şema kullanan [v1 Ingress spec'ini](./specs/ingress/v1/ingress.yaml) kullanacak şekilde güncellemeniz gerekir.

O kümelere şimdi ihtiyacımız yok, dolayısıyla onları kaldırabiliriz:

```
k3d cluster delete labs-clusters-116 labs-clusters-122
```

## Çok node'lu bir küme oluşturmak

Kubernetes'in Pod'ları birden fazla node genelinde nasıl yönettiğini görmek için çok node'lu bir küme oluşturacağız.

Bu, bir control plane node'u ve iki worker node'u olan bir küme oluşturacak, portları yayınlayarak `localhost` kullanarak NodePort Service'lerine trafik gönderebilelim:

```
k3d cluster create lab-clusters --servers 1 --agents 2 -p "30700-30799:30700-30799"
```

Node'ların aslında Docker container'ları olduğunu görebilirsiniz:

```
docker container ls
```

📋 Container çalışma ortamı dahil ekstra ayrıntıları gösteren node'ları listeleyin, sonra node'lar için tüm etiketleri yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

wide çıktısı node IP adresini ve bileşen sürümlerini ekler:

```
kubectl get nodes -o wide
```

Node'lar herhangi bir nesne gibidir, çıktıya etiket ekleyebilirsiniz:

```
kubectl get nodes --show-labels
```

</details><br />

> Tüm Kubernetes node'larının standart etiketleri vardır - host adı, işletim sistemi (Linux ya da Windows) ve CPU mimarisi (Intel ya da Arm) dahil.

Control plane node'larının onları tanımlayan ek bir etiketi vardır ve birçok platform kendi etiketlerini ekler (örneğin bulut kümeleri için region ve zone).

## Taint'ler ve toleration'lar

[Kubernetes zamanlayıcısı](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/) hangi node'un bir Pod çalıştıracağına karar verir. Bir Pod oluşturduğunuzda _Pending_ durumuna girer ve zamanlayıcının onu çalıştıracak bir node bulduğu an budur.

k3d kümemiz tüm node'lar pod çalıştırabilecek şekilde kurulmuştur; bu [whoami Deployment'ı](./specs/whoami/deployment.yaml) altı replika çalıştırır, dolayısıyla her node'un en az bir Pod çalıştırdığını görmeliyiz:

```
kubectl apply -f labs/clusters/specs/whoami
```

📋 Her Pod'u hangi node'un çalıştırdığını göstererek whoami Pod'larını listeleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get po -o wide -l app=whoami
```

</details><br />

> Tüm node'ların Pod çalıştırdığını görmelisiniz - büyük olasılıkla agent node'ları server node'undan daha fazla çalıştıracak. Server node'u control plane'dir ve sistem bileşenlerini çalıştırdığı için yeni Pod'lar için daha az kapasitesi vardır.

Diğer Kubernetes platformları, node'ları _tainting_ (işaretleyerek) uygulamaların control plane'de çalışmasını önler. Taint'ler etiketler gibidir, ama Pod zamanlamasını etkilerler.

Şimdiye kadar hiçbir node'da taint olmayacak:

```
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints --no-headers 
```

Pod'ların yalnızca bu node için, HDD depolama kullandığını _tolere ederlerse_ zamanlanması gerektiğini söyleyen bir taint oluşturabilirsiniz (bu uydurma bir örnek, taint'ler herhangi bir anahtar-değer çifti olabilir):

```
kubectl taint nodes k3d-lab-clusters-agent-1 disk=hdd:NoSchedule
```

> Bir _NoSchedule_ taint'i şu an çalışan Pod'ları etkilemez, dolayısıyla agent-1'de hâlâ whoami Pod'ları çalıştığını göreceksiniz.

Control plane'i izole etmek için, herhangi bir sistem-dışı Pod çalıştırmaması gerektiği anlamına gelen bir _NoExecute_ taint'i uygulayabilirsiniz, böylece yeni hiçbiri zamanlanmaz **ve** mevcut olanlar kaldırılır:

```
kubectl taint nodes k3d-lab-clusters-server-0 workload=system:NoExecute
```

> whoami Pod'larını listeleyin, server node'undaki Pod'ların sonlandırıldığını ve agent-0'da yeniden oluşturulduğunu göreceksiniz 

Taint nedeniyle agent-1'de yeni Pod oluşturulmayacak, dolayısıyla Deployment'ı tekrar rollout ederseniz tüm Pod'lar agent-0'da çalışacak:

```
kubectl rollout restart deploy whoami

kubectl get po -o wide -l app=whoami
```

Bu güncellenmiş [Deployment spec'inin](./specs/whoami/update/deployment.yaml) `disk=hdd` taint'i için bir _toleration_'ı var, ki bu zamanlayıcıya bu uygulamanın taint'li node'larda çalışabileceğini söyler.

Güncellemeyi uygulayın:

```
kubectl apply -f labs/clusters/specs/whoami/update

kubectl get po -o wide -l app=whoami
```
> Pod'ların agent 0 ve 1'de yayıldığını göreceksiniz, ama control plane node'unda değil çünkü spec `workload=system` taint'ini tolere etmiyor.

## Node Selector'larla zamanlamak

Toleration'lar bir Pod'un taint'li bir node'da çalışabileceğini (_can_) söyler, ama bir Pod'un taint'li bir node'da çalışacağını (_will_) istemez.

Pod'ların belirli node'larda zamanlanmasını sağlamak isterseniz bunu, istediğiniz node'ları etiketleriyle tanımlayan bir node seçicisiyle yapabilirsiniz.

- [ingress-controller/daemonset.yaml](./specs/ingress-controller/daemonset.yaml) - Nginx Ingress Controller'ı yalnızca Linux node'larında çalışacak ve `disk=hdd` taint'ini tolere edecek bir DaemonSet olarak çalıştırır

DaemonSet'i oluşturun:

```
kubectl apply -f labs/clusters/specs/ingress-controller 
```

📋 DaemonSet'ler her node'da bir Pod oluşturur. Kaç Pod görmeyi bekliyorsunuz?

<details>
  <summary>Emin değil misiniz?</summary>

Namespace'teki Pod'ları listeleyin:

```
kubectl get po -o wide -n ingress-nginx
```

Yalnızca iki tane var. Spec `disk=hdd` taint'ini tolere eder, dolayısıyla agent-1'de bir Pod var, ama `workload=system` taint'ini tolere etmez, dolayısıyla control plane node'unda Pod yok.

</details><br />

Bazı durumlarda Pod'ların yalnızca control plane'de çalışmasını isteyebilirsiniz - bu [güncellenmiş DaemonSet spec'i](./specs/ingress-controller/update/daemonset.yaml) workload taint'ini tolere eder ve control plane etiketine sahip node'ları seçer.

Güncellemeyi dağıtın ve Pod'ları kontrol edin:

```
kubectl apply -f labs/clusters/specs/ingress-controller/update

kubectl get po -n ingress-nginx -o wide
```

> Artık server node'unda tek bir Pod var

___

## Lab 

Bazı node yönetimi platform araçları tarafından yapılmalıdır (örneğin kubeadm ya da k3d komut satırı), ama bazı yönetim görevlerini Kubectl ile yapabilirsiniz.

Bir node'u bakım için, mevcut tüm Pod'ları kaldırtarak ve yeni Pod zamanlanmayacak şekilde hazırlayabilirsiniz. Bunu agent-1 node'u için yapın, sonra Pod çalıştırabilsin diye onu tekrar çevrimiçi hale getirin.

whoami Deployment'ının iyi dengelenmediğini bulacaksınız çünkü bakım penceresi sırasında tüm Pod'lar agent-0'a taşındı, dolayısıyla Pod'u iki worker node arasında tekrar yaymanın bir yolunu bulmanız gerekecek.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___

## EKSTRA Node ekleme ve kaldırma

<details>
  <summary>Node'lar gelip gittiğinde kümenin nasıl davrandığını keşfedin</summary>

k3d ile bir node'u durdurarak bir sunucunun çevrimdışı olmasını simüle edebilirsiniz:

```
k3d node stop k3d-lab-clusters-agent-1
```

Node'ları kontrol edin, durum güncellemesini göreceksiniz:

```
kubectl get nodes --watch
```
> Node hemen durur, ama Kubernetes'in fark etmesi 30+ saniye sürer. Node'lardan control plane'e bir kalp atışı (heartbeat) gönderilir, dolayısıyla Kubernetes node'un gerçekten çevrimdışı olduğundan emin olmak için bekler. agent-1'in durumu _NotReady_'ye değişir

Pod'ları kontrol edin, agent-1'de çalışan tüm Pod'ların sonlandırıldığını ve başka node'larda değiştirildiğini bulacaksınız:

```
kubectl get po -o wide -A
```

> Eskiler Terminating olarak kalır - node, kaldırıldıklarını onaylamak için çevrimiçi değil


agent-1 node'unu silin:

```
kubectl delete node k3d-lab-clusters-agent-1

kubectl get nodes
```

Bu node'u kümeden kaldırır, sunucunun kendisini etkilemez.

Bir yedek node oluşturun:

```
k3d node create -c lab-clusters new-node

kubectl get nodes --watch
```

> Yeni node'un katıldığını, sonra NotReady'den Ready durumuna geçtiğini göreceksiniz. Bazıları oluşturulup zamanlanana kadar bu node'da çalışan Pod olmayacak.

Worker node'ları çevrimdışı olduğunda, Kubernetes kaybedilen Pod'ları değiştirerek uygulamalarınızı çalışır tutar. Control plane node'ları çevrimdışı olduğunda kümenize erişimi kaybedebilirsiniz - bu yüzden yüksek erişilebilirlik için 3 (ya da 5 ya da 7) control plane node'una ihtiyacınız var.

Control plane'inizi durdurun:

```
k3d node stop k3d-lab-clusters-server-0
```

Node'ları listelemeyi deneyin (ya da başka bir şeyi):

```
kubectl get nodes 
```
> Bir zaman aşımı alacaksınız çünkü Kubectl'e yanıt verecek çalışan bir API sunucusu yok

</details><br />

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

k3d kümenizi kaldırın:

```
k3d cluster delete lab-clusters
```

Ve önceki kümenize geri dönün:

```
kubectl config use-context docker-desktop  # ya da küme adınız
```
