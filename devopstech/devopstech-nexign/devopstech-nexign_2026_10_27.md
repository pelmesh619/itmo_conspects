## Лекция 9. Хранение данных в Kubernetes

В Kubernetes файловая система контейнера временная, и данные удаляются после пересоздания контейнера. Чтобы хранить файлы долговременно в Kubernetes нужно создать PersistentVolume (PV, с англ. постоянный том) - объект, описывающий конкретное хранилище и одновременно абстрагирующий его

Чтобы приложение получило постоянное хранилище, оно создаёт PersistentVolumeClaim (PVC, с англ. запрос на постоянный том), который указывает размер хранилища и другие его свойства. PersistentVolume можно создать:

* Статически - администратор указывает в манифесте создание PersistentVolume, а далее по PersistentVolumeClaim из манифеста Kubernetes подбирает подходящий PersistentVolume для узла

    Статический PV может быть описан так:

    ```yaml
    apiVersion: v1
    kind: PersistentVolume
    metadata:
      name: data-pv
    spec:
      capacity:
        storage: 5Gi
      accessModes: [ReadWriteOnce]
      persistentVolumeReclaimPolicy: Retain
      storageClassName: manual
      hostPath:
        path: /mnt/data
    ```

*   Динамически - по PersistentVolumeClaim менеджер (обычно это драйвер CSI, Container Storage Interface) создает том в хранилище и PersistentVolume

    Например, так:

    ```yaml
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: data
    spec:
      accessModes: [ReadWriteOnce]
      storageClassName: standard
      resources:
        requests:
          storage: 5Gi
    ---
    apiVersion: v1
    kind: Pod
    metadata:
      name: app
    spec:
      containers:
        - name: app
          image: nginx:1.28
          volumeMounts:
            - name: storage
              mountPath: /data
      volumes:
        - name: storage
          persistentVolumeClaim:
            claimName: data
    ```

    При запросе тома по PVC менеджер создает том и объект PV, контроллер связывает PV и PVC, том подключается к узлу, а kubelet через CSI-драйвер монтирует его и пробрасывает в контейнер


У PersistentVolumeClaim в описании есть `storageClassName`, описывающий класс хранилища. Это позволяет Kubernetes поддерживать несколько типов хранилища, в том числе локальное, сетевое, облачное и так далее. Kubernetes позволяет создавать свои объекты `StorageClass` в манифесте, где указаны методы создания и обращения к хранилищу. Например, так выглядит класс хранилища для локального хранения:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-path
provisioner: rancher.io/local-path
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

Здесь `reclaimPolicy` - это политика высвобождения тома (`Delete` - удалить после использования, `Retain` - сохранить), а `volumeBindingMode` - режим привязки тома к PVC

Полный список классов хранилища можно посмотреть командой `kubectl get storageclass`

Также у PVС есть режимы доступа:

* `ReadWriteOnce` - чтение и запись со многих подов одного узла
* `ReadOnlyMany` - только чтение со многих узлов
* `ReadWriteMany` - чтение и запись со многих узлов
* `ReadWriteOncePod` - чтение и запись только одним подом

Доступный режим доступа также зависит от класса хранилища, например, сетевые диски поддерживают только `ReadWriteOnce`
