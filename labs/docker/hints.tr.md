# Lab İpuçları

Uygulamanın [Dockerfile'ı](./whoami/Dockerfile) uygulamayı başlatmak için `ENTRYPOINT` talimatını kullanır, dolayısıyla `docker run` komutuna geçirdiğiniz herhangi bir argüman container'a iletilir.

Dockerfile'da `EXPOSE` komutu Docker'a uygulamanın hangi portları dinlemeyi beklediğini söyler. Bu imaja meta veri olarak gömülüdür, uygulamanın gerçekten dinlediği portlara bağlı değildir.

Uygulama, container imajının beklediğinden farklı bir portu dinliyorsa, tüm portları yayınlamak istediğiniz şeyi yapmaz.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
