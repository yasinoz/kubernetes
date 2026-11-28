---
title: Namespace'ler
lang: tr
slug: namespaces
section: modelling
order: 4
duration: 35
requires: [kubernetes]
status: updated
upstream: labs/namespaces
---
# İş Yüklerini Namespace'lerle İzole Etmek

Kubernetes'in harika özelliklerinden biri her tür uygulamayı çalıştırabilmenizdir - birçok kurum tüm uygulama manzarasını Kubernetes'e taşımayı hedefliyor. Kümeyi bölümlere ayırmanın bir yolu olmasaydı bu operasyonları zorlaştırabilirdi, bu yüzden Kubernetes'in [namespace'leri](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) vardır.

Namespace'ler, başka kaynaklar için bir kap olan Kubernetes kaynaklarıdır. Onları iş yüklerini izole etmek için kullanabilirsiniz ve izolasyonu nasıl yapacağınız size kalmıştır. Her uygulama için farklı bir namespace'e sahip bir üretim kümeniz ve her ortam (dev, test, UAT) için namespace'lere sahip üretim-dışı bir kümeniz olabilir.

Namespace kullanarak biraz karmaşıklık eklersiniz, ama size çok sayıda koruma sağlarlar, böylece ölçek ya da güvenlikten ödün vermeden tek bir kümede birden fazla iş yükünü güvenle çalıştırabilirsiniz.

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

Süre: yaklaşık 35 dakika.

Bir **Kubernetes kümesi** çalışıyor olmalı. Docker Desktop bir tane sunar:
*Settings -> Kubernetes -> Enable Kubernetes*. Kontrol edin:

```
kubectl get nodes
```

`STATUS` değeri `Ready` olan en az bir node görmelisiniz. Komut takılıyor ya da
hata veriyorsa küme hâlâ başlıyordur - bir dakika verip tekrar deneyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## API spesifikasyonları

- [Namespace](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#namespace-v1-core)

<details>
  <summary>YAML'a genel bakış</summary>

Bir namespace için temel YAML son derece basittir:

```
apiVersion: v1
kind: Namespace
metadata:
  name: whoami
```

Bu kadar :) Namespace'in bir ada ihtiyacı var ve namespace içinde oluşturmak istediğiniz her kaynak için, namespace adını o nesnenin meta verisine eklersiniz:

```
apiVersion: v1
kind: Pod
metadata:
  name: whoami
  namespace: whoami
```

Namespace'ler iç içe geçemez, kümeyi bölümlemek için kullanılan tek seviyeli bir hiyerarşidir.

</details><br />

## Namespace oluşturmak ve kullanmak

Kubernetes'in çekirdek bileşenleri Pod'larda ve Service'lerde çalışır - ama onları Kubectl'de görmezsiniz çünkü ayrı bir namespace'tedirler:

```
kubectl get pods

kubectl get namespaces

kubectl get pods -n kube-system
```

> `-n` bayrağı Kubectl'e hangi namespace'i kullanacağını söyler; onu eklemezseniz komutlar default namespace'i kullanır

Şimdiye kadar dağıttığımız her şey `default` namespace'inde oluşturuldu.

`kube-system`'de ne göreceğiniz Kubernetes dağıtımınıza bağlıdır, ama bir DNS sunucusu Pod'u içermelidir.

Sistem kaynaklarıyla kendi uygulamalarınız gibi çalışabilirsiniz, ama namespace'i Kubectl komutuna eklemeniz gerekir.

📋 Sistem DNS sunucusunun loglarını yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl logs -l k8s-app=kube-dns

kubectl logs -l k8s-app=kube-dns -n kube-system
```

</details><br />

Her komuta bir namespace eklemek zaman alır ve Kubectl'in, komutlar için default namespace'i ayarlamanıza izin veren [context'leri](https://kubernetes.io/docs/reference/kubectl/cheatsheet/#kubectl-context-and-configuration) vardır:

```
kubectl config get-contexts

cat ~/.kube/config
```

> Context'ler kümeler arasında geçiş yapma şeklinizdir de; küme API sunucusu ayrıntıları kubeconfig dosyanızda saklanır

Uzak bir kümeyi ya da bir kümedeki belirli bir namespace'i göstermek için yeni bir context oluşturabilirsiniz. Context'ler kimlik doğrulama ayrıntılarını içerir, dolayısıyla dikkatle yönetilmelidirler.

Namespace'i değiştirmek için context'inizin ayarlarını güncelleyebilirsiniz:

```
kubectl config set-context --current --namespace kube-system
```

Tüm Kubectl komutları mevcut context'teki küme ve namespace'e karşı çalışır.

📋 Sistem namespace'inden ve default namespace'ten bazı Pod ayrıntılarını yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get po

kubectl logs -l k8s-app=kube-dns 

kubectl get po -n default
```

</details><br />

📋 Yanlışlıkla tehlikeli bir şey yapmayalım diye context'inizi `default` namespace'e geri çevirin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl config set-context --current --namespace default
```

</details><br />

## Nesneleri namespace'lere dağıtmak

Nesne spec'leri hedef namespace'i YAML'da içerebilir. Belirtilmezse namespace'i Kubectl ile ayarlayabilirsiniz.

- [sleep-pod.yaml](specs/sleep-pod.yaml) namespace'i olmayan bir Pod tanımlar, dolayısıyla namespace'e Kubectl karar verir - context için default'u ya da açık bir namespace'i kullanarak

📋 `labs/namespaces/specs/sleep-pod.yaml`'deki Pod spec'ini default namespace'e ve sistem namespace'ine dağıtın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/namespaces/specs/sleep-pod.yaml -n default

kubectl apply -f labs/namespaces/specs/sleep-pod.yaml -n kube-system

kubectl get pods -l app=sleep --all-namespaces
```

</details><br />

> Namespace erişimi erişim kontrolleriyle kısıtlanabilir, ama dev ortamınızda küme admin izinleriniz olacak, dolayısıyla her şeyi görebilirsiniz.

Uygulamaları izole etmek için namespace kullanıyorsanız, namespace spec'ini modelle birlikte dahil eder ve namespace'i tüm nesnelerde belirtirsiniz:

- [whoami/01-namespace.yaml](specs/whoami/01-namespace.yaml) - namespace'i tanımlar
- [whoami/deployment.yaml](specs/whoami/deployment.yaml) - namespace için bir Deployment tanımlar
- [whoami/services.yaml](specs/whoami/services.yaml) - Service'leri tanımlar; etiket seçicileri yalnızca Service ile aynı namespace'teki Pod'lara uygulanır

Kubectl bir klasördeki tüm YAML'ı dağıtabilir, ama nesneleri bağımlılıklar için kontrol edip doğru sırada oluşturmaz. Çoğunlukla bu sorun değildir çünkü gevşek bağlı mimari - Service'ler bir Deployment'tan önce ve tam tersi oluşturulabilir.

Ama namespace'lerin içinde herhangi bir nesne oluşturulmadan önce var olması gerekir, dolayısıyla namespace YAML'ı önce oluşturulmasını sağlamak için `01_namespaces.yaml` olarak adlandırılmıştır (Kubectl dosyaları dosya adına göre sırayla işler).

```
kubectl apply -f labs/namespaces/specs/whoami

kubectl get svc -n whoami
```

Uygulamaları ya da ortamları gruplamak için namespace kullanmak, üst seviye nesnelerinizin (Deployment'lar, Service'ler, ConfigMap'ler) o kadar çok etikete ihtiyaç duymaması anlamına gelir. Onlarla bir namespace içinde çalışacaksınız, dolayısıyla filtreleme için etiketlere ihtiyacınız olmaz.

İşte tüm bileşenlerin kendi namespace'lerinde izole edileceği başka bir uygulama:

- [configurable/01-namespace.yaml](specs/configurable/01-namespace.yaml) - yeni namespace
- [configurable/configmap.yaml](specs/configurable/configmap.yaml) - uygulama ayarlarıyla ConfigMap
- [configurable/deployment.yaml](specs/configurable/deployment.yaml) - ConfigMap'e referans veren Deployment. Yapılandırma nesnelerinin Pod ile aynı namespace'te olması gerekir.

📋 Uygulamayı dağıtın ve tüm namespace'lerdeki Deployment'ları listelemek için Kubectl kullanın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/namespaces/specs/configurable

kubectl get deploy -A --show-labels
```

</details><br />

Kubectl'i yalnızca bir namespace ya da tüm namespace'lerle kullanabilirsiniz, dolayısıyla Service'ler gibi nesneler için ek etiketler isteyebilirsiniz, böylece tüm namespace'lerde listeleyip etikete göre filtreleyebilirsiniz:

```
kubectl get svc -A -l kubernetes.courselabs.co=namespaces
```

## Namespace'ler ve Service DNS

Kubernetes'te ağ düzdür (flat), dolayısıyla herhangi bir namespace'teki herhangi bir Pod, başka bir Pod'a IP adresiyle erişebilir.

Service'ler namespace kapsamlıdır, dolayısıyla bir Service'in IP adresini DNS adıyla çözümlemek isterseniz namespace'i dahil edebilirsiniz:

- `whoami-np` yerel bir alan adıdır, dolayısıyla yalnızca aramanın çalıştığı aynı namespace'teki whoami-np Service'ini arar
- `whoami-np.whoami.svc.cluster.local` tam nitelikli bir alan adıdır (FQDN), whoami namespace'indeki whoami-np Service'ini arar

sleep Pod'unun içinde bazı DNS sorguları çalıştırın:

```
# bu bir adres döndürmez - Service farklı bir namespace'te:
kubectl exec pod/sleep -- nslookup whoami-np

# bu namespace'i içerir, dolayısıyla bir IP adresi döndürür:
kubectl exec pod/sleep -- nslookup whoami-np.whoami.svc.cluster.local
```

> En iyi pratik olarak bileşenler arasında iletişim için FQDN kullanmalısınız. Bu, dağıtımınızı daha az esnek yapar çünkü uygulama yapılandırmasını da değiştirmeden namespace'i değiştiremezsiniz, ama potansiyel olarak kafa karıştırıcı bir başarısızlık noktasını ortadan kaldırır.

## Kaynak limitleri uygulamak

Namespace'ler yalnızca bileşenleri mantıksal olarak gruplamak için değildir, mevcut kaynakları sınırlamak için bir namespace'e kota da uygulayabilirsiniz.

Bu, uygulamaların kümenin tüm işlem gücünü kullanıp diğer uygulamaları aç bırakmamasını sağlar. Namespace seviyesindeki [kaynak kotaları](https://kubernetes.io/docs/concepts/policy/resource-quotas/) ve [limit aralıkları](https://kubernetes.io/docs/concepts/policy/limit-range/), Pod seviyesindeki [kaynak limitleri ve istekleri](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) ile birlikte çalışır.

Pi hesaplayan web uygulaması işlem yoğundur, dolayısıyla kümemizi diğer uygulamalar için kullanılabilir tutmak için onu bir CPU kotası uygulanmış yeni bir namespace'te dağıtacağız:

- [pi/02-cpu-limit-quota.yaml](specs/pi/02-cpu-limit-quota.yaml) - namespace'teki tüm Pod'lar genelinde toplam 4 CPU çekirdeği limiti ayarlayan bir kota tanımlar
- [pi/web-deployment.yaml](specs/pi/web-deployment.yaml) - 125 milicore (bir çekirdeğin 0.125'i) limitine sahip bir Pod'u olan bir Deployment tanımlar

Kaynak **istekleri (requests)**, Pod oluşturulduğunda ne kadar bellek ya da CPU tahsis edilmesini istediğini belirtir; kaynak **limitleri (limits)**, Pod'un erişebileceği maksimum bellek ya da CPU'yu belirtir.

Pi uygulamasının bu sürümü için Nginx proxy'si yok ve CPU tahsisi çok küçük, dolayısıyla hesaplamalar yavaş olacak.

```
kubectl apply -f labs/namespaces/specs/pi

kubectl -n pi get quota

kubectl -n pi get po
```

> Uygulamayı http://localhost:30030/pi?dp=30000 adresinde deneyin. Benim makinemde yanıt vermesi yaklaşık 10.5 saniye sürüyor.

<details>
  <summary>ℹ Her dev Kubernetes kurulumu CPU sınırlamalarını uygulamaz</summary> 
  Kind ya da Minikube kullanıyorsanız uygulamanın yavaş yanıt verdiğini görmeyebilirsiniz. Docker Desktop ve k3d bunları uygular, tüm üretim Kubernetes platformları da öyle.
</details><br/>

Hızlandıralım:

- [mid-cpu/web-deployment.yaml](specs/pi/mid-cpu/web-deployment.yaml) işlem gücünü 2.5 CPU çekirdeğine çıkarır

📋 Uygulamayı güncelleyin ve Pod'da ayarlanan kaynakları kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/namespaces/specs/pi/mid-cpu

kubectl describe po -l app=pi-web,cpu=mid -n pi
```

</details><br />

> http://localhost:30030/pi?dp=30000 adresini yenileyin. Benim makinemde artık yanıt vermesi yaklaşık 1.2 saniye sürüyor.

Maksimuma gitmeyi deneyin - [max-cpu/web-deployment.yaml](specs/pi/max-cpu/web-deployment.yaml) namespace kotasından daha büyük olan 4.5 CPU çekirdeği limiti ayarlar:

```
kubectl apply -f labs/namespaces/specs/pi/max-cpu

kubectl -n pi get rs -l app=pi-web

kubectl -n pi describe rs -l app=pi-web,cpu=max
```

> Yeni ReplicaSet asla arzu edilen sayıya ölçeklenmez. Kotanın aşıldığını söyleyen güzel, net bir hata göreceksiniz. Kubernetes, kota değişir diye denemeye devam edecek

## Lab

O Pi servisinin çalışması çok uzun sürüyor, yanıtları önbelleğe almak için bir ters proxy ile çalıştırdığınızda daha iyi performans gösteriyor.

Pi uygulamasının önüne bir önbellekleyen proxy ekleyin ve ops ekibinin tüm proxy'leri `front-end` adlı bir namespace'te istediğini bilin.

Buradaki ters proxy kurulumunu başlangıç noktası olarak kullanabilirsiniz, ama spec'ler bir namespace içermiyor: [reverse-proxy/nginx.yaml](specs/reverse-proxy/nginx.yaml).

http://localhost:30040 adresine göz atın, bir hata bulacaksınız - çalışması için yapılandırmayı düzeltmeniz gerekecek.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___

## **EKSTRA** Context değiştirmek

<details>
  <summary>Kubectx ve Kubens'i öğrenin</summary>
  
Her biri çok sayıda namespace'e sahip çok sayıda Kubernetes kümesiyle çalıştığınızda, onları yönetmek çok zorlaşır.

Buna yardımcı olan [kubectx](https://kubectx.dev/) adında harika bir araç var - çapraz platform ve kümeler arasında kolayca geçiş yapmanızı sağlar, namespace'leri değiştirmek için eşlik eden `kubens` aracıyla birlikte.

Kubernetes'i daha çok kullandıkça çok kullanışlı araçlardır, onları [releases](https://github.com/ahmetb/kubectx/releases)'ten ya da şununla kurabilirsiniz:

```
# Windows
choco install kubectx kubens

# macOS
brew install kubectx kubens
```

Sonra namespace'leri şöyle yönetmek için kullanın:

```
# tüm namespace'leri listele
kubens

# pi'ye geç
kubens pi

# önceki namespace'e geri dön:
kubens -
```

Tüm kabuklarımda takma adlarım var:

```
alias d="docker"
alias k="kubectl"
alias kx="kubectx"
alias kn="kubens"
```

Dolayısıyla tipik iş akışım:

```
kx <client-cluster>
kn <namespace>
k etc.

kx -
```
Ve [ZSH ve PowerLevel10K](https://medium.com/@shivam1/make-your-terminal-beautiful-and-fast-with-zsh-shell-and-powerlevel10k-6484461c6efb) ile süslü bir kabuk kurarsanız, `k` yazdığınızda hangi context ve namespace'i kullandığınızı hatırlatan bir uyarı alırsınız:

![](../../img/ohmyzsh.png)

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
# bir namespace'i silmek içindeki her şeyi siler:
kubectl delete ns -l kubernetes.courselabs.co=namespaces

# ki bu yalnızca sleep Pod'larını bırakır:
kubectl delete po -A -l kubernetes.courselabs.co=namespaces
```
