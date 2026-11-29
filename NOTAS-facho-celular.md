# Facho dos LEDs no celular (branch claude/lp-celular-glow, v=20261129h)

## Causa encontrada

O facho não estava "fraco": ele estava sendo recolorido pelo modo escuro forçado do navegador no Android
(a barra inferior das fotos é a do Samsung Internet; no Chrome é o "tema escuro para sites").
Esse modo inverte a luminosidade de preenchimentos e degradês SVG claros que ele trata como fundo.

Evidência nas fotos do S26 Ultra:

- Branco Frio (#D4F0FF, quase branco) virou um cone cinza escuro, quase invisível. Só uma inversão de luminosidade explica isso.
- Ocean Blue (#2EE6D6) e o azul claro do Dual ficaram escurecidos e esverdeados, mas sem sumir, porque já são cores mais escuras.
- A foto do barco, os pontos de LED e os botões continuaram iguais: o filtro poupa fotos e elementos pequenos.
- A emulação headless nunca reproduziu porque roda sem esse modo escuro. Por isso aumentar opacidade e alcance (ea26e6f, 864c287) não resolvia.

O `color-scheme: dark` que já estava no CSS não bastou para esse navegador.

## O que mudou

1. Os cones deixaram de ser `path` com `radialGradient` SVG. Agora são um bitmap PNG por cor, gerado uma vez no carregamento
   por canvas 2D (pixel a pixel, sem filtro, blend ou degradê na hora de pintar) e reaproveitado por `<use>` em todos os LEDs,
   com translate, rotate e scale. O resultado é o mesmo no desktop e no Android.
2. Perfil de opacidade, alcance (80 laterais, 84 popa) e cores voltaram aos valores do print aprovado (51bdcac), sem o halo extra.
3. `<meta name="color-scheme" content="dark">` no head e `@media (prefers-color-scheme: dark)` para o navegador saber que a página já é escura.
4. Cache-bust em `?v=20261129h` (LP_V e query dos assets).

Sem mudança: botões Branco / Ambos / Azul só na prévia do Dual Color; resumo, WhatsApp e `cor_desejada` só com "Dual Color";
sem faixa de preview; Worker, formulário e envio de leads intocados.

## Como conferir no S26 Ultra

Depois do merge e da publicação, abrir a LP com `?v=20261129h` e testar Branco Frio: o cone tem que aparecer claro, não cinza.
Se ainda escurecer, conferir em Configurações do navegador se o modo escuro para páginas está ligado e testar com ele desligado
para confirmar o diagnóstico.
