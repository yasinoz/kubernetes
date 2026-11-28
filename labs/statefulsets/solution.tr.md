# Lab Çözümü

Bir StatefulSet tanımlamanız gerekir - spec Deployment'a çok benzer, ama bir Service'e ihtiyacınız var ve emptyDir volume'unu bir mount ve bir volumeClaimTemplate ile değiştireceksiniz:

- [solution/service.yaml](solution/service.yaml) - StatefulSet için headless Service
- [solution/statefulset.yaml](solution/statefulset.yaml) - PVC şablonu ve paralel yönetim politikası olan StatefulSet

StatefulSet'i oluşturmadan önce Deployment'ınızı kaldırmanız gerekecek:

```
kubectl delete deploy simple-proxy

kubectl apply -f labs/statefulsets/solution
```

Pod'ları izleyin - bunlar paralel oluşturulur:

```
kubectl get po -l app=simple-proxy --watch

# Pod'lar çalıştığında Ctrl-C

kubectl get pvc -l app=simple-proxy
```

> Her Pod'un `/cache` klasörüne mount edilen bir PVC'si var

Proxy'yi deneyin:

```
curl -v localhost:8040

# YA DA 
curl -v localhost:30040
```

> Tekrarlayın, yanıt başlıklarında `X-Cache: HIT` göreceksiniz

Önbellek her Pod için volume'da:

```
kubectl exec simple-proxy-0 -- ls /cache

kubectl exec simple-proxy-1 -- ls /cache
```

> [Alıştırmalara](README.md) geri dön.
