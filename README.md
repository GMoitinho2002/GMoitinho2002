<p align="center">
  <img src="./assets/profile-banner.svg" width="960" alt="Gustavo Moitinho — Desenvolvedor Full Stack">
</p>

<p align="center">
  <a href="https://github.com/GMoitinho2002/PulsoIO"><strong>⚡ Pulso I/O</strong></a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/gustavo-moitinho-3981131a2/"><strong>LinkedIn ↗</strong></a>
</p>

## 💼 Experiência profissional

Sou **Desenvolvedor Full Stack na Ravex**, com experiência em desenvolvimento e sustentação de aplicações, construção de APIs REST e integração entre sistemas. Atuo também na investigação de falhas em produção, da análise da causa à validação da correção.

Tenho **experiência em segurança cibernética**, incluindo análise de problemas de comunicação HTTPS/TLS em integrações. Já diagnostiquei falhas de handshake relacionadas ao suporte a SNI em clientes que utilizavam versões antigas do OpenSSL.

## 🎓 Formação e competências

- **Análise e Desenvolvimento de Sistemas** · Formação concluída
- **Engenharia de Software** · Em andamento

| Área | Tecnologias e práticas |
| :--- | :--- |
| ⚙️ **Backend** | C#, .NET, ASP.NET Core, Java, Entity Framework Core e APIs REST |
| 🖥️ **Frontend** | Angular, TypeScript, HTML e CSS |
| 🗄️ **Banco de dados** | PostgreSQL, SQL Server e MySQL |
| 🛡️ **Segurança cibernética** | HTTPS/TLS, diagnóstico de falhas de handshake e autenticação JWT |
| 🧰 **Ferramentas** | Git, GitHub, Azure, Docker e Postman |

## ⚡ Projeto em destaque · Pulso I/O

> [!TIP]
> **[Explore o código e as instruções para rodar o Pulso I/O ↗](https://github.com/GMoitinho2002/PulsoIO)**

Projeto autoral para administrar **clientes, ambientes e integrações**, com gestão de usuários e controle de acesso administrativo. Desenvolvido com **ASP.NET Core 10, Angular 22, PostgreSQL e EF Core**.

```mermaid
flowchart LR
    Web["Interface Angular"] --> API["ASP.NET Core"]
    API --> ID["Identidade"]
    API --> Admin["Administração"]
    ID --> DB[("PostgreSQL")]
    Admin --> DB
    classDef frontend fill:#123F45,color:#E4FFFA,stroke:#54E4CE
    classDef backend fill:#35215A,color:#F8F1FF,stroke:#AC87FF
    class Web frontend
    class API,ID,Admin,DB backend
```

<details>
<summary><strong>Ver decisões de arquitetura e segurança</strong></summary>

- **Monólito modular** com módulos de Identidade e Administração.
- **Persistência por módulo** com schemas e históricos de migrations separados no mesmo PostgreSQL.
- **Autenticação JWT** e acesso restrito às operações administrativas. Contas desativadas perdem o acesso inclusive em sessões abertas.
- **Testes automatizados no backend** e documentação local da API com OpenAPI e Swagger.

</details>

## 📂 Outros projetos

| Projeto | Escopo |
| :--- | :--- |
| [**TaskFlow**](https://github.com/GMoitinho2002/taskflow) | Aplicação full stack para gerenciar tarefas por prioridade e status. |
| [**HelpDesk API**](https://github.com/GMoitinho2002/helpdesk-api) | API de chamados com responsáveis, comentários e histórico. |
| [**Vehicle Control API**](https://github.com/GMoitinho2002/vehicle-control-api) | API para registrar posições, consultar históricos e identificar veículos sem comunicação. |
