# Lab İpuçları

Uygulamaları düzeltmek, çalışan nesnelerin durumunu kontrol edip neyin yanlış olduğunu görmek, sonra YAML'ı düzeltip yeniden dağıtmak sürecidir.

## Deployment Sorun Giderme

1. Spec geçerli değilse Kubectl'den kullanışlı bir hata alırsınız

2. Nesneler arasındaki ilişkiyi hatırlayın - Pod'lar, ReplicaSet'ler ve Deployment'lar için `get` ve `describe` ile araştırmanız gerekecek.

## Service Sorun Giderme

1. Spec geçerli değilse Kubectl'den kullanışlı bir hata alırsınız

2. Service'ler, Pod'lar ve container portları arasındaki ilişki araştırmanız gereken şeydir.

3. Port forward, uygulama Pod'unu doğrudan kontrol etmenin kullanışlı bir yoludur.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
