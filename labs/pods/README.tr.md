---
title: Pod'lar
lang: tr
slug: pods
section: core
order: 2
duration: 45
requires: [kubernetes]
status: updated
upstream: labs/pods
---
# Container'ları Pod'larda Çalıştırmak

[Pod](https://kubernetes.io/docs/concepts/workloads/pods/), Kubernetes'teki temel hesaplama birimidir. Pod'lar container çalıştırır - container'ın çalışmaya devam etmesini sağlamak onların işidir.

Pod spesifikasyonları çok basittir. Asgari YAML biraz meta veri ister - Pod'un adı gibi - ve spesifikasyon container için bir ad ve çalıştırılacak imajı ister.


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

## API spesifikasyonları

- [Pod](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/)

<details>
  <summary>YAML'a genel bakış</summary>

Bir Pod için en basit hali bu:

```
apiVersion: v1
kind: Pod
metadata:
  name: whoami
spec:
  containers:
    - name: app
      image: ghcr.io/yasinoz/sixeyed/whoami:24.07
```

Her Kubernetes kaynağı bu dört alanı gerektirir:

* `apiVersion` - kaynak spesifikasyonları, geriye dönük uyumluluğu desteklemek için sürümlenir
* `kind` - nesnenin tipi
* `metadata` - ek nesne verisi koleksiyonu
  * `name` - nesnenin adı

`spec` alanının biçimi her nesne tipi için farklıdır. Pod'lar için gereken asgari şudur:

* `containers` - Pod'da çalıştırılacak container listesi (en az bir)
  * `name` - container'ın adı
  * `image` - çalıştırılacak Docker imajı

> YAML'da girinti önemlidir - nesne alanları boşluklarla iç içe geçer.

</details><br/>

## Basit bir Pod çalıştırmak

Kubectl'i nesneleri sorgulamak, ama aynı zamanda yönetmek için de kullanırsınız. Herhangi bir nesneyi `apply` komutuyla YAML'dan oluşturursunuz.

- [whoami-pod.yaml](specs/whoami-pod.yaml) basit bir web uygulaması için Pod spesifikasyonudur

Uygulamayı eğitim deposunun yerel kopyanızdan dağıtın:

```powershell
kubectl apply -f labs/pods/specs/whoami-pod.yaml
```

Ya da YAML dosyasının yolu bir web adresi olabilir:

```powershell
kubectl apply -f https://kubernetes.courselabs.co/labs/pods/specs/whoami-pod.yaml
```

> Çıktı size hiçbir şeyin değişmediğini gösterir. Kubernetes **arzu edilen durum** (desired state) dağıtımıyla çalışır ve hem yerel hem uzak YAML dosyaları aynı spesifikasyona sahiptir.

Artık bilgi yazdırmak için tanıdık komutları kullanabilirsiniz:

```powershell
kubectl get pods

kubectl get po -o wide
```

> İkinci komut kısa ad `po`'yu kullanır ve Pod IP adresi dahil ekstra sütunlar ekler.

`wide` çıktısında hangi ek bilgiyi görüyorsunuz ve tüm Pod bilgisini okunur bir biçimde nasıl yazdırırsınız?

📋 Pod ayrıntılarını yazdırın.

<details>
  <summary>Nasıl yapılır? </summary>

Pod'lar için wide çıktısı, Pod'un IP adresi ve çalıştığı node için ek sütunlar gösterir. Pod'u `describe` ederseniz onu ve daha fazlasını görebilirsiniz:

```powershell
# get ve describe komutları tüm kaynaklar için çalışır:
kubectl describe pod whoami
```
</details><br/>

## Pod'larla çalışmak

Üretim Kubernetes kümelerinin iş yüklerini çalıştırmak için çok sayıda node'u vardır ve Pod bunlardan herhangi birinde çalışıyor olabilir. Onu Kubectl ile yönetirsiniz, dolayısıyla sunucuya doğrudan erişmeniz gerekmez.

📋 Container loglarını yazdırın (`kubectl --help`'i hatırlayın).

<details>
  <summary>Nasıl yapılır?</summary>

```powershell
kubectl logs whoami
```
</details><br/>

Bir Pod'da çalışan her tür uygulamadan logları alabilirsiniz. Pod container'ının içinde komutlar çalıştırıp çıktıyı da görebilirsiniz:

```powershell
kubectl exec whoami -- date
```

> `exec` ile Kubernetes Pod container'ına bir bağlantı kurar, bir kabuk oturumu başlatır ve iki tirenin `--` ardından geçirdiğiniz komutu içeri gönderir.

Bu container imajı minimal bir Linux işletim sistemine dayalıdır ve olağan komut satırı araçlarının hepsi kuruludur.

Başka bir Pod deneyelim:

- [sleep-pod.yaml](specs/sleep-pod.yaml) hiçbir şey yapmayan bir uygulama çalıştırır

📋 `labs/pods/specs/sleep-pod.yaml`'den yeni uygulamayı dağıtın ve çalıştığını kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```powershell
kubectl apply -f labs/pods/specs/sleep-pod.yaml

kubectl get pods
```
</details><br/>

Bu Pod container'ının bir Linux kabuğu ve bazı kullanışlı araçları kuruludur. Container'ın içinde bir kabuk başlatıp ona etkileşimli `-it` bayrağını kullanarak bağlanabilirsiniz:

```powershell
kubectl exec -it sleep -- sh
```

Artık container'ın içine bağlandınız; container ortamını keşfedebilirsiniz:

```container
# bilgisayarın adını yazdır - ki bu aslında bir container:
hostname

# tüm ortam değişkenlerini yazdır:
printenv
```

Container imajında bazı ağ araçları kuruludur:

- `nslookup` bir alan adı (DNS) araması yapar ve ad için bir IP adresi döndürür
- `ping` bir adrese ağ trafiği gönderir

Bunlar Pod container'ındaki bağlantıyı kontrol etmek için kullanışlıdır:

```container
# Kubernetes API sunucusunun adresini bul:
nslookup kubernetes

# API sunucusunu ping'lemeyi dene (bu_başarısız_olabilir):
ping kubernetes -c1 -W2
```

> Kubernetes API sunucusu Pod container'larının kullanması için mevcuttur, ama tüm Kubernetes dağıtımları iç adresler için ping protokolünü desteklemez, dolayısıyla `100% packet loss` görebilirsiniz

## Bir Pod'dan diğerine bağlanmak

sleep Pod'undaki kabuk oturumundan çıkın:

```container
exit
```

📋 Orijinal whoami Pod'unun IP adresini yazdırın.

<details>
  <summary>Nasıl yapılır?</summary>

Bunu görmenin birçok yolu var, ama wide çıktısı en kolayı:

```powershell
kubectl get pods -o wide whoami
```
</details><br/>

> Bu, Pod'un iç IP adresini gösterir - kümedeki başka herhangi bir Pod o adrese bağlanabilir.

sleep Pod container'ında cURL kuruludur, onu whoami Pod'undaki HTTP sunucusuna bir istek yapmak için kullanabilirsiniz. Komutları kolaylaştırmak için IP adresini bir değişkende saklayacağız:

```powershell
$ip = kubectl get pod whoami -o jsonpath='{.status.podIP}'
echo "whoami pod IP address: $ip"
kubectl exec sleep -- curl -s $ip
```

> Çıktı, whoami Pod'unda çalışan HTTP sunucusundan gelen yanıttır - host adını ve IP adreslerini içerir

## Lab

Pod'lar container'lar üzerinde bir soyutlamadır. Container'ı sarar ve izlerler - uygulama çökerse Pod yeniden başlar, uygulamanızı çalışır tutmak için yeni bir container oluşturur. Bu, Kubernetes'in sağladığı ilk yüksek erişilebilirlik katmanıdır.

Bunu, container'ın sürekli çıktığı kötü yapılandırılmış bir uygulamayla iş başında görebilirsiniz. `ghcr.io/yasinoz/courselabs/bad-sleep:latest` Docker Hub imajından bir container çalıştırmak için kendi Pod spesifikasyonunuzu yazın. Spesifikasyonunuzu dağıtın ve Pod'u izleyin - yaklaşık 30 saniye sonra ne oluyor? Ve birkaç dakika sonra?

Kubernetes Pod'u çalıştırmayı denemeye devam edecek, dolayısıyla işiniz bittiğinde onu kaldırabilirsiniz.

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

Devam etmeden önce temizlik yapacağız, oluşturduğumuz tüm Pod'ları siliyoruz:

```powershell
kubectl delete pod sleep whoami sleep-lab --ignore-not-found
```
