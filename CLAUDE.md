# Bia Marques Confeitaria — app

App da Bia Marques Confeitaria (bolos confeitados, Araras). Toda a interface é em português do Brasil.
Nasceu como artefato do claude.ai e foi trazido para fora do Claude do mesmo jeito que o app da DaylinTech
(repositório daylerson/daylintech-app): GitHub Pages + Supabase.

## Estrutura

- `index.html`: o app inteiro em um arquivo (HTML, CSS e JavaScript puro, sem framework). A logo está embutida em base64 (`LOGO`).
- `config.js`: URL e chave pública (publishable) do Supabase. Vazio = modo local, só no navegador. Nunca colocar a chave `service_role`/secret.
- `supabase/schema.sql`: tabelas `bia_docs` e `bia_membros`, função `bia_e_membro()`, regras de acesso (RLS), realtime e a pasta de fotos `bia-fotos`. Rodar uma vez no SQL Editor.
- `vendor/`: Supabase JS, gerador de QR Code (Pix), jsPDF (orçamento em PDF) e `vendor/tesseract/` (tesseract.js 6.0.1, núcleo 6.0.0 e português `por.traineddata.gz` best_int), servidos pelo próprio app. O Tesseract só é baixado quando a Bia lê uma foto (não está no cache inicial do `sw.js`).
- `manifest.webmanifest`, `sw.js` e `icons/`: PWA (instalar na tela inicial). Ao mudar a lista de arquivos do cache, subir a versão em `CACHE` no `sw.js`.
- `dados/`: backup com os dados reais. **Só local** (`.gitignore`), porque o repositório é público e tem chave Pix e dados de clientes.

## Supabase

- Projeto próprio da Bia Marques (`ruuzxqetlsrmhpidxfgo`), separado do da DaylinTech (`pxlftfobcgrmdvbhxunr`, usado antes).
- Tudo fica em `bia_docs` (`col`, `id`, `data` jsonb). Coleções: `ingredientes` (com `cat: 'embalagem'` para caixas, bases e fitas), `componentes` (tamanhos, massas, recheios, coberturas, toppers; campo `tipo`), `cardapio` (fotos de bolos), `receitas`, `pedidos`, `compras` (notas lidas) e `config/geral` (ajustes).
- `nuvemDb()` imita a API do banco do artefato (`collection().doc().set/update/delete`, `add`, `onSnapshot`), então o resto do app não mudou.
- Login por e-mail e senha. Usuários criados em Authentication → Users → Add user (Auto confirm). Cadastro público desligado. Quem não está em `bia_membros` vê "Sem acesso".
- Fotos do cardápio: bucket público `bia-fotos` (leitura aberta, envio só de membros). `blobUrl(id)` monta o endereço público.
- Authentication → URL Configuration: incluir o endereço do app em Redirect URLs, para o "Esqueci a senha" funcionar.

## Regras de negócio

- Venda por tamanho com preço fixo (Bentô, Mini, PP, P, M, G, GG; Bolo de andar sob consulta). 1 massa e até 2 recheios. Recheio especial cobra o extra do tamanho (`adicEspecial`). Topo de bolo Simples/3D. Decoração com valor digitado.
- Lucro estimado no pedido: ingredientes pelo peso aproximado do tamanho (`pesoKg`) × custo por kg das partes, + gás/energia (%) + embalagem + horas × valor da hora.
- Receitas: preço sugerido por kg a partir dos ingredientes.
- Pix: BR Code estático com CRC16-CCITT (`pixCodigo`, `crc16`). Valor automático: sinal (orçamento sem sinal), falta pagar (com sinal) ou total.
- Envio do pedido: PDF (links clicáveis; Pix sem QR Code, com a chave, o botão "Copiar código Pix" que abre `pix.html#<código>` e o código visível com texto invisível de linha única por cima), imagem ou texto.
- `pix.html#<BR Code>`: página pública que mostra valor e recebedor, confere o CRC e tem o botão de copiar. O código fica depois do `#`, então não vai para servidor nenhum. A página do link (`pedido.html`) também não mostra mais QR Code. Botões: Salvar, Compartilhar (Web Share com arquivo) e Enviar texto pelo WhatsApp.
- Retirada na Rua Amapá 227, Araras; prazo 3 dias com topo e 2 sem; horários em Ajustes.

## Rodar

Sirva a pasta com qualquer servidor estático (ex.: `npx serve .`). Para trazer os dados: Ajustes → Restaurar backup.

## Pedido com link para o cliente (igual à proposta da DaylinTech)

- `supabase/links.sql` (rodar depois do schema.sql): tabela `bia_links` (token de 43 caracteres, `pedido_id`, `dados` jsonb, `visto_em`, `aceite`), funções `bia_ver_pedido` e `bia_aceitar_pedido` (security definer, liberadas para anon) e pasta pública `bia-links` com o PDF de cada link (`<token>.pdf`).
- No app: Enviar via WhatsApp → "Por link" (`gerarLink`, `dadosLink`). Grava uma cópia do pedido (não o HTML) e envia o PDF; o pedido guarda `linkToken`. Gerar de novo atualiza a mesma cópia e mantém o link.
- `pedido.html#token`: página pública, sem login. Mostra o pedido, Pix (QR + "Copiar código Pix"), cartão, PDF (baixar/enviar), informações importantes, Instagram, avaliações e contatos. "Aceitar orçamento" pede nome e WhatsApp.
- O aceite grava `aceite` no pedido (`bia_docs`) sem mudar a situação: o pedido só vira Confirmado quando a Bia recebe o sinal. No app aparece o selo "Aceito pelo cliente" e um aviso ao vivo; abrir o link grava `linkVistoEm` ("Cliente viu").
- `read()` do formulário preserva `linkToken`, `aceite` e `linkVistoEm` ao salvar.

## Leitura de nota de compra (sem custo, sem IA)

- A Bia compra num distribuidor que dá um comprovante de venda (não é NFC-e: sem QR Code nem chave). Formato: `Cod  Descrição  Qtd Un  VL UN  Total`, com a descrição quebrada em várias linhas.
- "Tirar foto da nota": `prepNota` recorta o papel, amplia e aplica limiar adaptativo; o Tesseract lê no próprio aparelho (`getOcr`, `lerFotos`). "Colar texto da nota": texto copiado pelo Google Lens / Texto ao Vivo do iPhone (`abrirTextoNota`).
- `lerTextoNota(txt)` separa loja, CNPJ, data, total e itens (código, descrição, quantidade, total). Aceita texto em linhas ou por colunas (como o Lens copia). Quando a leitura erra um número, `opcoesValor` dá alternativas e escolhe a combinação que fecha com o total. Itens duvidosos aparecem com "Confira o preço".
- `tamanhoDe` tira o tamanho da descrição (1LT → 1000 ml, 395G → 395 g). Caixa, cake board, base, fita etc. viram `cat: 'embalagem'` (unidade `un`).
- Na conferência (`openRevisao`), o app reconhece o que já foi comprado pelo código da loja (`cods: ['<cnpj>:<cod>']` no ingrediente) ou pela descrição (`descNota`).
- Embalagem por tamanho: o tamanho guarda `embItens: [{ingId, qtd}]`; `custoEmbTam` soma e `calcPedido` usa esse valor como embalagem do pedido (sem embalagem escolhida, usa `embalagemPadrao` dos Ajustes).

## Pagamentos e recibo

- No pedido salvo, "Registrar pagamento" (`formPagamento`): referente a Sinal / Restante / Valor total (valor sugerido pelo `sinalPct` e pelo saldo), forma Pix, cartão de crédito (parcelas), débito, dinheiro ou transferência, data e nome no recibo.
- Fica em `p.pagamentos: [{id, num, data, valor, tipo, forma, parcelas, nome}]`; `p.sinal` guarda a soma (`totalPago`), então saldo e "A receber" continuam iguais. O primeiro pagamento muda o pedido de Orçamento para Confirmado. Pedido antigo com sinal anotado à mão vira um pagamento `antigo: true` (sem recibo).
- Número do recibo: sequência única (`cfg.reciboSeq`, `nRecibo`).
- `verRecibo`: prévia, "Enviar recibo no WhatsApp" (Compartilhar do celular com o PDF e a mensagem; sem isso, salva o PDF e abre a conversa), "Salvar PDF", mensagem editável (`textoRecibo`) e "Desfazer este pagamento". O recibo (`imagemRecibo`/`pdfRecibo`) é desenhado em canvas como o orçamento, com valor por extenso (`extenso`), referente a sinal/restante/total, forma, resumo (valor do pedido, recebido até aquele recibo, falta pagar ou quitado), cidade e data, assinatura e contatos clicáveis.

## Assinatura e avaliações

- Ajustes → "Sua assinatura": quadro para assinar com o dedo (`ligarAssinatura`, ligado em `render()` quando a aba é Ajustes). "Salvar assinatura" recorta o traço e grava PNG em `cfg.assinatura`. Aparece no recibo (acima da linha) e no orçamento (antes do "Obrigada").
- `cfg.linkAvaliar`: link do Google para deixar avaliação ("Pedir avaliações" do Perfil da Empresa). `linkAvaliar()` usa ele ou, em branco, `cfg.avaliacoes`. O recibo tem o cartão clicável "Gostou? Avalie a nossa página" e a mensagem do recibo termina com o link. O orçamento continua com "Veja nossas avaliações" (`cfg.avaliacoes`).
- Pedido entregue: ao salvar mudando a situação para Entregue, abre `pedirAvaliacao` (mensagem editável `textoAvaliacao` + WhatsApp do cliente; grava `avaliacaoPedidaEm`). No pedido entregue há o botão "Pedir avaliação".

## Fotos do bolo pronto e post do Instagram

- Pedido salvo: "Fotos do bolo pronto" (`galeriaPedido`), até 5 fotos em `p.fotos` (ids no bucket `bia-fotos`; sem nuvem, só na memória em `fotosLocais`). Gravam na hora, sem esperar "Salvar pedido". Excluir o pedido apaga as fotos que não estão no cardápio.
- Ao salvar mudando para Entregue abre `pedidoFinalizado`: fotos, "Criar post para o Instagram", "Colocar nas fotos do cardápio" (`paraCardapio`, cria/atualiza um bolo em `cardapio` com `pedidoId`) e "Pedir avaliação".
- Estilo padrão "Logo no canto" (selo pequeno), porque o feed dela (@biamarquesconfeitaria) é de fotos limpas do bolo na mesa de madeira, sem texto por cima. Legenda no tom da bio ("Bolos artesanais e personalizados", "📍 Retirada: Rua Amapá, 227 Araras").
- `criarPost`: escolhe as fotos (ordem do carrossel), formato (`FMT_POST`: Feed 4:5, Quadrado, Stories) e estilo (`ESTILO_POST`: faixa com texto, logo no canto, moldura rosa, só a foto), texto na foto e legenda (`legendaPost`: tema, tamanho e sabores, WhatsApp, cidade, hashtags; sem o nome do cliente). `desenharPost` desenha em canvas com a logo.
- Instagram não aceita publicação por app de fora sem a API oficial: "Publicar no Instagram" copia a legenda e abre o Compartilhar do celular com as imagens (Web Share); sem suporte, salva as fotos e abre o instagram.com. Grava `postEm`.
- Legenda (`legendaPost(p, dados, variação)`) no jeito dos posts dela: emojis do tema (`EMOJI_TEMA`, `emojisTema`), frase carinhosa, "para comemorar os 4 aninhos do Théo" e hashtags em CamelCase (#BoloPersonalizado #Tema #FestaInfantil/#BoloInfantil #ConfeitariaComAmor #Nome4Anos). Sem sabor, WhatsApp nem endereço. `dadosPost` tenta tirar tema, nome e idade dos "Detalhes e tema" do pedido; no post há campos Tema, Aniversariante, Idade e do/da que refazem a legenda (se ela não foi editada à mão) e o botão "Outra legenda" (4 modelos).

## Galeria

- Aba "Galeria" (`vGaleria`, sexta aba da barra). Coleção `galeria` (`S.gal`): `{foto, titulo, categoria, criado}` para fotos adicionadas ali (`galUpload`, bucket `bia-fotos`) e `{foto, oculta:true}` para tirar da galeria uma foto de pedido ou do cardápio sem apagar o arquivo.
- `itensGaleria()` junta, sem repetir, as fotos da galeria, do cardápio (`S.card[].fotos`) e dos pedidos (`S.ped[].fotos`), mais novas primeiro. Filtro por categoria (`gal.cat`).
- Tocar na foto (`verFotoGaleria`): nome/tema e categoria (gravados num registro da galeria), "Enviar para alguém" (`formEnviarFotos`: logo no canto opcional, mensagem, Compartilhar com as imagens), "Publicar no Instagram" (`criarPost(null, {fotos, p})`), "Salvar no celular", "Colocar no cardápio" / "Ver no cardápio" e "Excluir foto" / "Tirar da galeria".
- "Selecionar" (`gal.sel`, até 10): enviar ou publicar várias de uma vez (carrossel).
- `desenharPost` tem o formato `'original'` (proporção da foto, até 1800 px) usado no envio; a logo do estilo "logo" escala com a foto.
- Arquivos só são apagados do bucket quando a foto não está mais em pedido, cardápio nem galeria (`fotoNaGaleriaOuPedido`).

## Cardápio em PDF

- Cardápio → "Enviar cardápio em PDF" (`enviarCardapioPDF` → `pdfCardapio`). `desenharCardapio(pdf)` é o mesmo desenho da imagem ("Gerar imagem"); no PDF entra o bloco "Faça seu pedido" com links clicáveis (jsPDF `doc.link`): botão verde "Fazer meu pedido no WhatsApp" (wa.me com mensagem pronta), Instagram, avaliações (`cfg.avaliacoes`) e rota até a retirada (Google Maps). Enviar abre o Compartilhar com o PDF e a mensagem; sem isso, salva o PDF e copia a mensagem.

## Barra de abas e "Mais"

- Barra: Início, Pedidos, Agenda, Cardápio, Galeria e "Mais" (`data-act="mais"`, `abrirMais`). `NAV_MAIS` ([id, nome, frase, ícone]): Financeiro, Impostos, Receitas, Ingredientes, Ajustes, mostrados como cartões brancos (`.maisitem`) com ícone num quadrado rosa (`ICO_MAIS`), nome e frase, no estilo do "Mais" da DaylinTech. Quando a tela atual é do "Mais", o botão mostra o nome dela (em `render()`).

## Agenda

- `vAgenda`: calendário do mês (`ag.ano/mes/dia`) com os pedidos pela data de retirada. Dia com pedido fica rosa; com `capDia()` ou mais bolos (Ajustes → "Bolos por dia", `cfg.capacidadeDia`, padrão 3) fica "cheio". Orçamento sem resposta aparece como bolinha vazada e não conta para "cheio". Tocar no dia mostra os pedidos e "+ Pedido" (abre o pedido com a data). `avisosPedido` avisa "Agenda cheia nesse dia". Sem Google Agenda (pedido do usuário).

## Financeiro

- Coleção `lancamentos` (`S.lan`): `{tipo 'e'|'s'|'r' (retirada/pró-labore), valor, data, desc, cat, forma, fotos[], parcela 'i/N', grupo}`. Despesa no cartão de crédito com parcelas vira uma parcela por mês (mesmo `grupo`). Fotos do comprovante no bucket `bia-fotos`.
- `movimentos()` junta, sem precisar lançar de novo: lançamentos, pagamentos registrados nos pedidos (entrada, `src:'ped'`), notas de compra lidas (coleção `compras`, `S.compr`, saída em ingredientes/embalagens) e guias DAS pagas (`cfg.fiscal.das`). Categorias em `FIN_CATS`.
- Tela por mês: entrou, despesas, sobrou; retiradas; a receber dos pedidos; "Para onde foi o dinheiro" (por categoria); lista por dia com filtro; "Planilha" (CSV com `;` e BOM).

## Impostos (MEI)

- Dados em `cfg.fiscal` (`fiscal()`, `salvarFiscal`): `cnpj`, `consulta` (BrasilAPI, reserva minhareceita.org: razão social, situação, abertura, MEI/Simples, CNAE, endereço), `inicio` (abertura), `desde` (mês em que começou a controlar; meses anteriores ficam sem status), `ativ` (`MEI_ATIV`), `das` ({'AAAA-MM': {st:'pago', valor, data}}), `dasn` ({ano: {st:'entregue', data}}).
- Guia DAS = 5% do salário mínimo (`SAL_MIN`, atualizar todo janeiro) + ICMS/ISS; vence dia 20 do mês seguinte (`venceDAS`). "Paguei" grava e entra no Financeiro.
- Faturamento do ano (entradas do Financeiro) contra o limite do MEI (`LIMITE_MEI` = 81 mil); declaração anual DASN-SIMEI (até 31/05) com o faturamento do ano anterior; `LINKS_FISCAIS` (PGMEI, DASN, cartão CNPJ, e-CAC, Simples, Regularize, gov.br) copiam o CNPJ ao abrir. Débitos não vêm da consulta (PGMEI/e-CAC pedem login/captcha).
- `avisosFiscais()` no Início: guia vencida ou vencendo em 7 dias; declaração anual pendente de janeiro a maio.

## Link de pagamento do cartão

- Ajustes → "Operadora do cartão" (`escolherOperadora`, `cfg.operadora`: `OPERADORAS` InfinitePay/Mercado Pago/PagBank ou outra com `operadoraNome`/`operadoraUrl`). `opCartao()` dá nome e endereço.
- No pedido, embaixo do "Link de pagamento (cartão)": "Criar link na <operadora>" abre o site/app (InfinitePay: `app.infinitepay.io/link-de-pagamento`) e copia o valor a cobrar (sinal, ou o que falta se já pagou), no formato "65,00"; "Colar link" lê a área de transferência e põe o primeiro https:// no campo.
- Rascunho automático do pedido (`guardarRascunho`, chave `bia-rascunho-pedido` no localStorage, um por aparelho): grava 1 s depois de cada mudança no formulário (`autoRasc`, inclusive pílulas e outros bolos), ao fechar a folha, ao tocar "Criar link" e quando o app vai para segundo plano. Só grava se o pedido mudou desde que foi aberto (`snapPed`, ignora `criado`). O formulário mostra "✓ Rascunho salvo às…".
- Início e Pedidos mostram "Continuar o pedido" / "Descartar" (`avisoRascunho`, vale 12 h). Abrir o mesmo pedido (ou um pedido novo, se o rascunho é de pedido novo) mostra "Recuperar o rascunho". `formPed(id, dados, {deRascunho:true})` junta o rascunho ao pedido salvo. Salvar ou excluir o pedido apaga o rascunho.

## Pagamento no orçamento (PDF e imagem)

- Dois cartões rosa: Pix (valor, chave, botão "Copiar código Pix" e o código num quadro rosa claro tracejado "PIX COPIA E COLA") e "Cartão de crédito" (texto "podendo ser parcelado em até Nx com juros da operadora" e botão centralizado "Pagar com cartão", que é o link). Na imagem, o link aparece escrito.
- `parcelasCartao()` = `cfg.parcelasCartao` (Ajustes → "Parcelas no cartão (até)", padrão 12); usado no orçamento, no texto do WhatsApp e na página do link (`dados.parcelas`).

## Enviar para o cliente avaliar

- `pedirAvaliacao(id)` ("Enviar para o cliente avaliar", no pedido entregue e no pedido finalizado): escolhe uma das fotos do bolo (`fotosDe`) e manda pelo Compartilhar a foto (sem logo) + mensagem (`textoAvaliacao(p, comFoto)`) com o link de avaliação. Sem Web Share: salva a foto e abre o WhatsApp do cliente. Grava `avaliacaoPedidaEm`.
- O Google não deixa um link já trazer a foto dentro da avaliação: a mensagem pede para o cliente tocar em "Adicionar fotos". O melhor link é o "Pedir avaliações" do Perfil da Empresa (g.page/r/…/review), que abre direto as estrelas; os links share.google salvos em Ajustes (nov/2026) abrem a busca do Google com o perfil.

## Lixeira

- `remove(k, id)` não apaga direto: grava uma cópia em `lixeira` (`S.lix`: `{col, docId, data, titulo, excluidoEm, por}`) e depois apaga (`removeDireto`). `remove(k, id, {definitivo:true})` pula a lixeira (usado em "Tirar da galeria", que não é exclusão).
- Vale para pedidos/orçamentos, cardápio, ingredientes/embalagens, receitas, tamanhos/massas/recheios/toppers, lançamentos e fotos da galeria. As exclusões não apagam mais as fotos do bucket na hora; `apagarDeVez` apaga a cópia e as fotos que não estão em uso em lugar nenhum (`fotoEmUso`).
- Tela Mais → Lixeira (`vLixeira`): título (`tituloLixo`), quando e quem excluiu, dias que faltam, "Restaurar" (`restaurar`, volta com o mesmo id se estiver livre), "Excluir de vez" e "Esvaziar lixeira".
- `limparLixeira()` apaga sozinho o que tem mais de `LIX_DIAS` (5) dias, uma vez por abertura do app, depois de carregar os dados.

## Duplicar pedido

- No pedido salvo, "Duplicar" (`#pDup`): abre um pedido novo (`formPed(null, cópia)`) com o que está no formulário (cliente, data, bolo, sabores, detalhes, valor), mas como Orçamento e sem pagamentos, sinal, fotos, link, aceite, avaliação/post e `criado`. Só grava quando a Bia toca em Salvar.

## Compatibilidade com iPhone (Safari)

- Nada de "lookbehind" em expressão regular (`(?<!…)` / `(?<=…)`): o Safari só aceita a partir do iOS 16.4 e, antes disso, o erro de sintaxe impede o app inteiro de abrir (aconteceu em nov/2026 com a leitura de nota). A leitura de nota usa `decsDe`, `tiraDecs` e `antesDoPreco` no lugar.
- Evitar também `?.` e `??` (iOS 13.4+). Hoje o script principal passa no acorn com `ecmaVersion: 2018` (iOS 12+). Conferir antes de publicar mudanças grandes.

## Vários bolos no mesmo orçamento

- O 1º bolo é o do formulário (campos de sempre); os outros ficam em `p.outrosBolos` (`[{tamanhoId, valorBolo, massaId, recheioIds, coberturaId, topper, topperId, adicEspecial, decoracoes, extras, descricao, bolo:{tamanho, fatias, massa, recheios, cobertura, topper, decoracoes}}]`). `outrosDe(p)`, `nBolos(p)`.
- No pedido: "Mais bolos neste orçamento" + "Adicionar outro bolo" (`formBoloExtra`, folha 2, com o mesmo jeito de escolher tamanho, massa, recheios, cobertura, topo, decoração e detalhes). Tocar no bolo da lista edita ou tira.
- `calcUm(d)` calcula um bolo; `calcPedido(d)` soma o 1º com os outros (total, custos, horas e embalagem de cada tamanho) e devolve `outros` (cálculo de cada um) e `totalPrincipal`.
- `itensPedido(p)` (via `itensDeBolo`) monta as linhas "Bolo 1 · Bolo P", "Bolo 2 · Bolo M"… usadas no orçamento em PDF/imagem e na página do link (`dados.itens`, `dados.nBolos`); o texto do WhatsApp lista *Bolo 1*, *Bolo 2*. `resumoBolo` mostra "+ 1 bolo"; o recibo diz "do pedido de 2 bolos"; a Agenda conta bolos (não pedidos) para o dia cheio.

## Gramas e quilos (ingredientes, recheios e receitas)

- Tudo continua guardado em g / ml / un (`g.qtd`, `it.qtd`); kg e L existem só para digitar e mostrar (`fatorUn`, `baseDeUn`, `ROT_UN`).
- Ingrediente: unidade g, kg, ml, L ou un. Em kg/L grava `qtd`×1000 na unidade base e `unMostrar: 'kg'|'l'`, para reabrir e listar como "5 kg".
- Linhas de recheio/massa/cobertura e de receita: quantidade + seletor de unidade (g/kg ou ml/L conforme o ingrediente; `htmlLinhaIng`, `lerLinhaIng`, `unDaLinha`), com o custo da linha embaixo. Cada item guarda `un` (só para mostrar).
- "Rende quanto?" (receita) e "serve para quanto de bolo?" (recheio etc.) aceitam kg ou g; grava sempre em kg (`rendimentoKg`, `rendeKg`).

## Fatias pelo tamanho do bolo

- A Bia vende por tamanho/fatia, não por kg. No tamanho (`formTam`): formato (redondo/quadrado), aro ou lado e altura (`t.formato`, `t.aro`, `t.altura`). `pesoBolo` = área × altura × `DENS_BOLO` (0,85 g/cm³) e preenche o peso sozinho (enquanto ela não digitar outro); `fatiasDoPeso` usa o peso da fatia de Ajustes (`cfg.gFatia`, padrão 100 g) e oferece "Usar N fatias".
- Mostra preço por fatia e, se houver massas/recheios com custo, "Preço sugerido" (`precoSugerido`: custo médio por kg das massas+recheios+coberturas × peso + gás/energia + embalagem + mão de obra, com o lucro padrão dos Ajustes).
- Lista de tamanhos mostra aro, peso e "R$ x/fatia"; o lucro do pedido mostra preço, custo e lucro por fatia.
- Rendimento de recheio/massa/cobertura ("serve para quanto de bolo?") e de receita ("Rende quanto?"): kg, g, **fatias** ou **× tamanho** (ex.: "1 × Bolo P", usa o peso do tamanho). `optsRend`, `kgDeRend`, `notaRend`. Grava em kg (`rendeKg`/`rendimentoKg`) e guarda o que foi digitado (`rendeVal`/`rendeUn`, `rendVal`/`rendUn`) para reabrir igual. Mostram custo por fatia (recheio etc.) e preço sugerido por fatia (receita); a lista mostra "≈ N fatias · R$ x/fatia".

## Dois cardápios: bolos decorados e bolos de corte

- Tamanho tem `linha: 'decorado' | 'corte'` (`linhaTam`, `tamsDe`, `LINHAS`; sem campo = decorado) e `porUnidade` (vendido por unidade, ex.: "Fatia embalada (marmitinha)" R$ 6 cada). No formulário do tamanho: "Em qual cardápio?" e "Vendido por unidade".
- Cardápio tem três abas: Bolos decorados, Bolos de corte, Fotos de bolos (`segCard`, `linhaAtual`). PDF, imagem e texto saem do cardápio da aba aberta (`desenharCardapio(pdf, linha)`, `pdfCardapio`, `imagemCardapio`, `textoCardapio`). O de corte: título "CARDÁPIO DE BOLOS DE CORTE", "forma quadrada", seção "Fatia embalada", recheios, sem topo/decoração, e o quadro de pagamento de `cfg.infosCorte` (Ajustes; padrão `INFOS_CORTE_PADRAO`: 50% à vista, transferência, Pix e cartão 2x).
- Aba de corte vazia mostra "Criar o cardápio de corte" (`criarCardapioCorte`): P 30 fatias R$ 150, M 50 R$ 190, G 70 R$ 250, GG 100 R$ 350 (quadrados) e fatia embalada R$ 6.
- Pedido: as pílulas de tamanho marcam "corte"; item por unidade pede "Quantas unidades?" (`qtdUn`); `calcUm` multiplica preço e peso pela quantidade; `bolo.tamanho` vira "Fatia embalada (marmitinha) × 40".

## Sinal ou à vista

- No pedido, "Como o cliente vai pagar?": Sinal de N% (padrão, `cfg.sinalPct`) ou À vista (valor total). Grava `p.cobranca: 'vista'` (sem campo = sinal). `aVista`, `valorEntrada`, `rotEntrada`.
- À vista muda: o Pix do orçamento/link (`opcoesPix` só oferece o total, rótulo "Pagamento à vista"), a linha de pagamento no PDF/imagem e na página do link, o texto do WhatsApp ("Pagamento à vista: R$ … para confirmar o pedido"), o valor copiado no "Criar link" do cartão e o padrão de "Registrar pagamento" (Valor total).

## Divisão do dinheiro (como no app da DaylinTech)

- `cfg.divisao` (`divisao()`: imp 3, poup 10, diz 10, dizBase 'lucro'|'bruto', ing true, pl 50). Financeiro → "Porcentagens" (`divRegras`, com exemplo de R$ 100).
- `divPgto(p, valor)`, na ordem: recebido − impostos (% do recebido) − ingredientes e embalagem (`custoBoloPed`: ing+ind+emb do `calcPedido`, proporcional ao valor pago; desliga com `ing:false`) = margem − poupança (% da margem) − dízimo (% do que sobra, ou do recebido) = lucro → pró-labore da Bia (pl%) e empresa (o resto). `linhasDiv` mostra a conta.
- `divMes(ym)`: soma os pagamentos dos pedidos e as entradas lançadas do mês; "feito" = impostos pagos (DAS + lançamentos cat `impostos`), poupança guardada (cat `poupanca`), dízimo entregue (cat `dizimo`) e retiradas (tipo `r`).
- Quadro "Divisão do dinheiro" no topo do Financeiro (`divisaoHTML`): conta do mês, cartões Pró-labore / Poupança / Dízimo / Impostos com "do mês · feito · falta" e botões Retirar / Guardei / Entreguei (`data-divact`, abrem `formLanc(null, tipo, pre)` já preenchido), "Ver pedido por pedido" (`divPedidos`). Registrar pagamento mostra "Como este dinheiro se divide".
- Poupança e dízimo lançados não contam como despesa no mês (aparecem à parte em "Poupança e dízimo").

## Política de cancelamento

- Ajustes: "Cancelamento: devolve o sinal até quantos dias antes?" (`cfg.cancelDias`, padrão 5, `cancelDias()`) e "Política de cancelamento" (`cfg.cancelamento`; em branco usa `CANCEL_PADRAO(dias)`: com N dias ou mais devolve o valor pago; com menos, o sinal não é devolvido nem vira vale). `cancelLista()` dá as linhas.
- Aparece no orçamento PDF/imagem (quadro tracejado "Política de cancelamento", só em pedido ativo e não pronto), na mensagem do WhatsApp (*Cancelamento*), na página do link (`dados.cancel`; o aceite diz "Li o orçamento, as informações importantes e a política de cancelamento e aceito"), no recibo do sinal (texto e imagem, quando falta pagar) e no cardápio (junto das informações importantes; no de corte, no quadro de pagamento).
- Pedido mudado para Cancelado com sinal: `avisosPedido` diz se, pela política, devolve (e lembra de "Desfazer este pagamento") ou fica com o sinal, pelos dias até a data do bolo.
