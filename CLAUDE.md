# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Development

No build step. Open `index.html` directly or serve with `npx serve .` / `python3 -m http.server 8080`. Tailwind CSS and Inter load via CDN.

## Architecture

Single-page static site for **Instituto ByteCoração** (bytecoracao.ong.br). Only page: `index.html`. All assets in `assets/`. See `DESIGN.md` for component patterns.

## Nav

Logo: `logo-horizontal-compact.png` com `md:hidden` e `logo-horizontal.png` com `hidden md:block`,
ambos `h-7 w-auto`. O lockup completo tem 230px no `h-7` e estoura a nav abaixo de 768px - por isso
a versão mobile sai sem "Instituto".

Links: **O que fazemos | Voluntários | Seja voluntário**. Active anchor link: `text-[#7c4084] font-medium`. Inactive: `text-[#111111] hover:opacity-50 transition-opacity hidden md:block`. CTA button: `bg-[#7c4084]` hover `#5a2d60`.

## Footer

Setbox logo + address block only. No columns. `© 2026 Setbox Serviços Digitais`, `Rua João Bettega, 649 - Sala 3A, Curitiba / PR`.

## Content Rules

- Language: Brazilian Portuguese
- No trailing period on any title or subtitle (h1-h6)
- Never use em dash anywhere - use hyphen (-) or comma
- Volunteer CTA: `mailto:voluntario@bytecoracao.ong.br`
- Contact: `mailto:contato@bytecoracao.ong.br`

## Image Rules

- All `<img>` must have `width`, `height`, and `loading="lazy"` - except nav/footer logos (above fold)

## Assets

Marca: coração de fita em gradiente roxo (`#7B2FD4`) para magenta (`#E8256F`), com mosaico de
pixels se dissolvendo à esquerda. Logotipo em roxo escuro `#3B1259`. Todos os PNG têm fundo
transparente, inclusive o vazado interno do coração.

| Arquivo | Uso |
|---|---|
| `logo-horizontal.png` | lockup em linha única (símbolo + Instituto ByteCoração) - **nav, md+** |
| `logo-horizontal-compact.png` | símbolo + ByteCoração, sem "Instituto" - **nav, mobile** |
| `logo-horizontal-dark.png` / `-compact-dark.png` | idem, logotipo branco, para fundo escuro |
| `logo-lockup.png` / `-dark.png` | símbolo + Instituto ByteCoração em duas linhas, texto à direita |
| `logo-vertical.png` / `-dark.png` | lockup empilhado |
| `logo-simbolo.png` | só o símbolo, colorido |
| `logo-simbolo-branco.png` / `-roxo.png` | símbolo em uma cor só |
| `logo-texto.png` / `-branco.png` | só o logotipo |
| `og-image.png` | 1200x630, fundo `#f5eaf7` |
| `favicon.ico` | 16/32/48 |
| `favicon-{16,32,48,64,96,128,180,192,256,512}.png` | set completo; a nav referencia 16/32/192/512 |
| `apple-touch-icon.png` | 180x180, fundo branco (iOS não aceita alpha) |
| `icon-maskable-512.png` | PWA maskable, safe zone de 62% |
| `setbox-lateral.png` | logo Setbox no rodapé |
| `source/` | masters: JPEG de origem, PNG do frame completo, ícone 1024 |

Fonte é raster. Para escala ilimitada, vetorizar o símbolo e redigitar o logotipo (grotesco
geométrico, família Poppins/Montserrat).

## Colors

| Token | Hex | Usage |
|---|---|---|
| brand-primary | `#7c4084` | CTA buttons, icons, labels, active nav, accents |
| brand-hover | `#5a2d60` | CTA button hover |
| brand-dark | `#3d1a42` | Final CTA section background |
| brand-light-bg | `#f5eaf7` | Pillars section bg, icon bg, badge bg |
| brand-light-border | `#dbbde0` | Badge border, CTA section body text |
| cta-pink | `#e05a7b` | Final CTA button bg |
| cta-pink-hover | `#c0365a` | Final CTA button hover |
| text-primary | `#111111` | Headings, body text, nav links |
| text-secondary | `#555555` | Body paragraphs, descriptions |
| text-muted | `#888888` | Supporting text, subtitles |
| text-disabled | `#BBBBBB` | Footer text, X icons |
| text-light | `#444444` | Volunteer list items |
| bg-page | `#FAFAFA` | Page background, nav background |
| bg-section | `#F7F7F7` | "O que não fazemos" section bg |
| border | `#E5E5E5` | All dividers, card borders |
| border-soft | `#F0F0F0` | Mobile menu inner dividers |
| white | `#FFFFFF` | Cards bg, CTA button text |

## SEO

Every page needs: `meta[description]`, `link[canonical]`, Open Graph tags (`og:type/site_name/locale/url/title/description/image`), Twitter card. OG image: `assets/og-image.png` (1200x630). Tailwind CDN: add `<link rel="preload" as="script">` before the `<script>` tag.
