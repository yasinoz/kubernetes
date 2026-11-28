# Lab Çözümü

Helm chart'ının sırayla çözülmesi gereken birden fazla katmanda sorunu var.

`labs/troubleshooting-3/specs/app-chart` klasöründe değişiklik yapıp onları aynı Helm komutuyla uygulayabilirsiniz:

```
helm upgrade --install broken-app labs/troubleshooting-3/specs/app-chart/ --create-namespace --namespace troubleshooting-3
```

## Aşama 1: Helm Şablon Sorunları

Chart, şablon problemleri nedeniyle başarıyla kurulmaz:

1. **Web Deployment seçici uyuşmazlığı**: 
   - Seçici: `app: {{ .Release.Name }}-frontend`
   - Pod etiketleri: `app: {{ .Release.Name }}-web`
   - **Düzeltme**: Seçiciyi pod etiketleriyle eşleşecek şekilde değiştirin

2. **Şablon sözdizimi yanlış**:
   - `ingress-nodeport.yaml` dosyasında yanlış boşluk var
   - `{{ - if ... }}` ve `{{ - end }}` tirenin önünde boşluk olmamalı

## Aşama 2: StatefulSet Sorunları (Helm kurulduktan sonra)

Yalnızca web Pod'ları çalışıyor.

```
kubectl -n troubleshooting-3 describe sts
```

1. **Volume mount ile claim template adı uyuşmazlığı**:
   - volumeMount adı: `db-storage`
   - volumeClaimTemplate adı: `postgres-data`
   - **Düzeltme**: Adları eşleştirin

## Aşama 3: Ingress Erişimi Sorunları (StatefulSet çalıştıktan sonra)

1. **Service uyuşmazlığı**:
   - Ingress `{{ .Release.Name }}-web-service`'e bağlanıyor
   - **Düzeltme**: `{{ .Release.Name }}-web-svc` olarak değiştirin

## Düzeltilmiş Chart'ı Uygulayın

Bozuk dağıtımı düzeltilmiş bir chart ile değiştirebilirsiniz:

```
helm uninstall broken-app -n troubleshooting-3

helm upgrade --install fixed-app labs/troubleshooting-3/solution/app-chart/ --create-namespace --namespace troubleshooting-3
```

## Her Şeyin Çalıştığını Doğrulayın

```bash
# Tüm kaynakları kontrol et
kubectl get pods,svc,ing,pvc -n troubleshooting-3

# Web uygulamasını ingress üzerinden test et
curl http://whoami.local:8000

# Helm dağıtımını doğrula
helm list -n troubleshooting-app
helm get values fixed-app -n troubleshooting-app
```
