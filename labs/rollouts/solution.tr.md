# Lab Çözümü

## Teşhis

Helm chart'ı tarafından oluşturulan Deployment'ları kontrol edin:

```
kubectl get deploy -l app.kubernetes.io/managed-by=Helm
```

Pod'lara ve "slot" etiketine bakın:

```
kubectl get po -l component=web -L slot -o wide
```

Tüm Pod'ları Service'te göreceksiniz - seçici slot etiketine göre seçmiyor:

```
kubectl describe svc vweb-web
```

Uygulamaya http://localhost:30019 adresinde göz atın; istekler mavi ve yeşil Pod'lar arasında yük dengelenir.

## Chart'ı düzeltmek

Düzeltme Service'teki etiket seçicisinedir - `activeSlot` değerini ekleyerek:

- [solution/helm/vweb/templates/service.yaml](./solution/helm/vweb/templates/service.yaml)

Chart'ı yeni template'i kullanacak şekilde güncelleyin:

```
helm upgrade vweb labs/rollouts/solution/helm/vweb
```

http://localhost:30019 adresinde yenileyin - tüm yanıtlar mavi (v1), ki bu values dosyasındaki varsayılan slot.

Yeşil slota geçin:

```
helm upgrade --set activeSlot=green vweb labs/rollouts/solution/helm/vweb
```

Ve artık uygulama yeşil (v2) sürümü çalıştırıyor.

> Mavi-yeşil güncellemeyle yeni Pod'lar çevrimiçi olurken gecikme olmaz, zaten çalışıyorlar.

## Otomatik geri almalar

Mavi sürümdeki değişiklikleri takip edebilmek için yeni bir bölünmüş terminal açın:

```
kubectl get po -l slot=blue --watch
```

Helm `upgrade` komutu `atomic` bayrağını destekler - böylece yükseltmedeki herhangi bir hata tüm sürümün önceki tanıma geri alınmasına neden olur.

Bu güncelleme dağıtım sırasında bir hataya neden olmaz, dolayısıyla Pod'lar CrashLoopBackOff durumuna girdiğinde geri almayı zorlamak için bir zaman aşımına ihtiyacınız var:

```
helm upgrade --reuse-values --set blueImage=ghcr.io/yasinoz/kiamol/ch09-vweb:v3 --atomic --timeout 30s  vweb labs/rollouts/solution/helm/vweb
````

> Yeni v3 Pod'larının başarısız olduğunu göreceksiniz ve zaman aşımından sonra Helm geri alınca sonlandırılırlar. Güncelleme başarısız olduğu için v1 Pod'ları çalışmaya devam eder.

`reuse-values` belirtmek yeşil sürümün hâlâ aktif olduğu anlamına gelir, dolayısıyla başarısız mavi güncellemesi uygulamayı etkilemez.

> [Alıştırmalara](README.md) geri dön
