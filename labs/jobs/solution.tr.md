# Lab Çözümü

## Temizlik CronJob'unu askıya almak

`kubectl apply` kullanmayacaksanız bu biraz araştırma gerektirir. Onun yerine çalıştırılacak komut:

```
kubectl edit cronjob job-cleanup
```

Bu, YAML spec'ini editörünüzde açar - CronJob'un `spec`'inde `suspend` alanını bulacaksınız. Yalnızca değeri `false`'tan `true`'ya değiştirin, dosyayı kaydedin ve editörden çıkın.

Kubectl, editör kapandığında değişikliği uygular:

```
kubectl get cronjob
```

> Artık CronJob askıya alındı, dolayısıyla spec hâlâ orada ama daha fazla Job oluşturmayacak.

## Bir CronJob'dan Job oluşturmak

Bu basittir ama `kubectl create`'i nadiren kullanırsınız ve ne yapabileceğini unutabilirsiniz:

```
kubectl create job --help
```

Size ihtiyacınız olan tam sözdizimini gösterir. Bu lab için:

```
kubectl create job db-backup-job --from=cronjob/db-backup

kubectl get jobs -l app=db-backup

kubectl logs -l app=db-backup
```

Lab etiketini eklemek temizliğe yardım edecek:

```
kubectl label job db-backup-job kubernetes.courselabs.co=jobs
```

> [Alıştırmalara](README.md) geri dön
