# Lab Çözümü

Bu ArgoCD komutu doğru kaynak kurulumuyla ve otomatik senkronizasyona ayarlı yeni bir uygulama oluşturur:

```
argocd app create lab --repo http://gogs.infra.svc.cluster.local:3000/kiamol/kiamol.git --path labs/argo/project/apod/base --dest-server https://kubernetes.default.svc --dest-namespace default --sync-policy auto --self-heal
```

Uygulamanın oluşturulduğunu kontrol edin:

```
argocd app list
```

ArgoCD arayüzünde https://localhost:30018/applications/lab adresinde izleyin ya da Pod'ların oluşturulduğunu görmek için Kubectl kullanın:

```
kubectl get po -n default -l project=apod --watch
```

Pod'ların hepsi hazır olduğunda, ArgoCD arayüzünde ya da Kubectl'de açık (public) Service'lere bakarak uygulama URL'sini bulabilirsiniz.

Uygulamayı http://localhost:30008 adresinde deneyin. NASA'nın Günün Astronomi Resmi'ni görmelisiniz.
