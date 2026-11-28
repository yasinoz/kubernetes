# Lab Çözümü

Mavi-yeşil güncellemeler için iki Deployment nesnesine ihtiyacınız var - her biri uygulamanızın farklı bir sürümü için Pod'ları yönetir.

- [solution/whoami-deployments.yaml](./solution/whoami-deployments.yaml) aynı YAML'da tanımlanmış iki Deployment'a sahip, böylece onları kolayca karşılaştırabilirsiniz.

Kubectl bunu da destekler, nesneleri ayırmak için `---` kullanarak.

```
kubectl apply -f labs/deployments/solution/whoami-deployments.yaml

kubectl get pods -l app=whoami-lab,version=v1

kubectl get pods -l app=whoami-lab,version=v2
```

> Dört Pod çalışıyor, ama onların etiketlerini hedefleyen hiç Service yok

## v1 Service'ini dağıtın

Mavi-yeşil geçiş, Service'in etiket seçicisini değiştirerek yapılır.

- [solution/whoami-service-v1.yaml](./solution/whoami-service-v1.yaml) bir LoadBalancer ve NodePort Service tanımlar - her biri v1 Pod'larını seçmek için aynı seçiciyi kullanır.

v1'i dağıtın ve test edin:

```
kubectl apply -f labs/deployments/solution/whoami-service-v1.yaml

kubectl get endpoints whoami-lab-np whoami-lab-lb

curl localhost:8020 # YA DA curl localhost:30020
```

## v2'ye geçin

- [whoami-service-v2.yaml](./solution/whoami-service-v2.yaml) yalnızca seçicide bir değişiklikle aynı Service tanımlarına sahip.

Kubernetes bunu mevcut Service'lere bir güncelleme olarak dağıtır, dolayısıyla IP adresleri değişmez, yalnızca Service'lerin bulduğu uç noktalar değişir:

```
kubectl apply -f labs/deployments/solution/whoami-service-v2.yaml

kubectl get endpoints whoami-lab-np whoami-lab-lb

curl localhost:8020 # YA DA curl localhost:30020
```

> Service spec'ini değiştirerek deployment'lar arasında geçiş yapabilirsiniz

> [Alıştırmalara](README.md) geri dön.
