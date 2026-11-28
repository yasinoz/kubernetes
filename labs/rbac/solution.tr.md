# Lab Çözümü

## Kube-explorer RBAC

Önce uygulamanın ServiceAccount nesnelerine erişimi olmadığını doğrulayın:

```
kubectl auth can-i get serviceaccounts -n default --as system:serviceaccount:default:kube-explorer
```

Bu spec yeni izinleri içerir:

- [service-account-viewer.yaml](solution/service-account-viewer.yaml) - ServiceAccount'ları almak ve listelemek için kurallara sahip bir Role ve onu uygulamanın ServiceAccount'una uygulayan bir RoleBinding

> Orijinal Role'ü de düzeltebilirsiniz, ama bu, o rolü kullanan diğer öznelerin de yeni izni almasına neden olur.

```
kubectl apply -f labs/rbac/solution/service-account-viewer.yaml

kubectl auth can-i get serviceaccounts -n default --as system:serviceaccount:default:kube-explorer
```

Artık uygulamanın ihtiyaç duyduğu izinleri var, _Service Account_ bağlantısı çalışır (örneğin http://localhost:30010/ServiceAccounts), ama yalnızca `default` namespace'i için. Başka bir namespace'te ServiceAccount'ları görmeyi denerseniz yine bir 403 hatası almalısınız (http://localhost:30010/ServiceAccounts?ns=kube-system)

## sleep Deployment'ını güvenceye almak

Önce orijinal sleep Pod'unun SA jetonu mount edilmiş olduğunu doğrulayın:

```
kubectl exec deploy/sleep -- cat /var/run/secrets/kubernetes.io/serviceaccount/token
```

Bunu düzeltmenin en basit yolu Pod spec'indeki `automountServiceAccountToken` alanıdır:

- [sleep-without-sa-token.yaml](solution/sleep-without-sa-token.yaml)


```
kubectl apply -f labs/rbac/solution/sleep-without-sa-token.yaml

kubectl wait --for=condition=Ready pod -l app=sleep,sa-token=none

kubectl exec deploy/sleep -- cat /var/run/secrets/kubernetes.io/serviceaccount/token
```

Her Pod bir ServiceAccount bağlamında çalışır - kontrol edin, bunun `default` SA'yı kullandığını göreceksiniz:

```
kubectl get pod -l app=sleep,sa-token=none -o jsonpath='{.items[0].spec.serviceAccountName}'
```

Daha iyi bir yaklaşım, `automountServiceAccountToken` SA seviyesinde ayarlanmış özel bir ServiceAccount kullanmaktır.

API sunucusunu kullanmayan herhangi bir uygulama bu SA'yı kullanabilir - API sunucusunu kullanan uygulamaların her birinin, uygulamanın ihtiyaç duyduğu izinlere sahip kendi SA'sı olacak.

- [sleep-with-no-token-sa.yaml](solution/sleep-with-no-token-sa.yaml) - yeni bir SA ve onu kullanacak şekilde yapılandırılmış Pod

> [Alıştırmalara](README.md) geri dön.
