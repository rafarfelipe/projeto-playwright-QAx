# 🚀 Mark L - Gerenciador de Tarefas

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)
[![Playwright](https://img.shields.io/badge/Playwright-1.60.0-blue.svg)](https://playwright.dev/)

> Uma aplicação full-stack para gerenciamento de tarefas com testes E2E robustos usando Playwright.

## 📋 Índice

- [Sobre](#-sobre)
- [Tecnologias](#-tecnologias)
- [Funcionalidades](#-funcionalidades)
- [Instalação](#-instalação)
- [Como Usar](#-como-usar)
- [Testes](#-testes)
- [Endpoints da API](#-endpoints-da-api)
- [Estrutura de Arquivos](#-estrutura-de-arquivos)
- [Contribuindo](#-contribuindo)
- [Licença](#-licença)

## 🎯 Sobre

O Mark L é um gerenciador de tarefas simples e eficiente, construído com arquitetura full-stack. A aplicação permite criar, listar, atualizar e excluir tarefas, com uma interface limpa e testes automatizados garantindo qualidade e confiabilidade.

### ✨ Principais Características

- ✅ **API RESTful** - Backend com Node.js, Express e TypeORM
- 🎨 **Frontend Responsivo** - Interface web moderna e intuitiva
- 🧪 **Testes E2E Completos** - Cobertura total com Playwright
- 🔄 **Multi-Browser** - Testes em Chrome, Firefox, Safari e Mobile
- 📱 **Mobile First** - Design responsivo para todos os dispositivos
- ⚡ **Performance** - Banco de dados SQLite rápido e confiável
- 🔒 **Validação** - Dados validados com YUP no backend

## 🛠️ Tecnologias

### Backend
- **Node.js** - Runtime JavaScript
- **Express.js** - Framework web minimalista
- **TypeORM** - ORM para gerenciamento de banco de dados
- **Better-SQLite3** - Banco de dados SQLite rápido
- **YUP** - Validação de dados
- **UUID** - Geração de IDs únicos
- **CORS** - Habilita requisições cross-origin

### Frontend
- **HTML5** - Semântica e acessibilidade
- **CSS3** - Estilização moderna
- **Inter Font** - Fonte profissional do Google Fonts
- **JavaScript Vanilla** - Lógica otimizada e performática

### Testes
- **Playwright** - Testes de end-to-end
- **Multi-Browsers** - Chrome, Firefox, Safari, Mobile Chrome/Safari
- **HTML Reporter** - Relatórios visuais detalhados

## 🚀 Instalação

### Pré-requisitos

- Node.js >= 18.0.0
- npm >= 8.0.0
- npx (vem com npm)

### Clone o Repositório

```bash
git clone <seu-repositorio>
cd projeto-playwright-QAx
```

### Instale as Dependências

```bash
# Instalar dependências do projeto principal
npm install

# Instalar dependências da API
cd apps/api
npm install

# Instalar dependências do frontend
cd ../apps/web
npm install

# Voltar ao diretório raiz
cd ../..
```

### Instale os Browsers do Playwright

```bash
npx playwright install
```

## 🎮 Como Usar

### 1. Iniciar os Serviços

```bash
# Iniciar a API (porta 3333)
cd apps/api
npm start

# Em outro terminal, iniciar o frontend (porta 3000)
cd ../apps/web  
npm start
```

### 2. Acessar a Aplicação

- Frontend: http://localhost:3000
- API: http://localhost:3333

### 3. Usar a Aplicação

1. Abra http://localhost:3000 no navegador
2. Veja a interface do gerenciador de tarefas
3. Crie novas tarefas, marque como concluídas ou exclua

## 🧪 Testes

### Executar Todos os Testes

```bash
npx playwright test
```

### Executar Testes em Específico

```bash
# Apenas testes de tarefas
npx playwright tests/tasks.spec.ts

# Apenas testes de home
npx playwright tests/home.spec.ts
```

### Executar Testes com Relatório HTML

```bash
npx playwright test --reporter=html
```

O relatório será gerado em `playwright-report/index.html`

### Executar Testes em Específico Navegador

```bash
# Apenas Chrome
npx playwright test --project=chromium

# Apenas Firefox  
npx playwright test --project=firefox

# Apenas Mobile
npx playwright test --project="Mobile Chrome"
```

## 🔌 Endpoints da API

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `POST` | `/tasks` | Criar nova tarefa |
| `GET` | `/tasks` | Listar todas as tarefas |
| `PUT` | `/tasks/:id` | Atualizar status da tarefa |
| `DELETE` | `/tasks/:id` | Excluir tarefa por ID |
| `DELETE` | `/helper/tasks` | Excluir tarefa por nome (dev) |

### Exemplos de Requisições

#### Criar Tarefa
```bash
curl -X POST http://localhost:3333/tasks \
  -H "Content-Type: application/json" \
  -d '{"name":"Estudar Playwright","is_done":false}'
```

#### Listar Tarefas
```bash
curl http://localhost:3333/tasks
```

#### Atualizar Tarefa
```bash
curl -X PUT http://localhost:3333/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"is_done":true}'
```

#### Excluir Tarefa
```bash
curl -X DELETE http://localhost:3333/tasks/1
```

## 📁 Estrutura de Arquivos

```
projeto-playwright-QAx/
├── apps/
│   ├── api/                 # Backend
│   │   ├── src/
│   │   │   ├── controllers/ # Controladores
│   │   │   ├── database/    # Configuração DB
│   │   │   ├── models/      # Models TypeORM
│   │   │   ├── repositories/# Repositories
│   │   │   ├── errors/      # Handlers de erro
│   │   │   ├── app.js       # App Express
│   │   │   ├── routes.js    # Rotas
│   │   │   └── server.js    # Servidor
│   │   ├── package.json
│   │   └── ormconfig.json
│   └── web/                 # Frontend
│       ├── index.html       # HTML principal
│       ├── assets/          # Assets compilados
│       └── package.json
├── tests/                   # Testes E2E
│   ├── fixtures/            # Dados de teste
│   ├── support/            # Helpers e Page Objects
│   ├── home.spec.ts        # Testes de home
│   └── tasks.spec.ts       # Testes de tarefas
├── playwright.config.ts    # Configuração Playwright
├── package.json            # Configuração raiz
└── .env                    # Variáveis de ambiente
```

## 📊 Estratégia de Testes

### Page Objects Pattern
Os testes utilizam o padrão Page Objects para melhor organização:

```typescript
// tests/support/pages/tasks/index.ts
export class TasksPage {
  constructor(private page: Page) {}
  
  async go() {
    await this.page.goto('http://localhost:3000')
  }
  
  async create(task: TaskModel) {
    // Implementação
  }
  
  async shouldHaveText(taskName: string) {
    // Verificação
  }
}
```

### Fixtures e Dados de Teste
Dados de teste centralizados em `fixtures/tasks.json`:

```json
{
  "success": {
    "name": "Estudar Playwright",
    "is_done": false
  },
  "duplicate": {
    "name": "Estudar Playwright", 
    "is_done": false
  }
}
```

## 🚀 Contribuindo

Contribuições são sempre bem-vindas! Aqui estão algumas maneiras de ajudar:

1. **Faça um Fork** do projeto
2. **Crie uma Branch** para sua feature: `git checkout -b feature/nova-funcionalidade`
3. **Faça Commit** de suas mudanças: `git commit -am 'Adiciona nova funcionalidade'`
4. **Push** para a branch: `git push origin feature/nova-funcionalidade`
5. **Abra um Pull Request**

### Diretrizes de Contribuição

- Siga o código de conduta
- Mantenha o código limpo e comentado
- Adicione testes para novas funcionalidades
- Atualize a documentação quando necessário

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🤝 Contato

**Rafael Felipe**

- LinkedIn: [seu-linkedin](https://www.linkedin.com/in/rafaelrfelipe/)
- Email: [seu-email](mailto:rafarfelipe91@gmail.com.com)

---

⭐ Se este projeto te ajudou, considere dar uma star!