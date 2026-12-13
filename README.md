# My Wallet Buddy: API

API para controlar os gastos de uma pessoa ou de uma família: transações, cartões de crédito, contas do mês e metas em conjunto.

![Documentação da API no Swagger](docs/swagger.png)

**Tecnologias:** NestJS, TypeScript, PostgreSQL, TypeORM, Docker e Jest.

## O que dá para fazer

| Módulo | Função |
|---|---|
| `transactions` | Registrar entradas e saídas, pessoais ou de um grupo |
| `groups` | Criar o grupo da família e adicionar membros por e-mail |
| `credit-cards` | Cadastrar cartões e compras à vista, parceladas ou recorrentes |
| `monthly-bills` | Controlar as contas fixas e marcar o que foi pago em cada mês |
| `goals` | Criar metas com prazo, itens e contribuição de cada participante |
| `users` | Cuidar da conta e do acesso premium, com validação da assinatura no Google Play |
| `auth` | Entrar com senha e código por e-mail, ou com Google |

## Como o login funciona

```mermaid
sequenceDiagram
  participant A as App
  participant API
  participant E as E-mail
  A->>API: e-mail e senha
  API->>E: código de 6 dígitos (vale 5 minutos)
  A->>API: código
  API-->>A: token JWT
  A->>API: demais rotas, com o token
```

Cuidados de segurança:

- **Senhas** guardadas com bcrypt.
- **Código:** 5 erros seguidos bloqueiam as tentativas por 10 minutos.
- **Limite de requisições** em todas as rotas, menor nas de login e cadastro.
- **Ações sensíveis:** excluir a conta ou limpar os dados financeiros pede um novo código.
- **Rotas fechadas por padrão:** só as marcadas com `@Public()` dispensam o token.

## Como rodar

Requisitos: Node.js 20 ou 22 e Docker.

```bash
# 1. Configuração
cp .env.example .env

# 2. Banco de dados
docker compose up -d --wait db

# 3. API
npm install
npm run build
npm run migration:run:prod    # cria as tabelas
npm run start:dev
```

Abra http://localhost:3001/api/docs para testar as rotas no Swagger.

Sem um serviço de e-mail configurado, o código de login aparece no log da API.

### Comandos

| Comando | O que faz |
|---|---|
| `npm run start:dev` | Sobe a API e recarrega a cada mudança |
| `npm test` | Roda os testes, sem precisar do banco |
| `npm run migration:run:prod` | Aplica as migrations (depois do build) |
| `docker compose up --build` | Sobe a API e o banco em containers, sem o Swagger |

## Organização do código

```
src/
├─ domain/           entidades do negócio
├─ infrastructure/   banco, migrations e e-mail
├─ modules/          um módulo por assunto
│  └─ transactions/
│     ├─ api/        controller e validação dos dados
│     └─ use-cases/  uma classe por ação
└─ common, shared/   código compartilhado
```

## Limitações

- Os códigos de login ficam na memória da API. Com mais de uma instância, eles precisariam ir para um lugar comum, como o Redis.
- Os testes cobrem login, limites de requisição e regras de usuário. Transações, cartões e metas ainda não têm testes.

## Deploy

As variáveis de produção e os passos para a AWS estão em [DEPLOY.md](DEPLOY.md).
