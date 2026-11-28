---
title: Rol Tabanlı Erişim Kontrolü (RBAC)
lang: tr
slug: rbac
section: advanced-modelling
order: 1
duration: 50
requires: [kubernetes]
status: updated
upstream: labs/rbac
---
# Rol Tabanlı Erişim Kontrolü

Kubernetes ince taneli erişim kontrolünü destekler, dolayısıyla kümenizdeki kaynaklarla kimin çalışma iznine sahip olduğuna ve onlarla ne yapabileceklerine karar verebilirsiniz.

[RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)'in iki parçası vardır, izinleri ve izinlere kimin sahip olduğunu ayrıştırır - bu, güvenliği yönetilebilir sayıda nesneyle modellemenize olanak tanır:

- Role'ler kaynaklar (Pod'lar ve Secret'ler gibi) için erişim izinlerini tanımlar, belirli eylemlere (oluşturma ve silme gibi) izin verir
- RoleBinding'ler bir Role'deki izinleri bir özneye verir, ki bu bir Kubectl kullanıcısı ya da bir Pod'da çalışan bir uygulama olabilir.

Role'ler ve RoleBinding'ler belirli bir namespace'teki nesnelere uygulanır; ayrıca benzer bir API'ye sahip olan ve tüm namespace'ler genelinde nesnelere erişimi güvenceye alan ClusterRole ve ClusterRoleBinding'ler de vardır.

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

Süre: yaklaşık 50 dakika.

Bir **Kubernetes kümesi** çalışıyor olmalı. Docker Desktop bir tane sunar:
*Settings -> Kubernetes -> Enable Kubernetes*. Kontrol edin:

```
kubectl get nodes
```

`STATUS` değeri `Ready` olan en az bir node görmelisiniz. Komut takılıyor ya da
hata veriyorsa küme hâlâ başlıyordur - bir dakika verip tekrar deneyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## API spesifikasyonları

- [Role](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#role-v1-rbac-authorization-k8s-io)
- [RoleBinding](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#rolebinding-v1-rbac-authorization-k8s-io)
- [ClusterRole](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#clusterrole-v1-rbac-authorization-k8s-io)
- [ClusterRoleBinding](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#clusterrolebinding-v1-rbac-authorization-k8s-io)

<details>
  <summary>YAML'a genel bakış</summary>

## Role ve RoleBinding API spec'i

Role'ler **kurallar** olarak bir dizi izin içerir:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-viewer
  namespace: default 
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
```

Her kural bir ya da daha fazla kaynak tipine erişimi güvenceye alır. Her kural için:

- `apiGroups` - kaynağın namespace'i, ki onu nesne meta verisindeki `apiVersion`'da kullanırsınız; Pod'lar yalnızca `v1`'dir dolayısıyla apiGroup boştur, Deployment'lar `apps/v1`'dir dolayısıyla apiGroup `apps` olur
- `resources` - kaynağın tipi, ki onu nesne meta verisinde `kind` olarak kullanırsınız
- `verbs` - rolün kaynak üzerinde yapılmasına izin verdiği eylemler

Bu rol, `default` namespace'inde Kubectl `get pods` ve `describe pod` izinlerine eşittir.

RoleBinding'ler bir rolü bir dizi **özneye** uygular:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: student-pod-viewer
  namespace: default 
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-viewer
subjects:
- kind: User
  name: student@courselabs.co
  namespace: default
```

- `namespace`, Role'deki namespace ile eşleşmelidir
- `roleRef`, Role'e adıyla atıfta bulunur
- `subjects`, rolün uygulandığı User'lar, Group'lar ya da ServiceAccount'lardır - farklı namespace'lerde olabilirler

</details><br/>

___

## * **Docker Desktop kullanıyorsanız önce bunu yapın** *

Docker Desktop'ın eski sürümlerinde [varsayılan RBAC kurulumunda bir hata](https://github.com/docker/for-mac/issues/4774) var, ki bu izinlerin doğru uygulanmaması anlamına gelir. Docker Desktop v4.2 ya da öncesinde Kubernetes kullanıyorsanız, hatayı düzeltmek için bunu çalıştırın:

```
# Docker Desktop for Mac'te (ya da Windows'ta WSL2):
sudo chmod +x ./scripts/fix-rbac-docker-desktop.sh
./scripts/fix-rbac-docker-desktop.sh

# YA DA Docker Desktop for Windows'ta (PowerShell):
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope Process -Force
./scripts/fix-rbac-docker-desktop.ps1
```

> Docker Desktop 4.3.0 sorunu düzeltir, dolayısıyla komutu çalıştırıp _Error from server (NotFound): clusterrolebindings.rbac.authorization.k8s.io "docker-for-desktop-binding" not found_ görürseniz - bu, sürümünüzde hata olmadığı ve devam edebileceğiniz anlamına gelir. 
___

## API erişimini Service Account'larla güvenceye almak

Son kullanıcı erişimi için kimlik doğrulaması Kubernetes'in dışında yönetilir, dolayısıyla RBAC'ı kümeye dahili erişim için - Kubernetes'te çalışan uygulamalar için - kullanacağız.

Pod listesi almak için Kubernetes API sunucusuna bağlanan, onları gösteren ve silmenize izin veren basit bir web uygulaması kullanacağız.

Uygulamada görmek için bir Pod'umuz olsun diye bir sleep Deployment'ı oluşturun:

```
kubectl apply -f labs/rbac/specs/sleep.yaml
```

Web uygulaması için ilk spec hiç RBAC kuralı içermez, ama Pod için belirli bir güvenlik hesabı içerir:

- [kube-explorer/deployment.yaml](specs/kube-explorer/deployment.yaml) - bir ServiceAccount oluşturur ve Pod spec'ini o ServiceAccount'u kullanacak şekilde ayarlar

📋 `labs/rbac/specs/kube-explorer`'daki kaynakları dağıtın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/rbac/specs/kube-explorer
```

</details><br />

> Uygulamaya http://localhost:8010 ya da http://localhost:30010 adresinden göz atın

Bir hata göreceksiniz. Uygulama Pod listesi almak için Kubernetes REST API'sine bağlanmaya çalışıyor, ama bir 403 Forbidden hata mesajı alıyor.

Kubernetes Pod'da otomatik olarak bir kimlik doğrulama jetonu doldurur, ki uygulama onu API sunucusuna bağlanmak için kullanır:

📋 kube-explorer Pod'u hakkındaki tüm ayrıntıları yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
# Pod ID'sini alabilir ya da etiketi kullanabilirsiniz
kubectl describe pod -l app=kube-explorer
```

</details><br />

> `/var/run/secrets/kubernetes.io/serviceaccount` adresinde mount edilmiş bir volume göreceksiniz - bu Pod spec'inde değil, onu eklemek bir Kubernetes varsayılanı

```
kubectl exec deploy/kube-explorer -- cat /var/run/secrets/kubernetes.io/serviceaccount/token
```

> Bu, Service Account için kimlik doğrulama jetonu, böylece Kubernetes API kullanıcısının kimliğini biliyor

Dolayısıyla uygulama **kimlik doğrulanmış (authenticated)** ve API'yi kullanmasına izin veriliyor, ama hesap Pod listelemek için **yetkili (authorized)** değil. Güvenlik öznesi - ServiceAccount'lar, Group'lar ve User'lar - hiç izin olmadan başlar ve kaynaklara erişim verilmesi gerekir.

Bir kullanıcının izinlerini `auth can-i` komutuyla kontrol edebilirsiniz:

```
kubectl auth can-i get pods -n default --as system:serviceaccount:default:kube-explorer
```

> Bu komut kullanıcılar ve ServiceAccount'lar için çalışır - ServiceAccount ID'si namespace'i ve adı içerir

RBAC kuralları API sunucusuna bir istek yapıldığında uygulanır, dolayısıyla bu uygulamayı bir Role ve RoleBinding dağıtarak düzeltebiliriz:

- [rbac-namespace/role-pod-manager.yaml](specs/kube-explorer/rbac-namespace/role-pod-manager.yaml) - default namespace'inde Pod'ları listeleme ve silme izinlerine sahip bir Role oluşturur
- [rbac-namespace/rolebinding-pod-manager-sa.yaml](specs/kube-explorer/rbac-namespace/rolebinding-pod-manager-sa.yaml) - yeni Role'ü uygulamanın Service Account'una uygulayan bir RoleBinding oluşturur

📋 `labs/rbac/specs/kube-explorer/rbac-namespace`'teki kuralları dağıtın ve Service Account'un artık izni olduğunu doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/rbac/specs/kube-explorer/rbac-namespace

kubectl auth can-i get pods -n default --as system:serviceaccount:default:kube-explorer
```

</details><br />

Artık uygulamanın ihtiyaç duyduğu izinleri var. Siteyi yenileyin, bir Pod listesi göreceksiniz. sleep Pod'unu silebilirsiniz, sonra ana sayfaya geri dönün, ReplicaSet tarafından oluşturulan bir yedek Pod göreceksiniz.

## Küme çapında izinler vermek

Role binding erişimi default namespace'e sınırlar, aynı ServiceAccount sistem namespace'indeki Pod'ları göremez:

📋 `kube-explorer` hesabının `kube-system` namespace'inde Pod alıp alamayacağını kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl auth can-i get pods -n kube-system --as system:serviceaccount:default:kube-explorer
```
</details><br />

Her namespace'teki Pod'lara daha fazla Role ve RoleBinding ile erişim verebilirsiniz, ama izinlerin tüm namespace'ler genelinde uygulanmasını isterseniz bir ClusterRole ve ClusterRoleBinding kullanabilirsiniz:

- [rbac-cluster/clusterrole-pod-reader.yaml](specs/kube-explorer/rbac-cluster/clusterrole-pod-reader.yaml) - küme için Pod izinlerini ayarlar; meta veride namespace olmadığına dikkat edin
- [rbac-cluster/clusterrolebinding-pod-reader-sa.yaml](specs/kube-explorer/rbac-cluster/clusterrolebinding-pod-reader-sa.yaml) - rolü uygulamanın ServiceAccount'una uygular

📋 `labs/rbac/specs/kube-explorer/rbac-cluster`'daki küme kurallarını dağıtın ve SA'nın sistem namespace'inde Pod alabildiğini, ama onları silemediğini doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/rbac/specs/kube-explorer/rbac-cluster/

kubectl auth can-i get pods -n kube-system --as system:serviceaccount:default:kube-explorer

kubectl auth can-i delete pods -n kube-system --as system:serviceaccount:default:kube-explorer
```

</details><br />

> Uygulamaya querystring'de bir namespace ile göz atın, örneğin http://localhost:8010/?ns=kube-system ya da http://localhost:30010/?ns=kube-system

Uygulama artık diğer namespace'lerdeki Pod'ları görebilir.

RBAC izinleri ince kontrol edilir. Uygulamanın yalnızca Pod kaynaklarına erişimi var - _Service Accounts_ bağlantısına tıklarsanız uygulama tekrar 403 Forbidden hatasını gösterir.

## Lab

RBAC'a aşina olmanız gerekir. Üretim kümelerinde kesinlikle kısıtlı izinleriniz olacak ve yeni erişime ihtiyaç duyarsanız, admin'e ihtiyacınız olan şey için bir Role ve RoleBinding verirseniz onu daha hızlı alırsınız.

Biraz pratik yapın, kube-explorer uygulamasındaki ServiceAccount görünümünün default namespace'teki nesneler için doğru çalışması için yeni RBAC kuralları dağıtarak.

Ha - bir şey daha :) ServiceAccount jetonunu Pod'a mount etmek varsayılan davranıştır ama çoğu uygulama Kubernetes API sunucusunu kullanmaz. Bu potansiyel bir güvenlik sorunu, dolayısıyla sleep Pod'unu bir jeton mount edilmemiş olacak şekilde düzenleyebilir misiniz?

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___

## **EKSTRA** Son kullanıcı izinlerini yönetmek

<details>
  <summary>Kubectl kullanıcıları için RBAC</summary>

Kubernetes son kullanıcı kimlik doğrulaması için başka sistemlerle entegre olur, ama bir dev kurulumda kullanıcılar için sertifikalar oluşturup onlar için RBAC kuralları uygulayabilirsiniz. Bu günlük iş değil, ama ilgileniyorsanız [Kullanıcılar için RBAC](rbac-for-users.md)'taki alıştırmaları çalışabilirsiniz.

</details><br />

___

## **EKSTRA** ClusterRole'leri belirli namespace'lere uygulamak

<details>
  <summary>Standart Kubernetes rollerini kullanmak</summary>

Genel erişim için iyi bir başlangıç noktası veren yerleşik ClusterRole'ler var - `view`, `edit` ve `admin` dahil.

ClusterRole'ler bir ClusterRoleBinding ile küme çapında öznelere **ya da** bir RoleBinding ile belirli namespace'lere bağlanabilir:

- [rolebinding-edit-default.yaml](specs/user/rolebinding-edit-default.yaml) - `edit` ClusterRole'ünü yeni kullanıcıya, `default` namespace'iyle sınırlı olarak uygular

```
kubectl apply -f labs/rbac/specs/user/

kubectl auth can-i delete po/user-cert-generator --as reader@courselabs.co

kubectl delete pod user-cert-generator --context labreader
```
Kullanıcı artık default namespace'inde Pod silebilir. Aynı gruptaki başka kullanıcılar olsaydı bu izinleri olmazdı - özellikle kullanıcıya bağlı.

Ama ClusterRole `default` namespace'iyle sınırlı:

```
kubectl delete pod --all -n kube-system --context labreader
```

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

```
kubectl delete pod,deploy,svc,serviceaccount,role,rolebinding,clusterrole,clusterrolebinding -A -l kubernetes.courselabs.co=rbac
```
