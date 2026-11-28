# Lab Çözümü

Çözümüm burada:

- [deployment.yaml](solution/deployment.yaml)
- [service.yaml](solution/service.yaml)

Onu dağıtın, uygulama çalışacak:

```
kubectl apply -f labs/troubleshooting/solution
```

> http://localhost:8020 YA DA http://localhost:30020 adresine göz atın

## Deployment Sorun Giderme

Düzeltmeler:

1. Pod spec'indeki etiketler Deployment seçicisiyle eşleşecek şekilde düzenlendi.

2. Replika sayısı 1'e ayarlandı. 0 tamamen geçerlidir, bir uygulama kullanımda değilken işlem gücünü korumak isteyebilirsiniz, ama pek iyi bir varsayılan değil :)

3. Kaynak istekleri azaltıldı. Büyük sayılar geçerlidir, ama kümede gücü sağlayabilecek node yoksa Pod pending kalır.

4. İmaj adı düzeltildi. `ErrImagePull` size imaj adının yanlış olduğunu ya da Pod'unuzun özel bir imajı çekme izni olmadığını söyler.

5. Container komutundaki yazım hatası düzeltildi. `RunContainerError` size Kubernetes'in container'ı çalıştıramadığını söyler - hatayı, başarısızlığa bağlı olarak Pod loglarında ya da açıklamasında göreceksiniz.

6. readiness probe düzeltildi. Bir TCP soketinin dinlediğini kontrol edecek şekilde ayarlanmış, ama yanlış portu kullanıyor. `8020` Service portudur, container'daki uygulama `80` portunu kullanır.

7. liveness probe düzeltildi. Bir HTTP uç noktasını kontrol edecek şekilde ayarlanmış, ama /healthy mevcut değil - bir 404 yanıtı başarısız bir probe demektir.

## Service Sorun Giderme

Düzeltmeler:

1. NodePort Service'i için hedef port düzeltildi, 8020 geçerli değil.

2. Service seçicisi Pod spec'indeki etiketlerle eşleşecek şekilde düzenlendi. Endpoint yoksa, bu eşleşen Pod olmadığı anlamına gelir.

3. Service spec'indeki hedef port adı container spec'iyle eşleşecek şekilde düzeltildi. Port numaraları yerine adlar kullanmak daha esnektir, ama adlar eşleşmezse bir hata görmezsiniz - yalnızca boş bir endpoint listesi.
