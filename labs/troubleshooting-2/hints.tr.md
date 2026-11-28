# İpuçları

Uygulama `troubleshooting-app` adlı bir namespace'e dağıtılmalı.

Önce namespace'in var olup olmadığını ve kaynakların dağıtılıp dağıtılmadığını kontrol edin:

- `kubectl get ns`
- `kubectl get all -n troubleshooting-app`

Çöken ya da başlamayan Pod'ları arayın. Pod loglarını ve açıklamalarını kontrol edin:

- `kubectl describe pod -n troubleshooting-app <pod-name>`
- `kubectl logs -n troubleshooting-app <pod-name>`

Uygulama modellemesiyle ilgili yaygın sorunlar:

1. **ConfigMap/Secret mount etme**: ConfigMap ya da Secret'in aynı namespace'te var olup olmadığını kontrol edin
2. **Volume mount etme**: PersistentVolumeClaim'in bağlı (bound) ve erişilebilir olduğunu doğrulayın
3. **Namespace izolasyonu**: Kaynakların birbirine referans verebilmesi için aynı namespace'te olması gerekir
4. **İzinler**: Bazı volume tipleri belirli izinler ya da security context'ler ister

Kaynakları tek tek kontrol edin:

- `kubectl get cm -n troubleshooting-app`
- `kubectl get secret -n troubleshooting-app`
- `kubectl get pvc -n troubleshooting-app`
- `kubectl get pv`

> Hâlâ takılı mısınız? [Çözümü](solution.md) inceleyin
