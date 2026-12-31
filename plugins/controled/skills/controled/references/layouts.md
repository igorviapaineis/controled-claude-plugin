# Layouts

Um layout é uma tela desenhada que o player monta ao vivo: textos, imagens, notícias de um feed
RSS, relógio, clima, cotações e áreas que tocam mídias. As notícias giram sozinhas: o layout
mostra `item_count` notícias, cada uma por `seconds_per_item` segundos.

## Passo a passo

1. **Fonte das notícias** (só se o layout tiver notícias). `GET /fontes-conteudo` lista os feeds
   já cadastrados. Para um feed novo, `POST /fontes-conteudo` com `{"url": "<URL do RSS>"}`:
   devolve 201 quando cria e 200 quando a organização já tinha a mesma URL. Use a URL do RSS
   oficial do veículo. Se não souber a URL, procure (busca na web, se houver) ou pergunte ao
   usuário; não invente.
2. **Tamanho do canvas**. Use a resolução da tela onde o layout vai rodar (`GET /telas/{id}`,
   campos `width` e `height`): 1920×1080 para painel horizontal, 1080×1920 para totem vertical.
   Se for para várias telas com resoluções diferentes, pergunte ou faça um layout por formato.
3. **Criar**: `POST /layouts` com `{"name", "canvas_width", "canvas_height"}` (32 a 7680 px).
   Nasce vazio e devolve o `id`.
4. **Salvar o rascunho**: `PUT /layouts/{id}/rascunho` com o documento inteiro (modelo abaixo)
   e o `edit_seq` que `GET /layouts/{id}/rascunho` devolve (ela traz o rascunho, quando há um,
   senão a versão publicada; `GET /layouts/{id}` mostra só o que está no ar). Ele substitui o rascunho inteiro; as telas
   continuam com a versão publicada. Se voltar 409 `stale`, alguém salvou antes: leia de novo com
   `GET /layouts/{id}/rascunho`, refaça a mudança sobre o que voltou e reenvie com o `edit_seq` novo.
5. **Publicar**: você só pede; uma pessoa confirma. `POST /layouts/{id}/pedido-publicacao` (risco,
   `idempotency_key` obrigatório) com o `edit_seq` do rascunho que você salvou responde 202 com um
   pedido e o `confirmar_url`. Mande o link ao usuário: ele abre no painel, vê onde o layout aparece
   e confirma ou recusa. O pedido vale 30 minutos; `GET /pedidos/{id}` mostra o estado
   (`aguardando_confirmacao`, `concluido`, `recusado`, `expirado`). Se você salvar o rascunho de
   novo depois do pedido, a confirmação é recusada: peça outra vez. Nunca diga que publicou antes
   do estado `concluido`. Anunciante com o layout em campanha aprovada: a confirmação manda a
   revisão para a análise da rede, e o layout só vai ao ar depois dela. Publicar não põe um
   layout novo em tela nenhuma: siga "Pôr o layout na tela", abaixo.

O antigo `PUT /layouts/{id}`, que salvava e publicava de uma vez, responde 409
`publication_required` e não grava nada.

Outras ações: `PATCH /layouts/{id}` renomeia (o nome não vai no rascunho; o dono só muda no painel), `POST /layouts/{id}/duplicar` copia,
`DELETE /layouts/{id}` exclui. 409 `layout_in_use` = há item de conteúdo com ele, mesmo fora da programação: `details` traz os
ids, exclua cada um com `DELETE /itens-conteudo/{id}` e tente de novo. 422 = é moldura de alguma tela: troque a moldura antes.

## Pôr o layout na tela

O layout precisa estar publicado. `aplicavel_em`, em `GET /layouts`, diz onde ele serve: `programacao`, `moldura` ou `null` (nenhum
dos dois; por exemplo, nunca publicado).

- **Na programação** (`programacao`): ele toca num slot, como uma mídia.
  1. `POST /itens-conteudo` com `{"nome", "cliente_id", "tipo": "layout", "layout_id"}`. `cliente_id` é o anunciante dono do layout,
     ou `null` quando o layout é da rede.
  2. Ponha o `id` do item em `item_midia_ids` de uma faixa e salve: campanha do anunciante, ou programação institucional para item da
     rede (`references/conteudo.md`).
- **Como moldura** (`moldura`: layout da rede com área `ads`): ele fica fixo em volta dos anúncios da tela. `PATCH /telas/{id}` com
  `{"frame_layout_id": "<uuid do layout>"}`; `null` tira. Não usa item.

Pôr no ar é outra decisão da pessoa, além de publicar: diga em quais telas o layout vai aparecer e espere o ok. Faça isso depois do pedido
de publicação `concluido`: pôr o layout em mais telas muda o alcance que a pessoa viu, e a confirmação é recusada.

A resposta traz `avisos`. `tela_nao_exibe_layout` lista as telas em que o conteúdo não vai aparecer, porque o equipamento não suporta
layout ou o player ainda não informou (`supports_layout` em `GET /telas/{id}`). A gravação foi feita mesmo assim: conte ao usuário
quais telas ficaram de fora.

## Documento (`PUT /layouts/{id}/rascunho`)

| Campo | Regra |
|---|---|
| `edit_seq` | o número que `GET /layouts/{id}/rascunho` devolveu |
| `item_count` | 1 a 6 notícias por volta |
| `seconds_per_item` | 3 a 50 segundos por notícia |
| `content_source_id` | uuid da fonte RSS, ou `null` sem notícias |
| `catalog` | `{ "id", "setor_id"?, "categoria_id"? }` de `GET /catalogos`, ou `null`; obrigatório |
| `background` | cor `#RRGGBB` ou `#RRGGBBAA` |
| `elements` | até 20 elementos |

Todo elemento tem `id` (único no layout, até 64 caracteres), `type` e a caixa `x`, `y`, `w`, `h`
em **% do canvas** (0 a 100, origem no canto superior esquerdo). Texto mede a fonte em
`fontSizePct`, % da altura do canvas (1 a 30): num canvas de 1080 px, 4 dá cerca de 43 px.

Estilo de texto (`style`, obrigatório nos elementos de texto): `color` (padrão `#ffffff`),
`fontSizePct` (padrão 4), `align` (`left`, `center`, `right`), `maxLines` (0 a 5; 0 = sem
limite), `background` (cor ou `null`), `fontFamily` (`geist`, `inter`, `roboto`, `montserrat`,
`poppins`, `oswald`, `bebas`, `playfair`, `lora`, `source-serif`, `jetbrains-mono`,
`roboto-mono`), `bold`.

Animação de entrada opcional (`enter`): `{"kind": "fade" | "slide_left" | "slide_right" |
"slide_up" | "slide_down", "duration": 0.2-2, "delay": 0-3}`. No máximo 8 elementos animados.

### Tipos de elemento

| `type` | Campos próprios | Uso |
|---|---|---|
| `rect` | `fill` (cor) | faixas, fundos de bloco |
| `text` | `text` (até 500), `style` | texto fixo |
| `image` | `midiaId`, `fit` (`cover`/`contain`) | logo ou foto da biblioteca; só imagem, vídeo é recusado |
| `feed_title` | `itemOffset`, `style`, `field` | título da notícia |
| `feed_body` | `itemOffset`, `style`, `field` | resumo da notícia |
| `feed_image` | `itemOffset`, `imageIndex` (0-3), `fit`, `pan`, `fallbackMidiaId`, `field` | foto da notícia |
| `feed_date` | `itemOffset`, `style`, `format` (`date`/`datetime`) | data da notícia |
| `feed_qr` | `itemOffset` | QR code do link da notícia |
| `clock` | `style`, `format` (`time`, `date`, `datetime`, `weekday`) | relógio no fuso da tela |
| `weather` | `style`, `field` (obrigatório: `temperature`, `condition`, `icon`, `min_max`, `city`), `city`, `state` | clima; sem `city`/`state` usa a cidade da tela; `state` é a UF com 2 letras |
| `market` | `style`, `symbols` (1 a 6 de `IBOV`, `IFIX`, `PETR4`, `VALE3`, `ITUB4`, `AMBEV`) | cotações |
| `area` | `role` (`ads`, `playlist_1`, `playlist_2`), `items` | região que toca mídias |

`itemOffset` (0 a 5) escolhe qual notícia da volta o elemento mostra: 0 é a notícia da vez, 1 a
seguinte. Título, foto e data da mesma notícia usam o mesmo `itemOffset`.

Regras que o servidor recusa com 400 ou 422:
- `pan` (foto em movimento contínuo) em no máximo um `feed_image`, com `fit: "cover"` e sem
  `enter`.
- Áreas não se sobrepõem, cada `role` aparece uma vez, não têm `enter`. `items`
  (`[{"midiaId", "durationSeconds": 1-300}]`, até 50) só em `playlist_1` e `playlist_2`; a área
  `ads` toca os anúncios contratados da tela.
- Ids repetidos.

## Exemplo: notícias com faixa de clima embaixo (1920×1080)

```json
{
  "edit_seq": 0,
  "item_count": 5,
  "seconds_per_item": 10,
  "content_source_id": "<uuid da fonte>",
  "catalog": null,
  "background": "#0b1220",
  "elements": [
    {"id": "foto", "type": "feed_image", "x": 0, "y": 0, "w": 55, "h": 82, "itemOffset": 0, "fit": "cover"},
    {"id": "titulo", "type": "feed_title", "x": 58, "y": 8, "w": 39, "h": 40, "itemOffset": 0,
     "style": {"fontSizePct": 6, "bold": true, "maxLines": 4, "fontFamily": "montserrat"},
     "enter": {"kind": "fade", "duration": 0.6}},
    {"id": "resumo", "type": "feed_body", "x": 58, "y": 50, "w": 39, "h": 28, "itemOffset": 0,
     "style": {"fontSizePct": 3.2, "maxLines": 4, "color": "#cbd5e1"}},
    {"id": "faixa", "type": "rect", "x": 0, "y": 82, "w": 100, "h": 18, "fill": "#111827"},
    {"id": "clima-icone", "type": "weather", "field": "icon", "x": 3, "y": 85, "w": 7, "h": 12,
     "style": {}},
    {"id": "clima-temp", "type": "weather", "field": "temperature", "x": 11, "y": 85, "w": 12, "h": 12,
     "style": {"fontSizePct": 7, "bold": true}},
    {"id": "clima-cond", "type": "weather", "field": "condition", "x": 24, "y": 86, "w": 30, "h": 10,
     "style": {"fontSizePct": 3.5, "color": "#cbd5e1"}},
    {"id": "hora", "type": "clock", "format": "time", "x": 80, "y": 85, "w": 17, "h": 12,
     "style": {"fontSizePct": 7, "bold": true, "align": "right"}}
  ]
}
```

Para totem vertical (1080×1920), empilhe: foto em cima (`h` ~45), título e resumo no meio,
faixa de clima e hora embaixo. Ajuste `fontSizePct` pensando em leitura a distância: título
entre 4 e 7, corpo entre 2,5 e 4.

## Layout em HTML

Para um visual que os elementos prontos não alcançam (gradientes, SVG, tipografia livre,
animação em CSS), crie o layout em HTML+CSS. Não há JavaScript: o que muda na tela vem dos
marcadores `{{...}}`, que o player troca pelos dados reais.

1. `POST /layouts` com `"mode": "html"`. Ele nasce com um modelo inicial que já funciona.
2. Leia `GET /layouts/html-referencia`: marcadores, elementos e atributos aceitos, CSS
   permitido, fontes, limites e um exemplo completo. Para os campos próprios de um feed,
   `GET /fontes-conteudo/{id}/campos`.
3. `PUT /layouts/{id}/rascunho` com `edit_seq`, `item_count`, `seconds_per_item`,
   `content_source_id`, `catalog`, `background`, `html` (até 64 KB) e, se precisar, `areas`.
4. Se voltar `422 html_invalid`, `details` traz todos os erros de uma vez, com `line`,
   `column`, `rule` e `name`. Corrija todos e mande de novo.

Regras que mais derrubam o HTML:
- Desenhe em px contra `canvas_width` × `canvas_height`; a tela estica para o tamanho real.
- Marcador de texto fica dentro do texto (`<h1>{{feed[0].title}}</h1>`). Marcador de imagem é
  o `src` inteiro de um `<img>` (`<img src="{{feed[0].image[0]}}">`). Em atributo ou em CSS, é
  recusado.
- Sem `<script>`, `on*`, `<a>`, `<iframe>`, `<link>`, `@import`, `@font-face` ou `url()` externo;
  no CSS, `url()` só para `#id` do próprio SVG.
- Imagem da biblioteca: `{{media["<uuid>"]}}`. Reserva quando a foto falta:
  `{{feed[0].image || media["<uuid>"]}}`.
- Fontes: só as da referência (`font-family: "Bebas Neue", sans-serif`).

Exemplo curto (1920×1080):

```html
<style>
.tela { position: absolute; inset: 0; background: #0b1d3a; color: #fff; font-family: "Inter", sans-serif; }
.foto { position: absolute; right: 0; top: 0; width: 1040px; height: 1080px; object-fit: cover; }
.titulo { position: absolute; left: 80px; top: 120px; width: 760px; font-family: "Bebas Neue", sans-serif; font-size: 104px; line-height: 0.95; }
.hora { position: absolute; left: 80px; bottom: 72px; font-size: 48px; font-weight: 700; }
</style>
<div class="tela">
  <img class="foto" src="{{feed[0].image[0]}}" alt="">
  <h1 class="titulo">{{feed[0].title}}</h1>
  <div class="hora">{{clock.time}} · {{weather.temperature}}</div>
</div>
```
