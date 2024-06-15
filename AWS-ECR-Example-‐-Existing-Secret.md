Welcome to the k8s-registry-auth wiki!


Deployment example:
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-app
          image: mydomain.com/image:test
      imagePullSecrets:
        - name: my-registry-secret
```