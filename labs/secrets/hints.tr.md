# Lab İpuçları

Bunun için iki yaygın yaklaşım var. Biri, her güncelleme için Secret'i güncellemek yerine eski nesneleri Kubernetes'te tutarak yapılandırma değişikliklerinizi korur.

Diğeri mevcut secret'i günceller ve Deployment değişikliğini tetiklemek için meta veri kullanır.

Deployment'lar yalnızca Pod spec'i değişirse bir Pod rollout'u tetikler.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
