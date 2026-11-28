# Lab Çözümü

Nesneleri buyurgan şekilde oluşturmak için `kubectl create` komutunu kullanırsınız. Onu Pod'lar ya da Deployment'lar için kullanmayın - YAML çok daha iyi bir seçenek - ama ConfigMap'ler için iyi çalışabilir.

## Literal'den ConfigMap oluşturmak

En kolay seçenek, ortam değişkeni ayarları için anahtar ve değeri bir literal olarak belirtmektir:

```
kubectl create configmap configurable-env-lab --from-literal=Configurable__Release='21.04-lab'

kubectl describe cm configurable-env-lab
```

## env dosyasından ConfigMap oluşturmak

Alternatif olarak değerleri bir .env dosyasında saklayın - [configurable.env](solution/configurable.env) gibi. Bu, yapılandırmayı YAML'da saklamakla aynı değildir, çünkü yerel biçimdir ve Kubernetes dışında kullanılabilir.

Bunu denemek için literal ConfigMap'i silmeniz gerekecek - bu yüzden YAML'daki arzu edilen durum daha iyi bir seçenektir:

```
kubectl delete configmap configurable-env-lab

kubectl create configmap configurable-env-lab --from-env-file=labs/configmaps/solution/configurable.env

kubectl describe cm configurable-env-lab
```

## Yapılandırma dosyasından ConfigMap oluşturmak

- [override.json](solution/override.json) gerekli JSON ayarlarına sahip. Dosya adı, uygulamanın okuyacağı beklenen dosya adıyla aynıdır.

```
kubectl create configmap configurable-override-lab --from-file=labs/configmaps/solution/override.json

kubectl describe cm configurable-override-lab
```

## Uygulamayı dağıtın

- [deployment-lab.yaml](specs/configurable/lab/deployment-lab.yaml) kullandığımız aynı ConfigMap adlarını bekler, dolayısıyla dağıtabiliriz:

```
kubectl apply -f labs/configmaps/specs/configurable/lab/
```

> Service'inize göz atın, beklenen kaynaklardan gelen yapılandırılmış ayarları görmelisiniz

> [Alıştırmalara](README.md) geri dön.
