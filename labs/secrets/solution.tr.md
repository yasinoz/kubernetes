# Lab Çözümü

Yapılandırma değişikliklerini nasıl rollout ettiğiniz büyük ölçüde kurum yapınıza ve iş akışınıza bağlıdır.

Bu çözüm iki geçerli seçenek gösterir, ama süreç genellikle [Kustomize](https://kustomize.io) ya da [Helm](https://helm.sh) ile otomatikleştirilir.


## Yapılandırma nesneleri için yeni adlar kullanmak

Yapılandırmayı değiştirdiğinizde bir Deployment rollout'u tetiklemek isterseniz, yeni adlarla yeni yapılandırma nesneleri oluşturup Deployment'taki Pod spec'ini yeni nesneleri kullanacak şekilde güncelleyebilirsiniz.

v1 yapılandırma setini dağıtın:

```
kubectl apply -f labs/secrets/solution
```

> Uygulamaya :30020 ya da :8020'de göz atın

Güncelleme yeni bir Secret ve Deployment'a bir güncellemeyle yapılır:

- [secret-v2.yaml](solution/v2-name/secret-v2.yaml) - yeni ayarlara sahip tamamen yeni bir Secret nesnesi
- [deployment.yaml](solution/v2-name/deployment.yaml) - mevcut Deployment nesnesini Pod spec'indeki yeni Secret adıyla günceller

```
kubectl apply -f labs/secrets/solution/v2-name
```

Uygulamayı yenileyin, Pod rollout'u tamamlanır tamamlanmaz yeni yapılandırmayı göreceksiniz.

Bu seçeneğin avantajı eski yapılandırma ayarlarını korumasıdır, dolayısıyla bir sorun olursa geri alabilirsiniz:

```
kubectl get secrets -l app=configurable-lab

kubectl rollout undo deploy/configurable-lab
```

## Yapılandırma sürümleriyle annotation kullanmak

Annotation'lar diğer popüler seçenektir. Annotation'lar etiketler gibi meta veri öğeleridir, ama ekstra bilgi kaydetmek için kullanılırlar, etiketler ise Kubernetes tarafından dahili olarak kullanılır.

Kaldırıp yeniden dağıtarak lab'ı sıfırlayın:

```
kubectl delete deployment,secret -l app=configurable-lab

kubectl apply -f labs/secrets/solution
```

> :30020 ya da :8020'ye göz atın - yapılandırma v1'e geri döndü

Şimdi güncellemeyi dağıtın - mevcut Secret nesnesine bir değişiklik ve Pod spec'inde yeni bir annotation:

- [secret-v2.yaml](solution/v2-annotation/secret-v2.yaml) - mevcut Secret nesnesindeki veriye bir güncelleme
- [deployment.yaml](solution/v2-annotation/deployment.yaml) - mevcut Deployment nesnesini, hâlâ aynı Secret adıyla ama yapılandırma sürümünü saklamak için bir annotation ekleyerek günceller

```
kubectl apply -f labs/secrets/solution/v2-annotation
```

Pod spec'indeki meta veri değişiklikleri bir rollout tetikler (ama Deployment'ın kendi meta verisindeki değil). Yenilediğinizde v2 yapılandırma ayarını göreceksiniz.

Bu seçenek yapılandırma geçmişini korumaz, dolayısıyla değişiklikleri geri almak için v1 Secret'i tekrar uygulayıp sonra geri almanız gerekir:

```
kubectl get secrets -l app=configurable-lab

kubectl apply -f labs/secrets/solution/secret.yaml

kubectl rollout undo deploy/configurable-lab
```

> Bunlardan hangisinin bir proje için işe yaradığı kurumunuza, yapılandırmayı nasıl sakladığınıza ve dağıtımların tamamen otomatik olmasını mı istediğinize yoksa yapılandırma yönetimini uygulama dağıtımlarından ayırmanız mı gerektiğine bağlıdır.

> [Alıştırmalara](README.md) geri dön.
