# 🚀 Kubernetes Blue-Green Deployment

## 📌 Project Overview

This project demonstrates the implementation of a **Blue-Green Deployment strategy in Kubernetes**. It ensures zero downtime deployment by maintaining two identical environments:

* 🔵 **Blue Deployment** → Current live version
* 🟢 **Green Deployment** → New version for testing

Traffic is switched between environments using a Kubernetes Service.

---

## 🧠 What is Blue-Green Deployment?

Blue-Green Deployment is a release strategy where:

* Two environments run simultaneously
* One serves live traffic (Blue)
* The other is used for testing (Green)
* Traffic is switched instantly after validation

---

## 🛠️ Technologies Used

* Kubernetes
* kubectl
* Docker Images (nginx, httpd)

---

## 📁 Project Structure

```
.
├── blue.yaml
├── green.yaml
├── service.yaml
└── README.md
```

---

## 🔵 Step 1: Create Blue Deployment

* Deploy nginx application
* Label: `version=blue`

---

## 🟢 Step 2: Create Green Deployment

* Deploy httpd application
* Label: `version=green`

---

## 🌐 Step 3: Create Service

* Service initially points to Blue deployment
* Uses label selector:

  ```yaml
  version: blue
  ```

---

## 🚀 Step 4: Deploy Resources

```bash
kubectl apply -f blue.yaml
kubectl apply -f green.yaml
kubectl apply -f service.yaml
```

---

## 🌍 Step 5: Access Application

```bash
kubectl get svc
```

Open in browser:

```
http://<NodeIP>:<NodePort>
```

---

## 🔄 Step 6: Switch to Green Deployment

Edit service:

```bash
kubectl edit svc my-service
```

Change selector:

```yaml
version: blue
```

➡️ to

```yaml
version: green
```

---

## 🎯 Result

* Initially: NGINX page (Blue)
* After switch: Apache page (Green)
* No downtime observed ✅

---

## 🔁 Rollback Strategy

To rollback to Blue:

* Edit service again
* Change selector back to:

```yaml
version: blue
```

---

## 📸 Screenshots

### 🔵 Blue Deployment
![Blue](screenshots/blue.png)

### 🟢 Green Deployment
![Green](screenshots/green.png)



---

## 💡 Key Benefits

* Zero downtime deployment
* Easy rollback
* Safe testing environment
* Improved reliability

---

## 🧠 Conclusion

Blue-Green Deployment in Kubernetes allows seamless updates by switching traffic between two environments. This approach ensures high availability and minimizes risk during deployments.


