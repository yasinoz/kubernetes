# Lab Çözümü

Bir nesne için etiketleri görmenin en kolay yolu `get` komutunun `show-labels` seçeneğidir:

```
kubectl get nodes --show-labels
```

Belirli etiket değerlerini görmek için etiketleri sütun olarak yazdırabilirsiniz - bu, tabloya CPU mimarisini ve işletim sistemini ekler:

```
kubectl get nodes --label-columns kubernetes.io/arch,kubernetes.io/os
```

Alternatif olarak meta verideki labels alanını JSONPath kullanarak sorgulayabilirsiniz:

```
kubectl get node <node-name> -o jsonpath='{.metadata.labels}'
```

Ya da belirli değerleri bir Go template ile sorgulayabilirsiniz:

```
# Bash/pwsh ile:
kubectl get node <node-name> -o go-template='{{index .metadata.labels "kubernetes.io/arch"}}'

# YA DA Windows PowerShell ile (etiket anahtarındaki eğik çizgiyi sevmez):
kubectl get node <node-name> -o go-template='{{index .metadata.labels `"kubernetes.io/arch`"}}'
```

> [Alıştırmalara](README.md) geri dön.
