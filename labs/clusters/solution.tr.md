# Lab Çözümü

Önce Pod'ların nerede çalıştığına bakın:

```
kubectl get po -l app=whoami -o wide
```

Şimdi agent-1 node'unu zamanlanamaz (unschedulable) olarak işaretlemek için `cordon` komutunu kullanın, böylece ona yeni Pod atanmaz:

```
kubectl cordon k3d-lab-clusters-agent-1
```

DaemonSet'ler tarafından yönetilen Pod'ları göz ardı etmek için bayrağı kullanarak tüm Pod'ları kaldırmak üzere node'u boşaltın (drain) (yoksa o Pod'lar kaldırılmazdı):

```
kubectl drain k3d-lab-clusters-agent-1 --ignore-daemonsets --delete-emptydir-data
```

Pod listesini şimdi kontrol edin, agent-1 Pod'larının sonlandırıldığını ve yedeklerin oluşturulduğunu göreceksiniz; node listesini kontrol edin, cordon'lanan node'un durumunu göreceksiniz:

```
kubectl get po -l app=whoami -o wide

kubectl get nodes -o wide
```

Sunucudaki iş bittiğinde, tekrar zamanlamaya uygun hale getirilebilir:

```
kubectl uncordon k3d-lab-clusters-agent-1
```

Bir node'u tekrar çevrimiçi hale getirmek Pod'ların yeniden dağıtılmasına neden olmaz - agent-1 tekrar mevcut ama yeni Pod'lar zamanlansın diye rollout'u yeniden başlatmadıkça hiç whoami Pod'u çalıştırmayacak:

```
kubectl rollout restart deploy whoami 

kubectl get po -l app=whoami -o wide
```
