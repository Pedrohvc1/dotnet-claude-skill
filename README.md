# 🛠️ .NET Backend Skill para Claude Code

Uma skill para o [Claude Code](https://docs.anthropic.com/en/docs/claude-code) focada em desenvolvimento backend com .NET 8 e .NET 10, cobrindo Clean Architecture, DDD, CQRS, TDD, JWT, Swagger, Docker, GitHub Actions, PostgreSQL e Oracle.

---

## 📦 O que está incluído

- ✅ Clean Architecture (4 camadas)
- ✅ DDD (Entidades, Value Objects, Agregados, Eventos de Domínio)
- ✅ CQRS com MediatR + Pipeline Behaviors
- ✅ Padrão Controller → Handler → Repository
- ✅ Princípios SOLID na prática
- ✅ TDD com xUnit + Moq + FluentAssertions
- ✅ EF Core com PostgreSQL e Oracle
- ✅ Autenticação JWT
- ✅ Swagger / OpenAPI (nativo no .NET 10)
- ✅ Docker + docker-compose
- ✅ CI/CD com GitHub Actions
- ✅ Regras de estilo de código

---

## ✅ Pré-requisitos

Certifique-se de ter instalado:

- [Node.js](https://nodejs.org) v18+
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — instale com:

```bash
npm install -g @anthropic/claude-code
```

---

## 🚀 Instalação

Dentro da pasta do seu projeto .NET, execute:

```bash
npx skills add https://github.com/Pedrohvc1/dotnet-claude-skill --skill dotnet-backend
```

Isso criará o arquivo `.claude/skills/dotnet-backend.md` no seu projeto.

### Instalação global (opcional)

Para deixar a skill disponível em todos os seus projetos sem precisar rodar o comando a cada vez:

```bash
npx skills add https://github.com/Pedrohvc1/dotnet-claude-skill --skill dotnet-backend --global
```

---

## 💡 Como usar

Abra o Claude Code dentro da pasta do seu projeto:

```bash
claude
```

A skill é carregada automaticamente. Agora você pode pedir ao Claude coisas como:

```
Cria um CRUD de Product seguindo a arquitetura da skill
```
```
Gera os testes unitários para o CreateProductHandler
```
```
Configura o DbContext para PostgreSQL conforme a skill
```
```
Cria um comando CQRS para cadastrar um novo usuário
```
```
Implementa o repositório de Order seguindo os princípios SOLID
```

---

## 🔄 Atualizando a skill

Sempre que este repositório for atualizado, execute o seguinte comando dentro do seu projeto para obter a versão mais recente:

```bash
npx skills update dotnet-backend
```

---

## 📁 Estrutura do repositório

```
.
├── skill.json   → Metadados e configuração da skill
├── skill.md     → Conteúdo completo da skill (arquitetura, padrões, exemplos)
└── README.md    → Este arquivo
```

---

## 🤝 Contribuindo

Sinta-se à vontade para abrir issues ou pull requests para sugerir melhorias, adicionar novos padrões ou atualizar versões de pacotes.

---

## 📄 Licença

MIT
