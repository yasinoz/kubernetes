# Lab Çözümü

Çözümüm iki özel kaynak kullanır:

- [todo-list-queue.yaml](./solution/todo-list-queue.yaml) - Service adı olacak `todo-list-queue` adıyla bir NatsCluster nesnesi

- [todo-list-db.yaml](./solution/todo-list-db.yaml) - parola Secret'i ve beklenen `todo-db` adıyla MysqlCluster

Kaynakları oluşturun:

```
kubectl apply -f labs/operators/solution
```

Mesaj kuyruğunun oluşturulduğunu kontrol edin:

```
kubectl get po,svc -l app=nats
```

Mesaj işleyicisi bir backoff durumundaysa onu yeniden başlatmanız gerekebilir:

```
kubectl rollout restart deploy todo-save-handler

kubectl logs -l app=todo-list,component=save-handler
```

Veritabanının oluşturulduğunu kontrol edin:

```
kubectl get po,svc -l app.kubernetes.io/instance=todo-db
```

> Uygulamayı http://localhost:30028 adresinde deneyin

- Yeni bir öğe ekleyin
- Listeyi yenileyin
