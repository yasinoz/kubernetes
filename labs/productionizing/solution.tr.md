# Lab Çözümü

İşte çözümüm:

- [deployment-productionized.yaml](solution/deployment-productionized.yaml) - CPU kaynakları ve container probe'ları ekler
- [hpa-cpu.yaml](solution/hpa-cpu.yaml) - Deployment'ı ölçeklemek için HPA

```
kubectl apply -f labs/productionizing/solution
```

İki terminal açın, onarımı ve ölçeklemeyi iş başında izleyebilirsiniz:

```
kubectl get pods -l app=configurable --watch

kubectl get endpoints configurable-lb --watch
```

> Uygulamaya göz atın ve çokça yenileyin. Uygulama çok sık başarısız olduğu için hatalar görebilirsiniz, ama yenilemeler arasında birkaç saniye bırakın, uygulama tekrar çevrimiçi olur.

Ya da `watch` kuruluysa (macOS'ta `brew install watch`; Linux'ta zaten var; Windows'ta mevcut değil):

```
watch -n 0.5 kubectl get pods,endpoints,hpa

watch -n 0.5 curl -s http://localhost:8040
```

Sonunda tüm Pod'lar CrashLoopBackOff'a girecek çünkü Kubernetes uygulamanın kararsız olduğunu düşünüyor.

## HPA'yı test etmek

HPA, Deployment'tan bağımsızdır. Deployment'ı elle ölçekleyebilirsiniz (ya da node kaybını simüle etmek için Pod'ları silebilirsiniz) ve HPA onu geçersiz kılacak.

Elle ölçeği düşürün:

```
kubectl scale deployment/configurable --replicas 1

kubectl get hpa configurable-cpu --watch
```

> HPA birkaç dakika sonra tekrar ölçeği artırır - minimum CPU kullanımına bağlı değildir ve Deployment için ölçek ayarını geçersiz kılar.

Elle ölçeği artırın:

```
kubectl scale deployment/configurable --replicas 8

kubectl get hpa configurable-cpu --watch
```

> Birkaç dakika daha sonra HPA ölçeği düşürür - başlangıçta maksimuma düşürür, ama CPU aktivitesi olmadığı için minimuma ulaşana kadar tekrar tekrar ölçeği düşürecek.

v1 HPA'lar için ölçek-artırma ve ölçek-düşürme zamanlamalarını yapılandıramazsınız. O seviyede kontrole ihtiyacınız varsa, [başka metrikler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/#support-for-resource-metrics) için izin veren daha karmaşık bir HPA spec'i olan [HorizontalPodAutoscaler (autoscaling/v2)](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.24/#horizontalpodautoscaler-v2-autoscaling) kullanabilirsiniz.

> [Alıştırmalara](README.md) geri dön
