# sellect-site · v1

Site institucional da **Sellect Inteligência**.

- **Domínio alvo:** [sellectinteligencia.com.br](https://sellectinteligencia.com.br)
- **Stack:** HTML estático puro · CSS variables · Vanilla JS
- **Hospedagem:** Cloudflare Pages
- **Versão:** v1 · 2026-06-30

---

## Estrutura

```
/
├── index.html           # Home
├── manifesto/           # Carta-aberta SOU SELLECT
├── metodo/              # 3 verbos · 4 etapas · stats
├── pacotes/             # 3 formatos de atuação · base de entregáveis
├── casos/               # 3 casos detalhados
├── sobre/               # Augustto + ecossistema
├── contato/             # Form qualificador → WhatsApp wa.me
├── 404.html             # Página de erro custom
├── CNAME                # Domínio canônico
├── _headers             # Security headers + cache (Cloudflare Pages)
├── _redirects           # HTTPS canonical (Cloudflare Pages)
├── robots.txt           # Indexação aberta
├── sitemap.xml          # 7 URLs
└── assets/
    ├── tokens.css       # Design tokens W3C → CSS vars
    ├── site.css         # Stylesheet principal
    ├── fonts/           # Ganieo self-hosted (Bold · Medium · Regular)
    └── logo/            # Marca (PNG fallback)
```

---

## Fontes consumidas

- `~/Desktop/sellect-inteligencia/04-metodologia/01-branding/01-manifesto/MANIFESTO-SELLECT-v1.md`
- `~/Desktop/sellect-inteligencia/04-metodologia/01-branding/02-posicionamento/LEITURA-ICP-SELLECT-v1.md`
- `~/Desktop/sellect-inteligencia/04-metodologia/01-branding/03-copy/COPY-HOMEPAGE-v1.md`
- `~/Desktop/sellect-inteligencia/04-metodologia/01-branding/03-copy/SCRIPT-PITCH-CONSULTIVO-90s-v1.md`
- `~/Desktop/sellect-inteligencia/04-metodologia/01-branding/04-visual/tokens.json`
- `~/Desktop/sellect-inteligencia/04-metodologia/01-branding/05-arquitetura-site/ARQUITETURA-SITE-SELLECT-v1.md`

Qualquer divergência visual/textual entre o site e estes 6 artefatos é bug do site.

---

## Deploy local · preview

```bash
cd ~/Desktop/sellect-site-v1
python3 -m http.server 8787
# abre http://localhost:8787
```

---

## Deploy Cloudflare Pages · primeiro

Ver `_DEPLOY-WALKTHROUGH-AUGUSTTO.md` para passo-a-passo.

Resumo:
1. Push deste repo pro GitHub
2. Cloudflare dashboard → Pages → Create project → Connect to GitHub → escolher `sellect-site`
3. Build command: (vazio · é estático)
4. Output directory: `/`
5. Deploy
6. Add custom domain `sellectinteligencia.com.br`
7. Apontar nameservers do registro.br pra Cloudflare

---

## Checklist anti-IA (Sistema Visual §12)

Aplicado em toda página:
- Zero em-dash decorativo
- Zero emoji em peça formal
- Zero `#000000` ou `#FFFFFF` puros (exceto form input)
- Zero ícone fora do pack proprietário/Lucide
- Zero gradient fora de `135deg`
- Zero Ganieo abaixo de 24px
- Zero clichê textual (`transforme`, `imagine que`, `alavanque`, `destrave`)
- Zero layout cookie-cutter SaaS

---

## To-do v1.5 (próxima iteração)

- Substituir telefone hardcoded em `/contato/` (placeholder atual) pelo número oficial de qualificação (Talitta · Gabriel)
- Imagens reais dos 3 clientes em `/casos/` (autorização pendente)
- Plausible analytics
- OG images dinâmicas
- Manifesto: substituir `<svg>` isotipo improvisado pelo SVG oficial vetorial do PEV 2024
- Versão pt-BR + en-US

---

© 2027 Sellect Inteligência · Augustto Leão · Balneário Camboriú / SC
