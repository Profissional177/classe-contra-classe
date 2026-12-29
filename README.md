# ✊ Classe contra Classe — o blog da luta amiga

Blog de luta de classes **single-file** (HTML + CSS + JS puros), custo R$ 0/mês,
com publicação exclusiva para a administração. Identidade visual extraída do flyer
(neo-brutalismo amigável: creme, rosa, âmbar, bordas grossas e sombras duras).

## 🌐 URL do site (GitHub Pages)

```
https://profissional177.github.io/classe-contra-classe/
```

## 🚀 Como publicar (uma única vez)

### Opção A — pelo navegador (sem terminal)
1. Acesse **github.com/new** e crie o repositório **`classe-contra-classe`** (público, sem README).
2. Na página do repositório, clique em **“uploading an existing file”** e arraste os
   arquivos desta pasta: `index.html`, `404.html`, `README.md`, `RELATORIO-FINAL.md`.
   (O `.nojekyll` é opcional — se seu gerenciador mostrar arquivos ocultos, inclua.)
   Confirme em **Commit changes**.
3. Vá em **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` · pasta `/ (root)` → **Save**.
4. Em 1–2 minutos o blog estará no ar na URL acima. ✊

### Opção B — pelo terminal (git)
```bash
cd classe-contra-classe
git remote add origin https://github.com/Profissional177/classe-contra-classe.git
git push -u origin main
```
Depois faça uma vez o passo 3 (Settings → Pages → main / root).

## ✏️ Como atualizar o blog

- **Conteúdo:** entre numa cópia local, abra o menu **Admin** (senha de demonstração
  `luta2026`), edite/publique pelo painel — os posts ficam salvos no seu navegador
  (localStorage). Para publicar para todos os leitores, edite o conteúdo inicial no
  `index.html` (função `seedPosts`) ou conecte um CMS Git-based (Decap CMS, open source).
- **Código:** altere `index.html` e faça commit + push (ou novo upload).

## 🔒 Administração (demonstração)

- Painel: `#/admin` · senha: **`luta2026`**
- Só o admin cria, edita, publica e exclui posts; rascunhos não aparecem para leitores.
- Em produção com autenticação real de administrador, use um CMS baseado em Git
  (Decap CMS + Git Gateway / OAuth do GitHub) — continua custo zero.

## 📁 Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | O site completo (HTML + CSS + JS inline; únicos recursos externos: Google Fonts) |
| `404.html` | Redireciona rotas inexistentes para a home |
| `.nojekyll` | Desativa o processamento Jekyll do GitHub Pages (opcional) |
| `RELATORIO-FINAL.md` | Relatório dos 13 agentes (identidade visual, LGPD, métricas) |
| `README.md` | Este arquivo |

## 🛡️ LGPD

Sem cadastro de leitores, sem cookies de terceiros, sem analytics. Dados ficam apenas
no navegador do próprio usuário, com botão de exclusão em **Privacidade**.
