# Çözüm

Uygulamanın çalışmasını engelleyen birkaç sorun var:

## Sorun 1: Eksik Namespace

`troubleshooting-2` namespace'i mevcut değil. Önce onu oluşturun:

```
kubectl create ns troubleshooting-2
```

## Sorun 2: Secret Veri Biçimi

Secret, `data` alanında düz metin değerler kullanıyor, ama Kubernetes base64 kodlanmış değerler bekler. Secret, düz metin için `stringData` kullanmalı ya da değerleri base64'te kodlamalı.

## Sorun 3: Var Olmayan StorageClass

Spec'ler artık dağıtılıyor ama Pod Pending durumunda kalıyor:

```
kubectl describe po -n troubleshooting-2
```

PVC, kümede var olmayacak bir `fast-ssd` StorageClass'ı belirtiyor. PVC bağlanamadığı için Pod Pending kalacak.

Ya varsayılanı kullanmak için storageClassName'i kaldırın ya da kümenizde mevcut bir StorageClass belirtin. Ama bir PVC için storage class'ı güncelleyemezsiniz, dolayısıyla önce onu silmeniz gerekecek:

```
kubectl delete pvc --all -n troubleshooting-2
```

## Sorun 4: Yanlış Namespace'teki ConfigMap

Şimdi Pod ContainerCreating durumunda takılı:

```
kubectl describe po -n troubleshooting-2
```

ConfigMap default namespace'te oluşturulmuş ama Pod onu `troubleshooting-2`'de bekliyor. ConfigMap spec'inde namespace'i ayarlayın ya da onu `-n` bayrağıyla dağıtın.

## Sorun 5: Deployment Yanlış Mount Kullanıyor

Pod artık çalışıyor ama sürekli çöküyor. Loglar pek yardımcı değil:

```
kubectl -n troubleshooting-2 logs deploy/troubleshooting-app
```

Container, nginx ikilisini bulamadığı için çıkıyor. Deployment, PVC volume'unu `/usr/sbin`'e mount ediyor. Bu, ikilileri içeren klasörü boş bir klasörle değiştiriyor.

## Çalışan Çözüm

Düzeltilmiş spec'ler solution klasöründe:

```
kubectl apply -f labs/troubleshooting-2/solution/
```

Artık http://localhost:8040 ya da http://localhost:30040 adresine göz atıp uygulamanın doğru çalıştığını görebilirsiniz.
