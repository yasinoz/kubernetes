---
title: Operator'lar
lang: tr
slug: operators
section: advanced
order: 3
duration: 55
requires: [kubernetes, helm]
status: needs-review
upstream: labs/operators
---
# Uygulamaları Operator'larla Yönetmek

Bazı uygulamalar çok sayıda operasyonel bilgi gerektirir - yalnızca uygulamayı Kubernetes'te modellemenin karmaşıklığı değil, sürekli bakım görevleri de. Veri yedekleri oluşturmak istediğiniz durum bilgili (stateful) bir uygulama düşünün. Uygulama dağıtımı Kubernetes kaynaklarında modellenir ve operasyonları da Kubernetes'te modellemek harika olurdu.

[Operator deseni](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) bunu yapar. Kubernetes'i genişleten bir uygulama kurduğunuz bir yaklaşım için gevşek bir tanımdır. Yani o durum bilgili uygulamada operator'ınız uygulamayı dağıtırdı ve kümede özel bir _DataBackup_ kaynağı da oluştururdu. Ne zaman bir yedek almak isterseniz bir backup nesnesi dağıtırsınız, operator nesneyi görür ve tüm yedekleme görevlerini gerçekleştirir.

> Genel operator'larla ilgili problemlerden biri, dağıtımlarını bakımda tutmak ve güncellemek için üçüncü bir tarafa bağımlı olmanızdır. Bu labda kullandığımız operator'lar iyi örnekler - ARM64 işlemcileri desteklemiyorlar, dolayısıyla Apple Silicon kullanıyorsanız tüm alıştırmaları çalıştıramayacaksınız.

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

- [Özel Kaynaklar (Custom Resources)](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) - Kubernetes'i kendi nesne tipinizle genişletmek
- [NATS Operator](https://github.com/nats-io/nats-operator) - mesaj kuyrukları dağıtmak için örnek bir operator
- [Bitpoke MySql Operator](https://github.com/bitpoke/mysql-operator#readme) - MySql veritabanlarını yönetmek için operator

## Özel Kaynaklar

Operator'lar genellikle kümeye CustomResourceDefinition'lar (CRD'ler) ekleyerek çalışır.

CRD'ler kendi içlerinde oldukça basittir, yeni kaynak tipinizin şemasını açıklayan bir nesne dağıtırsınız:

- [student-crd.yaml](./specs/crd/student-crd.yaml) - _email_ ve _company_ alanları olan bir v1 _Student_ kaynağı tanımlar; spec'in geri kalanı Kubernetes'e nesneleri veritabanında saklamasını ve nesneler Kubectl'de gösterildiğinde belirli alanları yazdırmasını söyler

CRD'leri olağan şekilde dağıtırsınız:

```
kubectl apply -f labs/operators/specs/crd
```

📋 Kümedeki tüm özel kaynakları listeleyin ve yeni Student CRD'sinin ayrıntılarını yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get crd

kubectl describe crd students
```

</details><br/>

> CRD yalnızca nesne şemasıdır. Kubernetes nesneleri yalnızca tipi anlarsa saklar, ki CRD'nin açıkladığı budur.

Artık Kubernetes kümeniz _Student_ kaynaklarını anlıyor, onları YAML ile tanımlayabilirsiniz:

- [edwin.yaml](./specs/students/edwin.yaml) - Microsoft'ta çalışan bir öğrenciyi açıklar
- [priti.yaml](./specs/students/priti.yaml) - Google'da çalışan bir öğrenci

📋 `labs/operators/specs/students` klasöründeki tüm Student'ları oluşturun, onları listeleyin ve Priti için ayrıntıları yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

Bu nesneler standart YAML:

```
kubectl apply -f labs/operators/specs/students
```

Ve kaynaklara CRD adıyla erişilebilir:

```
kubectl get students

kubectl describe student priti
```

</details><br/>

> Bu YAML'ı Student CRD'si kurulu olmayan bir kümede uygulamaya çalışırsanız bir hata alırsınız.

Standart Kubectl fiilleri (get, delete, describe) özel kaynaklar dahil tüm nesneler için çalışır.

## NATS Operator

Bir CRD'nin kendisi bir şey yapmaz, yalnızca kümede kaynak saklamanıza izin verir. Operator'lar genellikle CRD'ler kurar ve kümede _controller_'lar da çalıştırır. Bir controller, Kubernetes API'sine bağlanan ve CRD'lerin oluşturulmasını ya da güncellenmesini izleyen, bir Pod'da çalışan bir uygulamadır.

Yeni bir özel kaynak oluşturduğunuzda controller bunu görür ve harekete geçer - ki bu Deployment, Service ve ConfigMap'ler oluşturmak ya da ihtiyaç duyduğunuz herhangi bir özel kodu çalıştırmak anlamına gelebilir.

[NATS](https://nats.io), dağıtık uygulamalarda asenkron mesajlaşma için çok popüler, yüksek performanslı bir mesaj kuyruğudur. NATS operator'ı bir Deployment olarak çalışır:

- [nats/operator/10-deployment.yaml](./specs/nats/operator/10-deployment.yaml) - bazı CRD'ler kuran ve controller'ı çalıştıran tek bir operator Pod'u çalıştırır

Operator'ı kurun ve çıktıya dikkatlice bakın:

```
kubectl apply -f labs/operators/specs/nats/operator
```

> Operator bazı RBAC nesnelerini ve Deployment'ı kurar

📋 Şimdi kümenizdeki özel kaynak tiplerini listeleyin. Bazı NATS tipleri göreceksiniz - bunlar nasıl oluşturuldu?

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl get crd
```

Özel _Student_ kaynağınızı ve ayrıca _NatsCluster_ ve _NatsServiceRole_ kaynaklarını gösterir.

Bu CRD'ler için YAML yok, dolayısıyla Pod'da çalışan NATS controller'ı onları Kubernetes API'sini kodda kullanarak oluşturmuş olmalı.

RBAC kurulumunun controller ServiceAccount'una bunu yapma izni verdiğini doğrulayabilirsiniz:

```
kubectl auth can-i create crds --as system:serviceaccount:default:nats-operator
```

</details><br/>

Uygulamaların kullanması için kümelenmiş, yüksek erişilebilir bir mesaj kuyruğu oluşturmak için bir _NatsCluster_ nesnesi kullanabiliriz:

- [msgq.yaml](./specs/nats/cluster/msgq.yaml) - 2.5 sürümünü çalıştıran 3 NATS sunuculu bir küme tanımlar

Küme kaynağını oluşturun:

```
kubectl apply -f labs/operators/specs/nats/cluster
```

Tek bir nesne oluşturulur.

📋 Yeni mesaj kuyruğunuzun ayrıntılarını yazdırın ve default namespace'inde çalışan diğer nesnelere bakın. Operator logları Pod'ların nasıl oluşturulduğunu gösterecek.

<details>
  <summary>Nasıl yapılır?</summary>

CRD'nin çıktısı pek bir şey göstermez:

```
kubectl get natscluster -o wide
```

Ama operator Pod'lar ve Service'ler oluşturdu:

```
kubectl get all --show-labels
```

Logları kontrol edin, operator'ın Pod'ları yönettiğini göreceksiniz - mesaj kuyruğu Pod'ları için Deployment ya da ReplicaSet yok:

```
kubectl logs -l name=nats-operator
```

</details><br/>

NATS operator'ı bir Pod controller'ı gibi davrandığı için olağandışıdır. Genellikle operator'lar Kubernetes kaynaklarının üzerine inşa edilir, dolayısıyla Pod'ları yönetmek için Deployment kullanırlar.

NATS Pod'larından birinin ayrıntılarını yazdırın, operator tarafından yönetildiğini göreceksiniz:

```
kubectl describe po msgq-1
```

> _Controlled By:  NatsCluster/msgq_ göreceksiniz

📋 NATS operator'ı hâlâ yüksek erişilebilirlik sağlar. Mesaj kuyruğu Pod'larından birini silin ve yeniden oluşturulduğunu doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl delete po msgq-2

kubectl get po -l app=nats

kubectl logs -l name=nats-operator
```

`msgq-2` adında yeni bir Pod'un oluşturulduğunu göreceksiniz ve operator logları onun çevrimiçi olduğunu gösterir.

</details><br/>

NATS operator'ıyla yapabileceğiniz pek fazla şey yok, dolayısıyla biraz daha fazla özelliği olan birini deneyeceğiz.

## MySql Operator

Bu depoda [Presslabs MySql operator'ı](https://www.presslabs.com/code/kubernetes/mysql-operator/) için bir Helm chart'ı var:

- [values.yaml](./specs/mysql/operator/values.yaml) - operator için varsayılan değerleri tanımlar; burada ayarlayabileceğiniz çok şey var

Operator'ı kurun ([Helm CLI](https://helm.sh/docs/intro/install/) kurulu olması gerekir):

```
helm install mysql-operator labs/operators/specs/mysql/operator/

# operator pod'u yeniden başlayabilir ve hazır olması birkaç dakika sürebilir:
kubectl get po -l app.kubernetes.io/name=mysql-operator -w
```

📋 Operator'ı kullanarak bir MySql veritabanı kümesi dağıtmak için hangi kaynakları oluşturmanız gerekiyor?

<details>
  <summary>Emin değil misiniz?</summary>

Helm çıktısı size neye ihtiyacınız olduğuna dair bir örnek verir:

- bir _MysqlCluster_ nesnesi - bu, operator tarafından kurulan bir CRD'dir

- veritabanı için admin kullanıcı parolasını içeren bir _Secret_

</details><br/>

Bu spec'leri kullanarak çoğaltılmış bir veritabanı kümesi oluşturabilirsiniz:

- [mysql/database/01-secret.yaml](./specs/mysql/database/01-secret.yaml) - veritabanı parolası

- [mysql/database/db.yaml](./specs/mysql/database/db.yaml) - iki MySql sunucusu kullanacak şekilde ayarlı küme

Veritabanını oluşturun:

```
kubectl apply -f labs/operators/specs/mysql/database
```

📋 Veritabanı Pod'larının başlaması biraz sürer. Operator hangi controller'ı kullanıyor ve Pod'lardaki container yapılandırması ne?

<details>
  <summary>Emin değil misiniz?</summary>

Pod'ları listeleyin, `db-mysql-0` göreceksiniz. O ad bunun bir StatefulSet tarafından yönetildiğini düşündürmeli:

```
kubectl get statefulset
```

Pod ayrıntılarını yazdırın, birden fazla container göreceksiniz:

```
kubectl describe po db-mysql-0
```

Container kurulumu oldukça karmaşık:

- veritabanı ortamını ve MySql yapılandırmasını kuruyor gibi görünen iki init container
- MySql çalıştıran ana veritabanı container'ı
- veritabanı metriklerini dışa aktaran ve veritabanı sunucuları arasında bir kalp atışı kontrolü yapan üç sidecar container


</details><br/>

Pod 0'daki birincil veritabanı sunucusunun loglarını kontrol edin:

```
kubectl logs db-mysql-0 -c mysql
```

> Veritabanı sunucusunun başarıyla çalıştığını gösteren _mysqld: ready for connections_ göreceksiniz

Ve Pod 1'deki ikincil veritabanı sunucusunun loglarını:

```
kubectl logs db-mysql-1 -c mysql
```

> İkincilin verileri birincilden çoğalttığını gösteren _'replication@db-mysql-0.mysql.default:3306',replication started_ göreceksiniz.

Operator, MySql'in üretim kalitesinde bir dağıtımını sağlar ve ayrıca veritabanı yedekleri oluşturup bulut depolamaya göndermek için bir CRD kurar.

## Lab

Operator'ları bir demo uygulaması için altyapı bileşenleri kurmak üzere kullanacağız.

Mevcut mesaj kuyruğu ve veritabanı kümelerini silerek başlayın:

```
kubectl delete natscluster,mysqlcluster --all
```

> Operator'lar kaynakların silinmesini izliyor ve oluşturdukları tüm nesneleri kaldıracak

Şimdi basit bir yapılacaklar listesi (to-do list) uygulaması dağıtın:

```
kubectl apply -f labs/operators/specs/todo-list
```

Uygulamanın http://localhost:30028 adresinde dinleyen ve yeni bir yapılacak öğesi oluşturduğunuzda bir kuyruğa mesaj gönderen bir web sitesi var. Bir mesaj işleyicisi aynı kuyruğu dinler ve veritabanında öğeler oluşturur.

> Uygulamaya şimdi göz atın, bir hata göreceksiniz - ihtiyaç duyduğu bileşenler henüz yok

Her şeyin doğru çalışması için uygulamadaki yapılandırmayla eşleşen NatsCluster ve MysqlCluster nesneleri oluşturmanız gerekecek.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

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

Temel nesneleri ve CRD'leri silin:

```
kubectl delete crd natsclusters.nats.io natsserviceroles.nats.io

kubectl delete all,cm,secret,crd -l kubernetes.courselabs.co=operators
```

> Sıra önemlidir, CRD'leri silmek özel kaynakları siler - temizlik için controller'ın hâlâ var olduğundan emin olun

NATS operator'ını silin:

```
kubectl delete -f labs/operators/specs/nats/operator
```

MySql CRD'sini ve operator'ını silin:

```
kubectl delete crd -l app.kubernetes.io/name=mysql-operator

helm uninstall mysql-operator
```
