# Alisson Paz Advocacia — Site Institucional
> Última atualização: 2026-12-04 | Base documentada: `origin/main` @ `d9f8a2a`

Este arquivo é **independente de computador**. Não registre aqui caminhos absolutos de nenhuma máquina (Windows, Linux ou nuvem).
`AGENTS.md` é cópia idêntica deste arquivo: ao alterar um, atualize o outro.

---

## Regras de ouro do ambiente

1. **Raiz do projeto:** sempre descubra por `git rev-parse --show-toplevel`. Não presuma caminho.
2. **Repositório oficial:** `AlissonPazAdvogado/alissonpaz-advogado` (`origin` deve apontar para ele; se apontar para outro, pare).
3. **Fonte de verdade:** `origin/main`.
4. **Produção:** `https://www.alissonpazadv.com.br/`, publicada pela Vercel a partir da `main`. Merge na `main` = deploy em produção.
5. **Antes de qualquer tarefa:** `git fetch origin`.
6. **Antes de alterar qualquer arquivo:** conferir a relação entre `HEAD` e `origin/main` e informar o resultado (igual, atrás, à frente ou divergente).

```bash
git rev-parse --show-toplevel
git remote -v
git fetch origin
git status -sb
git rev-list --left-right --count HEAD...origin/main   # "à-frente  atrás"
```

---

## Fluxo Git padrão

Não trabalhar diretamente na `main` para alterações novas. Não fazer commit em branch de sessão (`claude/...`) só por conveniência.

1. `git fetch origin`
2. Criar branch nova **a partir de `origin/main`**: `git switch -c <tipo>/<assunto> origin/main`
   (tipos usados no histórico: `feat/`, `fix/`, `style/`, `perf/`, `security/`, `infra/`)
3. Implementar.
4. Validar localmente (ver *Preview local*).
5. Commit **somente dos arquivos relacionados**: `git add <arquivo1> <arquivo2>` e `git commit`.
6. Push normal: `git push -u origin <branch>`.
7. Abrir PR para `main`.
8. Merge somente após aprovação do Dr. Alisson.

**Proibido:** `git add .` e `git add -A`; force push (`--force`, `--force-with-lease`) sem autorização expressa; push direto na `main`.

---

## Preview local

Site estático: sem Node, sem build, sem dependências. Servir a **raiz do repositório** na porta 8723:

```bash
cd "$(git rev-parse --show-toplevel)" && python3 -m http.server 8723
```

URL: **http://localhost:8723/**

Observações: o servidor de preview não aplica os cabeçalhos do `vercel.json` (CSP, HSTS etc.); a validação de CSP só é fiel na Vercel. Nenhum arquivo de configuração local (`.claude/`, `.codex/`, `.tools/`, `graphify-out/`) é necessário para o site funcionar.

---

## Infraestrutura

| Item | Valor |
|------|-------|
| **Domínio** | https://www.alissonpazadv.com.br (também `alissonpazadv.com.br`) |
| **GitHub** | https://github.com/AlissonPazAdvogado/alissonpaz-advogado |
| **Vercel Project ID** | `prj_iTTWr3phhsXG7HGI6ZFciTB1jmjz` |
| **Vercel Team ID** | `team_prUTVoTIIfgX0kukpuWNJ9Yo` |
| **Deploy** | Merge/push na `main` → Vercel publica em produção (~1 min) |
| **Config Vercel** | `vercel.json` (cabeçalhos de segurança + CSP com hashes sha256 de scripts inline) |

**Atenção CSP:** o `vercel.json` autoriza scripts inline por hash e `font-src 'self'`. Alterar qualquer `<script>` inline ou carregar recurso externo novo exige ajustar a CSP, ou o recurso é bloqueado em produção.

---

## Arquivos do Projeto (estado de `origin/main` @ `d9f8a2a`)

**Páginas indexáveis** (todas no `sitemap.xml`):

| Arquivo | Descrição |
|---------|-----------|
| `index.html` | Página principal |
| `advocacia-criminal.html` | Landing de Advocacia Criminal |
| `artigo-memphis-depay-corinthians.html` | Artigo (penal/desportivo) |
| `artigo-lei-15397-codigo-penal.html` | Artigo (Lei 15.397 / Código Penal) |
| `artigo-transacao-penal.html` | Artigo penal (transação penal) |
| `artigo-negativacao-indevida.html` | Artigo consumidor (negativação) |
| `artigo-guarda-pensao.html` | Artigo família (guarda e pensão) |
| `artigo-vazamento-dados.html` | Artigo digital/LGPD (vazamento) |
| `politica-de-privacidade.html` | Política de privacidade |
| `termos-de-uso.html` | Termos de uso |

**Páginas `noindex, nofollow`** (fora do sitemap):

| Arquivo | Descrição |
|---------|-----------|
| `obrigado.html` | Confirmação de formulário |
| `alisson-paz-ads-manager.html` | Página interna de apoio a Ads |

**Assets e SEO:**

| Arquivo | Descrição |
|---------|-----------|
| `assets/base.css`, `assets/site.js` | CSS e JS compartilhados |
| `assets/img/*.webp` | Fotografias institucionais da `index.html` (8 arquivos WebP): `hero-colunas`, `hero-colunas-m` (Hero, desktop/mobile), `formacao-mesa` (Formação), `orientacao-justica` (bloco "O momento de buscar orientação…"), `processo-assinatura` (Como funciona), `artigos-assinatura` (cabeçalho de Artigos; os cards seguem com imagens do Unsplash), `contato-justica`, `contato-justica-m` (fundo do Contato, desktop/mobile). Aplicadas só por CSS/`<figure>` decorativo; "Como posso ajudá-lo?" não tem foto |
| `assets/fonts/*.woff2` + `assets/fonts/licenses/` | Fontes auto-hospedadas (Cinzel, Cormorant Garamond, Manrope, Instrument Sans) e licenças OFL |
| `sitemap.xml`, `robots.txt` | SEO |
| `vercel.json` | Cabeçalhos/CSP |
| `hero-bg.jpg/.webp`, `hero-slide-1-logo-wall.webp`, `hero-slide-2-standing.webp`, `hero-slide-3-seated.webp` | Imagens do hero |
| `foto-advogado.jpg`, `brasao_alisson_paz.png`, `logo-preta.png` | Foto e marca |
| `favicon.ico`, `favicon.svg`, `favicon.png`, `favicon-32x32.png`, `favicon-48x48.png`, `favicon-192x192.png`, `favicon-512x512.png`, `apple-touch-icon.png` | Favicons |

**Documentação:** `CLAUDE.md`, `AGENTS.md`, `ARTIGO-PADRAO.md` (template de novos artigos), `AUDIT_SITE_2026-09.md`, `AUDIT_SECONDARY_PAGES_2026-09.md`, `AUDIT_ADS_GA4_2026-09.md` (auditorias de 2026-09).

Ao criar página nova: atualizar `sitemap.xml` e esta lista.

---

## Identidade Visual (Nova — Ônix & Ouro Velho)

```css
:root {
  --dark:    #14110D;   /* ônix quente */
  --dark-2:  #1B1712;   /* superfície */
  --dark-3:  #241F18;   /* elevado */
  --dark-4:  #332C22;   /* bordas */
  --gold:    #C2A14E;   /* ouro champagne */
  --gold-lt: #E4D2A0;   /* champagne claro */
  --bronze:  #8C6B2E;
  --white:   #F4EFE3;   /* marfim */
  --gray:    #8A8073;   /* pedra quente */
  --gray-lt: #5e5648;
  --radius:  6px;
  --tr: 0.35s cubic-bezier(0.4, 0, 0.2, 1);
}
```

**Fontes** (auto-hospedadas em `assets/fonts/`; **não** usar Google Fonts, a CSP bloqueia):
- `Cinzel` → logo/navbar (ALISSON PAZ · Advogado) + títulos institucionais
- `Cormorant Garamond` → títulos de seção
- `Manrope` / `Instrument Sans` → corpo e UI (conferir qual cada página usa no próprio CSS)

---

## Analytics (todas as 12 páginas HTML)

```html
<!-- No <head> — Google Analytics 4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-5J4N177RQL"></script>

<!-- Antes do </head> — Google Ads -->
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-17974605756"></script>
```

---

## Favicons (bloco padrão — todas as páginas)

```html
<!-- Favicons -->
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" type="image/svg+xml" href="/favicon.svg">
<link rel="icon" type="image/png" href="/favicon-48x48.png" sizes="48x48">
<link rel="icon" type="image/png" href="/favicon-192x192.png" sizes="192x192">
<link rel="icon" type="image/png" href="/favicon-512x512.png" sizes="512x512">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

**Canonical** (apenas index.html):
```html
<link rel="canonical" href="https://www.alissonpazadv.com.br/">
```

---

## Navbar — Estrutura HTML (todas as páginas)

```html
<a href="index.html" class="nav-logo" aria-label="Alisson Paz Advogado — página inicial">
  <div class="nav-lockup">
    <svg class="nav-mark" viewBox="0 0 240 270" fill="none" stroke="currentColor"
         stroke-width="3" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="M58,52 L182,52 Q196,52 196,66 L196,150 Q196,206 120,252 Q44,206 44,150 L44,66 Q44,52 58,52 Z"/>
      <circle cx="120" cy="37" r="6.5" stroke-width="2.6"/>
      <line x1="120" y1="43.5" x2="120" y2="96" stroke-width="2.6"/>
      <line x1="60" y1="96" x2="180" y2="96" stroke-width="2.6"/>
      <circle cx="82" cy="96" r="3.2" stroke-width="2"/>
      <circle cx="158" cy="96" r="3.2" stroke-width="2"/>
      <line x1="82" y1="99.2" x2="82" y2="112" stroke-width="2"/>
      <line x1="158" y1="99.2" x2="158" y2="112" stroke-width="2"/>
      <path d="M82,112 L65,140 Q82,147 99,140 Z" stroke-width="2.4"/>
      <path d="M158,112 L141,140 Q158,147 175,140 Z" stroke-width="2.4"/>
      <path d="M113,98 L113,230 L120,247 L127,230 L127,98" stroke-width="2.6"/>
      <line x1="120" y1="100" x2="120" y2="232" stroke-width="2"/>
    </svg>
    <div class="nav-txt">
      <span class="nav-name">ALISSON PAZ</span>
      <span class="nav-tagline">Advogado</span>
    </div>
  </div>
</a>
```

**CSS do navbar:**
```css
.nav-lockup { display: flex; align-items: center; gap: 16px; }
.nav-mark   { height: 54px; width: auto; color: var(--gold); }
.nav-txt    { display: flex; flex-direction: column; line-height: 1; }
.nav-name   { font-family: 'Cinzel', serif; font-size: 1.1rem; letter-spacing: .12em; color: var(--white); }
.nav-tagline{ font-family: 'Cinzel', serif; font-size: .58rem; letter-spacing: .4em; color: var(--gray); margin-top: 7px; }
```

---

## Estrutura index.html — Seções

1. **Navbar** fixo com menu hambúrguer mobile
2. **Hero** — foto do advogado, título Cormorant Garamond, kicker "Advocacia Estratégica"
   - Título: *"Defesa técnica, responsável e orientada pela **melhor estratégia jurídica**."*
   - Subtítulo: *"Com atuação em Advocacia Criminal, Direito do Consumidor, Direito Digital, Direito Cível e Direito de Família, o escritório presta assessoria jurídica com ética, discrição e rigor técnico."*
3. **#atuacao** — áreas de atuação (abas)
4. **#formacao** — formação
5. **#diferenciais** — lista de diferenciais + quote
6. **#processo** — como funciona
7. **#conteudo** — 6 cards de artigos
8. **#contato** — formulário + info
9. **Footer** — logo lockup SVG + links + OAB/PR 119.985

> Seções conferidas contra os `id` de `<section>` do `index.html` em `fa7a8a6`. Em dúvida, vale o código.

---

## Regras OAB (Provimento 205/2021) — OBRIGATÓRIO

- Linguagem **estritamente informativa e institucional**
- **PROIBIDO:** promessa de resultado, linguagem mercantilista, comparações com outros advogados, depoimentos de clientes, valores de honorários, sensacionalismo
- Sidebar dos artigos: **somente TOC** — sem card de captação/WhatsApp
- **NÃO alterar** hrefs do WhatsApp: `https://wa.me/5546999746391`

---

## Mobile — Breakpoints

```css
@media (max-width: 1024px) { /* tablet */ }
@media (max-width: 768px)  { section: 72px; menu overlay; grids→1col }
@media (max-width: 480px)  { section: 56px; container: 18px; hero clamp 9.5vw }
```

**Overlay mobile:** `background: rgba(20,17,13,0.97)` — ônix quente

---

## Efeitos Globais (todas as páginas)

```css
/* Seleção de texto */
::selection { background: var(--gold); color: var(--dark); }

/* Textura grain sutil */
body::before {
  content: ""; position: fixed; inset: 0; z-index: 9999;
  pointer-events: none; opacity: .04;
  background-image: url("data:image/svg+xml,...fractalNoise...");
}
```

---

## Informações do Advogado

| Campo | Valor |
|-------|-------|
| Nome | Dr. Alisson Nascimento Paz |
| OAB | OAB/PR 119.985 |
| WhatsApp | `https://wa.me/5546999746391` |
| E-mail | allissonpaz@hotmail.com |
| Endereço | Rua Major Estevão Ribeiro do Nascimento, 375, Centro, Coronel Vivida – PR, CEP 85550-088 |
| Especialidade | Advocacia Criminal (+ Consumidor, Digital, Cível, Família) |
| Atuação | Nacional |

---

## Como publicar

Não há deploy manual. Siga o *Fluxo Git padrão* acima; a publicação ocorre quando o PR é mergeado na `main` e a Vercel conclui o deploy. Conferir depois em https://www.alissonpazadv.com.br/.
