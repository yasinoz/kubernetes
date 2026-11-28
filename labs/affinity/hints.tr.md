# Lab İpuçları

Affinity kurallarının sözdizimi, özellikle birden fazla kural uygulamak istediğinizde zordur. Node affinity için:

-  aynı match ifadesinde birden fazla cümleyle AND koşulları ifade edebilirsiniz

- tercih sözdizimi Pod affinity'den farklıdır - [affinity API spec'ini](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#affinity-v1-core) kontrol edin

Bir şeyleri yapma sırası da önemlidir - genellikle dağıtmadan önce tüm node'larınızın doğru etiketlenmesini istersiniz, böylece zamanlayıcının ihtiyaç duyduğu tüm bilgi olur.

Ve son olarak, tercihler zamanlayıcının bir yargıda bulunabileceği anlamına gelir, dolayısıyla tam sonuçları (agent node'larında 5-1 dağılım) elde edemeyebilirsiniz.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
