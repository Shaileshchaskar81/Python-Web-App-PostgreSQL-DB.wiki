To build a Python web app using Flask with PostgreSQL in Azure and Kubernetes in Azure Kubernetes Service (AKS), you’ll need to create and deploy the Flask application, use PostgreSQL as your database in Azure, and deploy both services in AKS. Here’s a detailed guide to accomplish this.

### Steps Overview:
1. **Set Up the Flask Application**: Create a simple Flask app with PostgreSQL.
2. **Containerize the Flask App Using Docker**: Create a Docker image for the Flask app.
3. **Set Up PostgreSQL in Azure**: Create a PostgreSQL instance in Azure.
4. **Deploy PostgreSQL in Kubernetes**: Create and connect to the PostgreSQL service.
5. **Deploy Flask App in AKS Using Kubernetes**: Deploy the containerized app in AKS.
6. **Access the Flask App**: Expose the Flask app through Kubernetes.

### Step-by-Step Guide

#### Prerequisites:
- **Azure Account**: To create and manage resources.
- **Azure CLI**: To interact with Azure resources.
- **Docker**: To containerize your Flask app.
- **kubectl**: To interact with the AKS cluster.
- **Azure PostgreSQL**: For the database.
- **Azure Kubernetes Service (AKS)**: To run Kubernetes.

---

### 1. **Set Up the Flask Application**

Create a simple Flask application that connects to PostgreSQL.

**Directory Structure:**
```
my-flask-app/
│
├── app/
│   ├── __init__.py
│   ├── routes.py
│   └── models.py
├── requirements.txt
├── Dockerfile
├── k8s-deployment.yml
└── k8s-postgres.yml
```

**`app/__init__.py`**:
```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
import os

app = Flask(__name__)

# Configure PostgreSQL Database URI
app.config['SQLALCHEMY_DATABASE_URI'] = os.getenv('DATABASE_URL')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)

from app import routes, models
```

**`app/routes.py`**:
```python
from app import app

@app.route('/')
def hello():
    return "Hello from Flask with PostgreSQL in Azure!"
```

**`app/models.py`**:
```python
from app import db

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)

    def __repr__(self):
        return f'<User {self.username}>'
```

**`requirements.txt`**:
```
Flask==2.0.3
SQLAlchemy==1.4.32
psycopg2-binary==2.9.3
```

---

### 2. **Containerize the Flask App Using Docker**

Next, create a Dockerfile to containerize the Flask application.

**`Dockerfile`**:
```dockerfile
# Use the official Python runtime as the base image
FROM python:3.9-slim

# Set the working directory
WORKDIR /app

# Copy the current directory contents into the container
COPY . /app

# Install the necessary dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Expose port 5000
EXPOSE 5000

# Define environment variable for the PostgreSQL connection
ENV DATABASE_URL=postgresql://user:password@<your-azure-postgres-host>:5432/mydb

# Command to run the app
CMD ["flask", "run", "--host=0.0.0.0"]
```
ENV DATABASE_URL=postgresql:// Atharva:password@pyflaskgrp1.postgres.database.azure.com:5432/mydb
DATABASE_URL=postgresql://Atharva:password@pyflaskgrp1.postgres.database.azure.com:5432/mydb

export PGHOST=pyflaskgrp1.postgres.database.azure.com
export PGUSER=Atharva
export PGPORT=5432
export PGDATABASE=postgres
export PGPASSWORD="{your-password}"

#### Build and Push Docker Image to Azure Container Registry (ACR)

1. **Create an Azure Container Registry (ACR)**:
   ```bash
   az acr create --resource-group <resource-group> --name <acr-name> --sku Basic
   ```

2. **Login to the ACR**:
   ```bash
   az acr login --name <acr-name>
   ```

3. **Build and Tag Docker Image**:
   ```bash
   docker build -t flask-app:latest .
   docker tag flask-app:latest <acr-name>.azurecr.io/flask-app:latest
   ```

4. **Push Docker Image to ACR**:
   ```bash
   docker push <acr-name>.azurecr.io/flask-app:latest
   ```

---

### 3. **Set Up PostgreSQL in Azure**

Now, create a PostgreSQL instance using **Azure Database for PostgreSQL**.

1. Go to **Azure Portal** and search for **Azure Database for PostgreSQL**.
2. Click on **Create**.
3. Choose the deployment option **Single Server** or **Flexible Server** based on your needs.
4. Fill in the required details:
   - **Resource Group**: Use an existing or create a new one.
   - **Server Name**: Provide a unique name.
   - **Location**: Choose the Azure region closest to your users.
   - **Admin Username**: Define your PostgreSQL admin username and password.
   - **Version**: Select the desired PostgreSQL version.
5. Configure additional settings like **Backup retention**, **Compute**, and **Storage** as per your needs.
6. Review and create the database.

Once PostgreSQL is created, save the **Server Name**, **Admin Username**, **Password**, and **Database Name** for later use.

---

### 4. **Deploy PostgreSQL in Kubernetes (Optional)**

If you prefer to deploy PostgreSQL inside Kubernetes instead of using Azure’s managed PostgreSQL, use the following Kubernetes YAML configuration.

**`k8s-postgres.yml`**:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
spec:
  ports:
    - port: 5432
  selector:
    app: postgres
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  selector:
    matchLabels:
      app: postgres
  replicas: 1
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:13
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_USER
              value: user
            - name: POSTGRES_PASSWORD
              value: password
            - name: POSTGRES_DB
              value: mydb
          volumeMounts:
            - mountPath: /var/lib/postgresql/data
              name: postgres-storage
      volumes:
        - name: postgres-storage
          persistentVolumeClaim:
            claimName: postgres-pvc
```

Deploy PostgreSQL inside Kubernetes:
```bash
kubectl apply -f k8s-postgres.yml
```

---

### 5. **Deploy Flask App in AKS Using Kubernetes**

Create a Kubernetes deployment YAML file for the Flask app that uses Azure PostgreSQL.

**`k8s-deployment.yml`**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: flask-app
  template:
    metadata:
      labels:
        app: flask-app
    spec:
      containers:
      - name: flask-app
        image: <acr-name>.azurecr.io/flask-app:latest
        ports:
        - containerPort: 5000
        env:
        - name: DATABASE_URL
          value: postgresql://<db-admin-username>:<db-password>@<azure-postgres-host>:5432/mydb
---
apiVersion: v1
kind: Service
metadata:
  name: flask-app-service
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 5000
  selector:
    app: flask-app
```

Deploy the Flask app to AKS:
```bash
kubectl apply -f k8s-deployment.yml
```

---

### 6. **Access the Flask App**

1. Get the external IP address of your Flask app by running:
   ```bash
   kubectl get service flask-app-service
   ```

2. Once you get the external IP, open your browser and access your app by visiting the IP address.

---

### Summary:

1. **Set Up Flask App**: You build a simple Flask app connected to PostgreSQL.
2. **Containerize the App**: Use Docker to build the image and push it to Azure Container Registry (ACR).
3. **Set Up PostgreSQL in Azure**: Use **Azure Database for PostgreSQL** for the managed database service.
4. **Deploy to AKS**: Use Kubernetes manifests to deploy both the Flask app and the PostgreSQL instance.
5. **Access the App**: Use the external IP from AKS to access your Flask app.

This method allows you to run a fully containerized web app in Azure’s AKS, using a managed PostgreSQL service.
