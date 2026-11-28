---
title: Affinity
lang: tr
slug: affinity
section: production
order: 2
duration: 45
requires: [kubernetes]
status: updated
upstream: labs/affinity
---
# Pod ve Node Affinity ile Zamanlama

Affinity, Pod'ların başka Pod'lara ya da node'lara göre zamanlanmasını isteyebileceğiniz bir özelliktir. Bir Deployment'ta birden fazla Pod çalıştırıp hepsinin farklı node'larda çalışmasını isteyebilir ya da web Pod'larının API Pod'larıyla aynı node'da çalışmasını istediğiniz bir web uygulamanız olabilir.

Affinity kurallarını Pod spesifikasyonunuza eklersiniz. _required_ (gerekli) kurallar olabilirler, ki bu bir kısıtlama gibi davrandıkları ve karşılanamazlarsa Pod'un pending durumunda kaldığı anlamına gelir. Ya da _preferred_ (tercih edilen) kurallar olabilirler, ki bu Kubernetes'in onları karşılamaya çalışacağı, ama karşılayamazsa Pod'ları yine de zamanlayacağı anlamına gelir.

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

- [Affinity ve anti-affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity) - node'lara ve Pod'lara uygulamak

- [Affinity API spec'i](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#affinity-v1-core) - Pod spec'inin parçası

- [Standart node etiketleri ve taint'leri](https://kubernetes.io/docs/reference/labels-annotations-taints/) - node affinity için kullanabileceğiniz

## Node affinity

Pod'ların nasıl yerleştirildiğini görebilmek için çok node'lu bir küme kullanacağız. [k3d](https://k3d.io) bunun için harika bir araç.

- k3d'yi kurulum talimatlarından kurun https://k3d.io/v5.0.0/#installation **YA DA**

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

_Her worker node'un en fazla 5 Pod çalıştırmakla sınırlandığı ve k3d'nin kurduğu ekstra şeylerin kapatıldığı 3 node'lu bir küme oluşturun:_

```
k3d cluster create labs-affinity --servers 1 --agents 2 -p "30780-30799:30780-30799" --k3s-arg '--kubelet-arg=max-pods=5@agent:*' --k3s-arg '--disable=metrics-server@server:0' --k3s-arg '--disable=traefik@server:0'
```

Node listesini kontrol edin ve agent-1'in 5 Pod kapasitesi olduğunu doğrulayın:

```
kubectl get nodes

kubectl describe node k3d-labs-affinity-agent-1
```

📋 Control plane node'unun belirli bir Pod kapasitesi ayarlı değil. Varsayılan kapasite nedir?

<details>
  <summary>Nasıl yapılır?</summary>

Node'un ayrıntılarını yazdırıp kapasiteyi görmek için kaydırabilirsiniz:

```
kubectl describe node k3d-labs-affinity-server-0
```

Ya da Pod kapasitesini doğrudan JSONPath ile yazdırabilirsiniz:

```
kubectl get node k3d-labs-affinity-server-0 -o jsonpath='{.status.capacity.pods}'
```

> Varsayılan kapasitenin 110 Pod olduğunu göreceksiniz, ki bu [en iyi pratik önerilerinden](https://kubernetes.io/docs/setup/best-practices/cluster-large/) biridir

</details><br/>

Altı replika çalıştıran şu [whoami Deployment'ını](./specs/whoami/deployment.yaml) oluşturun:

```
kubectl apply -f labs/affinity/specs/whoami
```

Pod'ları kontrol edin, tüm node'lara dağıtılmış olduklarını göreceksiniz:

```
kubectl get pods -l app=whoami -o wide
```

> [clusters lab'ında](../clusters/README.md) Pod'ları zamanlamak için taint'leri ve toleration'ları ve node seçicilerini nasıl kullanacağımızı gördük - ama bu seçenekler affinity kadar esnek değil.

Tüm Pod'ları [CIS uyumlu](https://www.aquasec.com/cloud-native-academy/kubernetes-in-production/kubernetes-cis-benchmark-best-practices-in-brief/) olarak doğrulanmış node'larda çalıştırmak istiyorsak node'lara bir etiket ekleyip bir node seçicisi kullanabiliriz; ama worker node'larla sınırlayıp control plane'i hariç tutmak isteseydik, taint'ler ve toleration'lar kullanmak zorunda kalırdık.

Node affinity her iki gereksinimi tek bir yerde ayarlamanıza izin verir:

- [compliance-required/deployment.yaml](./specs/whoami/compliance-required/deployment.yaml) - Pod'ları control plane node'larından uzak tutmak için standart role etiketini ve Pod'ları doğrulanmış node'lara yerleştirmek için özel bir CIS etiketini kullanır

> Bu bir _requiredDuringSchedulingIgnoredDuringExecution_ kuralıdır, ki bu Pod'lar zamanlandığında karşılanması gerektiği, ama mevcut Pod'ların gereksinimleri karşılamasalar bile kaldırılmayacağı anlamına gelir.

📋 `labs/affinity/specs/whoami/compliance-required`'daki güncellemeyi uygulayın. Mevcut Pod'lara ne oluyor?

<details>
  <summary>Emin değil misiniz?</summary>

Değişikliği uygulayın:
```
kubectl apply -f labs/affinity/specs/whoami/compliance-required
```

ReplicaSet'leri izlerseniz mevcut RS'in bir Pod azaltıldığını ve yeni bir RS oluşturulduğunu göreceksiniz, ama asla tam kapasiteye ölçeklenmez:

```
kubectl get rs -l app=whoami --watch
```

Affinity kuralı mevcut Pod'ları etkilemez, ama kural Pod spec'inin parçasıdır ve Pod spec'inde bir değişiklik Deployment tarafından yeni bir ReplicaSet olarak rollout edilir.

</details><br/>

Pod'ları şimdi listeleyin, uygulamanın tam kapasitede olmadığını göreceksiniz:

```
kubectl get pods -l app=whoami -o wide
```

> Orijinal Pod spec'inden 5 Pod var - güncellemede yalnızca biri sonlandırıldı; 3 yeni Pod'un hepsi _Pending_ durumunda.

📋 Pod'lar neden pending? Tüm Pod'ların onda zamanlanması için agent-1 node'una ne yapabilirsiniz?

<details>
  <summary>Emin değil misiniz?</summary>

Yeni Pod'lardan birini describe edin (buna yardımcı olmak için ekstra bir etiket uygulanmış):

```
kubectl describe po -l app=whoami,update=compliance-required
```

Sorunu göreceksiniz:

_Warning  FailedScheduling  44s   default-scheduler  0/3 nodes are available: 3 node(s) didn't match Pod's node affinity/selector._

Affinity kuralı `cis-compliance=verified` etiketine sahip bir node gerektirir; bunu agent-1 node'una ekleyebilirsiniz:

```
kubectl label node k3d-labs-affinity-agent-1 cis-compliance=verified
```

</details><br/>

Node'unuz hazır olduğunda ReplicaSet'leri kontrol edin:

```
kubectl get rs -l app=whoami
```

> Yeni Pod'lardan bazılarının zamanlandığını ve çalışmaya başladığını göreceksiniz (bunlar agent-1'de olacak). Yeni ReplicaSet ölçeklenir ve eskisi ölçeği düşürülür - ama tam kapasiteye değil.

Rollout tamamlanamaz. Yeni Pod'ları tekrar describe edin, sorunu göreceksiniz:

```
kubectl describe po -l app=whoami,update=compliance-required
```

_Warning  FailedScheduling  3m24s  default-scheduler  0/3 nodes are available: 1 Too many pods, 2 node(s) didn't match Pod's node affinity/selector._

Yalnızca bir node affinity gereksinimleriyle eşleşir ve en fazla 5 Pod çalıştıracak şekilde yapılandırılmıştır. Daha fazla Pod çalıştıracak kapasitesi yok, dolayısıyla eskileri değiştirmek için yenileri başlatılamaz.

## Node topolojisi

Affinity için daha tipik bir kullanım, bir kümedeki node'lar arasında Pod'ların yayılmasını zorlamaktır. Bu, node'ların konumunun etiketlerde temsil edildiği kümenin _topolojisine_ bağlıdır.

Her küme, her node'u benzersiz olarak tanımlayan bir _hostname_ etiketi ekler:

```
kubectl get nodes -L kubernetes.io/hostname
```

> Bu topolojinin en düşük seviyesidir - her node'un farklı bir etiket değeri vardır

Kümeler genellikle node'ların coğrafyasını temsil etmek için daha fazla etiket ekler. Bulut servisleri genellikle node'un çalıştığı veri merkezini tanımlamak için _region_ etiketleri ve ayrıca region içindeki başarısızlık bölgesini tanımlamak için _zone_ etiketleri ekler.

Bunu kümemizde simüle ederek çalışmak için region'lar ve zone'lar elde edeceğiz:

```
kubectl label node --all topology.kubernetes.io/region=lab

kubectl label node k3d-labs-affinity-server-0 topology.kubernetes.io/zone=lab-a

kubectl label node k3d-labs-affinity-agent-0 topology.kubernetes.io/zone=lab-a

kubectl label node k3d-labs-affinity-agent-1 topology.kubernetes.io/zone=lab-b
```

> Artık tüm node'lar `lab` region'ında; control plane ve agent-0 ikisi de `lab-a` zone'unda; agent-1 `lab-b` zone'unda.

## Pod affinity ve anti-affinity

Node topolojisini Pod affinity kurallarında kullanırsınız - Pod'ların başka Pod'ların çalıştığı (ya da çalışmadığı) node'larda çalışması gerektiğini ifade ederek.

Çalışacak taze bir Pod setimiz olması için whoami Deployment'ını silerek başlayın:

```
kubectl delete deploy whoami 
```

[colocate-region/deployment.yaml](./specs/whoami/colocate-region/deployment.yaml)'deki yeni spec'in iki affinity kuralı var:

- Pod'ların control plane node'larında çalışmasını önlemek için node affinity
- tüm Pod'ların aynı region'daki node'larda çalışmasını gerektirmek için Pod affinity

Pod affinity, gruplamanın gerçekleştiği seviyeyi belirtmek için topology key'i kullanır - tüm Pod'ları aynı region, zone ya da node'a koymak için küme etiketlerimizi kullanabiliriz.

```
kubectl apply -f labs/affinity/specs/whoami/colocate-region

kubectl get po -l app=whoami -o wide
```

> Pod'lar her ikisi de aynı region'da olan iki agent node'una zamanlanacak

Zone'lar bir region içindeki farklı başarısızlık alanlarını tanımlamak için kullanılır - her zone'un özel gücü ve ağı olabilir, dolayısıyla bir zone başarısız olursa başka bir zone'daki sunucular çalışmaya devam eder.

Zone'lu bir kümede, yüksek erişilebilirlik için Pod'ların farklı zone'lardaki node'larda çalışmasını sağlamak isteyebilirsiniz. Bunu anti-affinity ile yaparsınız:

- [spread-zone/deployment.yaml](./specs/whoami/spread-zone/deployment.yaml) - Pod'ların control plane'de çalışabilmesi için node affinity'yi kaldırır; Pod'ları tek bir region'da tutmak için Pod affinity ve Pod'ları aynı zone'daki diğer Pod'lardan uzak tutmak için Pod anti-affinity kullanır.

Mevcut Deployment'ı temizleyin ve yenisini oluşturun:

```
kubectl delete deploy whoami 

kubectl apply -f labs/affinity/specs/whoami/spread-zone
```

📋 Kaç Pod çalışıyor? Hangi node'lardalar?

<details>
  <summary>Emin değil misiniz?</summary>

```
kubectl get po -l app=whoami,update=spread-zone -o wide
```

Biri agent-1'de diğeri agent-0 ya da server'da olmak üzere iki Pod çalıştığını göreceksiniz. Geri kalanların hepsi Pending kalacak ve bir Pending Pod'u describe ederseniz affinity kurallarıyla eşleşen mevcut node olmadığını göreceksiniz.

Bunlar _required_ affinity kurallarıdır ve aynı zone'daki bir node'da bu Deployment'tan başka bir Pod zaten çalışıyorsa Pod'ların bir node'da çalışmaması gerektiğini belirtir.

Dolayısıyla agent-1'de bir Pod çalışırken, lab-b zone'undaki node'lar için daha fazla Pod zamanlanmaz; ve agent-0 ya da server'da bir Pod çalışırken, lab-a zone'u için daha fazla Pod zamanlanmaz.

</details><br/>

Bu muhtemelen istediğiniz şey değil. Kural bunun yerine şöyle olabilir: _tüm Pod'lar aynı region'da çalışmak **zorunda**, ve region içinde Pod'lar zone'lar arasında yayılmalı (should) - ama aynı zone'da birden fazla Pod çalıştırmak sorun değil_. Bu spec o kuralı ifade eder:

- [prefer-spread-zone/deployment.yaml](./specs/whoami/prefer-spread-zone/deployment.yaml) - region seviyesinde required bir affinity kuralına ve zone seviyesinde preferred bir kurala sahip

Deployment'ı bu spec ile değiştirin:

```
kubectl delete deploy whoami

kubectl apply -f labs/affinity/specs/whoami/prefer-spread-zone
```

Artık altı replikanın hepsinin çalıştığını, her node'da en az bir Pod ile bulmalısınız (_ama bu kural yumuşak bir tercih olduğundan tüm Pod'ları bir node'da bulabilirsiniz_):

```
kubectl get po -l app=whoami,update=prefer-spread-zone -o wide
```

## Lab

Preferred affinity kurallarının bir ağırlığı vardır, dolayısıyla tercihlerinizin önceliğini ifade edebilirsiniz.

Bu lab için bunu whoami uygulaması için affinity kuralları ifade etmek için kullanmak istiyoruz - şöyle yapılandırılmış yeni bir Deployment spec'i oluşturun:

- Pod'lar yalnızca `cis-compliance` etiketi uygulanmış worker node'larda çalışsın

- Pod'lar `cis-compliance=verified` etiketli node'larda çalışmayı tercih etsin

- Ama Pod'lar `cis-compliance=in-progress` etiketli node'larda çalışabilsin

Bir rollout ile boğuşmanıza gerek kalmaması için mevcut Deployment'ı silerek başlayın:

```
kubectl delete deploy whoami 
```

agent-0'ın CIS uyumluluğu alma sürecinde olduğunu işaretlemeniz gerekecek, böylece Pod'lar onda çalışabilir. Deployment'ınızı agent-1'de - ki CIS doğrulanmış - beş Pod ve agent-0'da yalnızca bir Pod çalışacak şekilde yapılandırabilir misiniz?

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___

## **EKSTRA** Çoklu mimari imajlar için node affinity

<details>
  <summary>Çok platformlu kümelerle çalışmak</summary>

Docker imajları çoklu mimari desteğiyle yayınlanabilir, dolayısıyla bir imaj etiketinin aslında farklı CPU mimarilerinde ya da işletim sistemlerinde çalışan birkaç varyantı olur.

Bu örnek, Intel ya da Arm kullanan Linux sunucularında ya da Intel'de Windows sunucularında çalışabilen basit bir web sunucusudur: [ghcr.io/yasinoz/diamol/ch02-hello-diamol-web:latest](https://hub.docker.com/r/diamol/ch02-hello-diamol-web/tags).

Node'larınız için işletim sistemini ve CPU mimarisini kontrol edebilirsiniz:

```
kubectl get nodes -L kubernetes.io/os -L kubernetes.io/arch
```

> Sizinkiler (muhtemelen) hepsi amd64 (Intel) üzerinde Linux olacak - ama bir Kubernetes kümesi platformların bir karışımını içerebilir.

Çoklu mimari imajlarınız varsa affinity kurallarını kümenizden en iyi şekilde yararlanmak için kullanabilirsiniz. Belki üretim kümenizde 20 Linux node ve 5 Windows node var. Windows node'ları esas olarak eski (legacy) uygulamalar için - ama onların kapasitesini de kullanmak istiyorsunuz.

- [multi-arch/linux-or-windows.yaml](./specs/multi-arch/linux-or-windows.yaml) o gereksinimi ifade eder: Pod'lar (Linux ya da Windows) node'larda çalışmak zorunda, ama Linux için 10'a 1 tercihle, dolayısıyla yalnızca Linux node'ları doluysa Windows node'larında Pod olacak

📋 Spec'te neden bu kadar çok affinity kuralı var?

<details>
  <summary>Emin değil misiniz?</summary>

İşletim sistemi ve mimari etiketleri tüm Kubernetes kümeleri için standarttır, ama etiketlerin adı değişti:

- eski sürümler `beta.kubernetes.io/os` ve `beta.kubernetes.io/arch` kullandı
- yeni sürümler `kubernetes.io/os` ve `kubernetes.io/arch` kullanır

Kurallar her ikisini de kullanır, böylece aynı spec eski ve yeni kümelerde kullanılabilir.

</details><br/>

Kümeniz yalnızca Linux, ama yine de tüm Pod'ları çalıştırabilmelisiniz:

```
kubectl delete deploy whoami 

kubectl apply -f labs/affinity/specs/multi-arch

kubectl get po -o wide -l app=hello-web
```

> Server'da ve her iki agent'ta Pod'lar göreceksiniz - node rolleri için affinity kuralı yok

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

k3d kümenizi kullanmaya devam etmek istiyorsanız, lab kaynaklarını temizleyin:

```
kubectl delete svc,deploy -l kubernetes.courselabs.co=affinity
```

**YA DA** k3d kümenizi kaldırın ve önceki kümenize (örneğin Docker Desktop) geri dönün:

```
k3d cluster delete labs-affinity

kubectl config use-context docker-desktop

# adını bilmiyorsanız önceki context'inizi bulmak için bunu kullanın:
kubectl config get-contexts
```
