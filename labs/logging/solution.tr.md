# Lab Çözümü

Çözümüm, Pod'da tanımlanmış ve logger ile uygulama container'ları tarafından paylaşılan bir EmptyDir volume'uyla, logger olarak bir Alpine container'ı ekler:

- [solution/deployment.yaml](./solution/deployment.yaml)

Güncellemeyi dağıtın:

```
kubectl apply -f ./labs/logging/solution/
```

Güncellemenin rollout olmasını bekleyin, Pod'daki logları göreceksiniz:

```
kubectl logs -l app=fulfilment,component=processor -c logger
```

Kibana'ya göz atın ve Discover sekmesinde app logs index pattern'ini yükleyin. Etiketlere göre filtreleyin - app=fulfilment, component=processor - ve Fluent Bit'ten akan logları göreceksiniz.

> Olumsuz tarafı, log meta verisinin logger container'ına atıfta bulunmasıdır, örneğin uygulama imajı yok

> [Alıştırmalara](README.md) geri dön
