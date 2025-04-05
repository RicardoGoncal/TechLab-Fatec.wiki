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

## Passo 2: Criar Token Github Actions

### 🔐 Como Criar um Token Classic no GitHub

Este passo a passo simples vai te ajudar a gerar um **Personal Access Token (Classic)** no GitHub.

### ✅ Passo a Passo

1. Acesse seu GitHub e vá para:
   👉 [https://github.com/settings/tokens](https://github.com/settings/tokens)

2. Clique na aba **"Tokens (classic)"**

3. Clique no botão **"Generate new token"**  
   → Em seguida, selecione **"Generate new token (classic)"**

4. Preencha as informações:
   - **Note**: dê um nome para identificar o token (ex: "Token para CLI")
   - **Expiration**: escolha por quanto tempo o token será válido
   - **Scopes**: marque as permissões que o token precisa (ex: `repo` para acesso aos repositórios)

5. Clique em **"Generate token"** ao final da página

6. ⚠️ **Copie o token gerado e guarde com segurança**  
   Você **não poderá ver ele novamente** depois de sair da página.

---

> Agora você pode usar esse token como senha ao clonar, puxar ou empurrar (push) código via HTTPS.


## Passo 3: Instalar o GitHub Actions Controller

Agora que o Cert Manager está instalado, vamos instalar o agente do GitHub Actions no Kubernetes. Para isso, usamos o Helm para instalar o GitHub Actions Controller.

### 3.1 Instalar o GitHub Actions Controller

Com a criação do Token no passo acima, antes de dar prosseguimento no comando abaixo, precisamos acrescentar o Token em um campo especifico em um arquivo chamado `values.yaml`. Esse arquivo se encontra na pasta sinalizada na imagem abaixo.

![alt text](image.png)


Execute o seguinte comando para instalar o GitHub Actions Controller no seu cluster Kubernetes:

```bash
helm upgrade --install --namespace actions-runner-system --create-namespace actions-runner-controller actions-runner-controller/actions-runner-controller -f ./values.yaml
```

Esse comando fará o download e a instalação do GitHub Actions Controller no namespace actions-runner-system. Ele também cria o namespace se necessário.

### 3.2 Instalar o agente no cluster

Após a instação do controller do Github Actions, precisamos fazer o deployment do agente(runner) e dar as devidas permissões para ele. 

Na imagem de exemplo dada acima pode-se ver 2 arquivos, `runnerdeployment.yaml` e `clusterrolebinding.yaml`. Eles são arquivos que vão utilizar comandos kubernetes para serem instalados.

```bash
comando: kubectl apply -f (caminho do arquivo)
```

**Obs: Se atentem ao namespace ao executar o processo, ele é o mesmo do actions-runner-controller**

## Passo 4: Workflows Github Actions

### 📄 O que é um Workflow?

Um **workflow** é um arquivo YAML que define **o que deve ser feito, quando e como**.

Ele fica na pasta `.github/workflows/` do seu repositório.

<img width="368" alt="image" src="https://github.com/user-attachments/assets/5b387909-2028-42e4-82d7-f62f3d265140" />

Para o nosso processo, a pipeline será executada de forma manual e irá fazer um pequeno processo de construção de imagem docker e depois o deploy da aplicação no ambiente Cloud.

Nos arquivos de pipeline do Github Action algumas `Secrets` são utilizadas. Estas `Secrets` são aramzenadas na plataforma do Github e irei fazer o processo de adição durante a apresentação, mas segue uma imagem de onde elas ficam armazenadas.

<img width="373" alt="image" src="https://github.com/user-attachments/assets/c648aa2a-bbb0-4c90-9532-4dbbc5a80839" />
