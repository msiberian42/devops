## Домашнее задание к занятию «Запуск приложений в K8S»

### Задание 1. Создать Deployment и обеспечить доступ к репликам приложения из другого Pod

**1. Создать Deployment приложения, состоящего из двух контейнеров — nginx и multitool. Решить возникшую ошибку.**

Ошибка связана с тем, что multitool пытался занять порт 80, который уже занял nginx. Выделяем ему отдельный порт:

<img width="582" height="300" alt="image" src="https://github.com/user-attachments/assets/d7542738-72c6-4074-849b-4442ff911d8c" />

Результат:

<img width="640" height="135" alt="image" src="https://github.com/user-attachments/assets/c1f7088f-6d6c-4b87-be21-03da16436a10" />

<img width="1577" height="277" alt="image" src="https://github.com/user-attachments/assets/156f4cf8-7dde-4e90-bbff-0f8e6e382014" />

**2. После запуска увеличить количество реплик работающего приложения до 2.**

<img width="892" height="280" alt="image" src="https://github.com/user-attachments/assets/ad0b42b3-b020-4357-9d4d-628f9b3c299b" />

<img width="1582" height="367" alt="image" src="https://github.com/user-attachments/assets/610bfc76-3fc0-4786-9ab0-3fd00538e154" />

**4. Создать Service, который обеспечит доступ до реплик приложений из п.1.**

<img width="825" height="187" alt="image" src="https://github.com/user-attachments/assets/e537e20f-f513-411b-8215-fac9fbe79184" />

<img width="1527" height="277" alt="image" src="https://github.com/user-attachments/assets/9c6be50f-2004-48c9-91dc-eca94bebe421" />

**5. Создать отдельный Pod с приложением multitool и убедиться с помощью curl, что из пода есть доступ до приложений из п.1.**

<img width="876" height="422" alt="image" src="https://github.com/user-attachments/assets/d0ef0073-a169-46cd-b0df-c3c479f761a2" />

Файлы из задания 1:

[deployment.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_1.3/taks_1/deployment.yaml)

[multitool-pod.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_1.3/taks_1/multitool-pod.yaml)

[service.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_1.3/taks_1/service.yaml)

### Задание 2. Создать Deployment и обеспечить старт основного контейнера при выполнении условий

**1. Создать Deployment приложения nginx и обеспечить старт контейнера только после того, как будет запущен сервис этого приложения.**
**2. Убедиться, что nginx не стартует. В качестве Init-контейнера взять busybox.**

<img width="642" height="137" alt="image" src="https://github.com/user-attachments/assets/2b0d704b-9cd1-432d-8a06-dd6edf72628b" />

**3. Создать и запустить Service. Убедиться, что Init запустился.**

<img width="776" height="280" alt="image" src="https://github.com/user-attachments/assets/1399fda2-1468-406e-8a51-3b8088f6e395" />

Файлы из задания 2:

[deployment-init.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_1.3/task_2/deployment-init.yaml)

[service-init.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_1.3/task_2/service-init.yaml)
