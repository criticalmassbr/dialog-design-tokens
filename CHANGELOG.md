# Changelog

Formato: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) ·
Versionamento: [SemVer](https://semver.org/lang/pt-BR/).

## [0.7.1] — 2026-12-22

### Adicionado
- `--success-track`, `--warning-track`, `--info-track` e `--danger-track`: o trilho (o fundo) de uma barra que fica
  sobre uma superfície tingida do mesmo tom, como o aviso. O cinza do trilho some sobre o tingido. No claro, o tom a
  25% sobre o card; no escuro, a 32%. Ponte: `bg-warning-track` e os outros três.
- Texto de apoio mais claro nos temas escuros: `--muted-foreground` passa de #8A8F98 para #B4B8BF (escuro) e de
  #86868B para #AEAEB2 (preto). O claro segue #6B7280.
- Cor de categoria: `--cat-indigo`, `--cat-rosa`, `--cat-ciano` e `--cat-roxo`, cada um com o `-subtle`. Para as
  categorias fixas de um módulo (as seções do Contexto, por exemplo). Só no ícone e no quadrado claro atrás dele; nunca
  em fundo de card, botão ou status. Forte no ícone e o quadrado a 8%, como os steps de Jornadas; fora das cores que já têm significado.

### Mudado
- `--neutral-50` no escuro passa de #151618 para #1B1C1F, e no preto de #0B0B0C para #121214. Antes ele era igual
  ao card, e o card cinza do padrão (painel) não aparecia sobre o card branco.

## [0.7.0] — 2026-12-18

Temas escuros (estudo aprovado pelo Victor em 18/12). O claro não muda em nada.

### Adicionado
- Dois temas escuros por atributo no `<html>`: `data-tema="escuro"` (cinza neutro, referência Linear) e
  `data-tema="preto"` (página em preto puro, referência Gemini). Os dois trocam só os valores dos papéis
  (superfícies, texto, borda, escala de neutros, sombras, véu, fundo e texto forte dos tons) e ligam
  `color-scheme: dark`. Componente nenhum muda.
- `--primary-text`: texto, ícone e contorno na cor da marca. No claro é igual a `--primary`; no escuro é a
  primária clareada 60% com branco (#9CC8A5 com a marca padrão, 10,8:1 sobre a página), para qualquer cliente.
  Ponte: `text-primary-text`, `border-primary-text`.

### Mudado
- `--space-card-destaque` (Leitura da IA) passa de 32 para 24, o mesmo espaço do banner e do card (`--space-card`).

### Decidido
- A escala de neutros do escuro tem valores próprios e não é o gray do Tailwind: o 900 e o 950 dele puxam para o azul.
- `--primary` continua igual nos três temas: o fundo do botão é sempre a cor exata do cliente.
- "Sistema" (seguir o aparelho) é do produto: ele lê `prefers-color-scheme` e põe o atributo.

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
