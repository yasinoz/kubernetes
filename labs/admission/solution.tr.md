# Lab Çözümü

Kubectl apply çıktısı size ilk ihlali verir:

```
Error from server ([requiredlabels-ns] you must provide labels: {"kubernetes.courselabs.co"}): error when creating "labs//admission//specs//apod//01-namespace.yaml": admission webhook "validation.gatekeeper.sh" denied the request: [requiredlabels-ns] you must provide labels: {"kubernetes.courselabs.co"}
```

Dolayısıyla etiketi namespace spec'ine eklemeniz gerekecek; işte çözümüm:

- [01-namespace.yaml](./solution/01-namespace.yaml)

Artık kaynakların hepsi oluşturulabilir, ama Deployment'lar asla ölçeğe ulaşmaz:

```
kubectl get deploy -n apod
```

ReplicaSet'ler için ayrıntıları getirin (herhangi biri olur):

```
kubectl describe rs -n apod
```

Başarısızlıkları göreceksiniz:

```
Error creating: admission webhook "validation.gatekeeper.sh" denied the request: [resource-limits] container <web> has no cpu limit[requiredlabels-pods] you must provide labels: {"app", "version"} 
```

Pod spec'lerinin etiketlere ve container spec'lerinin kaynak limitlerine ihtiyacı var:

- [api.yaml](./solution/api.yaml)
- [log.yaml](./solution/log.yaml)
- [web.yaml](./solution/web.yaml)

Düzeltilmiş spec'leri uygulayın:

```
kubectl apply -f labs/admission/solution
```

Deployment'ların hepsi ölçeğe ulaşmalı ve uygulama http://localhost:30016 adresinde çalışıyor olmalı
