---
name: Mega Moda Mapa
description: Mapa das lojas do polo da 44 como a sinalização do próprio shopping. O número do box é uma placa.
colors:
  navy-deep: "#16163f"
  navy: "#2b2860"
  rose: "#cc3366"
  gold: "#ffc233"
  gold-ink: "#7a5200"
  couche: "#f6f5fa"
  panel: "#ffffff"
  panel-2: "#efeef7"
  ink: "#17163a"
  muted: "#58567c"
  line: "#dcdaea"
  corridor: "#e4e2f2"
  chip: "#eeedf6"
  selected: "#ffe4ee"
  vacant: "#fff1c2"
  featured: "#fff7e0"
  you-blue: "#1a73e8"
  list-orange: "#e65100"
  ok: "#0b7a3b"
  warn-bg: "#fff4d6"
  warn-line: "#e4b73a"
  whatsapp: "#0f8241"
  sign: "#16163f"
  sign-dark: "#38367c"
  sign-off: "#a9a6d6"
  soon: "#b45309"
  closed: "#b4232b"
  night: "#0f0f26"
  on-navy-muted: "#d9d7f2"
  lavender: "#c9c6ff"
  gold-bright: "#ffc933"
  shadow-overlay: "rgba(0,0,0,.4)"
typography:
  display:
    fontFamily: "Archivo, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "24px"
    fontWeight: 850
    lineHeight: 1.08
    letterSpacing: "0.005em"
    fontVariation: "'wdth' 72"
  ref-large:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "28px"
    fontWeight: 850
    lineHeight: 1
    letterSpacing: "0.01em"
    fontFeature: "'tnum' 1, 'lnum' 1"
    fontVariation: "'wdth' 72"
  headline:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 850
    lineHeight: 1
    letterSpacing: "0.01em"
    fontVariation: "'wdth' 72"
  title:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "19px"
    fontWeight: 850
    lineHeight: 1.15
    letterSpacing: "0.005em"
    fontVariation: "'wdth' 72"
  ref:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 850
    lineHeight: 1
    letterSpacing: "0.01em"
    fontFeature: "'tnum' 1, 'lnum' 1"
    fontVariation: "'wdth' 72"
  subhead:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 850
    lineHeight: 1.2
    fontVariation: "'wdth' 72"
  body:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.4
  item-name:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "15.5px"
    fontWeight: 750
    lineHeight: 1.25
  label:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "13.5px"
    fontWeight: 700
    lineHeight: 1.3
  meta:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.35
  nav-label:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    lineHeight: 1.2
  counter:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "11px"
    fontWeight: 800
    lineHeight: 1.2
    fontFeature: "'tnum' 1, 'lnum' 1"
rounded:
  mark: "2px"
  base: "3px"
  logo: "4px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "14px"
  gutter: "16px"
  section: "26px"
components:
  button-primary:
    backgroundColor: "{colors.rose}"
    textColor: "{colors.panel}"
    height: "56px"
  button-sign:
    backgroundColor: "{colors.sign}"
    textColor: "{colors.panel}"
    height: "56px"
  button-default:
    backgroundColor: "{colors.chip}"
    textColor: "{colors.ink}"
    rounded: "{rounded.base}"
    height: "48px"
  floor-tab-on:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.navy-deep}"
    height: "42px"
  ref-plate:
    backgroundColor: "{colors.sign}"
    textColor: "{colors.panel}"
    rounded: "{rounded.base}"
    width: "76px"
  ref-plate-selected:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.navy-deep}"
    rounded: "{rounded.base}"
  chip:
    backgroundColor: "{colors.chip}"
    textColor: "{colors.ink}"
    rounded: "{rounded.base}"
    height: "40px"
  search-field:
    backgroundColor: "{colors.panel}"
    rounded: "{rounded.base}"
    height: "50px"
---

# Design System: Mega Moda Mapa

## Overview

**Norte: "Placa de sinalização"**

A pessoa anda pelo corredor procurando um número de box. O app fala a mesma língua da sinalização do shopping: número em placa, cor chapada, canto reto, texto grande e pouco. Escolhido pelo dono do produto em 28/12/2026, no lugar do antigo "Catálogo de Atacado", que tinha cara de modelo pronto: caixinhas brancas arredondadas iguais, bordas finas, pílulas com sombra e negrito em tudo.

O mesmo sistema veste outro shopping trocando só as cores (no Gallo, vinho no lugar do marinho e vermelho no lugar do rosa).

## Cores: três papéis, sem mistura

- **Dourado (`--hi`) é o lugar.** Andar atual, placa do box escolhido, o mesmo box no mapa (2D e 3D), item ativo da barra e avanço dos passos. Texto sobre ele é sempre `--hi-ink`.
- **Marinho (`--sign`) é a placa.** Número do box nas listas, comandos do mapa, ações secundárias, cabeçalho. No escuro clareia para #38367c; no alto contraste escuro vira branco com texto preto.
- **Rosa (`--acc`) é a ação principal.** Uma por tela ("Traçar rota", "Próximo passo", "Navegar"), mais o "+" da lista e links.
- **Laranja (`--lst`)** é a Minha lista: pinos no mapa, números das paradas e contadores.
- **Azul (`--me`)** é você e a sua rota.
- Dourado não é cor de texto sobre papel claro: use `--gold-ink`.
- Toda cor nova entra nos três conjuntos: claro, `[data-theme=dark]` e `[data-hc]`.

### Cores de segmento
As 18 cores de `MM.SEGS` (Feminino #e0618e, Masculino #3b6fd1, Jeans #2f3d8f, Infantil #f2b632 etc.) identificam categorias e devem continuar distinguíveis entre si. No mapa: tira de 5px no topo do box, tinta translúcida e marcador quadrado. O ícone sobre a cor usa `MM.tinta`, que escolhe branco ou escuro. Na gaveta, a cor só aparece na lista "Tipos de loja", que serve de legenda; nas linhas e na ficha o tipo é só texto.

## Tipografia

Archivo variável em duas larguras. Condensada a 72% e pesada (800 a 850) só no que identifica: número do box, nome da loja na ficha, títulos. O que se lê para entender fica em largura normal e peso 450 a 500, com negrito apenas nas palavras que importam.

- Placa do box escolhido 32px; placa na lista 19px (14,5px quando passa de 6 caracteres).
- Nome na ficha 28px; título da gaveta 25px; subtítulo 20px.
- Instrução do passo 21px (18px em celular baixo).
- Nome na lista 17px/700; apoio 14px a 14,5px/450. Nada abaixo de 12px.
- Números que se comparam usam algarismos tabulares.

## Layout

Celular: cabeçalho e andares formam um bloco escuro só; o mapa ocupa o meio; a gaveta é papel, sem canto nem sombra. Os comandos do mapa ficam encostados na borda (coluna à direita, "Marcar onde estou" embaixo à esquerda), nunca flutuando. A partir de 900px, ou celular deitado, o painel de 420px fica ao lado do mapa. Alvo de toque mínimo de 40px, 44px ou mais nos botões de ícone.

## Forma e profundidade

Canto de 3px nos componentes, 2px no que é desenhado no mapa, zero no que encosta na borda. Sem sombra e sem borda em botões, listas e avisos: a separação vem da cor chapada, do espaço e de um fio de 1px entre linhas. No alto contraste, avisos ganham borda.

## Components

### Placa do box (assinatura)
O número do box aparece igual em todo lugar: placa marinho de 76px na lista, placa dourada grande na ficha. O box correspondente fica dourado no mapa: placa e lugar têm a mesma cor.

### Barra de ações
Na ficha e no passo, as ações formam uma peça única de 56px, separada por fios: primeiro a principal em rosa, depois as outras em marinho. Favorita ligada tem coração cheio dourado.

### Botões, filtros e campos
Botão comum e filtro: fundo `--chip`, sem borda. Filtro ligado: marinho. Busca de 50px com fio dourado em foco. A palavra encontrada ganha sublinhado dourado de 2px.

### Andares
Faixa dentro do bloco escuro; o andar atual é uma placa dourada. Contador quadrado ao lado do nome.

### Marcadores do mapa
Quadrado chapado na cor do tipo, sem contorno nem sombra. De perto, plaquinha com bloco de cor à esquerda e nome à direita. De longe, placa marinho com a contagem do corredor. Entrada e troca de andar são placas do mesmo desenho.

### Legenda da loja escolhida
`MM.legenda`: da loja escolhida sai uma linha de 1.2px em tinta (sem escalar com o zoom), com um ponto rosa de 4.5px e contorno na cor do fundo, que sobe ou desce 40px e corre na horizontal até o rótulo: REF em gold-ink a 13px sobre o nome em tinta a 17px, ambos 850 condensados, com halo de 4px. A direção (esquerda/direita, cima/baixo) segue a posição da loja na planta. Desenhada em pixels de tela (escala `--lgs`), entra com revelação da esquerda para a direita em 0.26s e fica estática com movimento reduzido. Some no zoom mais distante.

### Um passo por vez
Gaveta compacta no celular: "Passo 2 de 5", barra segmentada, texto de 21px e uma ação primária ("Próximo passo", e "Cheguei" no último). No mapa, o trecho do passo é uma linha azul cheia (`--me`) com ponta de seta; o resto da rota cai a 50%. No computador, a própria lista de passos é clicável e o passo ativo ganha fundo `--chip`.

### Rota acesa
Com rota aberta (loja, serviço ou Minha lista), o mapa inteiro perde a cor e escurece, em 2D e 3D. Ficam acesos só: o caminho, em azul contínuo de 5px com borda branca; o trecho do passo atual, mais grosso, com o resto em azul claro; o destino dourado; e as lojas citadas nos passos, que são referência para quem anda. Fechou a rota, as cores voltam. O primeiro passo mostra a rota do começo ao fim; a chegada aproxima da loja. A linha do passo se desenha uma vez, em 420 ms, e não se anima com `prefers-reduced-motion`.

- As cores viram cinza no próprio desenho (`apagaMapa`, classe `.ap`), sem filtro sobre as formas, para não pesar em celular simples. Só a imagem da planta usa filtro, com opacidade como garantia.
- No alto contraste, feito para sol forte, o fundo continua claro e só o caminho é reforçado.
- O nome da loja escolhida nunca fica atrás de "Marcar onde estou": sobe para cima da loja.

### Região
Ruas em volta dos prédios, chapadas e discretas: chão, vizinhos e vias nos tons do painel; verde e azul só no parque e no córrego. A cor forte fica para os nossos prédios.

- Prédio aberto ou de destino em dourado; os outros em marinho. Placa de 44px com nome e uma linha de apoio (lojas, encontradas, da lista ou "Você está aqui").
- Prédio sem contorno conhecido é só um ponto com placa. Nunca desenhar um contorno inventado.
- Placas e nomes de rua têm tamanho fixo na tela e nunca se cobrem, nem cobrem a linha da rota. Nome que não cabe no trecho reto some.
- Com rota entre prédios vale a "Rota acesa": o resto apaga e o passo atual fica mais forte.
- O crédito do OpenStreetMap fica sempre visível no canto de baixo.

### Compartilhar com QR Code
O QR é sempre preto sobre branco, nos três temas, com margem de 4 módulos. Acima da versão 15 o app não desenha o código e oferece só o link.

### Onde parei
Pino `--acc2` abaixo do ponto, com ícone de carro em traço; não usa rosa, porque não é seleção nem ação. Na tela inicial há uma linha de atalho (fio de 1px, ícone em `--acc2`): "Guardar onde parei" ou, com a vaga guardada, "Voltar para onde parei". Com a gaveta recolhida, o botão "Onde parei" da faixa faz o mesmo.

### Totem e apresentação
Capa e faixa de narração em `--navy2`, com fio e apoio em dourado e texto branco. No totem, controles de 56px ou mais e nada que dependa do aparelho da pessoa. "Destaque" é sempre escrito num selo com fio, nunca só pela estrela.

## Faça e não faça

- Faça: uma ação rosa por tela; dourado só para o lugar; ícone SVG de traço 1,9; respeite `prefers-reduced-motion`; fonte servida do próprio site.
- Não faça: pílula, sombra, borda fina em volta de caixa, cartão arredondado, negrito em texto corrido, quadradinho colorido como enfeite, emoji na interface do cliente, texto-chamada em caixa alta acima de título.
