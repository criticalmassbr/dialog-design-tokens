# @dialog/design-tokens

**Fonte da verdade em código** das *foundations* do Dialog DS: cor, tipografia,
espaçamento, raio e sombra. Todo projeto novo consome daqui. Nenhum projeto
declara valor de marca por conta própria.

> **Isto não é o Design System inteiro.** Aqui vivem só as foundations (Tier 0).
> **Componentes não moram aqui** — eles vivem no `dialog-ui` (com o Storybook),
> sob responsabilidade da Tech. A divisão de donos é a do handoff: *foundations → Design ·
> componentes → Tech*.

---

## Por que este repositório existe

O Storybook do DS nasceu **dentro do projeto Burst**, sem ser exposto a outros
consumidores. Consequência prática: **não havia nada consumível**, e o primeiro
projeto novo — a LP de Segurança — copiou valores na mão. Copiou do Manual da
Marca em vez do DS, e ninguém percebeu até o deploy.

Hoje os componentes saíram do Burst: vivem no
[`dialog-ui`](https://github.com/criticalmassbr/dialog-ui)
(`@criticalmassbr/dialog-ui`), repositório próprio da Tech, com o Storybook
dentro dele. Este pacote continua sendo a fonte das foundations, e o
`dialog-ui` consome os mesmos valores (paridade revisada na TECH-4432).

A primeira versão desta camada nasceu como uma pasta dentro do repositório de
mocks. Isso resolvia um repositório só. Quando a LP saiu para a Org, a pasta
deixaria de alcançá-la — e duas cópias divergindo em silêncio é exatamente o
problema original de volta. Por isso virou **pacote versionado**: dependência
tem versão, tem PR e tem histórico; cópia não tem nada disso.

---

## Como consumir

**Projeto novo:** não faça nada disto na mão. Use o
[`dialog-project-template`](https://github.com/criticalmassbr/dialog-project-template)
pelo botão *Use this template*. Ele já vem com o pacote instalado, os imports
na ordem certa, o crivo no CI e a regra para o editor de IA.

**Projeto que já existe** ou que não parte do template, siga daqui.

Sem registry privado montado, a instalação é direto do Git, com a versão
fixada por tag:

```bash
npm i github:criticalmassbr/dialog-design-tokens#v0.6.0
```

Fixar a tag é deliberado: ninguém é atualizado sem querer, e atualizar token
vira um PR visível no projeto.

No CSS de entrada do projeto (`globals.css`), **nesta ordem**:

```css
@import "tailwindcss";

@import "@dialog/design-tokens/tokens.css";        /* foundations de produto */
@import "@dialog/design-tokens/marketing.css";     /* só LP / institucional  */
@import "@dialog/design-tokens/tailwind-v4.css";   /* ponte p/ utilitários   */
```

A ordem importa: a ponte do Tailwind lê os valores declarados acima dela.
Projeto de produto importa só o primeiro e o terceiro.

### Se o bundler não resolver import de pacote no CSS

Copie os três arquivos para `src/styles/` e importe por caminho relativo. É o
caminho **temporário**, e nesse caso o crivo abaixo passa a ser obrigatório no
CI: ele detecta quando a cópia envelhece.

---

## Crivo de governança

O verificador viaja com o pacote e roda no projeto consumidor:

```bash
npx dialog-tokens-check
```

Ele falha (exit 1) quando encontra:

1. **Cor de marca cravada** no código do projeto, em **hex ou em rgb()/rgba()**
   — tanto os valores do DS (sintoma de cópia manual em vez de token) quanto os
   do Manual da Marca (sintoma de âncora na fonte errada, que foi o caso da LP).
   As duas formas importam: a LP passava no crivo antigo e mesmo assim servia o
   verde do Manual, porque os valores estavam escritos como
   `rgba(8,176,47,0.18)` dentro de gradientes e sombras.
2. **Cópia divergente** dos CSS, para quem mantém cópia local.
   `npx dialog-tokens-check --fix` re-sincroniza.

Para virar automático, copie o `modelo-ds.yml` deste repositório para
`.github/workflows/ds.yml` do projeto consumidor. Sem isso o crivo é um script
que alguém precisa lembrar de rodar; com ele, divergência vira build vermelho
no PR.

O modelo fica na raiz, e não em `.github/workflows/`, porque o Actions não
distingue modelo de workflow ativo: qualquer .yml naquela pasta é executado.

E registre o atalho no `package.json`:

```json
{ "scripts": { "check:ds": "dialog-tokens-check" } }
```

---

## Arquivos

| Arquivo | O que é | Quem usa |
|---|---|---|
| `dialog-tokens.css` | Foundations de **produto**. A marca é declarada aqui e em nenhum outro lugar. | todos |
| `dialog-marketing.css` | Extensão de **superfície institucional**: verde escuro de fundo, acento neon e chip sobre escuro. | só LP / institucional |
| `dialog-tailwind-v4.css` | Ponte que expõe os tokens como utilitários do Tailwind v4. Não define valor nenhum. | projetos em Tailwind v4 |

### Marca do cliente (white-label)

O cliente tem duas cores no cadastro. O projeto declara só essas duas, no mesmo
elemento onde os tokens vivem (normalmente o `:root`), e o resto é derivado:

```css
:root {
  --primary: #1D4ED8;    /* primeira cor do cliente */
  --secondary: #0D9488;  /* segunda cor do cliente; sem ela, repete a primária */
}
```

| Token | Como sai da cor do cliente |
|---|---|
| `--primary-hover` / `--secondary-hover` | 86% da cor + branco |
| `--primary-active` / `--secondary-active` | escurece 20% (80% da cor + preto) |
| `--primary-subtle` / `--secondary-subtle` | clareia 92% (8% da cor + branco) |
| `--border-hover` | 55% da primária + `--border` |
| `--ring` | a própria primária (foco) |

O texto sobre a marca (`--primary-foreground`, `--secondary-foreground`) é branco por
padrão. Se a cor do cliente for clara (amarelo, verde-limão), o branco perde
contraste: o projeto declara preto (`#030712`) no lugar, escolhendo pelo contraste
da cor do cliente. O `dialog-ui` faz essa conta ao montar a marca.

### Por que existe uma camada de marketing

Não é "outro DS". Aplicamos o DS **puro** sobre a LP de Segurança e medimos: o
hero institucional caía para o quase-preto do texto de produto, o destaque do
título perdia contraste e a pílula de eyebrow desaparecia. O DS de produto não
tem token para **superfície escura** nem para **acento neon**, que são os dois
pilares visuais de uma página de comunicação.

A camada existe para nomear esses papéis, e ela **não redefine a marca**: o
verde primário continua vindo do DS. Números medidos que sustentam a decisão:

| | contraste | |
|---|---|---|
| branco sobre `#08B02F` (paleta anterior da LP) | 2,89:1 | reprova AA |
| branco sobre `#07751F` (primária do DS) | 5,88:1 | passa AA |
| primária do DS sobre a superfície escura | 2,27:1 | reprova (daí o neon) |
| neon sobre a superfície escura | 8,16:1 | passa AA |

---

## Regras de governança

1. **Alterar token é PR neste repositório.** Projeto nenhum edita a própria
   cópia; se editar, o crivo acusa.
2. **Versão por tag.** Mudança de valor sobe *minor*; correção sem impacto
   visual sobe *patch*. O `CHANGELOG.md` registra o que mudou e por quê.
3. **Foundations aqui, componentes no `dialog-ui`.** Se a dúvida for "isto é
   token ou componente?", token é valor sem forma; componente tem comportamento.
4. **Dono:** Design (Victor). A Tech consome e propõe por PR.

---

## O que vem depois

O pacote de componentes já existe (`dialog-ui`). O próximo passo é ele importar
este pacote em vez de declarar os valores por conta própria; aí este
repositório vira a camada Tier 0 dele (ou é absorvido por ele). O modelo mental para os projetos
não muda: continua sendo `npm i` + `@import`.
