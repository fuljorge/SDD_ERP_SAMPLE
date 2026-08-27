# SDD ERP Sample

Projeto de exemplo (sample) demonstrando a metodologia **spec-driven design**: um ERP para
um brechó fictício — e-commerce + backoffice administrativo + cadastro de produtos assistido
por IA.

Este projeto segue a metodologia **spec-driven development**: nenhuma funcionalidade é
implementada sem uma spec correspondente em [`specs/`](specs/), e todas as specs devem estar
em conformidade com os princípios definidos em
[`memory/constitution.md`](memory/constitution.md).

## Estrutura

```
SDD_ERP_SAMPLE/
├── memory/
│   └── constitution.md          # princípios inegociáveis do projeto
├── specs/                       # uma pasta por domínio funcional
│   ├── 001-autenticacao/
│   ├── 002-usuarios/
│   ├── 003-categorias/
│   ├── 004-sku/
│   ├── 005-produtos-cadastro-manual/
│   ├── 006-produtos-cadastro-ia/
│   ├── 007-imagens/
│   ├── 008-auditoria/
│   └── 009-dashboard/
├── backend/                     # API Fastify + TypeScript + MongoDB
│   └── src/
├── frontend/                    # React + Vite 8 + TypeScript
│   └── src/
├── shared/                      # schemas/types Zod compartilhados entre front e back
└── Especificação Funcional e Técnica — SDD ERP Sample.md   # documento fonte original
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
