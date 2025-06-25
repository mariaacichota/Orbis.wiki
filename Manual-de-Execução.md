# 3. Manual de Execução

## 3.1 Pré-requisitos
- Java 17+, Maven, Node.js 18+, Docker, Minikube, kubectl.

## 3.2 Iniciando Localmente
### Backend (H2)
```bash
cd backend
mvn spring-boot:run
```
- Aplicação roda em `http://localhost:8080`.

### Frontend
```bash
cd frontend
npm install
npm start
```
- Frontend em `http://localhost:3000`.

## 3.3 Containerização e Deploy
### Docker Compose (dev)
```bash
./deploy-all.sh
```
- Utiliza `docker-compose.yml` com serviços `backend`, `frontend` e `postgres`.

### Kubernetes (Minikube)
```bash
# Defina contexto Docker
eval $(minikube docker-env)
# Aplique manifests
kubectl apply -f k8s/
```
- Manifests em `k8s/backend-deployment.yaml`, `k8s/frontend-service.yaml`, etc.

## 3.4 Execução de Testes
```bash
cd backend
mvn test
```
- Relatórios em `backend/target/surefire-reports`.

## 3.5 Interpretação dos Workflows
- `build.yml`: build + testes em PR.
- `manual-deploy.yml`: deploy seletivo.
- `sonar-analysis.yml`: análise estática.
