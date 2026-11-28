# Lab İpuçları

Bu imajı optimize etmek için Go uzmanı olmanıza gerek yok. Mevcut Dockerfile, Alpine'in eski bir sürümüne dayanan daha eski bir Go SDK sürümü kullanıyor.

İmaj ayrıntılarını registry'de bulun, Dockerfile'ın ilk aşamasında bir değişiklikle en son SDK'yı ve en son işletim sistemini kullanabileceğinizi göreceksiniz.

İkinci aşama için - hiç taban işletim sistemi imajı olmayan Docker imajları build edebilirsiniz. Bunun için kullanabileceğiniz, gerçek bir imaj olmayan bir imaj adı kullanan özel bir `FROM` talimatı var.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
