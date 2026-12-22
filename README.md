## Домашнее задание к занятию «Настройка приложений и управление доступом в Kubernetes»

### Задание 1: Работа с ConfigMaps

**Развернуть приложение (nginx + multitool), решить проблему конфигурации через ConfigMap и подключить веб-страницу.**

<img width="731" height="167" alt="image" src="https://github.com/user-attachments/assets/5d99c880-ccf8-4314-8acf-22c16e890cfb" />

Проверка в браузере:

<img width="702" height="612" alt="image" src="https://github.com/user-attachments/assets/77aaa31c-fb03-4cb6-80e1-4546c2f50adf" />

Файлы:

[configmap-web.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_2.3/configmap-web.yaml)

[deployment.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_2.3/deployment.yaml)

### Задание 2: Настройка HTTPS с Secrets

**Развернуть приложение с доступом по HTTPS, используя самоподписанный сертификат.**

Проверка:

<img width="920" height="410" alt="image" src="https://github.com/user-attachments/assets/bf592ee6-79cf-4c01-b0cd-7c749d512e25" />

<img width="807" height="610" alt="image" src="https://github.com/user-attachments/assets/ebc1f452-a84c-45de-8816-f29139c35978" />

Файлы:

[ingress-tls.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_2.3/ingress-tls.yaml)

[secret-tls.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_2.3/secret-tls.yaml)

[service.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_2.3/service.yaml)

### Задание 3: Настройка RBAC

**Создать пользователя с ограниченными правами (только просмотр логов и описания подов).**

Команды генерации сертификатов:

<img width="975" height="90" alt="image" src="https://github.com/user-attachments/assets/6e90baa5-5c3f-4c83-a404-0b656bcd2835" />

<img width="642" height="312" alt="image" src="https://github.com/user-attachments/assets/abcba284-0dfb-4b99-874c-cfcd1e0f0c5c" />

Проверка прав:

<img width="832" height="337" alt="image" src="https://github.com/user-attachments/assets/84e2e082-abba-42b4-aecd-28cc46e61464" />

<img width="1052" height="82" alt="image" src="https://github.com/user-attachments/assets/05e3c37f-3898-4511-8aa5-3639f80357fd" />

<img width="692" height="85" alt="image" src="https://github.com/user-attachments/assets/bf02d671-76c9-4bf3-a672-01eda09357bb" />

Файлы:

[role-pod-reader.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_2.3/role-pod-reader.yaml)

[rolebinding-developer.yaml](https://github.com/msiberian42/devops/blob/homework_kuber_2.3/rolebinding-developer.yaml)
