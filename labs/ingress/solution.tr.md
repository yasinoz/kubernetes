
## Yapılandırılabilir uygulamayı yayınlamak

Ingress nesneleri yerel namespace'teki Service'lere referans verir, dolayısıyla Ingress'inizi uygulamayla aynı namespace'te oluşturmanız gerekir:

- [configurable-http.yaml](solution/ingress/configurable-http.yaml) 

```
kubectl apply -f labs/ingress/solution/ingress
```

Yeni bir alan, dolayısıyla onu hosts dosyanıza eklemeniz gerekir:

```
# Windows'ta:
./scripts/add-to-hosts.ps1 configurable.local 127.0.0.1

# *nix'te:
./scripts/add-to-hosts.sh configurable.local 127.0.0.1
```

> Artık http://configurable.local:8000 (ya da http://configurable.local:30000) adresine göz atabilirsiniz

## Standart HTTP ve HTTPS portlarını kullanmak

Bunun için tek yapmanız gereken ingress controller LoadBalancer Service'inin genel portlarını değiştirmek:

- [controller/service-lb.yaml](solution/controller/service-lb.yaml)

```
kubectl apply -f labs/ingress/solution/controller

kubectl get svc -n ingress-nginx
```

Artık normal URL'leri kullanabilirsiniz:

- http://configurable.local
- http://pi.local
- http://localhost
- https://pi.local (TLS sertifikasının güvenilmez olduğuna dair bir hata göreceksiniz)

## LoadBalancer Service'lerini desteklemeyen bir kümeyle bunu neden yapamazsınız?

NodePort'lar ayrıcalıksız port aralığıyla sınırlıdır - 30000+. Bir NodePort'un 80 ya da 443'ü dinlemesini sağlayamazsınız.

> [Alıştırmalara](README.md) geri dön.
