# Lab Çözümü

Çözümüm Nginx'in çalışması için yeni bir namespace oluşturur ve Pi web uygulamasını proxy'lemek için Nginx yapılandırmasında bir FQDN kullanır - ve doğru portu belirtir:

- [solution/01-namespace.yaml](solution/01-namespace.yaml) - `front-end` namespace'i
- [nginx-configMap.yaml](solution/nginx-configMap.yaml) - `proxy_pass` ayarı olarak `http://pi-web-np.pi.svc.cluster.local:8030` kullanan yapılandırma

Önce namespace'i dağıtın:

```
kubectl apply -f labs/namespaces/solution/01-namespace.yaml
```

Sonra orijinal proxy kurulumunu:

```
kubectl apply -n front-end -f labs/namespaces/specs/reverse-proxy
```

> http://localhost:30040 adresine göz atın - tarayıcınızdan bir hata alacaksınız

Logları kontrol edin, "upstream" sunucu bulunamazsa proxy'nin çalışmayacağını göreceksiniz:

```
kubectl  logs -n front-end -l app=pi-proxy
```

> _nginx: [emerg] host not found in upstream "pi-web-internal" in /etc/nginx/nginx.conf:28_ göreceksiniz

ConfigMap'i doğru FQDN ile, mevcut `pi` namespace'indeki uygulamayı kullanarak güncelleyin, sonra yapılandırma değişikliğini almak için yeni Pod'ları rollout etmeniz gerekecek:

```
kubectl apply -f labs/namespaces/solution/nginx-configMap.yaml

kubectl rollout restart -n front-end deploy/pi-proxy
```

> http://localhost:30040/pi?dp=40000 adresine göz atın - artık proxy içeriği Pi uygulamasından yüklüyor; yanıt birkaç saniye sürecek

Önbelleğin kullanıldığını doğrulayın:

```
kubectl exec -n front-end deploy/pi-proxy -- ls /tmp
```

> Web uygulamasını yenileyin, yanıtınız anında olacak

> [Alıştırmalara](README.md) geri dön.
