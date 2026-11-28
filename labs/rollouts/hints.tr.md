# Lab İpuçları

Helm chart'ı iki Deployment nesnesi ve bir Service oluşturur. Deployment'lar mavi ve yeşil sürüm için farklı Pod etiketleri kullanır, ama Service seçicisinde bunları kullanmıyor...

`activeSlot` değişkeni values dosyasında zaten tanımlı, dolayısıyla güncellenmiş template'inizde kullanacağınız o.

Otomatik geri almalara geçtiğinizde, Helm'in bunu tanımlamanın farklı bir yolu var. Başarıyla tamamlanması gereken bir güncelleme belirtmek istiyorsunuz, yoksa tüm değişiklikler geri alınacak. Ve bunun bir zaman sınırına da ihtiyacı var, çünkü yeni v3 Pod'ları oluşturulacak ama asla hazır olmayacak.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
