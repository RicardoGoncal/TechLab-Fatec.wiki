# O que é GitHub Actions?

O GitHub Actions é uma ferramenta de automação dentro do GitHub que permite criar fluxos de trabalho para compilar, testar e implantar código automaticamente. Com ele, você pode configurar CI/CD (Integração Contínua e Entrega Contínua) de forma simples, usando YAML.

## Como funciona?

Os fluxos de trabalho no GitHub Actions são definidos dentro do repositório do GitHub, dentro da pasta `.github/workflows/`. Cada fluxo de trabalho é composto por:

- **Eventos**: O que aciona a automação (ex: um push, um pull request, ou até um agendamento).
- **Jobs**: Conjuntos de passos que serão executados.
- **Steps**: Cada comando ou ação dentro do job.
- **Actions**: Tarefas pré-definidas que podem ser reutilizadas.

## Exemplo básico

Aqui está um exemplo simples de um fluxo de trabalho que roda testes sempre que houver um push:

```yaml
name: Testes Automatizados

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Clonar o repositório
        uses: actions/checkout@v3

      - name: Configurar Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 16

      - name: Instalar dependências
        run: npm install

      - name: Rodar testes
        run: npm test
```

# Vantagens do GitHub Actions

✅ **Totalmente integrado ao GitHub**  
✅ **Suporte a múltiplos ambientes** (Linux, Windows, macOS)  
✅ **Reutilização de Actions da comunidade**  
✅ **Gratuito para repositórios públicos**  



# Instalando o GitHub Actions Agent em um Cluster Kubernetes

Aqui estão os passos para instalar o agente do GitHub Actions em um cluster Kubernetes, incluindo a instalação do Cert Manager, que é necessário para a configuração de certificados TLS.

## Passo 1: Instalar o Cert Manager

O Cert Manager é uma ferramenta que gerencia certificados TLS no Kubernetes. Para instalá-lo, siga os passos abaixo:

### 1.1 Instalar o CRD do Cert Manager

Primeiro, precisamos instalar as Custom Resource Definitions (CRDs) do Cert Manager. Use o seguinte comando para aplicar o CRD:

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.2/cert-manager.crds.yaml
```

### 1.2 Instalar o Cert Manager

Agora, vamos instalar o Cert Manager usando o Helm. Execute o comando abaixo para fazer isso:

```bash
helm install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --version v1.14.2
```

Este comando instala o Cert Manager no namespace cert-manager e cria esse namespace caso ele ainda não exista.

## Passo 2: Instalar o GitHub Actions Controller

Agora que o Cert Manager está instalado, vamos instalar o agente do GitHub Actions no Kubernetes. Para isso, usamos o Helm para instalar o GitHub Actions Controller.

### 2.1 Instalar o GitHub Actions Controller

Execute o seguinte comando para instalar o GitHub Actions Controller no seu cluster Kubernetes:

```bash
helm upgrade --install --namespace actions-runner-system --create-namespace actions-runner-controller actions-runner-controller/actions-runner-controller -f ./values.yaml
```

Esse comando fará o download e a instalação do GitHub Actions Controller no namespace actions-runner-system. Ele também cria o namespace se necessário.