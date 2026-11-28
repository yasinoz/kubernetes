# Lab Çözümü

## Etiketleri uygulayın

Bunu önce yapacağız, böylece Pod'lar zamanlandığında etiketler yerinde olur.

agent-1'e `verified` etiketini ekleyin:

```
# bu etiket alıştırmalardan zaten var olabilir
# bir hata görürseniz göz ardı edebilirsiniz
kubectl label node k3d-labs-affinity-agent-1 cis-compliance=verified
```

agent-0'a `in-progress` etiketini ekleyin:

```
kubectl label node k3d-labs-affinity-agent-0 cis-compliance=in-progress
```

Değerlerin doğru olduğundan emin olmak için etiketleri yazdırın:

```
kubectl get nodes -L cis-compliance -l cis-compliance
```

## Dağıtın

Çözümüm, Pod'ların yalnızca geçerli node'larda çalışmasını sağlamak için required kurallar ve doğrulanmış node'lara daha fazla Pod yerleştirmek için preferred kurallar kullanır:

- [whoami-compliance-preferred.yaml](././solution/whoami-compliance-preferred.yaml) 

```
kubectl apply -f labs\affinity\solution

kubectl get po -o wide -l app=whoami
```

> Pod'ların çoğunun doğrulanmış node agent-1'de, node'un maksimumu olan 5'e kadar zamanlandığını görmelisiniz. Geri kalanı agent 0'da olacak.

5-1 bölünme almayı garanti edemezsiniz çünkü kural yumuşak bir tercihtir - ve agent-1'de başka Pod'lar çalışıyor olabilir (benim kümemde DNS Pod'u agent-1'de çalışıyor, dolayısıyla 4-2 bölünme alıyorum).

> [Alıştırmalara](README.md) geri dön.
