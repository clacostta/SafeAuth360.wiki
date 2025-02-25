# 📌 SafeAuth360 - Autenticação Inteligente e Monitoramento com Azure Entra ID

## 🚀 Introdução
**SafeAuth360** é uma solução moderna baseada em **.NET 8 e Event-Driven Architecture**, projetada para **autenticação segura, sincronização de usuários e insights avançados sobre Azure Entra ID Tenants**.

🔐 **Principais funcionalidades:**
- **Autenticação via Azure Entra ID (OIDC Flow)**
- **Monitoramento de tentativas de login e acessos suspeitos**
- **Sincronização de usuários, grupos e eventos do Tenant**
- **Notificações inteligentes no Microsoft Teams**
- **Streaming de dados em tempo real com SignalR**
- **Dashboard interativo (React/Blazor) com visualização 3D dos dados**
- **Suporte a Event-Driven Architecture usando Azure Service Bus**

---

## 📖 Tabela de Conteúdos
- [🎯 Objetivo](#-objetivo)
- [⚙️ Tecnologias Utilizadas](#️-tecnologias-utilizadas)
- [🚀 Arquitetura](#-arquitetura)
- [📦 Estrutura do Projeto](#-estrutura-do-projeto)
- [🛠️ Instalação](#️-instalação)
- [📌 Configuração](#-configuração)
- [📢 Contribuição](#-contribuição)
- [📄 Licença](#-licença)

---

## 🎯 Objetivo
O **SafeAuth360** tem como objetivo fornecer uma solução **escalável e segura** para monitoramento e autenticação utilizando **Azure Entra ID**, facilitando a gestão de acessos e insights sobre os usuários e grupos do Tenant.

🔹 **Redução de riscos de acessos não autorizados**  
🔹 **Facilidade na gestão de segurança corporativa**  
🔹 **Monitoramento contínuo dos usuários e tentativas de login**  

---

## ⚙️ Tecnologias Utilizadas
✔ **.NET 8** (ASP.NET Core Web API)  
✔ **Azure Entra ID (OpenID Connect Authentication)**  
✔ **Entity Framework Core + Azure SQL Server**  
✔ **Azure Service Bus** (Event-Driven Architecture)  
✔ **SignalR** (Streaming de dados em tempo real)  
✔ **React ou Blazor** (Frontend SPA)  
✔ **Docker e Kubernetes**  
✔ **Azure DevOps CI/CD**  
✔ **Serilog + Application Insights** (Logging & Monitoring)  
✔ **Power BI Embedded (Opcional)**  

---

## 🚀 Arquitetura
A arquitetura segue o padrão **Clean Architecture + Event-Driven Architecture**, garantindo **escalabilidade, modularidade e separação de responsabilidades**.

```
📦 SafeAuth360
 ┣ 📂 src
 ┃ ┣ 📂 Application       # (Use Cases, DTOs, Serviços)
 ┃ ┣ 📂 Domain            # (Entities, Aggregates, ValueObjects)
 ┃ ┣ 📂 Infrastructure    # (Repos, Azure Integration, Logging)
 ┃ ┣ 📂 Presentation      # (Controllers da API)
 ┃ ┣ 📂 Web               # (React/Blazor Frontend)
 ┃ ┣ 📂 Events            # (Publicadores e Consumidores de eventos)
 ┃ ┣ 📂 Tests             # (Testes Unitários e Integração)
 ┃ ┗ 📂 Docs              # (Documentação e guias)
 ┣ 📜 docker-compose.yml  # Configuração do Docker
 ┣ 📜 README.md           # Documentação
 ┣ 📜 azure-pipelines.yml # CI/CD no Azure DevOps
```

---

## 📦 Estrutura do Projeto
✅ **Autenticação** com Azure Entra ID (OAuth 2.0 + OpenID Connect)  
✅ **Repositório de usuários** sincronizado com Azure  
✅ **Event-Driven Architecture** para integração assíncrona  
✅ **Banco de Dados SQL Server** gerenciado pelo EF Core  
✅ **Logs e métricas** centralizados no Application Insights  
✅ **Painel de visualização de dados** interativo com React/Blazor  

---

## 🛠️ Instalação
### 1️⃣ Pré-requisitos
Antes de começar, você precisará instalar os seguintes recursos:
- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- [Docker](https://www.docker.com/)
- [Node.js](https://nodejs.org/) (se for usar React)
- Conta no **Azure** com permissões para configurar **Azure Entra ID, Service Bus e SQL Server**  

### 2️⃣ Clone o Repositório
```bash
 git clone https://github.com/seuusuario/SafeAuth360.git
 cd SafeAuth360
```

### 3️⃣ Configure as Variáveis de Ambiente
Crie um arquivo **.env** com as credenciais do Azure:
```ini
AZURE_TENANT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
AZURE_CLIENT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
AZURE_CLIENT_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxx
AZURE_SERVICE_BUS_CONNECTION_STRING=xxxxx
SQL_SERVER_CONNECTION_STRING=xxxxx
```

### 4️⃣ Executando o Backend
```bash
 cd src
 dotnet restore
 dotnet run
```

### 5️⃣ Executando o Frontend (React)
```bash
 cd web
 npm install
 npm start
```

---

## 📌 Configuração do Azure
### 🔹 Registrar Aplicação no Azure Entra ID
1. Acesse o **[Azure Portal](https://portal.azure.com/)**  
2. Vá para **Azure Entra ID > App Registrations > New Registration**  
3. Adicione as permissões necessárias:
   - `User.Read.All`
   - `Directory.Read.All`
   - `AuditLog.Read.All`
4. Gere o **Client Secret** e copie o **Client ID**

---

## 📢 Contribuição
Contribuições são bem-vindas! Para colaborar:
1. Faça um **fork** do repositório  
2. Crie uma **branch** (`feature/nova-funcionalidade`)  
3. Envie um **Pull Request**  

---

## 📄 Licença
Este projeto está licenciado sob a **MIT License**. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 📌 Contato
📧 Email: `seuemail@exemplo.com`  
🌐 LinkedIn: [Seu Perfil](www.linkedin.com/in/claudio-soares-da-costa-junior-b7b06833)  
📂 GitHub: [Seu GitHub](https://github.com/clacostta)  

---

## 🚀 SafeAuth360 - Segurança e Monitoramento Inteligente no Azure!
🔐 **Proteja seus acessos. Monitore seus usuários. Automatize insights.** 🚀
