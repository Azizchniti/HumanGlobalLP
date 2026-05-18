# Human Global Aesthetics Program — Landing Page

Site institucional e comercial do programa internacional orquestrado por Dr. Ivan Rollemberg & Dr. Daniel Garcia. Tour EUA · Junho 2026.

## Estrutura

```
landing-site/
├── index.html       ← Landing page (self-contained, 3.4 MB)
├── assets/          ← 15 imagens originais para edição/reuso
└── README.md
```

## Contato / CTAs

Todos os botões de contato e CTAs do site (Reservar vaga, Garantir minha vaga, Reservar Platinum/Diamond/Black, Falar com um consultor, footer) estão conectados ao WhatsApp **+55 11 93619-8192** com mensagem pré-preenchida específica para cada contexto. Ao clicar, abre conversa direta com esse número.

## Como abrir localmente

Basta dar dois cliques em `index.html` e abrirá no navegador padrão.

## Como publicar online

Single file self-contained — pode ser hospedado em qualquer serviço estático sem configuração:

- **Vercel** — `vercel deploy` na pasta, ou arrastar em vercel.com/new
- **Netlify** — arrastar a pasta inteira em app.netlify.com/drop
- **GitHub Pages** — commit em branch `gh-pages` ou pasta `/docs`
- **Cloudflare Pages** — push do repositório
- **AWS S3 / CloudFront** — upload com Static Website Hosting

## Patrocinadores

- **Platinum** — Toskani, Fismatek, Rennova, Medbeauty, Fotona
- **Black** — Bxx, Dermalux, Merz, Evo, Galderma, Ilikia, LMG, Derma Dream, StinPharma, Medical San, Medsystem, i-motion group

## Tecnologia

- HTML5 + React 18 (CDN) + JSX pré-compilado
- Tailwind CSS via CDN
- Cormorant Garamond + Inter + JetBrains Mono (Google Fonts)
- 100% responsivo · mobile-first

---

© 2026 Human Clinic · Medicina desde 1886
