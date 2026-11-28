---
title: Rollout'lar
lang: tr
slug: rollouts
section: cicd
order: 4
duration: 45
requires: [kubernetes, helm]
status: updated
upstream: labs/rollouts
---
# Aşamalı Rollout'larla Güncellemeler

Pod controller'ları Pod'ları sizin için yönetir - Pod spec'ini güncellediğinizde controller değişikliği eski Pod'ları kaldırıp yenilerini oluşturarak rollout eder. Bunu sürekli yapacaksınız - her işletim sistemi yaması, kütüphane güncellemesi ve yeni özellik bir güncelleme olacak. Uygulamanıza bağlı olarak yapılandırma değişiklikleri de bir rollout gerektirebilir.

Controller'ı rollout'un nasıl gerçekleştiğini ayarlamak için yapılandırabilirsiniz - kritik bir bileşen için yavaş ama güvenli bir güncelleme seçebilirsiniz. Deployment nesneleri tipik Pod controller'ıdır, ama tüm controller'ların rollout seçenekleri vardır.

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

- [Deployment'lar için rollout'lar](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
- [Kubernetes'te mavi/yeşil dağıtımlar](https://kubernetes.io/blog/2018/04/30/zero-downtime-deployment-kubernetes-jenkins/#blue-green-deployment)
- [Helm upgrade komutu](https://helm.sh/docs/helm/helm_upgrade/)

## Hızlı aşamalı rollout'lar

Basit bir web uygulamasıyla başlayacağız:

- [vweb/deployment.yaml](./specs/vweb/deployment.yaml) - v1 uygulama imajının 3 replikası olan bir Deployment tanımlar. Ayrıca sleep'e ayarlı bir init container var, dolayısıyla Pod'ların başlaması birkaç saniye sürer

Yeni bir terminal açın - yapabiliyorsanız ekranınızı bölün - ve Pod'ların çevrimiçi olduğunu görmek için bir watch komutu çalıştırın:

```
# başlangıçta hiç Pod olmayacak:
kubectl get po -l app=vweb --watch
```

📋 Ana terminalinizde, uygulamayı `labs/rollouts/specs/vweb` klasöründen dağıtın ve `/v.txt` URL'sine bir HTTP isteği yapın.

<details>
  <summary>Nasıl yapılır?</summary>

Kaynakları oluşturun:

```
kubectl apply -f labs/rollouts/specs/vweb
```

watch penceresinde Pod'ların başladığını, init container'ın çalıştığını, sonra Pod'un başlatıldığını ve running durumuna girdiğini göreceksiniz

Service'leri kontrol edin, 30018 portunu dinleyen bir NodePort olduğunu göreceksiniz:

```
kubectl get svc 

curl localhost:30018/v.txt
```

</details><br/>

> Uygulamanın çıktısı yalnızca `v1` metni.

Deployment'a yapılan bu güncelleme v2'ye hızlı bir rollout'a neden olacak:

- [update-fast/deployment.yaml](./specs/vweb/update-fast/deployment.yaml) - `maxSurge` %100 olarak ayarlı, ki bu Kubernetes'in hemen 3 yeni Pod oluşturacağı anlamına gelir; `maxUnavailable` 0 olarak ayarlı, dolayısıyla yeniler çevrimiçi olana kadar hiç eski Pod kaldırılmaz.

Güncellemeyi ilk terminal oturumunuzda dağıtın, böylece değişiklikleri watch oturumunda görebilirsiniz:

```
kubectl apply -f labs/rollouts/specs/vweb/update-fast
```

📋 Pod watch'ı olan terminalde ne görüyorsunuz? Değişiklik nasıl yapılıyor?

<details>
  <summary>Emin değil misiniz?</summary>

Hemen 3 yeni Pod oluşturulur - v2 spec'i ve arzu edilen sayı 3 ile yeni bir ReplicaSet oluşturulur.

Mevcut üç Pod yeni Pod'lar hazır olana kadar kalır, sonra sonlandırılır - v1 ReplicaSet'i kademeli olarak 0'a ölçeklenir.

Güncellemenin gerçekleştiğini ReplicaSet'lerde görebilirsiniz:

```
kubectl get rs -l app=vweb
```

</details><br/>

Rollout gerçekleşirken uygulamayı deneyebilirsiniz:

```
curl localhost:30018/v.txt
```

Tüm v1 ve v2 Pod'ları Service seçicisiyle eşleşir, dolayısıyla her iki sürümden de yük dengeli yanıtlar alacaksınız.

> Aşamalı rollout'lar uygulamanın birden fazla sürümün eşzamanlı çalışmasını desteklemesini gerektirir ve bunun gibi hızlı bir rollout kümede yedek kapasite gerektirir.


## Yavaş aşamalı rollout'lar

Rollout'lar ayrı bir Kubernetes nesnesi değildir, ama bir Pod controller'ının rollout'larını Kubectl ile yönetebilirsiniz.

Deployment için rollout'ları kontrol edin:

```
kubectl rollout history deploy/vweb
```

📋 Güncellemeyi geri alın, böylece uygulama tekrar v1'de olsun - hiç YAML uygulamadan.

<details>
  <summary>Nasıl yapılır?</summary>

rollout komutunun birkaç alt komutu var:

```
kubectl rollout --help
```

Önceki Pod spec'ine geri dönmek için `undo` kullanın:

```
kubectl rollout undo deploy/vweb
```

</details><br/>

> Geri alma yeni özel rollout stratejisini kullanır, 3 adet v1 Pod çevrimiçi olur, v2 Pod'ları v1 Pod'ları çalışırken değiştirilir

Deployment'ı describe edin, yuvarlanan güncelleme stratejisinin değişmediğini göreceksiniz. _Bir geri alma önceki Pod spec'ine döner_, Deployment'ın önceki spec'ine değil.

Artık v1'e döndük, daha yavaş bir rollout stratejisiyle ne olduğunu görebiliriz:

- [update-slow/deployment.yaml](./specs/vweb/update-slow/deployment.yaml) - imajı v2'ye günceller, hâlâ `maxUnavailable` 0 ile, dolayısıyla yeniler hazır olana kadar hiç Pod değiştirilmez; artık `maxSurge` 1 olarak ayarlı, dolayısıyla bir seferde yalnızca bir yeni Pod oluşturulur

Yeni güncellemeyi uygulayın:

```
kubectl apply -f labs/rollouts/specs/vweb/update-slow
```

📋 Bu rollout nasıl farklı? Her iki sürüm daha uzun mu yoksa daha kısa bir süre mi eşzamanlı çalışıyor?

<details>
  <summary>Emin değil misiniz?</summary>

Bu rollout bir seferde 1 Pod günceller - bir v2 Pod oluşturulur ve v2 Pod çevrimiçi olduğunda bir v1 Pod kaldırılır.

Bu çok daha yavaş bir rollout, çünkü Pod'lar art arda değiştirilir. Rollout gerçekleşirken her iki uygulama sürümü de çalışır, ama çok daha uzun bir süre boyunca.

</details><br/>


## Big-bang rollout'lar

Tüm uygulamalar bir rollout sırasında farklı sürümler çalıştırmayı desteklemez. O durumda, aşamalı bir rollout kullanmak yerine tüm Pod'ların hemen değiştirildiği bir big-bang güncellemesi yapılandırabilirsiniz.

- [update-broken/deployment.yaml](./specs/vweb/update-broken/deployment.yaml) - `Recreate` güncelleme stratejisini kullanır ve init container'ı kaldırır, böylece rollout'ta gecikme olmaz

Bu stratejiyle mevcut ReplicaSet 0'a ölçeklenir, sonra arzu edilen ölçek 3 ile yeni bir ReplicaSet oluşturulur. Yeni sürümde bir problem varsa bu iyi değil - ki bu uygulamada var.

Güncellemeyi dağıtın ve watch pencerenizde Pod durumunu kontrol edin:

```
kubectl apply -f labs/rollouts/specs/vweb/update-broken
```

📋 Yeni Pod'lara ne oluyor? Uygulama hâlâ mevcut mu?

<details>
  <summary>Emin değil misiniz?</summary>

Mevcut Pod'ların hepsi sonlandırılır, sonra yenileri oluşturulur.

O Pod'larda bir problem var - imaj bozuk çünkü kötü bir başlangıç komutu var (bunu Pod loglarında göreceksiniz).

Yeni Pod'lar asla running durumuna girmeyecek, bir süre sonra CrashLoopBackOff'a girecekler.

0 Pod hazır olduğunda Service'te endpoint yok ve uygulama kullanılamaz.

</details><br/>

Recreate stratejisini kullanırken dikkatli olun - kötü bir güncelleme uygulamanızı çevrimdışı yapacak:

```
curl localhost:30018/v.txt
```

**Kubernetes'te otomatik geri alma yoktur.** Güncellemeler izlenmeli ve başarısız sürümler elle geri alınmalıdır.

📋 Önceki sürüme geri alın. Pod değişikliklerini izleyin - uygulama ne kadar hızlı tekrar çevrimiçi oluyor?

<details>
  <summary>Nasıl yapılır?</summary>

Geçmişi kontrol edin ve önceki sürüme geri alın:

```
kubectl rollout history deploy/vweb

kubectl rollout undo deploy/vweb
```

Başarısız olan tüm Pod'lar sonlandırılır, sonra yeni Pod'lar başlatılır. Önceki Pod spec'ini kullandıkları için init container'lar çalışana kadar uygulama çevrimiçi olmaz.

</details><br/>

> Geri alma güncelleme stratejisini değiştirmez, dolayısıyla Deployment hâlâ Recreate kullanacak şekilde ayarlı.


## Lab

Alternatif bir güncelleme stratejisi mavi-yeşil dağıtımdır; burada uygulamanızın iki sürümü çalışır, ama yalnızca biri trafik alır. Bunu iki Deployment ve bir Service ile yapmak basittir - mavi ve yeşil sürümler arasında geçiş yapmak için Service'teki etiket seçicisini değiştirirsiniz.

Bu lab mavi-yeşil güncelleme için Helm kullanır. Basit web uygulaması için Helm chart'ını dağıtarak başlayın:

```
helm install vweb labs/rollouts/helm/vweb
```

Uygulamaya göz atın ve yenileyin - mavi ve yeşil sürümler arasında titrediğini göreceksiniz. Hmm. Hedef, bunu düzeltip sürümleri şöyle basit bir güncellemeyle değiştirebilmeniz:

```
helm upgrade --set activeSlot=green # vb. 
```

Bunun çalışması için chart template'lerini düzeltmeniz gerekecek.

Buraya kadar gelirseniz, Helm'in desteklediği otomatik geri almalarla deney yapabilirsiniz.

Yeşil sürüm canlıyken, mavi sürümü kötü `ghcr.io/yasinoz/kiamol/ch09-vweb:v3` imajını kullanacak şekilde güncellemeyi deneyin - güncelleme 30 saniye içinde başarılı olmazsa geri alacak tek bir Helm komutu kullanarak.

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

Lab'daki Helm chart'ını kaldırın:

```
helm uninstall vweb
```

Ve alıştırmalardaki diğer tüm kaynakları:

```
kubectl delete ds,sts,deploy,svc -l kubernetes.courselabs.co=rollouts
```
___

## **EKSTRA** Diğer Pod controller'ları için rollout'lar

<details>
  <summary>DaemonSet'ler ve StatefulSet'ler için güncelleme stratejileri</summary>

DaemonSet'ler ve StatefulSet'ler de aşamalı rollout'lar kullanır, ama farklı yapılandırma seçenekleri vardır.

Bunun için yeni bir uygulama kullanacağız. Bölünmüş bir terminalde Nginx Pod'larını çevrimiçi olduklarında izleyin:

```
# başlangıçta hiç Pod olmayacak:
kubectl get po -l app=nginx --watch
```

DaemonSet'ler bir seferde bir node yükseltilir, dolayısıyla varsayılan olarak Pod'lar tek tek indirilir ve değiştirilir:

- [nginx-daemonset/1.18.yaml](./specs/nginx-daemonset/1.18.yaml) - ekstra yapılandırması olmayan basit bir DaemonSet çalıştırır

DaemonSet'i varsayılan güncelleme ayarlarıyla oluşturun:

```
kubectl apply -f labs/rollouts/specs/nginx-daemonset
```

[v1.20 güncellemesi](./specs/nginx-daemonset/update-ondelete/1.20.yaml) imaj sürümünü artırır ve güncelleme stratejisini `OnDelete`'e geçirir:

```
kubectl apply -f labs/rollouts/specs/nginx-daemonset/update-ondelete
```

📋 Nginx Pod'una ne oluyor? Güncellemenin başlamasını nasıl tetikleyebilirsiniz?

<details>
  <summary>Emin değil misiniz?</summary>

Hiçbir şey olmaz, orijinal Pod değiştirilmez.

Güncelleme stratejisi, Pod'ların açıkça silinene kadar değiştirilmeyeceği anlamına gelir:

```
kubectl delete po -l app=nginx
```

Eski Pod sonlandığında yenisi oluşturulur.

</details><br/>

> OnDelete stratejisi, Pod'ların ne zaman değiştirileceğini kontrol etmenize izin verir, ama yedeğin yine de otomatik olarak rollout edilmesini sağlar.

StatefulSet'lerin güncelleme stratejilerinde başka bir varyasyon var. Varsayılan olarak Pod'lar art arda değiştirilir, setteki son Pod'dan başlayıp geriye doğru ilkine çalışarak.

- [nginx-statefulset/1.18.yaml](./specs/nginx-statefulset/1.18.yaml) - daha eski Nginx sürümüyle 3-Pod'lu bir set çalıştırır

DaemonSet'i kaldırın ve StatefulSet'i oluşturun. Watch'ınız hâlâ çalışıyorsa eski Pod'un kaldırıldığını ve üç yeni Pod'un oluşturulduğunu göreceksiniz:

```
kubectl delete ds  nginx

kubectl apply -f labs/rollouts/specs/nginx-statefulset
```

Bu bir StatefulSet, dolayısıyla Pod'ların öngörülebilir adları var: `nginx-0`, `nginx-1` ve `nginx-2`.

[1.20 güncellemesi](./specs/nginx-statefulset/update-partition/1.20.yaml) bölümlenmiş (partitioned) bir güncelleme kullanır.

Güncellemeyi dağıtın:

```
kubectl apply -f labs/rollouts/specs/nginx-statefulset/update-partition
```

📋 Hangi Pod'lar güncelleniyor? Tam bir rollout'a nasıl devam ederdiniz?

<details>
  <summary>Emin değil misiniz?</summary>

Bölümlenmiş güncelleme rollout'u belirtilen Pod indeksinde durdurur - yalnızca Pod 2 değiştirilir.

Rollout'a devam etmek için YAML spec'inde bölümü (partition) güncelleyip değişikliği dağıtmanız ya da nesneyi doğrudan bir patch ile güncellemeniz gerekir:

```
# macOS/Linux'ta:
kubectl patch statefulset nginx -p '{"spec":{"updateStrategy":{"type":"RollingUpdate","rollingUpdate":{"partition":1}}}}'

# YA DA Windows'ta - tırnakları kaçırmanız gerekir:
kubectl patch sts nginx -p '{""spec"":{""updateStrategy"":{""type"":""RollingUpdate"",""rollingUpdate"":{""partition"":1}}}}'

```

</details><br/>

