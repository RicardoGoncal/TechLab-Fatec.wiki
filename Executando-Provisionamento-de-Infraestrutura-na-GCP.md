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
```

## 🐧 **Linux (Ubuntu)**

### 📌 Método: Usando **APT**

```
sudo apt update && sudo apt install -y gnupg software-properties-common
wget -O- https://apt.releases.hashicorp.com/gpg | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
```

## 🍏 **MacOS**

### 📌 Método: Usando Homebrew (Recomendado)

```
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

## 

