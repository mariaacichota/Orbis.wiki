# Manual de Execução e Interpretação

Este manual descreve os requisitos, passos e comandos para configurar, iniciar e interpretar o funcionamento do sistema Orbis, incluindo execução de testes e workflows do GitHub Actions.

---

### Pré-requisitos

- **Java 17+** (versão compatível)
- **Maven** (incluído no wrapper `./mvnw`)
- **Node.js 18+** e **npm**
- **Docker** (Desktop ou Engine)
- **Docker Compose**
- **kubectl**
- **Minikube**

Valide instalações:
```bash
java -version
./mvnw -v
node -v
npm -v
docker --version
docker compose version
kubectl version --client
minikube version
```

---

### Executando Localmente

#### Backend (H2)

No diretório `backend/`:
```bash
cd backend
./mvnw clean package -DskipTests   # gera o jar em backend/target
./mvnw spring-boot:run             # ou mvn spring-boot:run
```
- A API estará disponível em `http://localhost:8080`.

#### Frontend

No diretório `frontend/`:
```bash
cd frontend
npm install
npm start
```
- A SPA React rodará em `http://localhost:3000`.

---

### Containerização e Deploy

#### Docker Compose (Desenvolvimento)

Na raiz do projeto:
```bash
chmod +x deploy-all.sh  # caso não esteja executável
./deploy-all.sh         # script que invoca `docker-compose.yml`
```
- Serviços: `backend`, `frontend`, `postgres`.
- Arquivo: `docker-compose.yml`.

#### Kubernetes (Minikube)

1. Inicie Minikube e aponte o Docker da VM:
   ```bash
   minikube start
   eval $(minikube docker-env)
   ```
2. Construa imagens:
   ```bash
   docker build -f docker/backend.Dockerfile -t orbis-backend:latest .
   docker build -f docker/frontend.Dockerfile -t orbis-frontend:latest .
   docker build -f docker/sql.Dockerfile -t orbis-postgres:latest .
   ```
3. Carregue imagens no Minikube:
   ```bash
   minikube image load orbis-backend:latest
   minikube image load orbis-frontend:latest
   minikube image load orbis-postgres:latest
   ```
4. Aplique manifests:
   ```bash
   kubectl apply -f k8s/postgres-configmap.yaml
   kubectl apply -f k8s/postgres-pvc.yaml
   kubectl apply -f k8s/postgres-deployment.yaml
   kubectl apply -f k8s/postgres-service.yaml

   kubectl apply -f k8s/backend-deployment.yaml
   kubectl apply -f k8s/backend-service.yaml

   kubectl apply -f k8s/frontend-deployment.yaml
   kubectl apply -f k8s/frontend-service.yaml
   ```
5. (Opcional) faça túnel para LoadBalancer:
   ```bash
   minikube tunnel
   ```
6. Acesse serviços:
   ```bash
   minikube service orbis-backend
   minikube service orbis-frontend
   ```

---

### Execução e Interpretação de Testes

No diretório `backend/`:
```bash
cd backend
./mvnw test
```
- Relatórios em `backend/target/surefire-reports`.
- Cobertura JaCoCo: `backend/target/site/jacoco/index.html`.

---

### Workflows GitHub Actions

Os workflows estão em `.github/workflows/`:

| Workflow               | Arquivo                        | Descrição                                   |
|------------------------|--------------------------------|---------------------------------------------|
| Build & Test           | `build.yml`                    | Compila e executa testes em cada PR.        |
| Manual Deploy          | `manual-deploy.yml`            | Deploy seletivo (backend, frontend ou ambos)|
| SonarQube Analysis     | `sonar-analysis.yml`           | Analisa qualidade de código no SonarCloud.  |

- Logs e status podem ser vistos na aba **Actions** do repositório.

---

### Dicas e Solução de Problemas

- **Wrapper Maven**: se `./mvnw` não for executável:
  ```bash
  chmod +x mvnw
  ```
- **Deploy-all**: torne executável:
  ```bash
  chmod +x deploy-all.sh
  ```
- **Limpeza do cluster**:
  ```bash
  kubectl delete --all deployments,services,configmaps,pvc,pods --all-namespaces
  docker system prune -af --volumes
  minikube delete
  ```
- **Rollout restart**:
  ```bash
  kubectl rollout restart deployment orbis-backend
  kubectl rollout restart deployment orbis-frontend
  ```
- **Logs em tempo real**:
  ```bash
  kubectl logs -f -l app=orbis-backend
  ```
- **Ver containers**:
  ```bash
  kubectl get all
  ```
