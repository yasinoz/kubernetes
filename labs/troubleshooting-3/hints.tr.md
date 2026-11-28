# Lab İpuçları

Bu lab, Helm şablonlama sorunlarını ileri düzey Kubernetes kaynak problemleriyle birleştirir. Önce Helm'i başarıyla kurdurarak başlayın, sonra uygulama sorunlarını ayıklayın.

## Helm Kurulumu Sorun Giderme

1. Hangi şablonların üretileceğini görmek için `helm install --dry-run --debug` kullanın

2. Şablon sözdizimi hataları ve tanımsız değişkenler için kontrol edin

3. Şablon değişkeni referanslarının values.yaml yapısıyla eşleştiğini doğrulayın

4. İlgili kaynaklar arasında tutarsız etiket seçicileri arayın

5. Şablonları kurmadan render etmek için `helm template <chart-path>` kullanın

## Helm Başarıyla Kurulduğunda...

## Web Uygulaması Sorun Giderme

1. Web deployment pod'larının başarıyla başlayıp başlamadığını kontrol edin

2. Ingress'in doğru Service adını bulup bulamadığını kontrol edin

## Veritabanı StatefulSet Sorun Giderme

1. StatefulSet'ler `serviceName` alanında eşleşen bir headless Service adı ister

2. volumeMount adlarının volumeClaimTemplate adlarıyla tam olarak eşleştiğini doğrulayın

## Ingress Erişimi Sorun Giderme

1. Ingress'in localhost erişimini engelleyen host kısıtlamaları olabilir

2. Ingress backend service adının gerçek Service'le eşleşip eşleşmediğini kontrol edin

4. Kümenizde bir Ingress controller'ın çalıştığını doğrulayın

Her düzeltme denemesinden sonra tüm kaynakları görmek için `kubectl get pods,svc,ing,pvc -n troubleshooting-app` kullanın.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
