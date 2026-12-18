# Paula Oliveira · Estética e Beleza

Site estático (HTML, CSS e JS puros, sem build).

- `index.html` — página de links (link da bio do Instagram)
- `catalogo.html` — catálogo de serviços, agendamento pelo WhatsApp e vale-presente
- `img/` — foto da Paula (avatar.png) e logo (logo.webp)

## Publicar
Arraste a pasta inteira no Netlify Drop (app.netlify.com/drop) ou suba num repositório e conecte na Vercel/Netlify.

## Onde ajustar
- **WhatsApp, Google Maps e horário do estúdio:** objeto `CONFIG` no fim de `index.html` e de `catalogo.html`.
- **Serviços, preços e durações:** lista `ITENS` em `catalogo.html` (preço `null` = "sob consulta").
- **Horários de agendamento por local:** `CONFIG.agenda` em `catalogo.html`.
- **Faixa do vale-presente de Natal:** `CONFIG.natalAte` (some depois dessa data).
- **Fotos reais dos serviços:** objeto `FOTO` em `catalogo.html` (ex.: `escova: 'escova'` → `img/escova.webp`).

## Link direto para um serviço
`catalogo.html#progressiva`, `catalogo.html#pe-mao`, `catalogo.html#noiva`… (o id de cada serviço está em `ITENS`).

## Vale-presente com imagem
O compartilhamento do cartão como imagem funciona no celular com o site publicado (HTTPS). Sem suporte, envia só o texto pelo WhatsApp.
