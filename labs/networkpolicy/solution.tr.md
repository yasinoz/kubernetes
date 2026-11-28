# Lab Çözümü

Orijinal uygulamayı silerek başlayın:

```
kubectl delete -f labs/networkpolicy/specs/apod

kubectl delete -f labs/networkpolicy/specs/apod/network-policies
```

Hâlâ varsayılan deny politikanız olmalı:

```
kubectl get netpol
```

Çözümüm (labs/networkpolicy/solution/apod içinde) tüm Pod seçicilerine bir namespace ekler:

- [network-policies.yaml](./solution/apod/network-policies.yaml)

Uygulamayı dağıtın:

```
kubectl apply -f labs/networkpolicy/solution/apod
```

Web uygulamasının API'ye erişebildiğini ve API'nin harici API'ye erişebildiğini test edin:

```
kubectl exec -n apod deploy/apod-web -- wget -O- -T2 http://apod-api/image
```

> http://localhost:30016 adresini yenileyin, uygulama doğru çalışıyor olmalı

API'ye sleep Pod'undan erişmeyi deneyin:

```
kubectl exec sleep -- wget -O- http://apod-api.apod.svc.cluster.local/image
```

> Bir kötü adres hatası alacaksınız, çünkü Pod DNS'e erişemiyor

Bunun yerine IP adresiyle deneyin:

```
kubectl get po -n apod -l app=apod-api -o wide

# bu bir zaman aşımıyla başarısız olacak
kubectl exec sleep -- wget -O- -T2 http://<pod-ip-address>/image
```

> Artık bir zaman aşımı hatası alacaksınız, çünkü Calico bağlantıyı engelliyor

> [Alıştırmalara](README.md) geri dön
