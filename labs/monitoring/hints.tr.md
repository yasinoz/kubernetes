# Lab İpuçları

Yeni hedefler için yeni scrape job'ları eklemek üzere Prometheus ConfigMap'ini değiştirmeniz gerekecek. Pod'lar `kube-system` namespace'inde ve her birinin bir `app` etiketi var.

Prometheus yapılandırması basit değil, ama açılı parantezleri değiştirerek bunu başlangıç noktası olarak kullanabilirsiniz:

```
      - job_name: '<x>'
        kubernetes_sd_configs:
         - role: pod 
        relabel_configs:
         - source_labels: 
            - __meta_kubernetes_namespace
            - __meta_kubernetes_pod_labelpresent_app
            - __meta_kubernetes_pod_label_app
           action: keep
           regex: <ns>;true;<app>
```

Prometheus yapılandırma dosyasını değiştiğinde yeniden yüklemez, dolayısıyla bir Pod güncellemesini zorlamanız gerekecek.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
