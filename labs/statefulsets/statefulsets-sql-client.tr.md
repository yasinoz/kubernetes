# Kubernetes'te bir SQL İstemcisi Çalıştırmak

Veritabanlarını Kubernetes içinde çalıştırmak her zaman doğru seçim değildir, ama üretim-dışı ortamlar için harikadır.

Bu senaryoda veritabanınızın kümenin dışında erişilebilir olmasını istemeyebilirsiniz, dolayısıyla sorgu çalıştırmanız gerekirse [Adminer](https://www.adminer.org) dağıtabilirsiniz - bir Pod'da çalışan bir web uygulaması, böylece Postgres veritabanına dahili Service'i kullanarak bağlanabilir.

## Adminer SQL istemcisini dağıtmak

Adminer'ı dağıtın:

```
kubectl apply -f labs/statefulsets/specs/adminer

kubectl wait --for=condition=Ready pod -l app=adminer-web
```

> http://localhost:8020 YA DA http://localhost:30020 adresine göz atın ve giriş yapın:

* _System (açılır liste)_: **PostgreSQL**
* _Server (zaten doldurulmuş)_: **products-db-0.products-db.default.svc.cluster.local**
* _Username_: **postgres**
* _Password_: **w1dgetar!0**
* _Database_: **postgres**
* _Permanent login_: **işaretli**

![](../../img/adminer-login.png)


Artık Birincil Pod'daki veritabanına bağlısınız. Products tablosuna göz atıp veriyi görebilirsiniz:

- http://localhost:8020/?pgsql=products-db-0.products-db.default.svc.cluster.local&username=postgres&db=postgres&ns=public&select=products (LoadBalancer)

YA DA:

- http://localhost:30020/?pgsql=products-db-0.products-db.default.svc.cluster.local&username=postgres&db=postgres&ns=public&select=products (NodePort)

_Modify_ sütunundaki kalem ikonuna tıklayın ve bir satırda bir değişiklik yapın, bir ürünün adını düzenlemek gibi:


![](../../img/adminer-updated.png)

Şimdi sağ üstteki _Logout_'a tıklayın ve replika veritabanı sunucusuna tekrar giriş yapın. Bağlantı ayrıntılarının hepsi, Pod 1 için Service'i kullanan sunucu adı dışında aynı:

* _Server_: **products-db-1.products-db.default.svc.cluster.local**

Products tablosu için _select_'e tıklayın, birincil sunucuda yaptığınız değişikliğin ikincile çoğaltıldığını göreceksiniz. Burada bir satırı düzenlemeyi denerseniz bir hata mesajı alırsınız çünkü ikincil salt okunurdur.

## StatefulSet'leri güncellemek

StatefulSet'leri güncellemek art arda bir rollout kullanır, setteki son Pod'dan başlayıp ilkine doğru geriye giderek. Bu, ikincilllerin birincilden önce değiştirildiği anlamına gelir.

Pod spec'indeki bazı alanlar sabittir (volume claim şablonu gibi), dolayısıyla onları mevcut bir StatefulSet'te değiştiremezsiniz - onu kaldırıp yeniden oluşturmanız gerekir.

Diğer değişiklikler (container imajı, meta veri vb.) art arda Pod değiştirmeleriyle gerçekleştirilir:

- [statefulset-with-pvc-annotation.yaml](specs/products-db/update/statefulset-with-pvc-annotation.yaml) - Pod spec'ine bir annotation ekler

Güncellemeyi uygulayın ve rollout'un ters sırada gerçekleştiğini izleyin:

```
kubectl apply -f labs/statefulsets/specs/products-db/update

kubectl get po -l app=products-db --watch
```
>  products-db-1'in önce sonlandığını ve değiştirildiğini, sonra yeni products-db-1 çalışırken products-db-0'ı göreceksiniz.

```
# watch'tan çıkmak için Ctrl-C

kubectl get pvc -l app=products-db
```

> PVC'ler değişmez - yeni Pod'lar orijinal PVC'lere bağlanır ve veri korunur.

Art arda rollout daha çok zaman alır ama daha güvenlidir - rollout'ta bir problem olursa ikincil kullanılamaz olabilir ama birincil hâlâ kullanılabilir olacak.

Adminer web sitesine geri dönün ve SQL sorgunuzu yenileyin - yaptığınız değişiklikler hâlâ orada, çünkü yeni Pod'lar önceki Pod'ların oluşturduğu veritabanı dosyalarını yükler.

___

## Temizlik

```
kubectl delete svc,cm,secret,statefulset,deployment,pod -l kubernetes.courselabs.co=statefulsets
```

> [Alıştırmalara](README.md) geri dön.
