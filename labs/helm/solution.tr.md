# Lab Çözümü

Repo'yu ekleyerek ve yerel paket listenizi güncelleyerek başlayın:

```
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx

helm repo update
```

Chart'ı arayın - `4.2.0` sürümü uygulama sürümü `1.3.0`'ı kurar ve varsayılan değerleri görebilirsiniz:

```
helm search repo ingress-nginx --versions

helm show values ingress-nginx/ingress-nginx --version 4.2.0
```

Chart'ı özel bir namespace'e kurun, ki Helm yoksa onu oluşturacak; `f` bayrağı yerel values dosyasının yolunu taşır:

```
helm install -n ingress --create-namespace -f labs/helm/ingress-nginx/dev.yaml ingress-nginx ingress-nginx/ingress-nginx --version 4.2.0

# çıktı dökümanları örnek Ingress spec'i içerir
```

Helm sürümleri namespace kapsamlıdır - ingress controller'ı default namespace'te görmezsiniz:

```
helm ls

helm ls -A
```

Tipi ve portu doğrulamak için Service'i kontrol edin:
```
kubectl get svc -n ingress
```

> http://localhost:30040 adresine göz atın

Ve gördüğünüz üretim kalitesinde bir 404 :)

> [Alıştırmalara](README.md) geri dön.
