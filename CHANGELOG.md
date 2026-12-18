# Changelog

Formato: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) ·
Versionamento: [SemVer](https://semver.org/lang/pt-BR/).

## [Não lançado] — paridade com o dialog-ui (TECH-4432)

Decisões da revisão de paridade com o dialog-ui, categoria por categoria. A marca passa a funcionar como no
dialog-ui: o cliente informa duas cores e todo o resto é derivado delas.

### Mudado
- `--primary-active` e `--primary-subtle` deixam de ser fixos e passam a seguir a marca, com a conta do dialog-ui:
  `--primary-active` escurece 20% (`color-mix` com 80% da marca e preto) e `--primary-subtle` clareia 92%
  (`color-mix` com 8% da marca e branco). Com o verde Dialog: #065E19 (era #085F1D) e #EBF4ED (era #EDFFF0). Um
  cliente white-label passa a declarar só `--primary`.
- `--secondary` deixa de ser o cinza neutro do shadcn e passa a ser a segunda cor da marca do cliente, com a mesma
  estrutura da primária: `--secondary-foreground`, `--secondary-hover`, `--secondary-active` e `--secondary-subtle`
  (derivados). Sem cliente, repete a primária. O cinza neutro continua em `--muted` e `--accent`. Ponte:
  `bg-secondary`, `text-secondary-foreground`, `hover:bg-secondary-hover`, `bg-secondary-active`, `bg-secondary-subtle`.
- Crivo: os valores derivados da marca (#2A883E, #065E19, #EBF4ED) entram na lista de cores que não podem aparecer
  cravadas no projeto.
- `--ring` deixa de ser o verde fixo e passa a apontar para `--primary`: o foco segue o cliente. O papel continua
  separado para poder mudar sozinho (acessibilidade) sem mexer na marca.
- `--border` passa de #D1D5DB para `--neutral-200` (#E5E7EB), o valor do dialog-ui e dos mocks: card e painel ficam
  com a borda mais clara. A borda escura do Admin (0.3.1) continua no campo: `--input` → `--neutral-300`, que também
  vale para checkbox e radio (decisão da 0.5.x). `--border-hover` acompanha (55% da marca sobre a borda nova).
  `--divider` → `--neutral-200`.
- Status: tons, fundos, textos fortes, alerta neutro e steps passam a apontar para as paletas (nenhuma cor muda).
  `--destructive` vira apelido de `--danger` (o shadcn pede esse nome; o hex não se repete mais).
- Ponte: ganham utilitário os fundos e textos de status que faltavam: `bg-success-subtle`, `text-success-foreground`
  (e o mesmo para warning, info e danger), `bg-danger`, `text-destructive-foreground`, `text-neutral-tone-foreground`.
- Tipografia responsiva, a mesma do dialog-ui (que o PWA já usa): os tokens guardam o valor de celular e trocam a partir
  de 768 — título 20→32, subtítulo 16→20, corpo 14→16, pequeno 12→14; legenda (12) e título de card (16) fixos. Vale
  para quem usa a ponte do Tailwind e para quem lê as variáveis (MUI). A escala A−/A+ continua por cima.
- Estilos de texto completos: `--text-*-tracking` em todos (espaçamento do dialog-ui) e `--text-title-weight` /
  `--text-heading-weight` (500). `text-title` e `text-heading` já saem em peso 500, sem `font-medium` à parte.
- Régua de controles, a do dialog-ui: `--control-md` 36 → 40 (campo e botão padrão na mesma altura) e
  `--control-lg` 40 → 48 (botão grande e alvo de toque no celular). `--control-sm` segue 32. ⚠️ Quem usava
  `h-control-lg` para o botão principal de 40 passa a usar `h-control-md`.
- `--ease-out` → `--ease-enter` (⚠️ quebra): o nome colidia com o `ease-out` do Tailwind, que volta a ser o original.
  Os tokens de movimento ganham seção própria no arquivo.
- `--bp-lg` → `--bp-xl` (⚠️ quebra): 1280 é o `xl:` do Tailwind; o nome antigo fazia o `lg` do DS (1280) parecer o
  `lg:` do Tailwind (1024).
- Nomes em inglês, no padrão de mercado (⚠️ quebra quem usava os antigos):
  - espaço por papel: `--esp-titulo-apoio` → `--space-title-subtitle`, `--esp-irmas` → `--space-inline`,
    `--esp-rotulo-campo` → `--space-label`, `--esp-blocos` → `--space-stack`, `--esp-campos` → `--space-fields`,
    `--esp-tela` → `--space-page-margin`; `--esp-card` e `--esp-secoes` saem (eram `--space-card-mobile` e
    `--space-section`); `--space-card-destaque` → `--space-card-featured`;
  - barras e capa: `--barra-lista` → `--progress-bar-sm`, `--barra-progresso` → `--progress-bar-lg`,
    `--capa-card` → `--card-cover`;
  - steps do construtor de Jornadas: `--step-visualizar` → `--step-view`, `--step-fazer` → `--step-action`,
    `--step-receber` → `--step-receive`, `--step-estrutura` → `--step-structure` (`--step-auto` fica); ponte idem
    (`bg-step-view`…);
  - ponte: `gap-secoes` → `gap-section`, `mt-titulo-apoio` → `mt-title-subtitle`, `gap-irmas` → `gap-inline`,
    `mt-rotulo-campo` → `mt-label`, `gap-blocos` → `gap-stack`, `gap-campos` → `gap-fields`, `px-tela` →
    `px-page-margin`, `p-card-destaque` → `p-card-featured`, `gap-grade` → `gap-gutter`, `h-barra-*` →
    `h-progress-bar-*`, `h-capa-card` → `h-card-cover`. Novos: `mt-crumb`, `mt-notice`, `py-row`.
- Os papéis de superfície, texto e marca passam a apontar para a rampa em vez de repetir o hex: `--background`,
  `--card`, `--popover`, `--primary-foreground`, `--secondary-foreground` → `--white`; `--foreground` e os
  `*-foreground` escuros → `--neutral-950`; `--muted`, `--accent` → `--neutral-100`; `--muted-foreground` →
  `--neutral-500`. Nenhuma cor muda.
- README: o texto sobre a marca (`--primary-foreground`, `--secondary-foreground`) é branco por padrão; com cor de
  cliente clara, o projeto troca por preto conforme o contraste (o dialog-ui calcula ao montar a marca).
- README: os componentes e o Storybook saíram do Burst e vivem no `dialog-ui`, repositório próprio da Tech.

### Adicionado
- `--white` (#FFFFFF), na rampa: base dos papéis brancos.
- Paletas de status e de steps, só com os tons em uso (Tailwind): `--green-50/600/700`, `--yellow-50/600/700`,
  `--blue-50/600/700`, `--red-50/600/700`, `--orange-600`, `--violet-600`, `--teal-600`. Base dos papéis, não use
  direto no componente.
- `--shadow-primary`: sombra na cor da marca para o botão flutuante (publicar), calculada da primária; segue o
  cliente. Ponte: `shadow-primary`. Substitui a sombra verde escrita à mão no dialog-ui e nos mocks.
- Movimento: `--ease-spring` (curva que passa do ponto e volta, a dos mocks), ponte `ease-spring`; e as durações
  `--motion-*` zeram com `prefers-reduced-motion: reduce` (acessibilidade na base, sem `motion-reduce:` por peça).
- `--danger-hover` e `--danger-active`: hover e pressionado do botão perigoso **cheio** (confirmação final de algo
  irreversível), com a conta da marca (14% de branco; escurece 20%). Ponte: `hover:bg-danger-hover`,
  `active:bg-danger-active`. O botão perigoso suave (menu, lista) usa `--danger` com opacidade, sem token.
- `--border-subtle` (= `--neutral-100`): borda leve, contorno de avatar e linha discreta. Ponte: `border-border-subtle`.
  É o `border` #F3F4F6 do dialog-ui e o `border-neutral-100` dos mocks.
- `--canvas` (= `--neutral-50`): fundo da página, o cinza atrás dos cards. `--background` continua a base branca.
  Ponte: `bg-canvas`. Substitui o `background` cinza do dialog-ui e o `bg-neutral-50` dos mocks.
- `--subtle-foreground` (= `--neutral-400`): texto apagado, só para ícone e detalhe decorativo; contraste 2,5:1, não
  serve para texto de leitura nem placeholder. Ponte: `text-subtle-foreground`. É o `content-subtle` do dialog-ui.

### Removido
- `--ai`, `--ai-hover`, `--ai-subtle`, `--ai-glow` e os utilitários `text-ai`, `bg-ai-subtle`, `hover:bg-ai-hover`.
  Eram apelidos da primária: use `--primary`, `--primary-hover` e `--primary-subtle`.

## [0.6.0] — 2026-12-11

Grade A (decisão do Victor em 08/12): a página passa a ter colunas, e o card ganha mais espaço interno.

### Adicionado
- Grade: `--grid-cols` (4 no celular, 8 a partir de 768, 12 a partir de 1280) e `--grid-gutter` (16 no celular, 24 a
  partir de 768). Todo bloco começa e termina numa coluna. Ponte: `gap-grade`.
- Pontos de página: `--bp-sm` (640), `--bp-md` (768) e `--bp-lg` (1280).
- Card de destaque: `--space-card-destaque` (32), para a Leitura da IA. Ponte: `p-card-destaque`.

### Mudado
- `--space-card` passa de 20 para 24 no desktop. No celular continua 16 (`--space-card-mobile`).

## [0.5.2] — 2026-12-03

Decisões do Victor em 03/12 sobre a paridade com o dialog-ui (TECH-3901). Nenhum valor visível mudou.

### Adicionado
- Texto forte dos tons: `--success-strong` (#15803D), `--warning-strong` (#A16207), `--info-strong` (#1D4ED8) e
  `--danger-strong` (#B91C1C). O tom puro serve para ícone e fundo; texto pequeno sobre o fundo claro do tom usa a
  versão forte, que passa AA. Ponte: `text-success-strong` e os outros três. É o `content-*-strong` do dialog-ui.
- Escala de fonte para acessibilidade, a do dialog-ui: `--font-scale` (0) e `data-font-scale="decrease"` (-2px) ou
  `"increase"` (+2px) no `<html>`. Os tokens de texto (`--text-title`, `--text-heading`, `--text-body`, `--text-small`,
  `--text-caption`, `--text-card-title`) passam a somar a escala; com 0 o valor é o mesmo de antes. Layout, ícones,
  espaços e a escala de apresentação não mudam.
- Véu atrás do modal: `--overlay` (preto a 10%, o do Admin e do colaborador). Ponte: `bg-overlay`.

### Decidido sem token
- Borda forte (`border-stronger` #9CA3AF do dialog-ui, no checkbox): o Admin usa a borda normal (`--border`) no
  checkbox e no radio, então o dialog-ui passa a usar `--border` e o pacote não ganha token novo.

## [0.5.1] — 2026-12-03

O que ficou de fora da 0.5.0. Prepara a paridade com o dialog-ui (TECH-3901): o dialog-ui está em Tailwind v4, então
a ponte passa a expor tudo o que o componente precisa por papel. Nenhum valor visível mudou.

### Adicionado
- IA na cor do Assist: `--ai`, `--ai-hover`, `--ai-subtle` (a primária do produto) e `--ai-glow` (anel do campo da IA
  em foco). Antes viviam só no `globals.css` do Admin; agora são do DS. Como o `--primary-hover`, seguem a marca
  declarada no mesmo elemento dos tokens.
- Escala de apresentação: `--text-display-lg` (48), `--text-display-md` (32) e `--text-display-sm` (22). Só fora do
  produto (site do DS, página de entrada, apresentação); dentro do produto o maior texto segue `--text-title` (32).
- Ponte Tailwind v4:
  - cores da IA: `text-ai`, `bg-ai-subtle`, `hover:bg-ai-hover`;
  - pesos: `font-regular` (e `font-normal`), `font-medium`, `font-semibold`, todos lendo o DS;
  - escala: `text-title`, `text-heading`, `text-body`, `text-small`, `text-caption` (já com a altura de linha do DS),
    `text-card-title` e `text-display-*`;
  - espaço por papel: `gap-secoes`, `p-card` (`p-card-mobile`), `gap-blocos`, `gap-irmas`, `mt-titulo-apoio`,
    `gap-rotulo-campo`, `gap-campos`, `px-tela`, `mb-page-header`;
  - alturas por papel: `h-control-sm` (32), `h-control-md` (36), `h-control-lg` (40), `h-barra-lista`,
    `h-barra-progresso`, `h-capa-card`;
  - larguras: `max-w-page` (1680) e `max-w-content` (880);
  - movimento: `ease-standard` e `ease-out` (a do DS substitui a do Tailwind); duração por
    `duration-(--motion-fast|base|slow)`.

### Removido
- `--ai-tone`, `--ai-tone-foreground`, `--ai-tone-subtle` e os utilitários `text-ai-tone` / `bg-ai-tone-subtle`
  (obsoletos desde a 0.4.4). Nenhum consumidor usava em tela; o catálogo do Admin trocou a referência para `--ai`.

## [0.5.0] — 2026-11-30

Regras de 27/11 (Victor), já aplicadas no Admin e no app do colaborador; a página "Design System · regras de layout e
componentes" no Confluence (espaço Produto) é a referência.

### Alterado
- `--space-section` volta de 32 para **24** (`--space-x6`): 24 entre seções em tudo, desktop e celular. O 32 da 0.4.2
  valeu no Revisar e na home de Jornadas do Admin e saiu em 27/11. `--space-32` continua na escala.

### Adicionado
- Espaço por papel, por nome: `--esp-titulo-apoio` (4), `--esp-irmas` (8), `--esp-rotulo-campo` (8), `--esp-blocos` (12),
  `--esp-card` (16), `--esp-campos` (16), `--esp-tela` (16) e `--esp-secoes` (24). Mesmos valores dos `--space-*`; o nome
  diz o que o espaço separa.
- Barras: `--barra-lista` (8, progresso de item em linha ou card) e `--barra-progresso` (12, o card de resumo do dia).
- `--capa-card` (140): a faixa de imagem dos cards com capa.

### Fica para a próxima
- `--ai-tone` e `--ai-tone-subtle` (obsoletos desde a 0.4.4) ainda não saíram: o catálogo do Admin os referencia.

## [0.4.4] — 2026-11-24

### Adicionado
- Movimento: `--motion-fast` (150ms), `--motion-base` (280ms), `--motion-slow` (600ms), `--ease-standard` e `--ease-out`.

### Obsoleto
- `--ai-tone` e `--ai-tone-subtle`: a IA passa a seguir a cor do Assist (decisão do Victor em 24/11). Ficam por
  compatibilidade e saem numa próxima versão.

## [0.4.3] — 2026-11-24

### Alterado
- `--warning` passa de #EAB308 para **#CA8A04**: o amarelo claro não tinha contraste como ícone e texto sobre o fundo
  tingido, e o alerta de atenção já usava #CA8A04 à parte. Agora é um token só (decisão do Victor em 24/11).

### Adicionado
- Cores de tipo de step do construtor de Jornadas: `--step-visualizar`, `--step-fazer`, `--step-receber`,
  `--step-auto` e `--step-estrutura` (camada 2 das cores: só no construtor, nunca para status).

## [0.4.2] — 2026-11-24

Espaçamento v2 (decisão do Victor em 24/11, prancha "DS · Espaçamento v2", opção A): o ar vem da hierarquia.

### Alterado
- `--space-section` passa de 24 para **32**: seção → seção, com ou sem card. Card a card (lista e grade) segue 16.

### Adicionado
- `--space-32` (32px) na escala, que pulava de 24 para 40. O 40 fica para faixas de apresentação (hero).
- `--space-section-mobile` (24), `--space-page-header` (24: cabeçalho → abas ou conteúdo, e abas → conteúdo; 16 no
  celular), `--space-crumb` (8: breadcrumb → título) e `--space-notice` (16: aviso → o que ele comenta; 12 no celular).

## [0.4.1] — 2026-11-24

### Adicionado
- Os seis tons de alerta (decisão do Victor em 24/11, prancha "DS · Alertas: quantos tons"): sucesso, atenção,
  erro e informação, que já existiam, mais **Neutro** (`--neutral-tone`, `--neutral-subtle`: um limite do
  sistema, sem urgência) e **IA** (`--ai-tone`, `--ai-tone-subtle`: conteúdo gerado ou sugerido pela IA).
- O "Guia" (passo a passo na cor da marca) não virou tom: é uma ação, então segue a primária em botão ou chip.
- Ponte Tailwind: `bg-neutral-subtle`, `text-ai-tone`, `bg-ai-tone-subtle`.

## [0.4.0] — 2026-11-24

DS único: o Admin é o padrão e o app do colaborador (PWA) alinha 100% a ele.
Decisão do Victor em 23/11, depois do teste sem sombra no PWA.

### Alterado
- `--primary-hover` passa a ser derivado da marca:
  `color-mix(in srgb, var(--primary) 86%, white)` (era `#019420`). O cliente
  white-label troca só `--primary` e o hover acompanha. Atenção: declare a
  marca no mesmo elemento onde os tokens vivem (`:root`/`html`), senão o hover
  herda o valor calculado com o verde.

### Adicionado
- Elevação por papel: `--shadow-card` (none), `--shadow-hover` (só card
  clicável), `--border-hover`, `--shadow-overlay` (menu, modal, faixa fixa).
  Card selecionado/aberto não tem sombra.
- Contornos: `--divider`, `--border-width` (1px), `--border-width-emphasis` (1.5px).
- Raio por papel: `--radius-field` 12, `--radius-card` 16, `--radius-panel` 20,
  `--radius-pill`.
- Régua de controles: `--control-sm` 32, `--control-md` 36, `--control-lg` 40.
- Espaço por papel: `--space-card` 20, `--space-card-mobile` 16,
  `--space-section` 24, `--space-row` 12.
- `--text-card-title` (16px, peso 600).
- Ponte Tailwind: `rounded-field/card/panel/pill`, `shadow-card/hover/overlay`,
  `border-divider`, `border-border-hover`.

### Sem mudança
- Primitivos x1–x4 de sombra, raio e espaço continuam; componentes passam a usar
  os papéis.

## [0.3.1] — 2026-09-30

### Alterado
- `--border` e `--input` passam a `#D1D5DB` (neutral-300), a borda que o Admin já
  usava. Decisão do Victor sobre o diff: mais contraste nos cards e campos.

## [0.3.0] — 2026-09-30

Alinhamento com os protótipos (Admin e app do colaborador), a partir do diff de
foundations feito para a reunião do DS unificado.

### Alterado
- `--font-sans` passa a ser **DM Sans** (decisão do Victor em 25/09; era Rubik).
  O pacote não carrega a fonte: cada projeto carrega a DM Sans (next/font ou
  Google Fonts) e o token só a referencia.

### Adicionado
- `--page-max` (1680px) e `--content-max` (880px): largura única de página e
  limite de formulários e leitura.

### Sem mudança (registrado no diff)
- A marca white-label continua sendo `--primary*`. Os `--assist-brand*` do
  Admin existem porque o chrome do Admin ainda é azul; não viram foundation.

## [0.2.0] — 2026-08-27

Camada de luz e profundidade da extensão de marketing, nascida do pedido do
João Rego de uma LP de Segurança mais "tech". A referência dele usava um brilho
ciano que não existe no Manual da Marca; a resposta foi entregar a mesma
sensação de luz com o próprio neon sobre o verde escuro.

### Adicionado
- `--ink-elevated` — superfície elevada sobre `--ink` (cards/painéis em seção
  escura), opaca de propósito: alpha empilhado escurece diferente conforme o
  que há atrás.
- `--ink-grid` — linha de grade/circuito sobre `--ink` (textura de fundo;
  borda de componente continua sendo `--ink-border`).
- `--glow-neon` e `--glow-neon-strong` — halo neon para elementos "acesos"
  sobre `--ink`; efeito de luz, não cor de conteúdo.
- Ponte Tailwind correspondente: `bg-ink-elevated`, `--color-ink-grid`,
  `shadow-glow` e `shadow-glow-strong`.

## [0.1.0] — 2026-08-12

Primeira versão publicável. Extrai a camada de tokens que vivia como pasta em
`dialog-design-mocks/tokens` e a transforma em pacote consumível por qualquer
repositório da organização.

### Adicionado
- `dialog-tokens.css` — foundations de produto (marca, neutros, semânticos,
  tipografia, espaçamento, raio, sombra).
- `dialog-marketing.css` — extensão de superfície institucional: `--ink*`,
  `--accent-neon` e `--ink-chip`.
- `dialog-tailwind-v4.css` — ponte para utilitários do Tailwind v4.
- `bin/check.mjs` — crivo que roda no projeto consumidor (`dialog-tokens-check`).

### Corrigido
- O crivo passou a pegar cor de marca em `rgb()/rgba()`, não só em hex. A LP
  passava no check e mesmo assim servia o verde do Manual em produção: os
  valores estavam escritos como `rgba(8,176,47,0.18)` dentro de gradientes e
  sombras. Cinco arquivos da LP são acusados pela versão nova.

### Mudou em relação à pasta anterior
- O crivo **viaja com o pacote**. Antes ele só enxergava projetos dentro do
  repositório de mocks; um projeto em outro repositório ficava sem verificação
  nenhuma, que é justamente o cenário criado pela saída da LP para a Org.
- `--ink-chip` entrou depois de uma regressão real: o chip translúcido do hero
  virou `--primary-subtle` (opaco, quase branco) e apareceu como um quadrado
  claro sobre o verde escuro. O papel "chip sobre superfície escura" não existia
  em token nenhum.
