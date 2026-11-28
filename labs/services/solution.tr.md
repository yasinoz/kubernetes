# Lab Çözümü

Bir Service için tüm Pod'ları şununla listeleyebilirsiniz:

```
kubectl describe svc whoami

# YA DA
kubectl get endpoints whoami
```

> Endpoint'ler Kubernetes nesneleridir, ama genellikle Service'ler tarafından yönetilir ve onları kendiniz oluşturmazsınız

## Endpoint'i olmayan Service'ler

Bir etiket ekleyerek eşleşen Pod'u olmayan bir Service oluşturabilirsiniz:

- [whoami-svc-zeromatches.yaml](solution/whoami-svc-zeromatches.yaml)

whoami Pod'unun bir `version` etiketi olmadığı için eşleşen hiç Pod yok:

```
kubectl apply -f labs/services/solution/whoami-svc-zeromatches.yaml

kubectl get endpoints whoami-zero-matches

kubectl exec sleep -- nslookup whoami-zero-matches

kubectl exec sleep -- curl -v -m 5 http://whoami-zero-matches
```

> Service için bir IP adresi var ama endpoint yok, dolayısıyla curl çağrısı zaman aşımına uğrar


## Birden fazla endpoint'i olan Service'ler

Birçok Pod aynı etiketlerle çalışabilir. İlkiyle aynı spec'e sahip ikinci bir whoami Pod'u dağıtın - yalnızca adın değişmesi gerekir:

- [whoami-pod-2.yaml](solution/whoami-pod-2.yaml)

```
kubectl apply -f labs/services/solution/whoami-pod-2.yaml

kubectl get po -o wide -l app=whoami

kubectl get endpoints whoami
```

> Her iki Pod IP adresi de Service endpoint'leri olarak kaydedilir

```
kubectl exec sleep -- curl -v http://whoami
```

> Yanıttaki IP, Pod IP'sidir, istenen IP ise Service'tir. Çağrıyı tekrarlayın, yanıttaki Pod IP'si değişir - Service istekleri Pod'lar arasında yük dengeler.

> [Alıştırmalara](README.md) geri dön.
