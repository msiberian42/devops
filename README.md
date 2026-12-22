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





