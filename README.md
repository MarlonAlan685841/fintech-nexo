# nexo — Tela "Visão geral" da Fintech

Atividade FIAP: recriar uma tela do projeto **Fintech** (plataforma de gestão financeira pessoal) com
**HTML, CSS e Tailwind CSS**, e publicar no GitHub.

A tela implementada é o **painel "Visão geral"** do app *nexo*, baseada nas telas desenhadas no Figma
na Fase 2: saldo, receitas e despesas do mês, alerta de orçamento estourado, dinheiro guardado,
investimentos, dívidas, fluxo de caixa, despesas por categoria, transações recentes, orçamentos e metas.

## Como abrir

1. Baixe ou clone o repositório.
2. Dê dois cliques em **`index.html`** (abre direto no navegador, sem servidor e sem instalar nada).

O CSS do Tailwind já está compilado em `css/tailwind.css`, então **não é preciso internet nem Node**.
A única coisa externa é a fonte *Inter* (Google Fonts), opcional: sem internet o navegador usa a fonte do sistema.

> Requer um navegador atual (Chrome/Edge 111+, Firefox 128+ ou Safari 16.4+), exigência do Tailwind CSS v4.

## Estrutura

```
fintech-nexo/
├── index.html          # página (marcação + classes utilitárias do Tailwind)
├── css/
│   ├── tailwind.css    # Tailwind CSS compilado (gerado a partir de src/input.css)
│   └── styles.css      # CSS próprio: rosca do gráfico, animações, ícones, foco
├── src/
│   └── input.css       # fonte do Tailwind: importa o framework e define a paleta (@theme)
├── img/
│   └── favicon.svg
├── package.json        # scripts opcionais para recompilar o Tailwind
└── README.md
```

## Tecnologias

- **HTML5** semântico (`aside`, `nav`, `header`, `main`, `section`, `article`, `ul`) e acessível (`aria-*`, `sr-only`, foco visível).
- **Tailwind CSS v4** para layout, cores, espaçamento e responsividade (`grid`, `flex`, `sm:`, `md:`, `lg:`).
- **CSS próprio** (`css/styles.css`) para o que não tem utilitário pronto.
- **Sem JavaScript.** Os links do menu navegam entre as seções da própria página com âncoras (`#orcamentos`, `#metas`...).

## Responsividade

| Largura | Layout |
|---|---|
| Menos de 1024px (mobile/tablet) | barra superior com a marca, cartões em coluna única e **menu inferior** fixo com botão "+" |
| 1024px ou mais (desktop) | **menu lateral** fixo, indicadores em 3 colunas e gráficos lado a lado |

## Identidade visual

Paleta e tipografia definidas em `src/input.css` e reutilizadas em toda a tela:
azul-marinho `#12224a` (menu), azul `#3157d5` (ação), verde `#149968` (receitas),
vermelho `#dc4c5d` (despesas) e fonte *Inter*. Cartões brancos com borda `#e8ecf3` e cantos arredondados.

## Recompilar o Tailwind (opcional)

Só é necessário se você alterar as classes do HTML. Com Node instalado:

```bash
npm install
npm run build:css
```

## Autor

Marlon Alan de Sousa Oliveira — FIAP, Análise e Desenvolvimento de Sistemas.
Os dados exibidos na tela são fictícios.
