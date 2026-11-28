# Lab İpuçları

Uygulama loglarını kontrol edin, problemi doğrulayacaklar:

```
kubectl logs -l app=todo-list,component=save-handler
```

Mesaj işleyicisinin kuyruğa bağlanamadığını gösterir:

```
Connecting to message queue url: nats://todo-list-queue:4222
Unhandled exception. NATS.Client.NATSNoServersException: Unable to connect to a server.
```

Ve: 

```
kubectl logs -l app=todo-list,component=web --tail 100
```

Web sitesinin veritabanına bağlanamadığını gösterir:

```
---> MySql.Data.MySqlClient.MySqlException (0x80004005): Unable to connect to any of the specified MySQL hosts
```

Mesaj kuyruğu ve veritabanı için beklenen alan adlarını bulmak üzere uygulamanın yapılandırma nesnelerini kontrol edin.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
