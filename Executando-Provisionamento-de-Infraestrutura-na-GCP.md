# Provisionamento de Infraestrutura em um provedor Cloud

Esta seção tem como objetivo demonstrar como efetuar o provisionamento de recursos em um provedor Cloud.
A ferramenta utilizada será o Terraform, a qual utiliza a linguagem HCL e uma estrutra em YAML para
escrever os templates.


## 🌍 O que é Terraform?

Terraform é uma ferramenta de **infraestrutura como código (IaC)** usada para criar, gerenciar e automatizar servidores, redes, bancos de dados e outros recursos de TI na nuvem.

### 🛠 Como funciona?
1. **Você escreve código** 📜 → Define os recursos que precisa (exemplo: uma máquina virtual na AWS).  
2. **O Terraform lê e aplica** 🚀 → Ele cria ou modifica os recursos automaticamente.  
3. **Mantém tudo organizado** 🗂 → Se precisar mudar algo, basta atualizar o código e rodar o Terraform de novo.  

### 🔥 Por que usar Terraform?
✅ **Automatiza** a criação da infraestrutura  
✅ **Evita erros manuais** e facilita o gerenciamento  
✅ **Funciona com várias nuvens** (AWS, GCP, Azure, etc.)  
✅ **Fácil de versionar** (assim como código de software)  

### 🏗 Exemplo simples de código Terraform
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "meu_servidor" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}

## 🚀 Como Instalar o Terraform  

Terraform é uma ferramenta de linha de comando usada para gerenciar infraestrutura como código. Aqui está um guia passo a passo para instalar no **Windows**, **Linux (Ubuntu)** e **MacOS**.  

---

### 🏗 1️⃣ Verificar a Versão mais Recente  
Antes de instalar, verifique a versão mais recente no site oficial:  
🔗 [https://developer.hashicorp.com/terraform/downloads](https://developer.hashicorp.com/terraform/downloads)  

---

## 🖥️ 2️⃣ Instalação por Sistema Operacional  

## 🏠 **Windows**  

### 📌 Método: Usando **Chocolatey**  
Se você usa **Chocolatey**, rode este comando no **PowerShell** (como administrador):  
```powershell
choco install terraform

## 🐧 **Linux (Ubuntu)**

### 📌 Método: Usando **APT**

sudo apt update && sudo apt install -y gnupg software-properties-common
wget -O- https://apt.releases.hashicorp.com/gpg | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform

## 🍏 **MacOS**

### 📌 Método: Usando Homebrew (Recomendado)


brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

## GCP Cloud

Para esta parte do workshop iremos utilizar como provedor cloud a GCP. Para isso é necessária a criação de uma conta aproveitando
o seu e-mail `GOOGLE`. Caso já tenha realizado alguma vez o cadastro para utilizar a cloud da GCP, um novo e-mail deve ser criado
para conseguir utilizar novamente.

### ☁️ O que é o **GCP (Google Cloud Platform)?**  

O **Google Cloud Platform (GCP)** é um conjunto de serviços de computação em nuvem do Google. Ele permite que você armazene dados, crie servidores, use inteligência artificial e muito mais, sem precisar se preocupar com infraestrutura física.  

### 🛠️ **Para que serve?**  
✅ **Hospedar sites e aplicativos**  
✅ **Criar servidores na nuvem**  
✅ **Armazenar bancos de dados e arquivos**  
✅ **Rodar inteligência artificial e machine learning**  
✅ **Analisar grandes volumes de dados**  

---

### 📌 Como Criar uma Conta no GCP  

### **1️⃣ Acesse o site do Google Cloud**  
🔗 [https://cloud.google.com/](https://cloud.google.com/)  

Clique no botão **"Começar gratuitamente"** para criar sua conta.  

---

### **2️⃣ Faça login com sua Conta Google**  
Se você já tem uma conta do Google (Gmail), basta usá-la. Se não, crie uma nova conta.  

---

### **3️⃣ Preencha suas informações**  
📌 Insira seus dados pessoais, como nome e país.  

📌 Escolha se deseja uma conta **pessoal** ou **empresarial**.  

---

### **4️⃣ Adicione um método de pagamento**  
💳 O Google exige um cartão de crédito/débito para evitar fraudes, mas **não cobrará nada nos primeiros 90 dias**.  

💰 **Você ganha $300 de crédito grátis** para testar os serviços!  

---

### **5️⃣ Aceite os Termos e Conclua o Cadastro**  
📌 Leia e aceite os termos de uso.  

📌 Após a confirmação, você já pode usar o GCP!  

---

### 🚀 O que fazer depois de criar a conta?  
✅ **Acesse o Console do Google Cloud** ([console.cloud.google.com](https://console.cloud.google.com/))  
✅ **Crie um novo projeto** para organizar seus recursos  
✅ **Explore serviços como Compute Engine (máquinas virtuais), Cloud Storage (armazenamento) e BigQuery (análise de dados)**  

Agora você já pode começar a usar o GCP para criar aplicações, armazenar arquivos e muito mais! 🌎☁️  


## Criação da Infraestrutura 

Após a instalação do 'Terraform' e a criação da conta na 'GCP', vamos criar a o deployment da infraestrutura em ambiente Cloud.
No conjunto de pastas, temos uma pasta chamada de infraestrutura, onde se encontram os códigos terraform para os seguintes recursos:

- VPC: Virtual Private Cloud
- Bucket: Storage File
- GKE: Google Kubernetes Engine

### Explicando a função dos recursos

📌 VPC: rede virtual criada para os recursos computacionais interagirem dentro da Cloud. 

📌 Bucket: local onde podemos armazenar arquivos, neste caso, iremos guardar o arquivo de estado do Terraform

📌 GKE: nome dado ao recurso do Cluster Kubernetes na GCP.


### Aplicando os códigos

1. Primeiro vamos criar o Bucket que irá armazenar o estado Terraform de cada recurso criado;
2. Criação de uma VPC simples para alocar os endereços do nosso Cluster Kubernetes (o cluster depende da rede);
3. Criação do Cluster Kubernetes na Cloud.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/9fd8b8f7-b04a-4f44-bebb-1105cf85f4a4" />

### Comandos Terraform

📌 'terraform init': comando para inicializar o backend (terraform estate) carregando as informações de módulos, providers e outras
Configurações;

📌 'terraform plan': comando que faz uma simulação do que será aplicado. Exibe o que será feito, alterado ou removido, mas não aplica
a ação; 

📌 'terraform apply': comando que realmente faz a aplicação dos recursos.

📌 'terraform destroy': destroy tudo que foi criado. Um comando perigoso!!!!!!


**OBS**: o que for feito via 'Terraform' deve ser feito via 'Terraform', não importa se será uma modificação, um acréscimo ou uma
destruição de recursos.

## Configuração do ApiGateway para mapeamento das rotas

Para a configuração do ApiGateway vamos utilizar o tutorial abaixo. Ele está bem organizado e explicado.

Tutorial: https://linuxtips.io/descomplicando-gateway-api-no-kubernetes/

A ideia é ter um ApiGateway para ter uma configuração do tráfego de rede. Não é para ser muito complexo introduzindo
muita coisa, mas sim mostrar o mapeamento de rotas dos serviços.

Dentro do repositório já temos os arquivos de configuração para o ApiGateway e vamos fazer o processo através deles.

<img width="759" alt="image" src="https://github.com/user-attachments/assets/31d1fbe9-8a6c-4069-a8f3-dd44416195a2" />
