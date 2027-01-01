# Conteúdo: anunciantes, contratos, campanhas, institucional, mídias, ofertas e vídeo

## Como o conteúdo chega à tela

Cada tela tem `slots` (posições no loop) e `tempo_slot` (segundos de cada posição). Um
**contrato** reserva slots de uma tela para um **anunciante** num período. A **campanha** do
anunciante diz quais **mídias** dele tocam, em quais telas, datas, dias e horários. Slots sem
anunciante recebem a **programação institucional** da empresa. `GET /telas/{id}/slots` mostra a
sequência montada (anunciantes e inserções institucionais) da tela.

## Anunciantes e contratos

- `GET /clientes` com o nome em `q` acha o anunciante; `GET /clientes/{id}` traz os contratos.
- `GET /contratos` filtra por `cliente_id` ou `tela_ref` (tela_code ou uuid): é o caminho para
  "em quais telas a farmácia está".
- Novo anunciante: `POST /clientes`. Contrato: `POST /contratos` com `cliente_id`, `tela_id`,
  `slots_contratados`, `contract_start_date` e, opcionais, `contract_end_date`,
  `exhibition_limit` e `contract_number` (sem ele, o banco gera; `GET /contratos/proximo-numero`
  mostra o próximo). Vários contratos do mesmo anunciante: `{"cliente_id", "contratos": [...]}`,
  até 100.
- `PATCH /contratos/{id}` muda slots, datas e limite de exibições; o número é imutável.
- **Tirar o anunciante de uma tela** (cancelamento): `POST /contratos/{id}/desvincular`. Sem
  `confirmar` devolve a prévia: as campanhas e mídias que deixam de existir. Mostre a prévia,
  peça o ok e chame de novo com `params: {"id": ..., "confirmar": "true"}`. Se a prévia apaga
  campanhas ou mídias, a conexão precisa também de `campanhas:delete` ou `midias:delete`.
- Alternativas mais leves, quando o cliente só quer parar por um tempo: pausar a campanha
  (`POST /campanhas/{id}/pausar`) ou tirar aquela tela das faixas da campanha (`PUT
  /campanhas/{id}`). Se não ficar claro se é cancelamento ou pausa, pergunte.
- `PUT /telas/{id}/slots` só reordena o loop: uma entrada por slot contratado, cada anunciante
  repetido exatamente o número de slots dele (422 se o total não bater).

## Campanhas

Campanha = programação de um anunciante. Corpo do `POST /campanhas`:

```json
{
  "cliente_id": "<uuid>",
  "name": "Verão 2027",
  "active": true,
  "blocks": [{
    "name": "Janeiro e fevereiro",
    "start_date": "2027-01-01", "end_date": "2027-02-28",
    "weekdays": [0, 1, 2, 3, 4, 5, 6],
    "all_day": true, "start_time": null, "end_time": null,
    "target_tela_ids": ["<uuid da tela>"],
    "item_midia_ids": ["<uuid da mídia>"]
  }]
}
```

- `weekdays`: 0 = domingo até 6 = sábado. Com `all_day: false`, informe `start_time` e
  `end_time` (`HH:MM`).
- As telas precisam ter contrato com o anunciante, e as mídias precisam ser dele (`GET /midias`
  com `cliente_id`). Leia os dois antes de montar.
- `item_midia_ids` aceita também itens de layout e widget (seção abaixo). Na leitura, cada item da faixa traz `tipo` e `layout_id`.
- A resposta de criar e substituir traz `avisos`: telas que não vão mostrar o que foi salvo. A gravação foi feita; conte ao usuário.
- `PUT /campanhas/{id}` substitui todas as faixas (o anunciante não muda): leia a campanha,
  altere e mande inteira. Em cada faixa, `tela_ids` da leitura vai em `target_tela_ids`, e o
  `midia_id` de cada item em `item_midia_ids`. Vale igual para a programação institucional.
- Estado: `ativar`, `pausar`, `duplicar`, `DELETE`. Campanha criada pelo anunciante no painel
  dele espera aprovação: `aprovar` com o `updated_at` da campanha que você leu e mostrou à pessoa
  (409 `stale` = o anunciante mudou depois: leia e mostre de novo), ou `recusar` com
  `rejection_reason` (o anunciante vê o texto).

## Programação institucional

Conteúdo da própria empresa (avisos, datas comemorativas, autopromoção) que entra nos slots sem
anunciante. Mesmo formato de `blocks` da campanha, sem `cliente_id`, usando mídias da biblioteca
institucional. `layout_area` (`playlist_1`/`playlist_2`) só importa quando a tela usa um layout
com áreas de playlist; o aviso `tela_sem_area` diz quantas telas não têm essa área. Ações: `GET`, `POST`, `PUT` (inteira), `ativar`, `pausar`, `duplicar`,
`DELETE` em `/programacao-institucional`.

Para saber quais telas têm espaço sobrando: `get_network_summary` (ocupação) e `GET
/telas/{id}/slots` por tela.

## Horário forçado

Uma faixa com `forced` toca só nos horários marcados, fora da rodada. Vale na campanha e na programação institucional:

```json
"forced": { "mode": "exact", "times": ["08:00", "12:00"] }
```

- `exact` corta o que está no ar em todas as telas da faixa; `after` espera a mídia atual terminar. Antes de gravar com
  `exact`, diga à pessoa quantas telas são e espere o ok.
- Os horários são `HH:MM`, na hora local de cada tela, nas datas e nos dias da semana da faixa. `all_day`, `start_time` e
  `end_time` são ignorados.
- No `PUT`, mande todas as faixas com o `id` que veio no `GET`. `forced` ausente mantém o horário que a faixa tem; `null` a devolve à
  rodada. Mande `forced` só na faixa cujo horário vai mudar, com o `id` da última leitura: ele muda a cada gravação.
- 409 `forced_block_conflict`: uma faixa com horário ficou de fora do pedido, ou alguém gravou o programa depois da sua
  leitura. Nada foi gravado, e a mensagem diz qual faixa. Leia de novo. Para excluí-la, tire antes o horário com `forced: null`.
- `avisos` conta o efeito: `tela_sem_horario_forcado` (o player ainda não toca horário forçado, e a faixa não aparece na tela),
  `horario_forcado_coincide` (duas faixas no mesmo horário tocam uma depois da outra) e `horario_exato_interrompe`. Conte à pessoa.
- Não vale em faixa de área da moldura.

## Itens de layout e widget

Um layout publicado ou um widget (hora, clima, bolsa, notícias) entra na faixa como **item de conteúdo**, não como arquivo.

- `POST /itens-conteudo` com `nome`, `cliente_id` (uuid do anunciante, ou `null` para a rede) e `tipo`: `layout` (com `layout_id`),
  `relogio`, `clima`, `bolsa`, `combinado` (os três juntos) ou `noticias` (com `feed_url`, o endereço do RSS). `duracao_segundos`, de
  3 a 300, só em widget da rede.
- O `id` devolvido vai em `item_midia_ids`: item de anunciante na campanha dele, item da rede na programação institucional. Sozinho, o
  item não aparece em tela nenhuma.
- Item criado não se edita: para mudar o tempo ou o feed, crie outro, troque na faixa e exclua o antigo.
- `GET /itens-conteudo` lista (filtros `tipo`, `layout_id`, `cliente_id`, que aceita `rede`). Antes de criar, veja se já existe um igual.
- `DELETE /itens-conteudo/{id}` tira o item de todas as programações e o exclui; o layout continua existindo.

## Mídias

- `GET /midias` (filtros `cliente_id`, `tipo` `video`/`image`), `GET /midias/{id}`.
- **Upload em três passos**:
  1. `POST /midias/uploads` com `cliente_id`, `content_type` (`image/jpeg`, `image/png`,
     `image/webp`, `video/mp4`, `video/quicktime`, `video/webm`) e `size` em bytes (até 500 MB).
     Devolve `upload_url`, `storage_key` e `headers`.
  2. O arquivo vai para `upload_url` por HTTP PUT, com exatamente aqueles `headers`, em até 2 h.
     Esse passo acontece fora do conector: se você não tem como enviar o arquivo por HTTP, o
     caminho é o usuário subir pelo painel.
  3. `POST /midias` com `storage_key`, `cliente_id`, `filename` e, se souber, `tela_id`,
     `duracao_segundos`, `width`, `height`. O tipo é conferido pelo conteúdo do arquivo (422
     `invalid_media_content` se não bater). Vídeo nasce `processing`: consulte `GET /midias/{id}`
     até `transcode_status` ser `ready` ou `failed`.
- **Vídeo cortando no fim**: o vídeo é mais longo que o `tempo_slot` da tela. Confira a duração
  (`duracao_segundos`) e o slot da tela, e use `POST /midias/{id}/ajuste-slot` com
  `target_seconds` igual ao slot. Cria uma cópia acelerada (o original fica), que nasce
  `processing`; depois troque a mídia na campanha pela cópia.
- `DELETE /midias/{id}` exclui.

## Estúdio: elementos e pastas

Elemento é material para criar layouts e vídeos: foto, logo, fundo, clipe ou bloco. Não toca na tela sozinho; o que toca está em Mídias.

- `GET /estudio/elementos` procura por nome (`q`), `categoria` e `cliente_id`. Sem `cliente_id`, é o acervo da rede.
- Mídia que já existe: `POST /estudio/elementos` com `midia_id` e `categoria`. Não copia o arquivo nem gasta cota.
- Arquivo novo, em três passos: `POST /estudio/envios` devolve `upload_url` e `headers`; o arquivo vai por HTTP PUT, fora do
  conector, em até 2 h; `POST /estudio/envios/{id}/concluir` cria o elemento. Clipe volta `em_preparo`: consulte
  `GET /estudio/elementos/{id}` até `pronto`.
- Usar num projeto: `POST /estudio/elementos/{id}/usar` com `layout_id` ou `projeto_id` devolve os ids das mídias. Ponha o id
  no rascunho do layout ou no campo do vídeo. O elemento e o projeto têm de ser do mesmo dono.
- Para tocar numa campanha: `POST /estudio/elementos/{id}/publicar-em-midias`.
- `PATCH` com `retirado` tira da lista de escolha sem mexer em quem já usa. `DELETE` (risco) exclui; 409 `in_use` quando está em uso.
- Pastas: `/estudio/pastas`, com `secao` `elementos` ou `projetos`. `POST /estudio/mover` põe um elemento, layout ou vídeo
  numa pasta, ou o tira dela (`pasta_id: null`). Excluir a pasta não exclui o conteúdo.
- `GET /estudio/projetos` com `tipo` `layout` ou `video` lista os projetos e a pasta de cada um. Pede também a permissão de ler
  layouts ou vídeos.

## Catálogo de ofertas

O catálogo guarda produtos, preços, ofertas e lojas. Um layout com fonte de catálogo mostra as
ofertas vigentes na tela e as tira sozinho quando vencem.

1. `GET /catalogos`: veja antes se já existe um para a rede ou para o anunciante.
2. `POST /catalogos` com `nome`, `ramo` e `cliente_id` (`null` = da rede). O ramo traz os campos
   extras e as casas decimais; mande `campos` só para trocar os do ramo (`[]` = nenhum).
   403 `catalog_terms_required`: uma pessoa precisa aceitar o termo do catálogo ao conectar o
   assistente. Passe a mensagem ao usuário; tentar de novo não resolve.
3. `POST /catalogos/{id}/produtos/importar` com `itens`. Mande antes com `simular: 1` nos params e mostre o
   resumo. Produto que não vier continua no catálogo; `ativo: false` desativa.
4. Ofertas: `POST /catalogos/{id}/ofertas/importar` **troca a lista vigente inteira**, e a oferta
   que não vier deixa de valer. Para uma só, `POST /catalogos/{id}/ofertas`; para mudar ou
   encerrar, `PATCH /catalogos/{id}/ofertas/{oferta}` e `.../encerrar`.
5. Preço por loja: `PUT /catalogos/{id}/lojas/{codigo}` cadastra a loja e
   `PUT /telas/{id}/catalogos/{catalogo}` liga a tela a ela.
6. Na tela: layout com `catalog` (`references/layouts.md`), depois publicação e item de conteúdo.

- Campo extra: `PUT /catalogos/{id}/campos/{chave}` inclui ou altera um, sem mexer nos outros. Tipo
  e escopo não mudam depois. O valor de cada produto vai em `extra`, na importação. Remover o campo
  (`DELETE`) tira o valor do layout na hora.
- `DELETE /catalogos/{id}` (risco) apaga produtos, ofertas e histórico, sem volta: confirme pelo
  nome do catálogo. 409 `catalog_in_use` lista os layouts que o usam.
- Preço, condição e aviso legal são de quem anuncia: use os que a pessoa deu, nunca invente.

## Criador de vídeo (arte e vídeo a partir de modelo)

É o caminho quando o usuário pede "uma arte", "um vídeo", "uma peça" para as telas. O vídeo sai
na resolução e na duração do slot da tela escolhida e cai na biblioteca de mídias.

1. `GET /videos/modelos`: modelos (`aviso`, `oferta`, `livre`, `canvas`, `html`) e os campos de cada um.
   `livre` e `canvas` trazem `document_schema` (JSON Schema do roteiro ou do canvas). `livre`
   só aparece quando está liberado para a organização. `html` é vídeo escrito em HTML e CSS com
   animação, sem script nem rede: `reference` traz as regras; arquivos entram pelo nome, ligados
   em `campos.elementos`. HTML recusado volta em `html_erros` no projeto salvo.
2. `POST /videos/projetos` com `cliente_id` (uuid do anunciante, ou `"institucional"` para peça
   da empresa), `template_id`, `tela` (tela_code ou uuid; a tela precisa ter resolução e
   `tempo_slot`) e `campos` (textos; imagens e vídeos são ids de mídias do dono). Salva como
   rascunho e não gasta crédito; erro de campo volta em `details`. `PUT /videos/projetos/{id}`
   edita; mande o `updated_at` que você leu e, se voltar 409 `stale`, alguém salvou antes: leia
   de novo e reenvie.
3. `GET /videos/saldo`: saldo e custo de um vídeo. Mostre ao usuário e peça o ok.
4. `POST /videos/projetos/{id}/pedido-geracao` (risco, `idempotency_key` obrigatório) com o
   `updated_at` do projeto responde 202 com um pedido e o `confirmar_url`. Nada é cobrado aqui:
   mande o link ao usuário, que vê custo e saldo no painel e confirma. Os créditos saem na
   confirmação. 402 `insufficient_credits` sem saldo. O pedido vale 30 minutos; acompanhe em
   `GET /pedidos/{id}` e, `concluido`, `resultado` traz a geração. O antigo
   `POST /videos/projetos/{id}/gerar` responde 409 `confirmation_required`.
5. `GET /videos/geracoes/{id}` até ficar pronta: traz `midia_id`. Cancelar só na fila
   (`POST /videos/geracoes/{id}/cancelar`).
6. Coloque o vídeo no ar: campanha do anunciante, ou programação institucional para peça da
   empresa.

Exemplo, "arte de natal para as telas sem anunciante": veja as telas com slots livres, crie o
projeto com `cliente_id: "institucional"`, modelo `aviso` ou `canvas`, mostre saldo e custo e
peça o ok para pedir a geração (quem confirma no painel é ele). São duas decisões: gastar o crédito e pôr no ar. Proponha junto as telas e
o período (de dezembro até o Natal) e só crie a programação institucional, que nasce ativa,
depois do ok para a veiculação. Sem esse ok, não crie a programação: o vídeo fica na biblioteca
e você diz como pôr no ar depois.
