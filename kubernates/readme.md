# Spring Boot + MySQL on Minikube

This project demonstrates running a Spring Boot application with MySQL using Kubernetes on Minikube.

---

## Steps to Run Locally on Minikube

1. **Start Minikube**

```powershell
minikube start
```

2. **Switch Docker environment to Minikube**

```powershell
& minikube -p minikube docker-env | Invoke-Expression
```

3. **Build Docker image inside Minikube**

```powershell
docker build -t springboot-app:latest .
```
##### Note: Check app.properties and YML files please
4. **Verify image exists in Minikube**

```powershell
docker images | findstr springboot-app
```

5. **Apply Kubernetes deployment and service**

```powershell
kubectl delete -f kubernates/springboot-deployment.yml
```
```
kubectl apply -f kubernates/springboot-deployment.yml
kubectl apply -f kubernates/mysql-deployment.yml
```

6. **Check pod status**

```powershell
kubectl get pods
```

Ensure MySQL and Spring Boot pods are running.

7. **Access the Spring Boot service**

```powershell
minikube service springboot-app --url
```

Open the printed URL in your browser.

---

## Notes

* If `ImagePullBackOff` or `ErrImageNeverPull` occurs, make sure the Docker image is built inside Minikube and `imagePullPolicy: Never` is set in the deployment YAML.
* The readiness and liveness probes are configured on `/actuator/health` endpoint of the Spring Boot application.
* Environment variables for database connection are set in the deployment YAML.
