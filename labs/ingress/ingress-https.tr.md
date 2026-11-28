# HTTPS için Ingress

Ingress'i SSL sonlandırması için kullanabilir, HTTPS sertifikalarınızı Kubernetes Secret'leri olarak saklayabilirsiniz.

Ingress controller'ı trafiği şifrelemek için sertifikayı uygulamayla ilgilenir ve ayrıca HTTP isteklerini HTTPS'e yönlendirebilir.

##  HTTPS erişimi için bir TLS sertifikası oluşturmak

Ingress controller'ları tüm uygulamalarınız için tek giriş noktasıdır. Önbellekleme ve HTTPS gibi konuları merkezileştirmek için harikadırlar.

Controller TLS sertifikalarını genel uç noktaya uygular ve içeride uygulamalar düz HTTP üzerinde çalışır.

Ingress spec'i HTTPS'i destekler ve Nginx ingress controller'ı zaten bir TLS sertifikasıyla çalışıyor:

> https://whoami.local:8040 ya da https://whoami.local:30040 adresine göz atın

Bir hata göreceksiniz çünkü bu kendinden imzalı (self-signed) bir sertifika, ki bu güvenilir olmadığı anlamına gelir. Sertifika ayrıntılarını tarayıcınızda kontrol edebilirsiniz ve şöyle bir şey göreceksiniz:

![](../../img/ingress-controller-cert.png)

Ingress kurallarında kendi sertifikalarınızı uygulayabilirsiniz. Host alanlarınıza özgü bir TLS sertifikasını çevrimiçi bir sağlayıcıdan satın alabilirsiniz, ama biz kendimizinkini üreteceğiz:

- [cert-generator.yaml](specs/tls/cert-generator.yaml) - alanlarımız için bir TLS sertifikası oluşturmak üzere bir araç kullanır

Sertifikaları üretin:

```
kubectl apply -f labs/ingress/specs/tls

kubectl wait --for=condition=Ready pod tls-cert-generator

kubectl logs tls-cert-generator
```

(Pod bazı OpenSSH komutları çalıştırır - nasıl yapıldığını görmek isterseniz işte
[script](https://github.com/sixeyed/kiamol/blob/master/ch15/docker-images/cert-generator/start.sh)).

Şimdi sertifika dosyalarını Pod'dan yerel makinenize kopyalayabilirsiniz:

```
kubectl cp tls-cert-generator:/certs/server-cert.pem tls.crt

kubectl cp tls-cert-generator:/certs/server-key.pem tls.key
```

Ve onları bir Secret oluşturmak için kullanın. Kubernetes TLS sertifikalarını özel bir Secret tipi olarak destekler ve sertifika dosyasını ve anahtarını `create secret` komutuna geçirirsiniz:

```
kubectl create secret tls https-local --key=tls.key --cert=tls.crt

kubectl label secret https-local kubernetes.courselabs.co=ingress

kubectl describe secret https-local
```

Artık yerel uygulama alanlarımız için kullanılabilecek bir TLS sertifikasına sahip bir Secret'imiz var.

<details>
  <summary>ℹ Sertifikalarınızı almak için elle bir süreciniz varsa yapacağınız şey bir TLS Secret'i oluşturmaktır. </summary>

İdeal olarak sertifikalarınızın süresi asla dolmasın diye bunun yerine otomatik bir süreç kullanmalısınız - Kubernetes'te bunu [cert-manager](https://cert-manager.io) ile yaparsınız.

</details><br />

___

## Uygulamaları HTTPS üzerinden açmak

HTTPS'i ingress ile uygulamak gerçekten kolaydır - yalnızca TLS sertifikasını içeren Secret'in adını Ingress spec'ine eklersiniz:

- [pi-https.yaml](specs/tls/ingress/pi-https.yaml) - Pi uygulaması için TLS Secret'ini kullanır; klasör diğer Ingress nesneleri için aynı güncellemeleri içerir

TLS desteği ekleyin:

```
kubectl apply -f labs/ingress/specs/tls/ingress

kubectl get ingress
```

> Temel Ingress görünümü TLS kurulumunu göstermez, onu görmek için `describe` etmeniz gerekir

Artık sitelere HTTPS uç noktasında göz atabilirsiniz:

- https://pi.local:8040
- https://whoami.local:8040

> Hâlâ bir tarayıcı uyarısı alacaksınız, ama bu gerçek bir otoriteden güvenilir bir sertifika olsaydı almazdınız

Ingress ayrıca HTTP isteklerini HTTP'ye yönlendirir **ama yalnızca varsayılan port 443'ü kullanır**:

```
curl -v http://pi.local:8040/
```

> HTTPS için standart olmayan bir port kullanıyoruz, dolayısıyla yönlendirme çalışmayacak. Gerçek bir kümede Ingress controller'ı için Service 80 ve 443 portlarını dinlerdi.

___

## Temizlik

```
kubectl delete all,secret,ingress,ns -l kubernetes.courselabs.co=ingress
```
