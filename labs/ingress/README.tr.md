---
title: Ingress
lang: tr
slug: ingress
section: advanced-modelling
order: 3
duration: 50
requires: [kubernetes]
status: updated
upstream: labs/ingress
---
# Ingress

Ingress'in iki parçası vardır:

- controller, tüm gelen trafiği alan bir ters proxy'dir
- controller için yönlendirme kurallarını ayarlayan Ingress nesneleri.

Farklı controller'lardan seçebilirsiniz. Biz [Nginx Ingress Controller](https://kubernetes.github.io/ingress-nginx/) kullanacağız, ama [Traefik](https://doc.traefik.io/traefik/providers/kubernetes-ingress/) ve [Contour - bir CNCF projesi](https://projectcontour.io) popüler alternatiflerdir.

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

- [Ingress (networking.k8s.io/v1)](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#ingress-v1-networking-k8s-io)

<details>
  <summary>YAML'a genel bakış</summary>

Ingress kuralları birden fazla eşleme içerebilir, ama oldukça basittirler.

Genellikle uygulama başına bir nesneniz olur ve bunlar namespace kapsamlıdır, dolayısıyla onları uygulamayla aynı namespace'te dağıtabilirsiniz:

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: whoami
spec:
  rules:
  - host: whoami.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: whoami-internal
            port: 
              name: http
```

- `rules` - yönlendirme kuralları koleksiyonu
- `host` - web uygulamasının DNS host adı
- `http` - ingress yönlendirmesi yalnızca web trafiği içindir
- `paths` - Kubernetes Service'lerine eşlenen istek yolları koleksiyonu
- `path` - HTTP istek yolu, genel `/` ya da belirli `/admin` olabilir
- `pathType` - yol eşleştirmesinin `Prefix` mi `Exact` mi olduğu
- `backend.service` - controller'ın içeriği getireceği Service

</details><br/>

## Bir Ingress controller'ı dağıtmak

İyi bir ad değil, çünkü bir ingress controller'ı belirli bir tür Kubernetes nesnesi değildir - bir Deployment'ın bir Pod controller'ı olması gibi.

Bir ingress controller'ı mantıksal bir şeydir, bir Service, bir Pod controller'ı ve bir dizi RBAC kuralından oluşur:

- [01_namespace.yaml](specs/ingress-controller/01_namespace.yaml) - ingress controller'ları tüm uygulamalar için paylaşılır, dolayısıyla genellikle kendi namespace'leri olur
- [02_rbac.yaml](specs/ingress-controller/02_rbac.yaml) - ingress controller'ın Service endpoint'leri, Ingress nesneleri ve daha fazlası için Kubernetes API'sini sorgulayabilmesi için RBAC kuralları
- [configmap.yaml](specs/ingress-controller/configmap.yaml) - proxy önbelleklemeyi etkinleştirmek için Nginx için ek yapılandırma
- [daemonset.yaml](specs/ingress-controller/daemonset.yaml) - ingress controller Pod'larını çalıştırmak için DaemonSet; henüz görmediğiniz birkaç alan içerir
- [services.yaml](specs/ingress-controller/services.yaml) - dış erişim için Service'ler

Controller'ı dağıtın:

```
kubectl apply -f labs/ingress/specs/ingress-controller

kubectl get all -n ingress-nginx

kubectl wait --for=condition=Ready pod -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

> http://localhost:8000 ya da http://localhost:30000 adresine göz atın. Kümede çalışan uygulama yok ama ingress controller'dan gelen bir 404 yanıtı alacaksınız

Ingress controller'ı Nginx tarafından güçlendirilir, ama Nginx içinde yönlendirmeyi yapılandırmanız gerekmez - onu bir kara kutu olarak ele alır ve tüm yapılandırmayı Ingress nesneleriyle yaparsınız.

## Varsayılan bir uygulamayı ingress üzerinden yayınlamak

Bir yakalama (catch-all) olacak varsayılan bir uygulamayla başlayacağız, böylece kullanıcılar ingress controller'dan gelen 404 yanıtını asla görmeyecek.

- [default/deployment.yaml](specs/default/deployment.yaml) - ingress controller imajını değil standart Nginx imajını kullanan basit bir Nginx deployment'ı
- [default/configmap.yaml](specs/default/configmap.yaml) - Nginx'in göstermesi için HTML dosyası içeren yapılandırma
- [default/service.yaml](specs/default/service.yaml) - ClusterIP Service

📋 Varsayılan web uygulamasını `labs/ingress/specs/default`'tan dağıtın:

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/ingress/specs/default
```

</details><br/>

Henüz bir şey olmuyor. Service'ler ingress controller'a otomatik olarak bağlanmaz - bunu bir Ingress nesnesinde yönlendirme kuralları belirterek yaparsınız:

- [ingress/default.yaml](specs/default/ingress/default.yaml) - host belirtilmemiş Ingress kuralı, dolayısıyla tüm istekler varsayılan olarak buraya gidecek

📋 Şimdi `labs/ingress/specs/default/ingress`'teki ingress kuralını dağıtın ve tüm kuralları listeleyin:

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/ingress/specs/default/ingress

kubectl get ingress
```

</details><br/>

Herhangi bir URL'ye göz attığınızda varsayılan yanıtı göreceksiniz:

> http://localhost:8000/a/bc.php ya da http://localhost:30000/a/bc.php adresine göz atın

<details>
  <summary>ℹ Ingress controller'larının genellikle kendi varsayılan backend'i olur.</summary>
 
 404 yanıtının başlangıçta Nginx'ten geldiği yer orasıdır. Kendi varsayılan uygulamanızı çalıştırmaya alternatif, [varsayılan backend'i özelleştirmektir](https://kubernetes.github.io/ingress-nginx/user-guide/default-backend/) - ama bu, kullandığınız ingress controller'a özgüdür.

</details><br/>

## Bir uygulamayı belirli bir host adresine yayınlamak

Tüm uygulamalarınızı ingress controller üzerinden yayınlamak için aynı desen geçerlidir - uygulama Pod'ları üzerinde dahili bir Service ve yönlendirme kurallarıyla bir Ingress nesnesi.

İşte belirli bir host adına yayınlanacak whoami uygulaması için spec:

- [whoami.yaml](specs/whoami/whoami.yaml) - uygulama için Deployment ve ClusterIP Service, ingress'e özgü bir şey yok
- [whoami/ingress.yaml](specs/whoami/ingress.yaml) - `whoami.local` host alanıyla trafiği ClusterIP Service'ine yönlendiren Ingress

📋 `labs/ingress/specs/whoami`'deki uygulamayı dağıtın ve Ingress kurallarını kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/ingress/specs/whoami

kubectl get ingress
```

</details><br/>

Siteye yerel olarak erişmek için [hosts dosyanıza](https://en.wikipedia.org/wiki/Hosts_(file)) bir girdi eklemeniz gerekecek - bu script bunu sizin için yapacak (uzak bir küme kullanıyorsanız IP adresini bir node IP'siyle değiştirin):

```
# Powershell kullanarak - terminaliniz Admin olarak çalışıyor olmalı:
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope Process -Force
./scripts/add-to-hosts.ps1 whoami.local 127.0.0.1

# macOS ya da Linux'ta - sudo parolanız istenecek:
sudo chmod +x ./scripts/add-to-hosts.sh
./scripts/add-to-hosts.sh whoami.local 127.0.0.1
```

> http://whoami.local:8000 ya da http://whoami.local:30000 adresine göz atın, siteyi göreceksiniz. Birden fazla replika var - aralarındaki yük dengelemeyi görmek için yenileyin

## Yanıt önbelleklemeli ingress kullanmak

Ingress API'si her ingress controller'ın tüm özelliklerini desteklemez, dolayısıyla özel özellikleri kullanmak için yapılandırmayı annotation'larda ayarlarsınız.

Pi web uygulamasını `pi.local` host adında yayınlayacağız, önce yanıt önbelleği olmayan basit bir Ingress kullanarak:

- [pi.yaml](specs/pi/pi.yaml) - uygulama için Deployment ve Service
- [pi/ingress.yaml](specs/pi/ingress.yaml) - `pi.local`'i Service'e yönlendiren Ingress

📋 `labs/ingress/specs/pi`'deki uygulamayı dağıtın, durumu kontrol edin ve `pi.local`'i hosts dosyanıza ekleyin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/ingress/specs/pi

kubectl get ingress

kubectl get po -l app=pi-web

# Windows:
./scripts/add-to-hosts.ps1 pi.local 127.0.0.1

# *nix:
./scripts/add-to-hosts.sh pi.local 127.0.0.1
```

</details><br/>

> http://pi.local:8000/pi?dp=25000 / http://pi.local:30000/pi?dp=25000 adresine göz atın, yanıtı görmek bir saniye kadar sürecek. Yenileyin, isteğin yük dengelendiğini ve yanıtın her seferinde hesaplandığını göreceksiniz.

Ingress nesnesini yanıt önbelleklemesi kullanacak şekilde güncelleyebiliriz - ki Nginx ingress controller'ı bunu destekler:

- [ingress-with-cache.yaml](specs/pi/update/ingress-with-cache.yaml) - önbelleği kullanmak için Nginx annotation'ları kullanır; controller site için yapılandırmayı kurarken bunu arar

Uygulamada değişiklik yok, yalnızca Ingress:

```
kubectl apply -f labs/ingress/specs/pi/update
```

> Şimdi http://pi.local:8000/pi?dp=25000 / http://pi.local:30000/pi?dp=25000 adresine göz atın - her yenilemede önbelleklenmiş yanıtı göreceksiniz.


<details>
  <summary>ℹ Genellikle uygulamanızın tüm parçalarını önbelleklemek istemezsiniz.</summary>

Farklı Ingress kurallarınız olabilir - önbellek annotation'ına sahip tüm statik içerik için biri ve dinamik içerik için başka biri.

</details><br />

## Lab

Bu labın iki parçası var. Önce yapılandırılabilir web uygulamasını alıp ingress controller üzerinden yayınlamak istiyoruz.

Uygulama spec'i başlamanız için zaten yerinde, işiniz Ingress yönlendirmesini oluşturup dağıtmak:

```
kubectl apply -f labs/ingress/specs/configurable
```

İkinci parça, ingress controller'ı standart portları kullanacak şekilde değiştirmek istiyoruz - HTTP için 80, HTTPS için 443. Bunu yalnızca LoadBalancer kullanıyorsanız yapabilirsiniz.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___

## **EKSTRA** HTTPS için Ingress

<details>
  <summary>SSL sonlandırması ve yönlendirmeler</summary>

Ingress controller'ları HTTPS trafiğini şifrelemek için TLS sertifikaları uygulayabilir, böylece o mantığa uygulamalarınızda ihtiyaç duymazsınız. [HTTPS için Ingress](ingress-https.md) sizi bundan geçirir.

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
kubectl delete all,secret,ingress,clusterrolebinding,clusterrole,ns,ingressclass -l kubernetes.courselabs.co=ingress
```
