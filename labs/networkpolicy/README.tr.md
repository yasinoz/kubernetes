---
title: NetworkPolicy
lang: tr
slug: networkpolicy
section: advanced
order: 1
duration: 45
requires: [kubernetes]
status: updated
upstream: labs/networkpolicy
---
# Trafiği Network Policy'lerle Güvenceye Almak

Kubernetes'te ağ düzdür (flat) - Pod'ların ve Service'lerin küme çapında IP adresleri vardır ve farklı namespace'ler ve node'lar arasında iletişim kurabilirler.

Bu, dağıtık uygulamaları modellemeyi kolaylaştırır, ama küme içinde ayrılmış ağlara sahip olamayacağınız ya da Pod'lardaki uygulamaların kümenin dışına ulaşmasını durduramayacağınız anlamına gelir.

Bunlar, Network Policy API'sinin doldurduğu güvenlik açıklarıdır; ağ erişimini uygulama dağıtımınızın parçası olarak modellemenize olanak tanır. API basittir ama Kubernetes'in ağ bileşeni için bir eklenti modeli vardır ve tüm ağ eklentileri politikaları uygulamaz.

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

- [NetworkPolicy API spec'i](https://v1-18.docs.kubernetes.io/docs/reference/generated/kubernetes-api/v1.18/#networkpolicy-v1-networking-k8s-io)
- [Ağ eklentileri (CNI)](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
- [Yaygın NetworkPolicy reçeteleri](https://github.com/ahmetb/kubernetes-network-policy-recipes)
- [Calico CNI ile bir k3d kümesi oluşturmak](https://k3d.io/usage/guides/calico/)

## APOD uygulamasını dağıtmak

Basit bir dağıtık uygulama dağıtarak başlayalım. Spec'lerde özel bir şey yok - yalnızca Deployment'lar ve Service'ler:

- [apod/api.yaml](./specs/apod/api.yaml) - NASA'nın günlük astronomi resmi hakkında bilgi sağlayan bir REST API; web uygulaması tarafından dahili olarak kullanılır

- [apod/log.yaml](./specs/apod/log.yaml) - uygulama kullanıcıları hakkında bilgi loglayan bir REST API; web uygulaması tarafından dahili olarak kullanılır

- [apod/web.yaml](./specs/apod/web.yaml) - REST API'leri tüketen ve günün resmini gösteren web uygulaması; bir NodePort Service'iyle yayınlanır

_Kaynakları oluşturun:_

```
kubectl apply -f labs/networkpolicy/specs/apod
```

> Tüm Pod'ların hazır olmasını bekleyin, sonra http://localhost:30016 adresine göz atın, çalışan uygulamayı görmelisiniz

Şimdi bir hepsini-engelle (deny-all) ağ politikası uygulayacağız:

- [deny-all/default-deny.yaml](./specs/deny-all/default-deny.yaml) - seçici boş olduğu için bu tüm Pod'lar için uygulanacak

📋 Bu, tüm Pod'lara giden ve gelen tüm ağ trafiğini durduracak. Neden?

<details>
  <summary>Emin değil misiniz?</summary>

Politika kuralları eklemelidir (additive) - RBAC gibi - dolayısıyla özneler hiç izin olmadan başlar.

Kurallarda ingress ya da egress izni yok, dolayısıyla bu hiçbir şeye izin vermeyen bir politika - fiilen tüm Pod'lara tüm giden ve gelen iletişimi engeller.

</details><br />

_deny-all politikasını uygulayın:_

```
kubectl apply -f labs/networkpolicy/specs/deny-all

kubectl get netpol
```

Bu trafiği engellemeli (**should**), böylece web uygulaması API'lerle iletişim kuramaz. Ama Kubernetes kümeniz muhtemelen ağ politikasını uygulamıyor, dolayısıyla politika oluşturulur ama uygulanmaz.

> http://localhost:30016 adresini yenileyin, uygulama (muhtemelen) hâlâ çalışıyor

Politikayı uygulayan bir ağ sağlayıcısıyla yeni bir kümeye geçeceğiz ve onu oluşturacağız.

_Kaynakları boşaltmak için mevcut uygulamayı kaldırın:_

```
kubectl delete  -f labs/networkpolicy/specs/apod
```

** Zaten K3d kullanıyorsanız, port çakışması almayalım diye kümenizi durdurun:**

```
k3d cluster stop k8s
```

## k3d CLI'ı kurmak

[k3d](https://k3d.io), her node'un bir Docker container'ının içinde çalıştığı yerel Kubernetes kümeleri oluşturmak için bir araçtır. Docker Desktop kadar kullanıcı dostu değil, ama kümenizi yapılandırmak için gelişmiş seçenekler verir.

- Kurulum talimatlarını kullanın https://k3d.io/v5.0.0/#installation **YA DA**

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

_k3d, Docker gerektirir - Linux'ta Docker Engine ya da Mac/Windows'ta Docker Desktop, dolayısıyla onu başka bir container çalışma ortamıyla kullanamazsınız._

## NetworkPolicy destekli yeni bir küme denemek

Farklı ortamları ya da projeleri temsil etmek için k3d ile basit kümeler oluşturabilir, sonra ihtiyaç duyduğunuzda onları başlatıp durdurabilirsiniz. [k3d cluster create](https://k3d.io/v5.0.0/usage/commands/k3d_cluster_create/)'in birçok seçeneği var.

k3d kümeleri varsayılan olarak Flannel CNI eklentisini kullanır (çoğu küme gibi), ama yeni bir kümeyi hiç ağ eklentisi olmadan yapılandırabilirsiniz.

_Ağsız yeni bir küme oluşturun:_

```
k3d cluster create labs-netpol -p "30000-30040:30000-30040@server:0" --k3s-arg '--flannel-backend=none@server:0' --k3s-arg '--disable=servicelb@server:0' --k3s-arg '--disable=traefik@server:0' --k3s-arg '--disable=metrics-server@server:0'
```

- bu, Flannel CNI kurulu olmadan tek node'lu bir küme oluşturur
- portlar yerel makineye yayınlanır, böylece NodePort Service'leriyle localhost kullanabilirsiniz
- LoadBalancer desteği ve metrikler gibi ekstra k3d özellikleri kapatılır

> k3d, Kubectl context'inizi yeni kümeyi gösterecek şekilde değiştirecek

Kümede bir node'unuz olmalı - aslında bir Docker container'ı:

```
docker ps
```

📋 Yeni kümenizin durumunu kontrol edin. Şimdi uygulama çalıştırmaya hazır mı?

<details>
  <summary>Emin değil misiniz?</summary>

Küme hazır değil:

```
kubectl get nodes
```

Node _NotReady_ durumunda, çünkü kurulu bir ağ yok.

Biraz daha derine inin, DNS sunucusunun çalışmadığını göreceksiniz:

```
kubectl get deploy -n kube-system
```

DNS bir ağ eklentisi gerektirir.

</details><br />

[Calico](https://docs.projectcalico.org/getting-started/kubernetes/) NetworkPolicy'yi destekleyen bir ağ eklentisidir. Açık kaynak ve ağ politikası gerektiğinde çok yaygın kullanılır.

Ağ eklentisi bir DaemonSet olarak çalışır, ama node'daki işletim sisteminin ağ yapılandırmasını değiştirmek için privileged init container'lar da kullanır. Bu yüzden k3d kullanıyoruz, böylece ana kümenizdeki ağı etkilemiyoruz:

- [k3d/calico-v3.33.0.yaml](./specs/k3d/calico-v3.33.0.yaml) - Calico dökümanlarından, ağ eklentisini ve RBAC kurallarını içerir

_Calico'yu kurun ve Pod'ların hazır olmasını bekleyin:_

```
kubectl apply -f labs/networkpolicy/specs/k3d

kubectl get pods -n kube-system --watch
```

> `kube-system` namespace'inde çeşitli Calico Pod'larının başladığını göreceksiniz

📋 Küme şimdi hazır mı?

<details>
  <summary>Emin değil misiniz?</summary>

```
kubectl get nodes
```

Node'unuz şimdi hazır olmalı ve `coredns` Deployment'ı ölçeğe ulaşmış olmalı.

</details><br />

Artık ağ politikası uygulayan bir kümemiz var, APOD uygulamasını tekrar deneyebiliriz:

```
kubectl apply -f labs/networkpolicy/specs/apod
```

> Bu, aynı uygulamayı yeni kümede çalıştırır. Pod'lar çalışırken http://localhost:30016 adresine göz atın ve hepsinin çalıştığını kontrol edin

Aynı deny-all politikasını uygulayın:

```
kubectl apply -f labs/networkpolicy/specs/deny-all

kubectl get netpol
```

> Calico bu politikayı uygulayacak. http://localhost:30016 adresini yenileyin, uygulama zaman aşımına uğrar
 
Web uygulamasından API'ye **ya da DNS sunucusuna bile** iletişime izin veren bir egress politikası yok.

```
# bu bir kötü adres mesajıyla başarısız olacak: 
kubectl exec deploy/apod-web -- wget -O- http://apod-api/image
```

📋 Bunun yalnızca bir DNS sorunu olmadığını, API Pod'unun IP adresini bulup web Pod'undan bir exec ile çağırarak kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

IP adresini wide bir Pod listesiyle yazdırın:

```
kubectl get po -l app=apod-api -o wide
```

Artık IP adresini komutta kullanabilirsiniz:

```
# bu bir zaman aşımıyla başarısız olacak
kubectl exec deploy/apod-web -- wget -O- -T2 http://<pod-ip-address>/image
```

</details><br />

## Uygulama bileşenleri için politikalar dağıtmak

Herhangi bir kazara ağ iletişimini önlemek için genellikle varsayılan bir deny-all politikası görürsünüz. O durumda bileşenleriniz arasındaki tüm iletişim hatlarını açıkça modellemeniz gerekir:

- [network-policies/apod-log.yaml](./specs/apod/network-policies/apod-log.yaml) - web Pod'undan API portuna ingress'e izin verir; bu bileşen giden çağrı yapmadığı için egress yok

- [network-policies/apod-web.yaml](./specs/apod/network-policies/apod-web.yaml) - herhangi bir konumdan ingress'e izin verir; iki API Pod'una ve DNS sunucusuna egress (böylece uygulama API Pod'larının IP adreslerini alabilir)

- [network-policies/apod-api.yaml](./specs/apod/network-policies/apod-api.yaml) - web Pod'undan ingress'e izin verir; DNS sunucusuna ve 3. taraf API'sinin barındırıldığı IP adresi aralıklarına egress

> Erişimi bunun gibi IP bloklarıyla sınırlamak isterseniz, kullandığınız servislerin statik adreslerinin olması gerekir (onları örneğin `dig api.nasa.gov` kullanarak bulabilirsiniz)

_Yeni politikaları uygulayın:_

```
kubectl apply -f labs/networkpolicy/specs/apod/network-policies

kubectl get netpol
```

_Web Pod'unun API'yi kullanabildiğini doğrulayın:_

```
kubectl exec deploy/apod-web -- wget -O- -T2 http://apod-api/image
```

API, NASA API'lerinden veri getirir:

```
kubectl describe netpol apod-api
```

> http://localhost:30016 adresini yenileyin, uygulama tekrar çalışıyor olacak

## Lab

APOD uygulamasını güzelce güvenceye alınmış bir ağla çalışır hale getirdik, ama politikalar olabileceği kadar sıkı kontrol edilmiyor.

Trafiğe etiket seçicilerine göre izin veriliyor ve kötü niyetli bir kullanıcı beklenen etiketlerle bir Pod dağıtıp erişim kazanabilir:

- [apod-hack/sleep.yaml](./specs/apod-hack/sleep.yaml) - `apod-web` etiketine sahip temel bir sleep Pod'u

O Pod'u dağıtın, onu güvenliği atlamak ve API'yi kullanmak için kullanabilirsiniz:

```
kubectl apply -f labs/networkpolicy/specs/apod-hack

kubectl exec sleep -- wget -O- http://apod-api/image
```

Bu, uygulamayı RBAC ile güvenceye alınabilen özel bir namespace'e dağıtarak önlenebilir. Sizin için iki görev:

- uygulamayı `apod` namespace'ini kullanacak şekilde değiştirin
- ağ politikalarını ingress trafiğini `apod` ns'indeki Pod'larla sınırlayacak şekilde değiştirin

(Başlamak için mevcut APOD uygulamasını silmek isteyeceksiniz).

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

k3d kümenizi yeniden kullanmak **isterseniz**, tüm alıştırma kaynaklarını silebilirsiniz:

```
kubectl delete ns apod

kubectl delete all,netpol -A -l kubernetes.courselabs.co=network-policy
```

**Ya da** bu kümeyi silip eskisine geri dönmek isterseniz:

```
k3d cluster delete labs-netpol

kubectl config use-context docker-desktop # YA DA eski küme adınız

kubectl delete all,netpol -A -l kubernetes.courselabs.co=network-policy
```

**Ve** başlangıçta durdurduğunuz bir K3d kümesi kullanıyorduysanız, onu tekrar başlatmanız gerekecek:

```
k3d cluster start k8s
```
