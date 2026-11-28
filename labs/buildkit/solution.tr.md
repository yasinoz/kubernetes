# Lab Çözümü

BuildKit CLI Pod'unda bir kabuk oturumuna bağlanın (zaten bağlı değilseniz):

```
kubectl exec -it buildkit-cli -- sh
```

Build sürümü için bir ortam değişkeni ayarlayın:

```
export BUILD_VERSION=0.1.0
```

Etiketi, `output` parametresindeki `name` alanına, imaj adından iki nokta üst üste ile ayırarak ekleyin:

```
cd ~

buildctl --addr tcp://buildkitd:1234 build --frontend=dockerfile.v0 --local context=. --local dockerfile=. --output type=image,name=${REGISTRY}/${REPOSITORY}/simple:${BUILD_VERSION},push=true
```

Artık sürüm numarasını güncelleyip aynı komutu tekrarlayabilirsiniz:

```
export BUILD_VERSION=0.2.0

buildctl --addr tcp://buildkitd:1234 build --frontend=dockerfile.v0 --local context=. --local dockerfile=. --output type=image,name=${REGISTRY}/${REPOSITORY}/simple:${BUILD_VERSION},push=true
```

Yeni imajların push edildiğini doğrulamak için Docker Hub'daki (ya da kendi registry'nizdeki) etiketlerinizi kontrol edin.
