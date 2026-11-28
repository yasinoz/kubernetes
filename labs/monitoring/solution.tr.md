# Lab Çözümü

Çözümüm iki yeni scrape config kullanır, biri cAdvisor için biri kube-state-metrics için:

- [solution/prometheus-config.yaml](./solution/prometheus-config.yaml)

Değişikliği dağıtın:

```
kubectl apply -f ./labs/monitoring/solution/prometheus-config.yaml
```

Yeni yapılandırmayı yüklemek için bir rollout tetikleyin:

```
kubectl -n monitoring rollout restart deploy/prometheus
```

> Prometheus hedef yapılandırmasına göz atın, yeni hedeflerin ayakta olduğunu kontrol edin:

![](../../img/monitoring-lab-targets.png)

Sonra yeni dashboard'u Grafana'ya yükleyin:

![](../../img/monitoring-lab-dashboard.png)

> [Alıştırmalara](README.md) geri dön
