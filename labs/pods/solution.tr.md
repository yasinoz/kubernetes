# Lab Çözümü

Pod spesifikasyonunuz şöyle görünecek - [solution/lab.yaml](./solution/lab.yaml)'deki örneği kullanabilirsiniz:

```
apiVersion: v1
kind: Pod
metadata:
  name: sleep-lab
spec:
  containers:
    - name: app
      image: ghcr.io/yasinoz/courselabs/bad-sleep:latest
```

Onu Kubectl ile olağan şekilde dağıtın:

```
kubectl apply -f labs/pods/solution/lab.yaml
```

Şimdi Pod durumunu izleyin:

```
kubectl get pod sleep-lab --watch
```

Yaklaşık 30 saniye sonra container'daki uygulama sona erer, dolayısıyla container çıkar - sonra Kubernetes Pod'u yeniden başlatır. İzleme çıktısında, yeniden başlatma sayısı 1'e yükselmiş yeni bir satır göreceksiniz:

```
NAME        READY   STATUS    RESTARTS   AGE
sleep-lab   1/1     Running   0          3s
sleep-lab   0/1     Completed   0          33s
sleep-lab   1/1     Running     1          35s
```

> Pod'lar eski container'ı silip bir yenisini oluşturarak yeniden başlar, mevcut container'ı yeniden başlatarak **değil**

Yeni container, uygulama 30 saniye sonra tekrar çıkana kadar çalışır. Kubernetes Pod'u yeniden başlatır - ama Pod container'ları sürekli çıkarsa, Kubernetes yeniden başlatmadan önce artan bir gecikme ekler.

> Durum `Completed`, sonra tekrar `Running` olur, ama sonunda Pod `CrashLoopBackOff` durumuna girer:

```
NAME        READY   STATUS    RESTARTS   AGE
sleep-lab   1/1     Running   0          3s
sleep-lab   0/1     Completed   0          33s
sleep-lab   1/1     Running     1          35s
sleep-lab   0/1     Completed   1          64s
sleep-lab   0/1     CrashLoopBackOff   1          79s
sleep-lab   1/1     Running            2          80s
sleep-lab   0/1     Completed          2          110s
sleep-lab   0/1     CrashLoopBackOff   2          2m4s
sleep-lab   1/1     Running            3          2m17s
```

Pod'u adına göre silebilirsiniz:

```
kubectl delete pod sleep-lab
```

Ya da delete komutunu YAML dosyanızla kullanarak:

```
kubectl delete -f labs/pods/solution/lab.yaml
```

> [Alıştırmalara](README.md) geri dön.
