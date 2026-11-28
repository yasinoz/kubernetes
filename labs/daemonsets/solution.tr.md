# Lab Çözümü

DaemonSet'ler güncelleme stratejisini belirtmenize izin verir ve Kubectl, controller'lar için Pod'ları silmeden silmeyi destekler.

## Pod'u yalnızca elle silindiğinde değiştirmek

- [daemonset-update-on-delete.yaml](solution/daemonset-update-on-delete.yaml) - OnDelete türünde bir güncelleme stratejisi belirtir

DaemonSet, yalnızca mevcut Pod başka bir süreç tarafından silindiğinde bir yedek Pod oluşturacak:

```
kubectl apply -f labs/daemonsets/solution

kubectl get pods -l app=nginx --watch
```

DaemonSet güncellendi, ama **Pod spec'i değişmiş olsa bile** Pod'u değiştirmeyecek.

Pod'u silerek güncellemeyi tetikleyin:

```
kubectl delete pod -l app=nginx

kubectl get pods -l app=nginx
```

## DaemonSet'i silip Pod'u korumak

Kubernetes Pod'lar ve controller'lar arasındaki ilişkiyi korur, ama kademesiz (non-cascading) silmelerle o ilişkiyi koparmanıza izin verir.

```
kubectl delete ds nginx --cascade=false

kubectl get ds

kubectl get po -l app=nginx
```

DaemonSet kaldırıldı, ama kontrol ettiği Pod hâlâ orada.

> [Alıştırmalara](README.md) geri dön.
