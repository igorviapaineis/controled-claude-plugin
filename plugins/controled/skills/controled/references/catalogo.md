# Catálogo de ações do Controled

Gerado do código da API; não edite à mão. São 147 ações. O id da ação é `MÉTODO /caminho`, igual ao que `search_actions` devolve.
Para o schema exato de params e body, chame `search_actions` com o id exato (ex.: `search_actions({query: "PUT /layouts/{id}", limit: 1})`).

Legenda: `[escopo]`; **risco** = ação destrutiva ou privilegiada, a mesma marca `risk` do `search_actions` (confirmar antes): roda pelo `risk_action`, e as outras escritas pelo `write_action`; **Idempotency-Key** = a ação exige `idempotency_key`; **cargo N+** = pelo conector, só usuário com cargo de nível N ou mais (abaixo disso, 403 `insufficient_role`). Todo POST pede `idempotency_key`.

## Rede e telas

- `GET /resumo` [telas:read]: Resumo da operação e da ocupação da rede. Ocupação e contratos a vencer exigem contratos:read; anunciantes sem campanha exige clientes:read. Sem o escopo, o bloco é null.
- `GET /telas` [telas:read]: Lista telas.
- `GET /telas/{id}` [telas:read]: Detalha uma tela.
- `POST /telas/{id}/serial` [telas:write] **risco**: Mostra o serial de ativação de uma tela pendente a uma pessoa conectada. Pede também a permissão `telas:serial` e cargo de criar tela (nível ≥ 30); chave de API recebe 403 `serial_forbidden`. O serial é uma credencial: mostre só a quem pediu e não repita em resumos. Só tela sem player; numa tela já ativada,…
- `GET /telas/{id}/slots` [telas:read]: Sequência de anunciantes e inserções institucionais da tela.
- `PATCH /telas/lote` [telas:write] **risco**: Aplica os mesmos campos a até 100 telas. Valida todas as referências e regras antes de escrever. A escrita usa o rollback compensatório do painel; se o desfazer falhar, parte das alterações pode ter ficado aplicada.
- `POST /telas` [telas:write]: Cria uma tela. O serial de ativação só é incluído para o OAuth do app Controled; a entrega é auditada.
- `PATCH /telas/{id}` [telas:write]: Atualiza uma tela (só os campos enviados). `frame_layout_id` define a moldura: um layout da rede com `aplicavel_em: "moldura"` em `GET /layouts`; `null` tira. A moldura não precisa de item de conteúdo. `rotation` gira a tela inteira (90 ou 270 = em pé, vertical); o player pode…
- `DELETE /telas/{id}` [telas:delete] **risco**: Exclui uma tela sem contratos de anunciante.
- `GET /telas/{id}/status` [telas:read]: Estado ao vivo da tela, com o último screenshot.
- `GET /telas/{id}/exibicoes` [telas:read]: Exibições recentes da tela. Janela de até 31 dias, das mais recentes, só dentro da retenção do log bruto (dias recentes). Mês inteiro ou histórico mais antigo: GET /relatorios/exibicoes.
- `PUT /telas/{id}/slots` [telas:write]: Define a sequência de anunciantes nos slots da tela.
- `GET /telas/{id}/brilho` [telas:read]: Agenda de brilho da tela.
- `PUT /telas/{id}/brilho` [telas:write]: Substitui a agenda de brilho da tela.
- `POST /telas/pareamentos` [telas:write]: Vincula um player à tela pelo QR que ele exibe.
- `GET /telas/pareamentos/{id}` [telas:write]: Estado do último pareamento da tela (`{id}` é a tela).
- `GET /telas/{id}/arquivos` [telas:write]: Lista os arquivos de configuração da tela.
- `DELETE /telas/{id}/arquivos` [telas:write] **risco**: Apaga um arquivo de configuração da tela.
- `PUT /telas/{id}/catalogos/{catalogo}` [telas:write]: Liga a tela a uma loja de um catálogo, ou desliga. Na tela ligada, a oferta da loja vence a oferta geral do mesmo produto. `{ "loja": null }` desliga. Só credencial da rede.

## Diagnósticos

- `POST /telas/{id}/diagnosticos` [diagnosticos:write] **cargo 50+**: Abre (ou reafirma) um diagnóstico.
- `GET /diagnosticos` [diagnosticos:read]: Lista diagnósticos.
- `GET /diagnosticos/{id}` [diagnosticos:read]: Detalha um diagnóstico.
- `PATCH /diagnosticos/{id}` [diagnosticos:write] **cargo 50+**: Resolve um diagnóstico.
- `GET /diagnostico-codigos` [diagnosticos:read]: Lista o catálogo de códigos.

## Comandos ao player

- `POST /telas/{id}/comandos` [comandos:write] **risco**: Enfileira um comando para a tela. Responde 202. `MACHINE_REBOOT` exige também `comandos:reboot`. Tela offline fica `pending` com `warning`.
- `POST /comandos` [comandos:write] **risco**: Enfileira um comando para várias telas. Até 100 telas, um comando por máquina. Tudo ou nada: uma tela fora da organização recusa o lote inteiro. `MACHINE_REBOOT` exige também `comandos:reboot`.
- `GET /comandos/{id}` [comandos:read] **cargo 30+**: Estado de um comando. Como o player reportou; no screenshot, o link da imagem quando ela chega.

## Anunciantes e contratos

- `GET /clientes` [clientes:read]: Lista anunciantes.
- `GET /clientes/{id}` [clientes:read]: Detalha um anunciante.
- `POST /clientes` [clientes:write]: Cria um anunciante (contratos vão por POST /contratos).
- `PATCH /clientes/{id}` [clientes:write]: Atualiza um anunciante (só os campos enviados).
- `GET /contratos` [contratos:read]: Lista contratos (filtros `cliente_id` e `tela_ref`).
- `POST /contratos` [contratos:write]: Cria um contrato, ou vários de um anunciante (`contratos[]`).
- `GET /contratos/proximo-numero` [contratos:read]: Próximo número de contrato que o banco vai gerar.
- `PATCH /contratos/{id}` [contratos:write]: Atualiza um contrato. Slots, datas e limite de exibições. O número do contrato é imutável.
- `POST /contratos/{id}/desvincular` [contratos:write] **risco**: Desvincula a tela do anunciante. Sem `confirmar=true` devolve só a prévia do impacto. Com `confirmar=true`, se a prévia apagar campanhas exige também `campanhas:delete`, e se apagar mídias exige `midias:delete` (403 sem eles).

## Campanhas

- `GET /campanhas` [campanhas:read] **cargo 30+**: Lista campanhas.
- `GET /campanhas/{id}` [campanhas:read] **cargo 30+**: Detalha uma campanha.
- `POST /campanhas` [campanhas:write]: Cria uma campanha. Com faixas, telas e mídias, pelas mesmas regras do editor do painel. Layout e widget entram como item: crie em `POST /itens-conteudo` e use o `id` em `item_midia_ids`. `forced` numa faixa a faz tocar em horários marcados. `avisos` diz…
- `PUT /campanhas/{id}` [campanhas:write]: Substitui uma campanha. Troca todas as faixas; o anunciante não muda. Envie o `id` de cada faixa que veio do GET. Horário forçado: `forced` marca ou muda, `forced: null` tira, e a faixa que não cita `forced` mantém o que tem. Deixar de fora uma faixa com…
- `DELETE /campanhas/{id}` [campanhas:delete] **risco**: Exclui uma campanha.
- `POST /campanhas/{id}/duplicar` [campanhas:write]: Duplica a campanha como "<nome> (cópia)". Copia também o horário forçado das faixas. `avisos` diz onde ele coincide com o da campanha original.
- `POST /campanhas/{id}/ativar` [campanhas:write]: Ativa a campanha. `avisos` diz quais telas não vão mostrar a campanha e o que o horário forçado interrompe.
- `POST /campanhas/{id}/pausar` [campanhas:write]: Pausa a campanha.
- `POST /campanhas/{id}/aprovar` [campanhas:write]: Aprova a campanha (o aprovador registrado é o criador da chave). Aprova a versão que você revisou: envie o `updated_at` recebido em `GET /campanhas/{id}`. Se o anunciante salvou a campanha depois disso, a resposta é 409 `stale` e nada é aprovado. O campo é obrigatório.
- `POST /campanhas/{id}/recusar` [campanhas:write]: Recusa a campanha com a observação que o anunciante vê.

## Programação institucional

- `GET /programacao-institucional` [campanhas:read] **cargo 30+**: Lista as programações institucionais da organização.
- `POST /programacao-institucional` [campanhas:write]: Cria uma programação institucional. Usa mídias da biblioteca institucional. Layout e widget entram como item da rede: crie em `POST /itens-conteudo` com `cliente_id` nulo e use o `id` em `item_midia_ids`. `forced` numa faixa a faz tocar em horários marcados. `avisos` diz…
- `GET /programacao-institucional/{id}` [campanhas:read] **cargo 30+**: Detalha uma programação institucional. Traz faixas, telas e mídias.
- `PUT /programacao-institucional/{id}` [campanhas:write]: Substitui a programação institucional inteira (todas as faixas). Envie o `id` de cada faixa que veio do GET. Horário forçado: `forced` marca ou muda, `forced: null` tira, e a faixa que não cita `forced` mantém o que tem. Deixar de fora uma faixa com horário forçado recusa a gravação inteira. `avisos`…
- `DELETE /programacao-institucional/{id}` [campanhas:delete] **risco**: Exclui uma programação institucional.
- `POST /programacao-institucional/{id}/duplicar` [campanhas:write]: Duplica a programação como "<nome> (cópia)". Copia também o horário forçado das faixas. `avisos` diz onde ele coincide com o da programação original.
- `POST /programacao-institucional/{id}/ativar` [campanhas:write]: Ativa a programação institucional. `avisos` diz quais telas não vão mostrar a programação e o que o horário forçado interrompe.
- `POST /programacao-institucional/{id}/pausar` [campanhas:write]: Pausa a programação institucional.

## Mídias

- `GET /midias` [midias:read] **cargo 30+**: Lista as mídias (imagens e vídeos) da organização.
- `POST /midias/uploads` [midias:write]: Gera a URL assinada de envio de mídia. Envie o arquivo com PUT e exatamente os `headers` devolvidos, dentro de 2 h. Depois registre com POST /midias.
- `POST /midias` [midias:write]: Registra o arquivo enviado. O tipo é conferido pelo conteúdo (assinatura do arquivo): se não bater, o arquivo é apagado e a resposta é 422 `invalid_media_content`. Vídeo nasce `processing`.
- `GET /midias/{id}` [midias:read] **cargo 30+**: Detalha uma mídia. Traz `transcode_status`: consulte até `ready` ou `failed`.
- `DELETE /midias/{id}` [midias:delete] **risco**: Exclui uma mídia.
- `POST /midias/{id}/ajuste-slot` [midias:write]: Acelera um vídeo para uma duração. Cria uma cópia do vídeo acelerada para caber em `target_seconds`. A cópia nasce `processing`. Se o anunciante já tem a cópia deste vídeo com esta duração, devolve a que existe. Com 20 ajustes da organização na fila, 429 com `Retry-After`.

## Itens de conteúdo (layout e widget na programação)

- `GET /itens-conteudo` [midias:read] **cargo 30+**: Lista os itens de layout e widget da programação. Ativos e inativos. Com `layout_id`, os itens que impedem excluir aquele layout.
- `POST /itens-conteudo` [midias:write]: Cria o item que põe um layout publicado ou um widget na programação. Sozinho o item não aparece em tela nenhuma: use o `id` dele em `item_midia_ids` ao salvar a campanha (`/campanhas`) ou a programação institucional (`/programacao-institucional`). Layout: precisa estar publicado, com `aplicavel_em:…
- `GET /itens-conteudo/{id}` [midias:read] **cargo 30+**: Detalha um item de layout ou widget.
- `DELETE /itens-conteudo/{id}` [midias:delete] **risco**: Exclui um item de layout ou widget e o tira das programações. O layout continua existindo; só o item é excluído.

## Layouts e fontes de notícia

- `GET /layouts` [layouts:read]: Lista os layouts da organização.
- `POST /layouts` [layouts:write]: Cria um layout vazio (o documento entra com `PUT /layouts/{id}/rascunho`). `mode: "html"` cria um layout em HTML+CSS livre com marcadores como `{{feed[0].title}}`, já com um modelo inicial válido. Leia `GET /layouts/html-referencia` antes de escrever o HTML. Sem `mode`, layout visual. Nasce sem publicar…
- `GET /layouts/{id}` [layouts:read]: Detalha um layout. Traz `mode`, fundo e elementos, com posições em % do canvas. No modo HTML, `html` traz o documento como gravado e `elements` só as áreas.
- `POST /layouts/{id}/pedido-publicacao` [layouts:publish] **risco** **Idempotency-Key** **cargo 30+**: Pede a publicação do rascunho; uma pessoa confirma. Nada vai ao ar por esta chamada. Grava um pedido com o rascunho lido (`edit_seq` de `GET /layouts/{id}/rascunho`) e responde 202 com `confirmar_url`: mande o link à pessoa, que abre no painel, vê onde o layout aparece e confirma ou…
- `GET /layouts/{id}/rascunho` [layouts:read]: Lê o rascunho do layout para editar. O documento a editar: o rascunho quando há um (`rascunho: true`), senão a versão publicada, com o `edit_seq` que `PUT /layouts/{id}/rascunho` espera. Leia daqui, não de `GET /layouts/{id}`, que mostra só o que está no ar.
- `PUT /layouts/{id}/rascunho` [layouts:write]: Salva o rascunho do layout. Grava o documento inteiro como rascunho; as telas continuam com a versão publicada. Publicar é com uma pessoa, no Estúdio do painel, que mostra antes onde o layout aparece. Leia com `GET /layouts/{id}/rascunho` e mande o `edit_seq`…
- `PUT /layouts/{id}` [layouts:write]: Descontinuada: use o rascunho. Salvava e publicava na mesma chamada. Desde a publicação em duas etapas, responde 409 `publication_required` e nada é gravado: salve com `PUT /layouts/{id}/rascunho` e publique no Estúdio do painel.
- `PATCH /layouts/{id}` [layouts:write]: Renomeia um layout.
- `DELETE /layouts/{id}` [layouts:delete] **risco**: Exclui um layout. 409 `layout_in_use` enquanto houver item de conteúdo com ele, mesmo fora da programação: exclua os itens antes (ids em `details`). 422 enquanto for moldura de alguma tela.
- `POST /layouts/{id}/duplicar` [layouts:write]: Duplica um layout como "<nome> (cópia)".
- `GET /layouts/html-referencia` [layouts:read]: Referência do layout HTML: marcadores, elementos, CSS, limites e exemplo. Leia antes de escrever um layout HTML. Marcadores como `{{feed[0].title}}`, `{{feed[0].image[0]}}`, `{{clock.time}}` e `{{weather.temperature}}` viram os dados reais na tela. Sem JavaScript; o `example` passa no filtro.
- `GET /fontes-conteudo` [layouts:read]: Lista as fontes de conteúdo (feeds RSS) da organização.
- `GET /fontes-conteudo/{id}/campos` [layouts:read]: Campos que os itens atuais de uma fonte de notícias trazem. Cada campo serve num marcador `{{feed[n]["campo"]}}` (texto) ou `{{feed[n].image["campo"]}}` (imagem) do layout HTML.
- `POST /fontes-conteudo` [layouts:write]: Resolve uma URL de RSS em fonte de conteúdo. 201 quando cria, 200 quando a organização já tinha a mesma URL.

## Catálogos de ofertas

- `GET /catalogos` [catalogos:read]: Lista os catálogos de ofertas. Chave do anunciante: só os catálogos dele.
- `GET /catalogos/{id}` [catalogos:read]: Detalha um catálogo com campos extras, setores e lojas.
- `POST /catalogos` [catalogos:write] **cargo 30+**: Cria um catálogo de ofertas, da rede ou de um anunciante. Exige o termo do catálogo aceito por uma pessoa ao criar a chave ou ao conectar o assistente. Sem ele, 403 `catalog_terms_required`: tentar de novo não adianta, a mensagem diz o que a pessoa precisa fazer. O ramo traz os campos extras e…
- `DELETE /catalogos/{id}` [catalogos:delete] **risco** **cargo 30+**: Exclui um catálogo com os produtos, as ofertas e o histórico. Não tem volta. 409 `catalog_in_use` enquanto um layout usar o catálogo: troque a fonte ou exclua os layouts antes (ids em `details`). Só credencial da rede.
- `PUT /catalogos/{id}/campos/{chave}` [catalogos:write] **cargo 30+**: Inclui ou altera um campo extra do catálogo, sem mexer nos outros. Campo novo entra no fim da lista e pede `tipo`. Em campo que já existe mudam o rótulo e as opções; tipo e escopo não mudam (422): remova e crie outro, com outra chave. Até 20 campos. O valor de cada produto entra em `extra`, na…
- `DELETE /catalogos/{id}/campos/{chave}` [catalogos:write] **risco** **cargo 30+**: Remove um campo extra do catálogo. O layout que usa o campo deixa de mostrar o valor na hora, e a importação que ainda mandar a chave é recusada. Os produtos guardam o valor sem mostrar, então a chave não serve para um campo novo enquanto houver valor nela. Só credencial…
- `GET /catalogos/{id}/produtos` [catalogos:read]: Lista os produtos de um catálogo.
- `GET /catalogos/{id}/ofertas` [catalogos:read]: Lista as ofertas vigentes com os textos prontos. Inclui as que começam nas próximas 24 h. Oferta sem produto ou sem o aviso obrigatório fica de fora, como na tela. O `id` é o que `PATCH /catalogos/{id}/ofertas/{oferta}` e `.../encerrar` recebem.
- `GET /catalogos/{id}/atualizacoes` [catalogos:read]: Histórico de atualizações de um catálogo, mais recentes primeiro.
- `POST /catalogos/{id}/produtos/importar` [catalogos:write] **cargo 30+**: Importa produtos (upsert por código), tudo ou nada. Até 5.000 itens e 4 MB; um item só também vale, para cadastrar, alterar ou desativar (`ativo: false`) um produto. Produto que não vier não é apagado. `?simular=1` só devolve o resumo. Com erro em qualquer linha, 422 com os primeiros 200…
- `POST /catalogos/{id}/ofertas/importar` [catalogos:write] **cargo 30+**: Substitui a lista vigente de ofertas, tudo ou nada. Manda a lista vigente inteira: oferta que não vier deixa de valer. Até 5.000 itens e 4 MB. `?simular=1` mostra preços alterados, novas, as que deixam de valer e códigos sem produto, sem gravar. Com erro em qualquer linha, 422 com os…
- `POST /catalogos/{id}/ofertas` [catalogos:write] **cargo 30+**: Inclui uma oferta ao lado da lista vigente. Corpo = um item da importação de ofertas. Não mexe nas outras ofertas (a importação troca a lista inteira). Recusa loja não cadastrada ou desativada, fim que não é depois do início ou já passou e outra oferta do produto na loja no período.
- `PATCH /catalogos/{id}/ofertas/{oferta}` [catalogos:write] **cargo 30+**: Altera preço, preço "de", fim, destaque, condição ou campos extras de uma oferta. O que não vier fica como está e `null` apaga. A condição (tipo, leve, pague, desconto da 2ª unidade, quantidade mínima, preço e rótulo do clube, parcelas, valor da parcela, texto) se mescla com a gravada; combinação que o tipo não…
- `POST /catalogos/{id}/ofertas/{oferta}/encerrar` [catalogos:write] **cargo 30+**: Encerra uma oferta agora: sai das telas e fica no histórico.
- `PUT /catalogos/{id}/lojas/{codigo}` [catalogos:write] **cargo 30+**: Cadastra, renomeia, desativa ou reativa uma loja pelo código. A loja nunca é apagada. O código é o que a coluna `loja` das ofertas usa.

## Estúdio: elementos, pastas e projetos

- `GET /estudio/elementos` [midias:read] **cargo 30+**: Lista os elementos do Estúdio: fotos, logos, fundos, clipes e blocos. Elemento é material de criação para layouts e vídeos; o que toca nas telas está em Mídias. Procure o logo de um anunciante com `cliente_id` e `categoria: "logo"`. Sem `cliente_id`, mostra o acervo da rede.
- `POST /estudio/elementos` [midias:write]: Põe uma mídia que já existe nos Elementos do Estúdio. Usa o mesmo arquivo, sem copiar nem gastar cota. Repetir devolve o mesmo elemento. Arquivo novo entra por `POST /estudio/envios`.
- `GET /estudio/elementos/{id}` [midias:read] **cargo 30+**: Detalha um elemento, com as camadas quando é um bloco.
- `PATCH /estudio/elementos/{id}` [midias:write]: Retira um elemento da lista de escolha ou o restaura. Os layouts e vídeos que já o usam não mudam. Para retirar, mande a `versao` da sua leitura.
- `DELETE /estudio/elementos/{id}` [midias:delete] **risco**: Exclui um elemento e o arquivo dele, se ninguém o usa. O que está em Mídias continua lá.
- `POST /estudio/elementos/{id}/usar` [midias:write]: Prepara um elemento para um layout ou vídeo e devolve os ids das mídias. Diga em qual projeto: o elemento tem de ser do mesmo dono. Ponha o `id` devolvido no rascunho do layout (`PUT /layouts/{id}/rascunho`) ou no campo do vídeo (`PUT /videos/projetos/{id}`). Layout não aceita clipe nem bloco com item que…
- `POST /estudio/elementos/{id}/publicar-em-midias` [midias:write]: Põe um elemento em Mídias. Daí em diante ele pode entrar numa campanha. Repetir devolve a mesma mídia. Bloco não vai para Mídias.
- `POST /estudio/elementos/{id}/tentar-novamente` [midias:write]: Prepara de novo um clipe que falhou. Usa o arquivo já enviado, até três vezes.
- `POST /estudio/envios` [midias:write]: Pede o endereço para enviar uma foto, logo ou clipe aos Elementos. Primeiro de três passos: peça o endereço, envie o arquivo por HTTP PUT com os `headers` devolvidos, fora do conector, e conclua em `POST /estudio/envios/{id}/concluir`. O endereço vale 2 horas; vencido, peça outro com uma…
- `POST /estudio/envios/{id}/concluir` [midias:write]: Confere o arquivo enviado e cria o elemento. Foto fica pronta na hora. Clipe volta `em_preparo`: consulte `GET /estudio/elementos/{id}` até `pronto`. Só quem pediu o envio conclui.
- `GET /estudio/pastas` [midias:read] **cargo 30+**: Lista as pastas do Estúdio de um acervo.
- `POST /estudio/pastas` [midias:write]: Cria uma pasta no Estúdio. Nome que já existe na seção devolve a mesma pasta, com 200. Até 100 por seção.
- `PATCH /estudio/pastas/{id}` [midias:write]: Renomeia uma pasta do Estúdio.
- `DELETE /estudio/pastas/{id}` [midias:write] **risco**: Exclui uma pasta do Estúdio; o conteúdo dela continua no acervo.
- `GET /estudio/projetos` [midias:read] **cargo 30+**: Lista os layouts ou vídeos do Estúdio, com a pasta de cada um. `tipo: "layout"` pede também `layouts:read`; `tipo: "video"`, `videos:read`. Para ler ou editar um projeto, use `/layouts` e `/videos/projetos`.
- `POST /estudio/mover` [midias:write]: Põe um elemento, layout ou vídeo numa pasta do Estúdio, ou o tira dela. `layout` pede também `layouts:write`; `video`, `videos:write`. A pasta é do mesmo dono e da seção certa.

## Criador de vídeo

- `GET /videos/saldo` [videos:read] **cargo 30+**: Saldo de créditos de vídeo da organização e custo de um vídeo.
- `GET /videos/modelos` [videos:read] **cargo 30+**: Modelos de vídeo com os campos que cada um aceita. Para `livre` e `canvas`, `document_schema` traz o JSON Schema do roteiro ou do documento do canvas. O roteiro livre só aparece enquanto o super admin o mantém ligado.
- `GET /videos/projetos` [videos:read] **cargo 30+**: Projetos de vídeo de um anunciante.
- `POST /videos/projetos` [videos:write] **cargo 30+**: Cria um projeto de vídeo para uma tela. Valida como rascunho, com as regras do painel: a tela precisa de resolução e tempo de slot (422), e o campo inválido volta em `details` (400). Não gasta créditos; gerar é POST /videos/projetos/{id}/gerar.
- `GET /videos/projetos/{id}` [videos:read] **cargo 30+**: Detalha um projeto de vídeo, com a última geração.
- `PUT /videos/projetos/{id}` [videos:write] **cargo 30+**: Substitui modelo, tela e campos de um projeto de vídeo.
- `POST /videos/projetos/{id}/gerar` [videos:write] **cargo 30+**: Antigo: gerar agora pede confirmação (responde 409). Desde a spec 055 nenhuma credencial gasta créditos sozinha. Responde sempre 409 `confirmation_required`, sem ler nem cobrar: use `POST /videos/projetos/{id}/pedido-geracao` e mande o `confirmar_url` à pessoa.
- `POST /videos/projetos/{id}/pedido-geracao` [videos:generate] **risco** **Idempotency-Key** **cargo 30+**: Pede a geração do vídeo; uma pessoa confirma e os créditos saem aí. Nada é cobrado por esta chamada. Grava um pedido com o projeto lido (`updated_at` de `GET /videos/projetos/{id}`), o custo e a tela, e responde 202 com `confirmar_url`: a pessoa abre no painel, vê custo e saldo e confirma. Projeto,…
- `GET /videos/geracoes/{id}` [videos:read] **cargo 30+**: Estado de uma geração de vídeo: fila, renderizando, pronta ou falha. Pronta, traz `midia_id`, o vídeo na biblioteca do anunciante (GET /midias/{id}).
- `POST /videos/geracoes/{id}/cancelar` [videos:write] **cargo 30+**: Cancela uma geração que ainda está na fila. Geração já renderizando ou concluída responde `{ cancelled: false }`.

## Pedidos de confirmação

- `GET /pedidos/{id}` [qualquer]: Estado de um pedido de publicação ou de geração. Pedidos que esta credencial fez (`POST /layouts/{id}/pedido-publicacao`, `POST /videos/projetos/{id}/pedido-geracao`). Exige o escopo de leitura do tipo (`layouts:read`, `videos:read`) ou o de pedir. `confirmar_url` só vem enquanto…

## Relatórios

- `GET /relatorios` [relatorios:read]: Lista os relatórios gerados da organização, em ordem de ID.
- `POST /relatorios` [relatorios:write]: Pede um relatório em PDF. Anunciante e período de até 31 dias. Responde 202 com o relatório `queued`; consulte GET /relatorios/{id} até `completed` ou `failed`.
- `GET /relatorios/{id}` [relatorios:read]: Detalha um relatório. Traz `status` (queued, processing, completed, failed). Falhou: peça outro.
- `GET /relatorios/{id}/download` [relatorios:read]: Link temporário do PDF do relatório. Válido por 5 min; vencido, peça outro aqui. 409 `report_not_ready` enquanto aguarda geração; 409 `report_failed` se a geração falhou (`failed`).
- `GET /relatorios/exibicoes` [relatorios:read]: Exibições de um mês por tela, anunciante ou dia. Os números do relatório "Exibições por tela" do painel, do mês atual até 12 meses atrás. Comece por `agrupar=tela` (inclui a tela que não exibiu nada, com zero) ou `agrupar=anunciante`; `agrupar=dia` detalha uma tela ou um anunciante.…
- `GET /relatorios/agendamentos` [agendamentos:read]: Lista os agendamentos do relatório mensal dos anunciantes. Só anunciantes com agendamento salvo, em ordem de cliente_id.
- `GET /relatorios/agendamentos/{id}` [agendamentos:read]: Agendamento do relatório mensal de um anunciante. `{id}` é o cliente_id do anunciante. 404 quando não há agendamento salvo.
- `PUT /relatorios/agendamentos/{id}` [agendamentos:write] **risco** **cargo 30+**: Cria ou substitui o agendamento do relatório mensal de um anunciante. `{id}` é o cliente_id. Mesmas regras do painel: cargo 30 ou mais; ligar exige ao menos um e-mail e respeita a cota de automações da organização (422); desligar sempre é aceito. O relatório sai todo mês por e-mail para recipient_emails.

## Audiência

- `POST /telas/{id}/contagens` [contagens:write] **cargo 50+**: Envia a contagem de fluxo de uma tela.
- `GET /telas/{id}/contagens` [contagens:read]: Lista a contagem de fluxo de uma tela.
- `GET /audiencia/fatores` [audiencia:read]: Fatores de ocupação por classe: o vigente hoje e os futuros. O fator da organização vence o padrão global (`origem`). É o mesmo fator que os relatórios de audiência usam.
- `POST /audiencia/fatores` [audiencia:write] **cargo 50+**: Registra uma nova versão do fator de ocupação de uma classe. Mesmas regras do painel: cargo 50 ou mais; vigência hoje ou depois (422 se retroativa, porque mudaria relatórios já emitidos); uma versão por classe e dia (409). Não há edição nem exclusão: um fator novo substitui o anterior a partir da…
- `GET /telas/{id}/validacao-contagem` [audiencia:read]: Validação da contagem da câmera de uma tela. `{id}` aceita tela_code ou uuid. Campos null quando a tela nunca foi validada.
- `PUT /telas/{id}/validacao-contagem` [audiencia:write] **cargo 50+**: Registra a validação da contagem da câmera de uma tela. `{id}` aceita tela_code ou uuid. Substitui data, erro e observação. Cargo 50 ou mais, como no painel.

## Equipe e acessos

- `GET /equipe` [equipe:read]: Lista os administradores. Com cargo e estado do convite.
- `POST /equipe` [equipe:write] **risco**: Convida um administrador. Mesmo e-mail do painel. 201 quando cria o convite, 200 quando o e-mail já tinha conta ou convite. Cargo acima do nível do criador da chave: 403.
- `GET /equipe/cargos` [equipe:read]: Cargos que a chave pode atribuir. Até o nível do criador da chave.
- `PATCH /equipe/{id}` [equipe:write] **risco**: Muda o cargo de um administrador. Membro ou cargo acima do nível do criador da chave: 403.
- `DELETE /equipe/{id}` [equipe:write] **risco**: Remove um administrador da organização (mesmas regras do painel).
- `POST /equipe/{id}/reenviar-convite` [equipe:write] **risco**: Reenvia o convite pendente. Convite já aceito devolve `already_member`.
- `POST /clientes/{id}/acesso` [equipe:write] **risco**: Cria o acesso do anunciante ao painel. Envia o convite. 201 quando cria.
- `PATCH /clientes/{id}/acesso` [equipe:write] **risco**: Muda o e-mail de login do acesso do anunciante. Manda um código para o novo e-mail; a pessoa cria a senha com ele. A senha, a verificação em duas etapas, as sessões, as conexões e as chaves de API atuais deixam de valer. O mesmo e-mail não muda nada.
- `GET /clientes/{id}/membros` [equipe:read]: Lista os membros do painel do anunciante. Com cargo e estado do convite.
- `POST /clientes/{id}/membros` [equipe:write] **risco**: Convida um membro do painel do anunciante. `cargo_id` é um cargo de anunciante. 201 quando cria o convite, 200 quando vincula uma conta existente.
- `DELETE /clientes/{id}/membros/{membro}` [equipe:write] **risco**: Remove o membro do painel do anunciante.
- `POST /clientes/{id}/membros/{membro}/reenviar-convite` [equipe:write] **risco**: Reenvia o convite pendente do membro do anunciante.

## Identidade

- `GET /eu` [qualquer]: Identidade do principal: usuário, organização, cargo e escopos. Usuário (app ou conector) traz usuário e cargo; chave de API, só organização e escopos. `permissoes` é o JSONB do cargo, sem transformação.
