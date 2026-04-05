# VERMESET — Deploy no Vercel

## Estrutura do projeto

```
vermeset-vercel/
├── vercel.json          ← configuração do Vercel
└── public/
    ├── index.html       ← site público (vermeset.html)
    └── dashboard.html   ← portal cliente/admin
```

## Como fazer o deploy

### Opção 1 — Vercel CLI (recomendado)

```bash
# Instalar Vercel CLI (se ainda não tiver)
npm i -g vercel

# Entrar na pasta do projeto
cd vermeset-vercel

# Fazer deploy
vercel

# Para produção
vercel --prod
```

### Opção 2 — Deploy pelo site do Vercel (sem CLI)

1. Acesse [vercel.com](https://vercel.com) e faça login
2. Clique em **"Add New Project"**
3. Escolha **"Deploy without Git"** ou suba via GitHub
4. Arraste a pasta `vermeset-vercel` para o painel
5. Clique em **Deploy**

### Opção 3 — Via GitHub

1. Crie um repositório no GitHub com o conteúdo desta pasta
2. No Vercel, importe o repositório
3. Configure:
   - **Framework Preset:** Other
   - **Output Directory:** `public`
4. Clique em **Deploy**

## URLs após o deploy

| Página        | URL                          |
|---------------|------------------------------|
| Site público  | `https://seu-dominio.vercel.app/`          |
| Portal/Dashboard | `https://seu-dominio.vercel.app/dashboard` |
| Alias alternativo | `https://seu-dominio.vercel.app/portal` |

## Domínio personalizado

No painel do Vercel → Settings → Domains → adicione seu domínio:
- Ex: `vermeset.com.br` ou `diegovermeset.com`

---
© 2026 Diego Vermeset · Templo Tattoo · Campo Grande MS
