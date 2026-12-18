# CEM do Brasil — Landing Page Medição de Ruído

Landing page estática (HTML + CSS + JS puro), construída a partir do layout `LP.pdf` com os ajustes do documento *Ajustes Landing Page - Cem do Brasil*.

```
index.html
assets/
  css/style.css   # layout fiel ao PDF (desktop 1920) + responsivo
  js/main.js      # animações de entrada, FAQ, máscara WhatsApp, formulário
  img/            # imagens extraídas do PDF (webp)
```

Para visualizar, basta abrir `index.html` no navegador.

## Publicação

Desde 24/11/2026 a página está na Cloudflare Pages, projeto `cemdobrasil`. Antes ficava na Vercel (time
claudev4mundim, projeto `cemdobrasil`, https://cemdobrasil.vercel.app).

| Endereço | Como chega |
|---|---|
| https://lp.ceminstrumentos.com.br | CNAME `lp` → `cemdobrasil.pages.dev` no DNS da HostGator; certificado emitido pela Cloudflare |
| https://cemdobrasil.pages.dev | endereço da Cloudflare, sempre ativo |

O site principal (`ceminstrumentos.com.br`) e o e-mail continuam na HostGator e não dependem deste repositório.

| Campo (Settings → Build) | Valor |
|---|---|
| Framework preset | None |
| Build command | `bash cloudflare/build.sh` |
| Build output directory | `dist` |
| Production branch | `claude/magical-cannon-vp0848` (a branch padrão deste repositório) |

Cada commit na branch padrão publica a página. Outra branch vira prévia pública em `<branch>.cemdobrasil.pages.dev`.

O [`cloudflare/build.sh`](cloudflare/build.sh) copia `index.html` e `assets/` para `dist/`, sem o README e
`cloudflare/`, e junta [`cloudflare/404.html`](cloudflare/404.html). Sem ela, a Cloudflare responde 200 com o
`index.html` em endereço que não existe.

Para ligar outro domínio: criar no DNS um CNAME desse nome para `cemdobrasil.pages.dev` e adicionar o nome em Custom
domains do projeto na Cloudflare.

## Ajustes aplicados

| Seção | Ajuste | Status |
|---|---|---|
| 1 · Hero | Texto "+15 anos" → **"+20 anos de atuação"** | ✅ |
| 1 · Hero | Nova imagem com os seis instrumentos: Defender 510, BDX II, SV 971, QUESTemp 34, GilAir Plus e calibrador SV 34B à direita | ✅ |
| 2 · Produtos | Imagem de acessórios exibida **completa** (sem corte) | ✅ |
| 2 · Produtos | Decibelímetro Instrutherm trocado pelo **SV 971A** | ✅ |
| 3 · Sobre | "15 anos" → **"20 anos"** | ✅ |
| 4 · Calibração | OK | ✅ |
| 5 · FAQ | OK | ✅ |
| 6 · Indicação técnica | Texto → **"Nós analisamos sua aplicação e te indicamos o instrumento adequado"** | ✅ |
| 6 · Indicação técnica | Imagem do especialista substituída pelo **SV 104 BIS** recortado, flutuando (animação contínua suave) | ✅ |

### Imagem do banner

`assets/img/hero-bg.webp` é a imagem final enviada pelo cliente ("Seis instrumentos industriais em destaque"). No CSS ela fica ancorada em `75% center` para manter todos os equipamentos visíveis em telas de notebook.

## Animações

Animações de entrada (fade/slide/zoom acionados ao entrar na tela via `IntersectionObserver`) e, a pedido do cliente, flutuação contínua do SV 104 BIS na seção de indicação técnica. Tudo respeita `prefers-reduced-motion`.

## Formulário

O formulário valida os campos no navegador e envia cada lead (`POST` `x-www-form-urlencoded`, sem preflight CORS) para o
webhook do n8n definido em `data-endpoint` no `<form id="form-indicacao">`:

| Peça | Onde |
|---|---|
| Webhook | `https://webhook.v4mundim.com/webhook/cem-lp-indicacao-tecnica` |
| Fluxo n8n | "LP - CEM do Brasil Indicação técnica → planilha (claude)", https://n8n.v4mundim.com/workflow/TSKe5r4ar2UMzFHz |
| Planilha | "Leads - LP Cem do Brasil", aba Página1 (gid 0), https://docs.google.com/spreadsheets/d/1J7CsDZuecbz59NJtcU5dVp8U15R0_pzooyU6uMopsBs — o n8n grava com a credencial "Google Felipe Sant'Anna", dona da planilha |

Campos enviados: `nome`, `email`, `whatsapp`, `tipo_avaliacao`, `norma`, as UTMs, `gclid` e `fbclid` da primeira página
vista na sessão, `pagina`, `referrer` e `suspeito` (`sim` quando o campo-isca escondido vem preenchido ou o envio
acontece menos de 3 s depois de a página abrir). Envio aceito dispara `generate_lead` no `dataLayer` para o GTM.
O webhook só devolve CORS para `lp.ceminstrumentos.com.br`, `cemdobrasil.pages.dev` e a prévia da branch
`claude/leads-planilha`; outro domínio precisa entrar em "Allowed Origins" no nó do webhook.

> As respostas das perguntas 02–05 do FAQ não constavam no PDF; foram redigidas com base nas informações da própria página e podem ser revisadas.
