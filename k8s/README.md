# CloudTask Manager V2 — Quick EKS Deployment

React + Nginx → Express API → Amazon RDS MySQL. No Helm required.

Run from the repository root. Assumes Docker, AWS CLI, eksctl and kubectl are configured, and the files in `k8s/` have the correct image names, database settings, namespace and Ingress class. Do not commit real database passwords.

## 1. Create EKS cluster (skip if already created)

```bash
eksctl create cluster --name eks-cloud-devops --region ap-northeast-1 --version 1.36 --nodegroup-name linux-nodes --node-type c7i-flex.large --nodes 1
aws eks update-kubeconfig --name eks-cloud-devops --region ap-northeast-1
kubectl get nodes
```

## 2. Build and push images to Docker Hub

```bash
docker build --platform linux/amd64 --build-arg NGINX_CONFIG=nginx.ingress.conf -t mukunddeotale49/task-manager-frontend:v2 ./frontend
docker build --platform linux/amd64 -t mukunddeotale49/task-manager-backend:v2 ./backend
docker login -u mukunddeotale49
docker push mukunddeotale49/task-manager-frontend:v2
docker push mukunddeotale49/task-manager-backend:v2
```

Use public image repositories for this lab or configure imagePullSecrets. If rebuilding later, use a new tag and update both Deployment manifests.

## 3. Configure RDS MySQL

Create a private MySQL RDS instance (`database-1`) in the EKS VPC in `ap-northeast-1`. Allow TCP 3306 from the worker node security group in the RDS security group. Use the actual endpoint and credentials for this deployment.

```bash
export DB_HOST=$(aws rds describe-db-instances --db-instance-identifier database-1 --region ap-northeast-1 --query 'DBInstances[0].Endpoint.Address' --output text)
export DB_USER=admin
kubectl run mysql-client --image=mysql:8.4 --restart=Never --command -- sleep 3600
kubectl wait --for=condition=Ready pod/mysql-client --timeout=300s
kubectl cp db/init.sql mysql-client:/tmp/init.sql
kubectl exec -it mysql-client -- sh -c 'mysql -h "$1" -u "$2" -p < /tmp/init.sql' sh "$DB_HOST" "$DB_USER"
kubectl exec -it mysql-client -- mysql -h "$DB_HOST" -u "$DB_USER" -p -e 'USE taskmanager; SHOW TABLES; SELECT id,title,status,priority FROM tasks;'
```

## 4. Apply namespace, ConfigMap and Secret

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
read -r -s -p 'Enter RDS password: ' DB_PASSWORD; echo
kubectl create secret generic task-db -n task-manager --from-literal=DB_HOST="$DB_HOST" --from-literal=DB_USER="$DB_USER" --from-literal=DB_PASSWORD="$DB_PASSWORD" --dry-run=client -o yaml | kubectl apply -f -
unset DB_PASSWORD
```

If you already prepared a correct local Secret manifest, apply that instead of creating the Secret above. Do not apply `secret.example.yaml` with placeholder values or commit real credentials. Avoid `kubectl apply -f k8s/` because it also applies the example Secret.

## 5. Deploy backend and frontend

```bash
kubectl apply -f k8s/backend-deployment.yaml -f k8s/backend-service.yaml
kubectl rollout status deployment/backend -n task-manager --timeout=300s
kubectl apply -f k8s/frontend-deployment.yaml -f k8s/frontend-service.yaml
kubectl rollout status deployment/frontend -n task-manager --timeout=300s
kubectl get deploy,pods,svc -n task-manager
```

Expected: backend 1/1, frontend 2/2; both Services are ClusterIP (5000 and 80 respectively).

## 6. Install NGINX Ingress Controller

Skip installation if already running.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
kubectl rollout status deployment/ingress-nginx-controller -n ingress-nginx --timeout=300s
kubectl get svc -n ingress-nginx
kubectl get ingressclass
```

Legacy lab only: Ingress NGINX is retired and the unpinned main-branch URL may change or become unavailable. Review before applying; use a maintained controller for production.

## 7. Apply Ingress and access application

The existing `k8s/ingress.yaml` must use class `nginx`, route `/` to frontend:80 and `/api` to backend:5000, with no rewrite.

```bash
kubectl apply -f k8s/ingress.yaml
kubectl get ingress -n task-manager
export INGRESS_HOST=$(kubectl get svc ingress-nginx-controller -n ingress-nginx -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "http://$INGRESS_HOST/"
curl -fsS "http://$INGRESS_HOST/api/tasks"
```

Wait for the external hostname if empty. Open the URL in a browser. The application has no authentication; restrict exposure to a short-lived lab and do not store sensitive data.

## 8. Quick troubleshooting

```bash
kubectl get pods,svc,ingress -n task-manager
kubectl logs deployment/backend -n task-manager
kubectl get endpointslices -n task-manager
```

If MySQL returns `Access denied`, verify credentials using the MySQL client, repeat step 4 to update the Secret, then run:

```bash
kubectl rollout restart deployment/backend -n task-manager
kubectl rollout status deployment/backend -n task-manager --timeout=300s
```

Delete the temporary client when finished:
## THis can show bugs in end deployment 
```bash
kubectl delete pod mysql-client --ignore-not-found
```

EKS, RDS and load balancers incur charges. After the lab, remove dedicated application and load balancer resources, back up/delete RDS if no longer needed, and delete the dedicated EKS cluster. Do not delete shared infrastructure.
