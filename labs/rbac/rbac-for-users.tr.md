# Kullanıcılar için RBAC

Kubernetes yetkilendirmeyi roller ve binding'lerle yönetir ama bir kimlik doğrulama sistemi yoktur. İstemcilerin (örneğin Kubectl kullanıcıları) güvenilir bir sistem tarafından kimlik doğrulanmasını bekler, sonra rol izinlerini uygulamak için kimlik doğrulanmış kimliği kullanır.

## Yeni bir son kullanıcı oluşturmak

Üretim Kubernetes sistemleri üçüncü taraf kimlik sağlayıcılarıyla entegre olur - AKS için Azure AD, OpenID Connect ve LDAP diğer seçeneklerdir. Bir dev küme için kullanıcıların kimlik doğrulayabileceği bir istemci sertifikası oluşturmak üzere Kubernetes kullanabilirsiniz.

Bunun adımları user-cert-generator uygulamasında paketlenmiştir:

- [01_service-account.yaml](specs/user-cert-generator/01_service-account.yaml)  - uygulama için ServiceAccount, clusterrolebinding'den önce oluşturulmalı
- [02_rbac.yaml](specs/user-cert-generator/02_rbac.yaml) - uygulamanın Kubernetes'ten bir sertifika isteyebilmesi için roller ve binding'ler
- [03_pod.yaml](specs/user-cert-generator/03_pod.yaml) - uygulama Pod'u

> ℹ Sertifikanın nasıl oluşturulduğuyla ilgileniyorsanız, hepsi bu [kabuk scriptinde](https://github.com/sixeyed/kiamol/blob/master/ch17/docker-images/user-cert-generator/start.sh)

📋 Bir istemci sertifikası oluşturmak için uygulamayı çalıştırın ve tamamlandıktan sonra logları kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/rbac/specs/user-cert-generator/

kubectl wait --for=condition=Ready pod user-cert-generator

kubectl logs user-cert-generator
```

</details><br />

Yeni kullanıcının sertifikası ve anahtarı Pod container'ının dosya sisteminde. Onları yerel makinenize kopyalayabilirsiniz:

```
kubectl cp user-cert-generator:/certs/user.key user.key
kubectl cp user-cert-generator:/certs/user.crt user.crt
```

Kubectl'in yeni kullanıcının sertifikasını kullanması için yeni bir context oluşturun:

```
# kullanıcıyı kimlik doğrulamak için sertifikayı Kubeconfig'e kaydedin:
kubectl config set-credentials labreader --client-key=./user.key --client-certificate=./user.crt --embed-certs=true

# yeni context için kümeyi mevcut context'le aynıya ayarlayın:
kubectl config set-context labreader --user=labreader --cluster $(kubectl config view --minify -o jsonpath='{.clusters[0].name}')

# yeni context'inizi kontrol edin:
kubectl config get-contexts
```

Yeni kullanıcıyı context'inizle doğrudan kullanabilirsiniz, kimlik doğrulanmış olduklarını ama hiç izinleri olmadığını göreceksiniz:

```
kubectl apply -f labs/rbac/specs/sleep.yaml --context labreader

kubectl get pods --as reader@courselabs.co
```


## Son kullanıcı ve grup izinleri vermek

Tıpkı Service Account'lar gibi, yeni istemci kullanıcıları sıfır izinle başlar.

İzinleri aynı şekilde, RoleBinding'ler ve ClusterRoleBinding'lerle uygularsınız. Binding'in öznesi ya kullanıcının adı ya da ait oldukları grup olabilir.

Farklı kimlik doğrulama sistemleri bunu farklı şekillerde temsil eder; kullandığımız sertifika kullanıcı adını ve grubu içerir:

```
openssl x509 -in user.crt -noout -subject

# OpenSSL kurulu değilse, görecekleriniz şuydu:
# subject=C = UK, ST = LONDON, L = London, O = courselabs, CN = reader@courselabs.co
```

- CN, Common Name'dir - Kubernetes'te bu kullanıcı adıdır
- O, Organization'dır - Kubernetes onu grup adı olarak kullanır

Bir grup izni oluşturabiliriz, böylece tüm courselabs kullanıcıları Pod listeleyebilir, Pod ayrıntılarını gösterebilir ve log yazdırabilir:

- [group/clusterrole-podviewer.yaml](specs/group/clusterrole-podviewer.yaml) - Pod ve log izinleriyle role
- [group/clusterrolebinding-podviewer-courselabs.yaml](specs/group/clusterrolebinding-podviewer-courselabs.yaml) - role'ü gruba bağlama

📋 Yeni grup kurallarını uygulayın ve reader kullanıcısının Pod ayrıntıları ve logları alabildiğini, ama Pod silemediğini ya da Secret'lerle çalışamadığını kontrol edin.

<details>
  <summary>Nasıl yapılır?</summary>

```
kubectl apply -f labs/rbac/specs/group

kubectl get pods --context labreader

kubectl get pods -n kube-system --context labreader
```

Yeni izinler ayrıca reader'ın Pod ayrıntıları almasına ve log yazdırmasına izin verir, ama hepsi bu:

```
kubectl describe pods -l app=sleep --context labreader

kubectl logs user-cert-generator --tail=3 --context labreader

kubectl delete pod user-cert-generator --context labreader

kubectl get secrets --context labreader
```

</details><br />

___

## Temizlik

```
kubectl delete pod,deploy,svc,serviceaccount,role,rolebinding,clusterrole,clusterrolebinding -A -l kubernetes.courselabs.co=rbac
```
