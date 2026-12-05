# Deploy de Aplicação Fullstack em Kubernetes (Kind)

## Integrantes da Equipe
- Cosme Cristiano (GitHub/DockerHub: cosme11cristiano)

## Objetivo do Projeto
Realizar o deploy completo de uma aplicação fullstack (React + Flask + PostgreSQL) em um cluster Kubernetes utilizando Kind, garantindo alta disponibilidade (múltiplas réplicas), isolamento por namespaces, configuração desacoplada via ConfigMap e Secrets, persistência de dados com StatefulSet e PVC, e exposição externa via NGINX Ingress Controller.

## Arquitetura da Solução
- **Namespace `app-ns`**:
  - **Frontend (React + NGINX)**: Deployment com 2 réplicas + Service `ClusterIP` (porta 80).
  - **Backend (Flask + Gunicorn)**: Deployment com 2 réplicas, probes de saúde (`/api/health`) + Service `ClusterIP` (porta 5000).
  - **Configuração**: `ConfigMap` (`backend-config`) para parâmetros de conexão e `Secret` (`backend-db-secret`) para credenciais.
  - **Ingress**: NGINX Ingress Controller roteando `/` para o frontend e `/api` para o backend.
- **Namespace `db-ns`**:
  - **Banco de Dados (PostgreSQL 15)**: `StatefulSet` (1 réplica) + Service `ClusterIP` (porta 5432).
  - **Persistência e Credenciais**: `PersistentVolumeClaim` (`postgres-pvc` de 1Gi) e `Secret` (`postgres-secret`).

## Passos para Execução

1. **Criar o cluster Kind com suporte a Ingress e instalar o NGINX Ingress Controller:**
   ```bash
   kind create cluster --config kind-config.yaml
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
   ```

2. **Aplicar os manifestos do Kubernetes:**
   ```bash
   kubectl apply -f namespace.yaml
   kubectl apply -f database/
   kubectl apply -f backend/
   kubectl apply -f frontend/
   kubectl apply -f ingress/
   ```

3. **Verificar os recursos:**
   ```bash
   kubectl get pods -n db-ns
   kubectl get pods -n app-ns
   kubectl get pvc -n db-ns
   kubectl get ingress -n app-ns
   ```

## Endereço de Acesso
- **Frontend:** `http://localhost/` (ou `http://localhost:8080/` via port-forward/túnel SSH)
- **API Backend:** `http://localhost/api/mensagens`
