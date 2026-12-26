
# Домашнее задание к занятию «Kubernetes. Базовые объекты K8S»  - `Некрасов Александр`

### Цель задания
В тестовой среде для работы с Kubernetes, установленной в предыдущем ДЗ, необходимо развернуть Pod с приложением и подключиться к нему со своего локального компьютера.

### Задание 1. Создать Pod с именем hello-world
1. Создать манифест (yaml-конфигурацию) Pod.
2. Использовать image - gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
3. Подключиться локально к Pod с помощью kubectl port-forward и вывести значение (curl или в браузере).

### Задание 2. Создать Service и подключить его к Pod
1. Создать Pod с именем netology-web.
2. Использовать image — gcr.io/kubernetes-e2e-test-images/echoserver:2.2.
3. Создать Service с именем netology-svc и подключить к netology-web.
4. Подключиться локально к Service с помощью kubectl port-forward и вывести значение (curl или в браузере).

### Правила приёма работы
Домашняя работа оформляется в своем Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
Файл README.md должен содержать скриншоты вывода команд kubectl get pods, а также скриншот результата подключения.
Репозиторий должен содержать файлы манифестов и ссылки на них в файле README.md.
Правила приема работ







mkdir k8s-homework
cd k8s-homework

Манифест hello-world.yaml:

```
apiVersion: v1
kind: Pod
metadata:
  name: hello-world
spec:
  containers:
  - name: hello-world
    image: gcr.io/kubernetes-e2e-test-images/echoserver:2.2
    ports:
    - containerPort: 8080
```

kubectl apply -f hello-world.yaml
kubectl get pods

kubectl port-forward pod/hello-world 8080:8080

Манифест netology-web.yaml:
```
apiVersion: v1
kind: Pod
metadata:
  name: netology-web
  labels:
    app: netology-web
spec:
  containers:
  - name: netology-web
    image: gcr.io/kubernetes-e2e-test-images/echoserver:2.2
    ports:
    - containerPort: 8080
```

Манифест netology-svc.yaml:

```
apiVersion: v1
kind: Service
metadata:
  name: netology-svc
spec:
  selector:
    app: netology-web
  ports:
  - protocol: TCP
    port: 8080
    targetPort: 8080

```

kubectl apply -f netology-web.yaml
kubectl apply -f netology-svc.yaml
kubectl get pods
kubectl get svc
kubectl get endpoints netology-svc

kubectl port-forward --address 0.0.0.0 pod/hello-world 8081:8080


![Screenshot_1.png](img/Screenshot_1.png)

![Screenshot_2.png](img/Screenshot_2.png)

![Screenshot_3.png](img/Screenshot_3.png)
