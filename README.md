# Guia Completo de Kubernetes — Conceitos Fundamentais

**Última atualização:** 09/09/2025

---

## Índice

- [1. Pods](#1-pods)
- [2. Labels e Selectors](#2-labels-e-selectors)
- [3. ReplicaSet](#3-replicaset)
- [4. Deployment](#4-deployment)
- [5. Service](#5-service)
- [6. Relação entre Recursos](#6-relação-entre-recursos)
- [7. Boas Práticas](#7-boas-práticas)
- [8. Comandos Úteis](#8-comandos-úteis)
- [9. Comparação de Recursos](#9-comparação-de-recursos)
- [10. Conclusão](#10-conclusão)

---

## 1. Pods

### O que é?

O **Pod** é a menor unidade de implementação no Kubernetes — um grupo de um ou mais containers que compartilham armazenamento, rede e especificações de execução.

### Características principais

- `apiVersion`: use `v1` para Pods.
- São efêmeros (podem ser destruídos e recriados).
- Cada Pod tem seu próprio endereço IP único.
- Containers dentro do Pod compartilham namespace de rede.

### Exemplo de manifesto

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: meu-pod
  labels:
    app: minha-app
    environment: production
spec:
  containers:
    - name: nginx
      image: nginx:1.25
      ports:
        - containerPort: 80
      resources:
        requests:
          memory: "64Mi"
          cpu: "250m"
        limits:
          memory: "128Mi"
          cpu: "500m"
```

---

## 2. Labels e Selectors

### Labels (Rótulos)

Pares chave-valor anexados a objetos Kubernetes. Usados para organizar e selecionar subconjuntos de objetos.  
Exemplos: `app: frontend`, `environment: production`, `tier: backend`.

### Selectors (Seletores)

Critérios para selecionar objetos com base em seus labels.

Tipos:

- **matchLabels**: seleção por igualdade (ex.: `app: minha-app`).
- **matchExpressions**: seleção mais complexa (operators: `In`, `NotIn`, `Exists`, `DoesNotExist`).

### Uso prático

```yaml
# Em um Service
selector:
  matchLabels:
    app: minha-app
    environment: production

# Em um Deployment
selector:
  matchLabels:
    app: minha-app
```

---

## 3. ReplicaSet

### O que é?

Controlador que garante que um número específico de réplicas de um Pod esteja sempre em execução.

### Funcionalidades

- Mantém a contagem desejada de réplicas.
- Substitui Pods que falham ou são excluídos.
- Usa labels e selectors para identificar os Pods que deve gerenciar.

### Exemplo de manifesto

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: meu-replicaset
  labels:
    app: minha-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: minha-app
  template:
    metadata:
      labels:
        app: minha-app
        environment: production
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```

---

## 4. Deployment

### O que é?

Objeto de alto nível que gerencia ReplicaSets e fornece atualizações declarativas para Pods.

### Funcionalidades principais

- **Rolling updates**: atualizações graduais sem downtime.
- **Rollbacks**: reverte para versões anteriores se necessário.
- **Escalabilidade**: ajuste fácil do número de réplicas.
- Histórico de revisões.

### Estratégias de implantação

- `RollingUpdate` (padrão): substituição gradual de Pods.
- `Recreate`: elimina todos os Pods antigos antes de criar novos.

### Exemplo de manifesto

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: minha-app
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
  selector:
    matchLabels:
      app: minha-app
  template:
    metadata:
      labels:
        app: minha-app
        environment: production
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
```

---

## 5. Service

### O que é?

Abstração que define um conjunto lógico de Pods e uma política para acessá-los — funciona como um balanceador de carga interno.

### Tipos de Service

- **ClusterIP** (padrão): expõe o serviço em um IP interno no cluster.
- **NodePort**: expõe o serviço em cada nó em uma porta estática (30000–32767).
- **LoadBalancer**: cria um balanceador externo (dependente do cloud provider).
- **ExternalName**: mapeia o serviço para um DNS externo.

### Service discovery

- DNS automático: `<service-name>.<namespace>.svc.cluster.local`
- Dentro do mesmo namespace, use apenas o nome do Service.

### Exemplo de manifesto

```yaml
apiVersion: v1
kind: Service
metadata:
  name: meu-service
spec:
  type: LoadBalancer
  selector:
    app: minha-app
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
  # sessionAffinity: ClientIP (para manter sessões do mesmo cliente)
```

---

## 6. Relação entre Recursos

### Fluxo de trabalho (resumido)

1. O **Deployment** gerencia ReplicaSets.
2. O **ReplicaSet** garante o número desejado de Pods.
3. O **Service** fornece acesso de rede estável aos Pods.
4. **Labels** e **Selectors** conectam esses recursos.

### Diagrama simples (ASCII)

```
[Deployment] --> cria/gerencia --> [ReplicaSet] --> cria --> [Pods]
                                                                                           --> [Service] (usa selector para rotear para Pods)
```

---

## 7. Boas Práticas

- **Labels consistentes:** adote convenções claras (`app`, `component`, `environment`, `version`).
- **Health checks:** implemente `readinessProbe` e `livenessProbe`.
- **Resource limits:** sempre defina `requests` e `limits` de CPU/memória.
- **Versionamento de imagens:** evite `latest`; use tags versionadas.
- **Namespaces:** use para segmentar ambientes (dev, staging, prod) e times.
- **Segurança:** configure `securityContext`, `PodSecurityPolicy`/PSA e `serviceAccounts`.
- **Monitoramento:** logs centralizados, métricas (Prometheus), alertas.
- **Imutabilidade:** trate imagens como imutáveis e promova através de tags/versioning.
- **Backups:** estratégias para volumes persistentes (PV/PVC) e etcd.

---

## 8. Comandos Úteis

```bash
# Aplicar configurações
kubectl apply -f arquivo.yaml

# Verificar recursos
kubectl get pods,deployments,services,replicasets

# Ver detalhes específicos
kubectl describe deployment/meu-deployment
kubectl describe service/meu-service

# Ver logs de Pods
kubectl logs nome-do-pod
kubectl logs -f nome-do-pod   # follow mode

# Escalar aplicação
kubectl scale deployment/meu-deployment --replicas=5

# Gerenciar rollouts
kubectl rollout status deployment/meu-deployment
kubectl rollout history deployment/meu-deployment
kubectl rollout undo deployment/meu-deployment

# Executar comandos em Pods
kubectl exec -it nome-do-pod -- /bin/bash

# Ver recursos com labels específicas
kubectl get pods -l app=minha-app

# Deletar recursos
kubectl delete deployment/meu-deployment
kubectl delete -f arquivo.yaml
```

---

## 9. Comparação de Recursos

| Recurso    | Finalidade                                | API Version | Escopo/Observação         |
| ---------- | ----------------------------------------- | ----------- | ------------------------- |
| Pod        | Unidade básica de execução (containers)   | `v1`        | Contém 1+ containers      |
| ReplicaSet | Garantir contagem de réplicas de Pods     | `apps/v1`   | Gerenciamento de réplicas |
| Deployment | Gerenciar atualizações e ciclo de vida    | `apps/v1`   | Gera/gerencia ReplicaSets |
| Service    | Expor aplicações e descoberta de serviços | `v1`        | Rede e balanceamento      |

---

## 10. Conclusão

Este guia reúne os conceitos fundamentais para começar a trabalhar com Kubernetes: Pods, Labels/Selectors, ReplicaSets, Deployments e Services. Na prática, trabalhará principalmente com **Deployments** (para gerir aplicações) e **Services** (para exposição e descoberta), enquanto ReplicaSets são normalmente gerenciados automaticamente pelo Deployment.

Para aprofundar, consulte a documentação oficial do Kubernetes e pratique criando manifests e processos de CI/CD para deploys automatizados.

---

### Download / Uso

- Para usar como documentação: copie todo o conteúdo e salve como `guia-kubernetes.md`.
- Formatos alternativos: converta para PDF/HTML via seu editor Markdown favorito ou ferramentas como `pandoc`.
