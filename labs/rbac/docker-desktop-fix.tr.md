## Ön koşul - Docker Desktop kullanıyorsanız

- docker desktop düzeltmesi

```
# Docker Desktop for Mac'te:
kubectl patch clusterrolebinding docker-for-desktop-binding --type=json --patch $'[{"op":"replace", "path":"/subjects/0/name", "value":"system:serviceaccounts:kube-system"}]'

# YA DA Docker Desktop for Windows'ta - PowerShell:
kubectl patch clusterrolebinding docker-for-desktop-binding --type=json --patch '[{\"op\":\"replace\", \"path\":\"/subjects/0/name\", \"value\":\"system:serviceaccounts:kube-system\"}]'
```
