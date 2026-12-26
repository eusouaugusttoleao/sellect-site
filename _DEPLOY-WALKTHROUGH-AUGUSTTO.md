# Deploy Sellect Site v1 · Walkthrough Augustto

**Tempo total estimado: 25-40 minutos** (10min Cloudflare + 5min Pages + 15-20min DNS).

---

## 0 · O que já está pronto (eu fiz)

✅ 7 páginas HTML (Home · Manifesto · Método · Pacotes · Casos · Sobre · Contato)
✅ Design system completo aplicado (Ganieo + Barlow Condensed self-hosted, paleta signature, gradient 135deg)
✅ Form de contato funcional (qualifica em 3 perguntas + abre WhatsApp wa.me)
✅ Repo público no GitHub: <https://github.com/eusouaugusttoleao/sellect-site>
✅ Cloudflare Pages config files: `_headers` (security + cache), `_redirects` (HTTPS canonical), `CNAME`, `sitemap.xml`, `robots.txt`, `404.html`

❌ **Pendente VOCÊ executar:** registrar domínio `sellectinteligencia.com.br`, conectar Cloudflare Pages ao repo, apontar DNS.

---

## 1 · Registrar o domínio (10 min · ~R$40/ano)

1. Abre <https://registro.br>
2. Login com seu CPF
3. Busca **`sellectinteligencia.com.br`**
4. Carrinho → "Registrar 1 ano" (~R$40)
5. Pagamento (cartão ou boleto)
6. Confirma e-mail de validação

> Se já estiver registrado por outro CPF, me avisa: a estratégia muda (negociar transferência ou escolher domínio alternativo). O `_redirects` e `CNAME` precisarão de ajuste.

---

## 2 · Criar projeto Cloudflare Pages (5 min)

1. Abre <https://dash.cloudflare.com>
2. Login (cria conta se não tiver · gratuito · usa mesmo e-mail dos outros sites teus)
3. Menu lateral: **Workers & Pages** → **Create application** → aba **Pages** → **Connect to Git**
4. **Authorize Cloudflare** no GitHub se for a primeira vez
5. Escolhe o repo **`eusouaugusttoleao/sellect-site`**
6. Setup do build:
   - **Project name:** `sellect-site`
   - **Production branch:** `main`
   - **Framework preset:** None
   - **Build command:** (deixa vazio)
   - **Build output directory:** `/`
7. **Save and Deploy**
8. Aguarda ~30s · deploy sai com URL preview tipo `sellect-site.pages.dev` · clica e confere

> A partir desse ponto, **todo push em `main` no GitHub deploya automaticamente** (~30s). Eu posso continuar editando o site daqui que sai live sem você fazer nada.

---

## 3 · Adicionar Cloudflare como DNS do domínio (10-15 min)

1. No dashboard Cloudflare: **Websites** (menu lateral) → **Add a site**
2. Digita `sellectinteligencia.com.br` → **Continue**
3. Escolhe plano **Free** → **Continue**
4. Cloudflare mostra **2 nameservers** tipo:
   - `xxx.ns.cloudflare.com`
   - `yyy.ns.cloudflare.com`
5. **Copia esses 2 nameservers** (vai precisar agora)
6. Volta no <https://registro.br>:
   - Painel → meu domínio → **DNS** → **Alterar servidores DNS**
   - Cola os 2 nameservers da Cloudflare (substitui os que estiverem lá)
   - **Salvar**
7. Volta na Cloudflare → clica **Check nameservers**
8. Propagação leva de 5min a 2h · normalmente em ~15min Cloudflare envia e-mail "Active"

---

## 4 · Conectar domínio custom ao Pages (5 min)

1. Cloudflare dashboard → **Workers & Pages** → projeto `sellect-site`
2. Aba **Custom domains** → **Set up a custom domain**
3. Digita `sellectinteligencia.com.br` → **Continue** → **Activate domain**
4. Cloudflare cria os registros DNS automaticamente (CNAME · A · AAAA)
5. Aguarda SSL provisionar (~2-5min)
6. Repete pra `www.sellectinteligencia.com.br` (vai redirecionar pro apex pelo `_redirects`)
7. Testa <https://sellectinteligencia.com.br> → deve carregar a home

---

## 5 · Smoke test pós-deploy (5 min)

Abre essas 7 URLs em sequência e checa se carregam:

- [ ] <https://sellectinteligencia.com.br>
- [ ] <https://sellectinteligencia.com.br/manifesto/>
- [ ] <https://sellectinteligencia.com.br/metodo/>
- [ ] <https://sellectinteligencia.com.br/pacotes/>
- [ ] <https://sellectinteligencia.com.br/casos/>
- [ ] <https://sellectinteligencia.com.br/sobre/>
- [ ] <https://sellectinteligencia.com.br/contato/>

Mais 2 testes específicos:
- [ ] **404 custom:** abre <https://sellectinteligencia.com.br/nao-existe> · deve mostrar a página 404 com brand (não a página padrão do Cloudflare)
- [ ] **Form WhatsApp:** abre `/contato/`, preenche 3 perguntas + nome/empresa/WhatsApp, submete → deve abrir `wa.me/5547997864782` com mensagem pronta. **⚠️ Esse número é PLACEHOLDER** (peguei do contato AURA). Antes de divulgar o site, me avisa qual número oficial vai receber qualificação (Talitta? Gabriel? novo?) que eu troco e refaço push.

---

## 6 · Pendências v1.5 (depois de tudo no ar)

| Item | Quem |
|---|---|
| Confirmar número WhatsApp oficial do `/contato/` | Augustto |
| Foto real dos 3 clientes em `/casos/` (Henrick, Luis Felipe, Alessandro) | Augustto pede autorização |
| Plausible analytics (privacy-friendly · sem cookie banner) | Eu adiciono quando você decidir |
| Substituir isotipo SVG improvisado pelo vetor oficial do PEV 2024 | Eu, quando você liberar o `.ai` ou `.svg` oficial |
| Imagens OG dinâmicas por página | v1.5 |
| Sellect na pasta `~/Desktop/sellect-inteligencia/06-operacao-interna/` referenciada como "site live" | Eu, depois do go-live |

---

## 7 · Diagnóstico se algo der ruim

| Sintoma | Causa provável | Solução |
|---|---|---|
| `sellectinteligencia.com.br` não carrega | Nameservers ainda propagando | Espera até 2h · checa em <https://dnschecker.org> |
| Site carrega mas "Not Secure" | SSL ainda provisionando | Espera ~5min após Custom Domain ativar |
| Fontes Ganieo não aparecem (texto vira Times) | Cache do browser | Hard reload (Cmd+Shift+R) |
| Form abre WhatsApp mas mensagem vai pro número errado | Telefone hardcoded no JS | Me avisa o número correto que eu corrijo + faço push |
| Página 404 mostra design da Cloudflare | `404.html` não foi servido | Confirma que está na raiz do output directory |

---

## Resumo do que você precisa fazer

1. Registrar domínio no registro.br (R$40 · 10min)
2. Criar projeto Pages conectado ao GitHub (5min)
3. Adicionar Cloudflare como DNS (15min · propagação automática)
4. Conectar custom domain (5min)
5. Testar as 6 URLs (5min)
6. Me avisar o número WhatsApp oficial pro form (1min)

**Total real do seu tempo: ~30 min de ação manual.** O resto é espera de propagação DNS.

---

## Como me chamar pra continuar

Quando quiser que eu mexa no site (texto, novas páginas, ajustes), abre esse mesmo terminal Claude Code aqui — eu já sei o caminho do repo (`~/Desktop/sellect-site-v1/`) e como faço o push pra o site atualizar sozinho.

---

© 2027 Sellect Inteligência · v1
