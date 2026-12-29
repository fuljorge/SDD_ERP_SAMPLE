# SDD ERP Sample

Projeto de exemplo (sample) demonstrando a metodologia **spec-driven Development**: um ERP para
um brechó fictício — e-commerce + backoffice administrativo + cadastro de produtos assistido
por IA.

Este projeto segue a metodologia **spec-driven development**: nenhuma funcionalidade é
implementada sem uma spec correspondente em [`specs/`](specs/), e todas as specs devem estar
em conformidade com os princípios definidos em
[`memory/constitution.md`](memory/constitution.md).

## Estrutura

```
SDD_ERP_SAMPLE/
├── LICENSE
├── README.md
├── Especificação Funcional e Técnica — SDD ERP Sample.md         # documento fonte original (v1.0)
├── Especificação Funcional e Técnica — SDD ERP Sample (v1.1).md  # revisão (Azure Blob Storage)
│
├── memory/                          # princípios e decisões inegociáveis do projeto
│   ├── constitution.md
│   ├── constitution_update_checklist.md
│   ├── decisions.md
│   └── glossary.md
│
├── specs/                           # uma pasta por domínio funcional (spec + plan + tasks)
│   ├── 001-autenticacao/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── tasks.md
│   ├── 002-usuarios/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── tasks.md
│   ├── 003-categorias/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── tasks.md
│   ├── 004-sku/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── tasks.md
│   ├── 005-produtos-cadastro-manual/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── tasks.md
│   ├── 006-produtos-cadastro-ia/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── tasks.md
│   ├── 007-imagens/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── tasks.md
│   ├── 008-auditoria/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── tasks.md
│   └── 009-dashboard/
│       ├── spec.md
│       ├── plan.md
│       └── tasks.md
│
├── backend/                         # API Fastify + TypeScript + MongoDB
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── server.ts
│       ├── database/                # conexão e client MongoDB
│       ├── middleware/               # auth, error handling, etc.
│       ├── modules/                  # módulos de domínio (feature-first)
│       ├── plugins/                  # plugins Fastify (cors, cookie, multipart, rate-limit...)
│       ├── repositories/             # acesso a dados (MongoDB)
│       ├── routes/                   # definição de rotas HTTP
│       ├── schemas/                  # validação Zod (request/response)
│       └── services/                 # regras de negócio
│
├── frontend/                        # React + Vite + TypeScript (backoffice + e-commerce)
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── src/
│       ├── app/                      # App.tsx, main.tsx, providers, roteamento raiz
│       ├── components/               # componentes de UI reutilizáveis
│       ├── features/                 # módulos de feature (feature-first)
│       ├── hooks/                    # hooks compartilhados
│       ├── layouts/                  # layouts de página (backoffice, e-commerce)
│       ├── pages/                    # páginas/rotas
│       ├── schemas/                  # validação Zod (formulários)
│       ├── services/                 # chamadas HTTP / integração com a API
│       └── types/                    # tipos TypeScript compartilhados no front
│
└── shared/                          # schemas/types Zod compartilhados entre front e back
    ├── schemas/
    └── types/
```

## Ordem de leitura recomendada

1. [`memory/constitution.md`](memory/constitution.md) — princípios e restrições do projeto.
2. `specs/001-autenticacao` → `009-dashboard` — specs do MVP (fase 1 e 2 do roadmap), na
   ordem de dependência indicada em cada spec.
3. Documento fonte (`Especificação Funcional e Técnica...md`) — referência histórica completa;
   em caso de conflito, a constituição e as specs prevalecem.

## Como rodar (após `npm install` em cada pacote)

```bash
# Backend
cd backend
cp .env.example .env   # preencher MONGODB_URI, JWT secrets, AI_API_KEY, Azure Storage
npm install
npm run dev             # http://localhost:3333

# Frontend
cd frontend
npm install
npm run dev              # http://localhost:5173
```

## Escopo do MVP

Login, Dashboard, Usuários, Categorias, Produtos (cadastro manual e por IA), SKU automático,
upload de imagens, edição de produto, busca, controle de status e auditoria básica. Detalhes
completos em [`memory/constitution.md`](memory/constitution.md#4-escopo-do-mvp).

## Autoria

Fulvio Jorge da Silva
Email: fuljorge@gmail.com
Telefone: +55 (11) 996.122.471

## Licença

Distribuído sob a licença MIT — veja [`LICENSE`](LICENSE) para detalhes.
