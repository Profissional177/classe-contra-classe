# 🐾 gatinhosfofinhosblog

Blog de gatos **Ronrom** — site estático de arquivo único, custo R$ 0/mês,
com publicação exclusiva para a administração.

## 🌐 URL do site (GitHub Pages)

```
https://profissional177.github.io/gatinhosfofinhosblog/
```

## 🚀 Como publicar (uma única vez)

### Opção A — pelo navegador (sem terminal)
1. Acesse **github.com/new**, crie o repositório **`gatinhosfofinhosblog`** (público).
2. Na página do repositório, clique em **“uploading an existing file”** e arraste
   os arquivos desta pasta: `index.html`, `404.html`, `.nojekyll`, `README.md`, `RELATORIO-FINAL.md`.
   Confirme em **Commit changes**.
3. Vá em **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` · pasta `/ (root)` → **Save**.
4. Em 1–2 minutos o site estará no ar na URL acima. 🎉

### Opção B — pelo terminal (git)
```bash
cd gatinhosfofinhosblog
git remote add origin https://github.com/Profissional177/gatinhosfofinhosblog.git
git push -u origin main
```
Depois faça uma vez o passo 3 (Settings → Pages → main / root).

## ✏️ Como atualizar o blog

- **Conteúdo:** entre numa cópia local do site, abra o menu **Admin** (senha de
  demonstração `ronrom2026`), edite/publique pelo painel — os posts ficam salvos no
  seu navegador (localStorage). Para publicar para todos os leitores, edite o
  conteúdo inicial no `index.html` (função `seedPosts`) ou, no futuro,
  conecte um CMS Git-based (Decap CMS, open source) ao repositório.
- **Código:** altere `index.html` e faça commit + push (ou novo upload).

## 🔒 Administração (demonstração)

- Painel: `#/admin` · senha: `ronrom2026`
- Só o admin cria, edita, publica e exclui posts; rascunhos não aparecem para leitores.
- Para produção com autenticação real de administrador, use um CMS baseado em Git
  (Decap CMS + Git Gateway / OAuth do GitHub) — continua custo zero.

## 📁 Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | O site completo (HTML + CSS + JS inline, sem dependências externas) |
| `404.html` | Redireciona rotas inexistentes para a home |
| `.nojekyll` | Desativa o processamento Jekyll do GitHub Pages |
| `RELATORIO-FINAL.md` | Relatório dos 13 agentes (arquitetura, LGPD, métricas) |
| `README.md` | Este arquivo |

## 🛡️ LGPD

Nenhum dado de leitor é coletado; posts e consentimento ficam apenas no navegador
do próprio usuário, com botão de exclusão em **Privacidade**. Detalhes no
`RELATORIO-FINAL.md`.
