## Домашнее задание к занятию «Хранение в K8s»

### Задание 1. Volume: обмен данными между контейнерами в поде

Описание пода с контейнерами:

<img width="1117" height="500" alt="image" src="https://github.com/user-attachments/assets/c28b49d8-9705-4d75-b13c-c7ed567bce01" />

<img width="956" height="590" alt="image" src="https://github.com/user-attachments/assets/43f09bc1-3b34-472c-b2a1-964d24ecfc34" />

<img width="892" height="587" alt="image" src="https://github.com/user-attachments/assets/47d24ad1-60a4-4e2a-a2e5-366032371e45" />

<img width="930" height="496" alt="image" src="https://github.com/user-attachments/assets/64ee7c2d-370b-49df-bef6-58d37d098eff" />

Вывод команды чтения файла:

<img width="1012" height="407" alt="image" src="https://github.com/user-attachments/assets/797d0dfc-28f6-41cd-9303-934930c06dc3" />


[Файл containers-data-exchange.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_1.5/containers-data-exchange.yaml)

### Задание 2. PV, PVC

**1. Создать Deployment приложения, состоящего из контейнеров busybox и multitool, использующего созданный ранее PVC**

**2. Создать PV и PVC для подключения папки на локальной ноде, которая будет использована в поде.**

<img width="1030" height="330" alt="image" src="https://github.com/user-attachments/assets/69579eff-55be-45e7-8f25-47cb90ebb0a8" />

**3. Продемонстрировать, что контейнер multitool может читать данные из файла в смонтированной директории, в который busybox записывает данные каждые 5 секунд.**

<img width="1055" height="277" alt="image" src="https://github.com/user-attachments/assets/d59fc8ca-4b4a-4a9b-9203-ca7b835df320" />

**4. Удалить Deployment и PVC. Продемонстрировать, что после этого произошло с PV. Пояснить, почему. (Используйте команду kubectl describe pv).**

<img width="796" height="132" alt="image" src="https://github.com/user-attachments/assets/f6666166-4c56-400d-a1d5-aa3f389680eb" />

<img width="620" height="72" alt="image" src="https://github.com/user-attachments/assets/6f270359-a842-43de-b03c-9ed57466544d" />

<img width="707" height="50" alt="image" src="https://github.com/user-attachments/assets/171bec8a-d268-4f42-9406-b26e06bc4d95" />

<img width="1376" height="97" alt="image" src="https://github.com/user-attachments/assets/1258295c-a08e-4446-a39a-7fed2bae1ca2" />

<img width="732" height="456" alt="image" src="https://github.com/user-attachments/assets/9d48a1c0-e182-47fd-b04c-c1dcf5ce9ae6" />

После удаления Deployment сначала был удалён Pod, который использовал PVC. Затем был удалён сам PVC. Поскольку PersistentVolume настроен с политикой удаления Retain, Kubernetes не удаляет PV автоматически и не освобождает его для повторного использования. Вместо этого PV переходит в состояние Released. Это означает, что PVC, к которому ранее был привязан PV, уже удалён, но том всё ещё содержит информацию о предыдущей привязке и требует ручного вмешательства администратора для повторного использования.

**5. Продемонстрировать, что файл сохранился на локальном диске ноды. Удалить PV. Продемонстрировать, что произошло с файлом после удаления PV. Пояснить, почему.**

<img width="622" height="270" alt="image" src="https://github.com/user-attachments/assets/057f515f-a3c3-4d2f-9698-d4e46550445e" />

<img width="682" height="106" alt="image" src="https://github.com/user-attachments/assets/7a84de3a-f54f-495a-8077-c9ec8f41f0f0" />

<img width="640" height="165" alt="image" src="https://github.com/user-attachments/assets/06efa7fe-d05c-4e96-9dce-b43ea1462bd2" />

После удаления PersistentVolume файл data.txt остался в директории /mnt/k8s-pv/data-exchange. PV является Kubernetes-ресурсом, который описывает и предоставляет доступ к физическому хранилищу, но не управляет удалением файлов внутри локальной файловой системы.

В нашем случае используется local PersistentVolume с политикой Retain. При удалении PV Kubernetes удаляет только объект из кластера. Физическая директория и находящиеся в ней файлы не удаляются автоматически. Для удаления данных необходимо вручную удалить файлы с диска.

[Файл pv-pvc.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_1.5/pv-pvc.yaml)

### Задание 3. StorageClass

**1. Создать Deployment приложения, состоящего из контейнеров busybox и multitool, использующего созданный ранее PVC.**

**2. Создать SC и PVC для подключения папки на локальной ноде, которая будет использована в поде.**

<img width="1096" height="177" alt="image" src="https://github.com/user-attachments/assets/48ed8d3b-43aa-432c-b7b1-98280586b440" />

<img width="1251" height="247" alt="image" src="https://github.com/user-attachments/assets/ca118e43-1ad0-4e9b-9f77-acb3c528cf83" />

<img width="737" height="405" alt="image" src="https://github.com/user-attachments/assets/96c674ba-12f1-49dd-b21d-affd573345f1" />

<img width="895" height="377" alt="image" src="https://github.com/user-attachments/assets/6b02b554-28c0-4055-aaff-4a4b98f59d4f" />

**3. Продемонстрировать, что контейнер multitool может читать данные из файла в смонтированной директории, в который busybox записывает данные каждые 5 секунд.**

<img width="1032" height="160" alt="image" src="https://github.com/user-attachments/assets/c38b9eed-628f-4b08-a273-7ff54815ccb3" />

[Файл sc.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_1.5/sc.yaml)
