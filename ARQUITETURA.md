# ARQUITETURA.md — App "Preços"

Documento de referência para quem for mexer no código (Claude ou pessoa). Ler inteiro antes de começar uma versão nova. Conferido contra o código da v1_79 em 2026-11-15; se algo aqui divergir do `index.html`, o código vale e este documento deve ser corrigido.

---

## 1. O que é

App 100% offline para registrar preços de itens e, sobre eles, gerenciar receitas, preparos, transformações e listas de compras.

- HTML único (`index.html`), sem servidor, sem dependências externas.
- Dados no IndexedDB do celular.
- PWA instalado pelo Chrome, publicado no GitHub Pages (branch `main`, raiz).
- Hoje: ~146 itens, ~610 preços. **O histórico do usuário não pode ser perdido em nenhuma versão.**

## 2. Arquivos do repositório

| Arquivo | Função |
|---|---|
| `index.html` | Todo o app (HTML + CSS + JS). Manter único. |
| `sw.js` | Service worker (cache offline, timeout de rede de 3 s). |
| `manifest.webmanifest` | Manifesto do PWA. |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Ícones. |
| `ARQUITETURA.md` | Este documento. |

## 3. Regras de ouro (não quebrar)

1. **Nunca perder dados.** Mudança de esquema exige migração sem perda e incremento de `DB_VERSION`.
2. **Todo dado novo precisa entrar no backup completo `.json`.** O backup é genérico: exporta *todos* os stores do banco e todas as chaves de `localStorage` que começam com `precario_`. Logo: store novo e campo novo em registro existente entram sozinhos; **chave nova de `localStorage` deve começar com `precario_`**, senão fica fora do backup. Dado guardado em qualquer outro lugar (variável, cache, outra chave) é perdido na restauração.
3. **Reaproveitar antes de criar:** mesmo picker, mesma máscara de quantidade/dinheiro, mesmos helpers. Padronizar tem prioridade sobre fazer rápido.
4. **HTML único.** Não dividir em vários arquivos.
5. **Toda versão incrementa o número** (`v1_NN`), mesmo que pequena.
6. **Confirmação antes de qualquer exclusão.** Diálogos próprios (o nativo mostra o endereço do site).
7. **Nunca mostrar custo zero quando faltar dado:** mostrar o motivo (sem preço, sem conversão, referência circular).

## 4. Versão e publicação

- A cada versão, trocar **juntos**: `APP_VERSION` (em `index.html`) e `CACHE` (em `sw.js`, formato `precos-vX_YY`).
- Fluxo com Git: uma branch por versão; commit; push com `-u`; **só mergear na `main` (ff-only) quando o usuário disser "pode publicar"**, porque a `main` publica o app instalado.
- Lembrar o usuário de fazer **backup `.json` antes de publicar**.
- Depois de publicar, criar a branch da próxima versão.
- A tela "Sobre" mostra a versão instalada.

## 5. Verificação antes de entregar

1. Extrair o JS do `index.html` e rodar `node --check`.
2. Smoke test com Playwright (chromium, `file://`): semear dados via `putRecord` + `reloadAll`, navegar, voltar com `page.go_back()`.
3. Quando mexer em preparo, comparar as telas com o backup real do usuário.
4. Conferir que o dado novo aparece no backup e volta na importação (store novo precisa existir no `onupgradeneeded` para ser restaurado; a importação ignora stores que o banco não conhece).

## 6. Dados (IndexedDB)

`DB_VERSION = 10`. Todos os stores usam `{keyPath:'id', autoIncrement:true}` e são criados em `onupgradeneeded` com `if(!contains)`. Acesso via `getAll`, `putRecord(store,obj)`, `deleteRecord`, `reloadAll()` (recarrega as variáveis globais, ex.: `LISTAS`, `TRANSFORMACOES`).

Stores:

- **Preços:** `categorias`, `subcategorias`, `itens`, `locais`, `precos`, `duplicatas_ignoradas`, `tags`.
- **Medidas:** `unidades`, `conversoes`, `estados` (cru, cozido, assado...).
- **Agrupamento de itens:** `grupos_itens` (`nome`), `grupo_itens_membros` (`grupoId`, `itemId`). Na interface chama-se **Ingrediente genérico** (v1_81): um conjunto de itens usado como um ingrediente (`grupoId` em `receita_ingredientes`/`preparo_ingredientes`). Criado e editado pelo seletor de ingrediente (`openGenericoForm`, tela cheia). Custo (`statsGenerico`): média simples dos itens na janela de preços mais recente entre eles; os demais ficam "fora da média". Regra de custo mínimo e densidade por item não se aplicam. Na importação de receitas (v1_82) o ingrediente pode casar com um genérico: nome igual (item com o mesmo nome tem prioridade), equivalência lembrada (`alvoTipo:'grupo'`), sugestão (`'g:id'`), escolha no seletor (`comGenericos:true`) ou "Criar genérico…" (gravado na hora, não é rascunho).
- **Receitas:** `receita_categorias`, `receita_subcategorias`, `equipamentos`, `receitas`, `receita_ingredientes`, `receita_etapas`.
- **Preparos:** `receita_preparos`, `preparo_ingredientes`, `preparo_etapas`.
- **Transformações:** `transformacoes`.
- **Listas de compras:** `listas_compras` (`nome`, `descricao`, `criadaEm`), `lista_compras_itens` (`listaId`, `itemId`, `quantidade`, `unidadeId`, `comprado`, `precoId`, `obs`). **Item avulso** (v1_74): `itemId = null` + `nome` livre; não tem preço, histórico nem gráfico, não aparece como 🛒 na tela Itens e não é cadastro (helpers `itemListaAvulso`, `nomeDoItemLista`; criado em `abrirNovoItemAvulso` → `openListaItemForm` com `li` sem `id`, só grava ao salvar; nome repetido na mesma lista é recusado). Sem mudança de `DB_VERSION`. Todo código que lê `lista_compras_itens` deve tratar `itemId` nulo.
- **Importação de receitas:** `importacao_equivalencias` (`tipo` = `item`|`unidade`|`estado`|`categoria`, `chave` = nome normalizado do arquivo, `alvoId`): ligações escolhidas à mão na conferência, reaproveitadas nas próximas importações.

Fotos **não** têm store próprio: ficam como imagem redimensionada (data URL) no campo `foto` do próprio registro (`itens`, `categorias`, `receitas`...), e por isso já vão no backup `.json` (o `.csv` não leva fotos).

Configurações ficam em `localStorage` com prefixo `precario_cfg_*` (lidas por `loadConfig()`; padrões em `CONFIG_DEFAULTS`).

Campos relevantes já decididos:

- **Item:** `dimensaoReferencia` (`peso` | `volume` | `unidade`); a quantidade/unidade da embalagem fica em **cada lançamento de preço**, não no item. Regra de custo mínimo: `custoMinQtd` e `custoIndivQtd` (quantidades, não R$), `regraUnidadeId`, `regraPrioridade` (`'maior'` padrão, `'indivisivel'`, ...). Item de contagem: `convQtd` + `convUnidadeId` ("1 un = X g/ml"). Densidade: `densVolQtd`, `densVolUnId`, `densPesoQtd`, `densPesoUnId` (ex.: 100 ml = 92 g; só para itens de peso/volume). `foto`.
- **Preço (`precos`):** `itemId`, `preco`, `data`, `localId`, `comprou`, `quantidadeRef` + `unidadeRefId` (embalagem), `obs`, `url` (v1_75; link do produto no site, opcional, só http/https; sem `https://` o app assume; ao registrar preço novo de um produto o campo vem sugerido com o link do último preço dele que tenha link). O `.csv` de preços não leva `url`.
- **Local (`locais`):** `nome`, `obs`, `foto` (v1_75; miniatura redimensionada a 480 px, data URL, opcional; sem foto o app mostra um quadradinho colorido com as iniciais, cor fixa pelo nome — `localTileHTML`).
- **Preparo (`receita_preparos`):** `receitaId`, `data`, `escala`, `custoRealizado`, `pesoFinalReal`, `porcoesFinais`, `rodadaGrupos`, `rodadas`, `obs`, `fatorBase` (texto da base do fator, ex.: "alho 590 g"; zera se o fator for mexido à mão).
- **Ingrediente de preparo (`preparo_ingredientes`):** `quantidade` (prevista, somente leitura), `quantidadeReal`, `comentarioPreparo` (separado do `observacao` da receita), `transformacaoId` (liga a transformação ao preparo e, por ele, à receita).
- **Transformação:** item de origem, data, valor pago (vazio = preço médio), `layout` (`'padrao'` | `'cachorros'`; **ausente = `'cachorros'`**, ver `layoutDaTransformacao`). Layout padrão usa `etapas[]` com `pesoInicial`, `estadoInicialId`, `pesoFinal`, `estadoFinalId`; layout cachorros usa `rodadas`, cozido, caldo e purê.
- **Categoria de receita (`receita_categorias`):** `layoutTransformacao` (`'padrao'` | `'cachorros'`; ausente = `'padrao'`), `foto` (imagem redimensionada, data URL, opcional; v1_73; aparece no card da tela Receitas e na lista de categorias do Mais). O último layout usado fica em `CONFIG.transfLayoutUltimo`.
- **Migrações únicas:** marcadas por chave em `localStorage` (ex.: `precario_mig_layout_cat_v1`); devem ser idempotentes e, por terem prefixo `precario_`, entram no backup.

## 7. Motor de custo

- Recursivo: sub-receita = custo total ÷ rendimento.
- Protege contra referência circular e contra itens sem preço ou sem conversão (mostra o motivo).
- **Janela de preços (v1_80, fixa, sem configuração):** `custoPorBaseDoItem` usa a média dos preços dos últimos 6 meses; sem preço, 1 ano; depois 2 anos; senão o último preço (`precosDaJanela`, `notaDaJanela`; a nota aparece junto do custo via `custoRegraTxt`). A janela conta a partir de `PRECO_REF`, definido com `comPrecoRef(data, fn)`: data do preparo nos custos de preparo, data da transformação no valor estimado dela, hoje no resto. Preços posteriores à referência são ignorados; sem nenhum até ela, usa o mais antigo. **Todo cálculo novo de custo de preparo precisa passar por `comPrecoRef`.** `custoRealizado` é regravado ao abrir o preparo.
- Rendimento %: bruto = líquido ÷ rendimento%.
- Custo mínimo/indivisibilidade: soma o mesmo item dentro da receita/preparo **antes** de aplicar a regra e depois rateia.
- Conversão peso↔volume via densidade do item (`densidadeDoItem`, `converterPesoVolumeDoItem`).
- Transformação: custo por unidade útil = valor pago ÷ (comprado − descarte) no layout cachorros; no layout padrão, valor pago ÷ peso final da última etapa.
- Exibição: custo por kg/L (não por g/ml); peso < 100 g com 2 casas, ≥ 100 g sem casas; dinheiro com 2 casas; milhar com ponto.

## 8. Preparo e lotes dos cachorros

Processo real (a cada 3–4 semanas): (1) cru → cozido; (2) cada ingrediente cozido é batido em purê, com ou sem caldo; (3) tudo junto em rodadas de liquidificador (máx. ~10 porções; rodadas de tamanho parecido, no máximo 2 tamanhos diferentes; capacidade fica na receita).

- Receita cadastrada por 1 porção com o item cozido.
- Nº de porções finais decidido pelo purê sem caldo; a referência por porção é a da receita padrão, ajustando g/porção para compensar ingrediente que rendeu menos (não é "purê ÷ porções"; tolerância ~10%).
- Caldo não tem custo. Custo por potinho conta só o usado; a sobra fica à parte.
- Usa-se o peso **real** de cada etapa na etapa seguinte.
- Helpers globais: `gp*`, `gpRodLinhas`, `gpCaldoPlanejado`.
- Novo preparo = mini-formulário (data + escala, com "quero produzir X" e modo "tenho X de um ingrediente"). `openPreparoForm` só serve para editar.

## 9. Navegação e camadas de UI

- **Pilha única `navStack`** (telas + modais). O botão voltar do celular desempilha; não sai do app.
- `camadaTopoAtiva()` devolve a camada do topo.
- Camadas (`criarCamada`) têm `dirty` / `salvando` / `confirmarDescarte`: sair de edição com alterações pede confirmação.
- **Só empilha** por atalhos dentro das telas. Barra inferior, itens do "Mais" e "← Voltar" do Mais são **raiz** e zeram a pilha: `switchView(name, {raiz:true})`.
- Barra inferior (`.tab-btn[data-view]`; v1_77: ícones SVG de linha, `currentColor`, aba ativa em laranja): Preços, Itens, Receitas, Transf., Gráfico, Boas, Mais. Categorias, Locais e demais telas ficam dentro do Mais.

## 10. Padrões visuais

Modos de leitura têm **3 estilos de texto**:

| Estilo | Classe | Uso |
|---|---|---|
| Título | `.view-heading` | Cabeçalhos de bloco |
| Texto normal | `.leitura` (14 px) | Conteúdo |
| Nota de rodapé | `.view-nota` / `.hint` / `.obs` (12 px, cinza) | Observações, custos, metas |

- Observações de item (da receita e comentário do preparo) são **sempre** nota de rodapé.
- Textos explicativos estáticos usam o ícone "?" que abre/fecha: `.ajuda-p`, `.ajuda-btn`, `.ajuda-txt`. Hints calculados ou vazios não.
- Helpers de UI compartilhados: `optionsHTML`, fábrica de camadas, `fatorPorIngredienteHTML/Attach`, picker de itens, máscaras de quantidade e dinheiro.
- Textareas crescem com o texto. Campo de busca tem ✕; filtros têm "✕ Limpar".
- `openItemForm(item, opts)` (v1_79, tela cheia — ver "Itens" abaixo): `opts.sub` abre em sub-sheet; `opts.onSalvar(obj)` entrega o cadastro a quem chamou em vez de gravar; `item` sem `id` = cadastro novo já preenchido (rascunho, sem botão Excluir); `opts.voltarLeitura` reabre a leitura do item ao salvar/cancelar.
- **Formulário de preço** (v1_75, `openPriceForm`; primeira tela no visual minimalista, sem cartões — referência para redesenhar as outras): abre em **tela cheia** (`openSheet(html, {full:true})` → classe `.overlay.full`, sem fundo escurecido; `criarCamada.abrir` aceita `opts.full`). Ordem: título (Novo/Editar/Repetir preço, lixeira pequena à direita só ao editar) → foto (1/3) + nome do produto com ">" (toca = `openIngredientePicker({apenasItens:true})`, que agora mostra miniatura do item) → preço grande com "R$ x/kg|L|un" calculado ao vivo (`fmtCustoPorBase`) + quantidade e unidade empilhadas (a unidade é um `<select>` invisível sobre o texto) → Local (toca = `openLocalPicker`, lista em sub-sheet com busca, miniatura, "Novo local" no topo e "Sem local") → Data + **interruptor** "Comprei" (`input.pf-switch`, bolinha laranja; o `id` continua `p-comprou`) → Link do produto + seta ↗ laranja (`p-url-abrir`, desabilitada com o campo vazio) → Observação (campo grande). Classes `.pf-*`, `.loc-tile`; helpers `localTileHTML`, `localIniciais`, `normalizarUrl`, `urlValida`. "Novo local" abre `openLocalForm(null, {level:'sub2', onSaved})` por cima da lista e já seleciona o local criado. `openLocalForm(local, opts)` ganhou foto, `opts.level` (camada) e `opts.onSaved(id)`. Como a camada principal não vê as trocas feitas por picker, o formulário marca `camadaMain.dirty` à mão.
- **Lista de Preços** (v1_77, `renderPrecos`; segunda tela no visual minimalista): sem cartões; topo = busca com linha embaixo + "Filtros" laranja sempre visível (`pf-toggle-filtros`, rótulo em `.lbl`: Filtros/Ocultar) + "Limpar" só com filtro ativo (`atualizarLimparPrecos`). O título e o contador continuam no cabeçalho global. Linha (`.card.pr-row`, a classe `card` é necessária para o contador do cabeçalho): foto quadrada 56 px (ou 💲), "Comprei" verde sob a foto (não existe mais "Não comprei"), nome + preço, "data · local", R$/L laranja e quantidade sob o preço (`precoQtdECusto`), observação inteira em itálico. **Tocar na linha seleciona** (de novo desmarca; em outra troca; sem ✕ nem bolinha); a linha selecionada ganha barra laranja à esquerda e mostra **Editar · Repetir · Gráfico** embaixo (`data-act`, delegação em `el.onclick`). Antes, tocar na linha abria a edição.
- **Filtros da Lista de Preços** (v1_78, opção A do canvas): "Limpar" (com ✕, só com filtro ativo) fica na linha da busca, ao lado de Filtros/Ocultar. Bloco `#pf-filtros-extra` = grade de 2 colunas sem caixas (rótulo `.pf-lbl` + valor com linha embaixo; filtro ativo em laranja): De/Até (`input[type=date]`), Categoria/Item (botões `.pf-campo`) e Local (largura toda). Os `<select id="pf-cat|pf-item|pf-local" hidden>` continuam sendo a **fonte do valor** (`renderPrecos`, `refreshFilterSelects`, `goToPrecos` e o Limpar não mudaram); `syncFiltrosPrecos` copia o texto escolhido para o botão. Tocar num `.pf-campo` abre `openListaOpcoes(selId, titulo, thumbFn)`: folha de baixo (`openSheet`, classes `.lo-*`) com linhas finas, opção escolhida em laranja com ✓, sem bolinhas, busca quando há mais de 8 opções, "Todas/Todos" no topo; tocar aplica, dispara `change` no select e fecha. Item e Local mostram miniatura (`thumbOpcaoFiltro`). Itens passou ao mesmo visual na v1_79 (ver abaixo); só o Gráfico ainda usa os filtros antigos.
- **Dinheiro**: `fmtMoney` usa `toLocaleString('pt-BR')` (milhar com ponto em todo valor em R$, inclusive R$/kg|L|un via `fmtCustoPorBase`); desde a v1_78 o R$/L passa de 1.000 com ponto (ex.: R$ 1.199,87/L).
- **Tela Receitas** (v1_73): visão padrão = **cards por categoria** (`renderReceitasCards`; imagem da categoria ou 🍲, nome, nº de receitas; "Sem categoria" só aparece se houver receitas sem categoria) com botão **Ver tudo (N)** no topo. Estado `recVisao` (`null` = cards; `{tipo:'todas'|'cat'|'sem', id}` = lista filtrada, a lista de cards de receita de sempre). Entrar numa lista empilha `{k:'recvisao'}` no `navStack` (`recAbrirVisao`); o voltar do celular e o botão "← Categorias" (`recVoltarCards`) voltam aos cards. Tocar na aba Receitas (raiz) sempre volta aos cards; `zerarPilhaTelas` conta `view` e `recvisao`. Com texto na busca e sem visão escolhida, mostra a lista de todas as receitas que casam ("Resultados da busca"). "Mostrar arquivadas" vale para as contagens dos cards. O contador do cabeçalho nos cards é "N categorias · M receitas" (`recModoCards`). Sem campo novo além de `foto` na categoria e sem mudança de `DB_VERSION`.
- **Itens (v1_79, terceira tela no visual minimalista)**. *Lista*: mesma identidade da lista de Preços — busca + Limpar (só com filtro ativo) + Filtros/Ocultar; filtros inline (`#if-filtros-extra`, `.pf-filtros`/`.pf-campo`, `<select hidden>` como fonte do valor, `syncFiltrosItens`, lista de opções `openListaOpcoes`): Categoria, Subcategoria, Atualização do preço, Ordenar por, e Considerar/Período só quando a ordenação é por preço (`#if-sort-opts`); "Ver possíveis duplicatas" ao fim dos filtros. Linha sem cartão (`.card.pr-row`): foto 56 px, nome (+ marca 🛒 da lista de compras), categoria › subcategoria, último preço com R$/kg|L|un e quantidade; **sem bolinha de seleção e sem barra de botões** (`itemSelecionadoId` foi removido); tocar abre a leitura. *Leitura* (`openItemView(item, {tab, filtro})`, tela cheia `{full:true}`, topo "‹ Itens"/"Editar"): foto 56 + nome + categoria; pílulas **+ Preço / + Lista / Gráfico**; resumo ÚLTIMO · MÉDIA · MENOR (cada um com R$/kg|L|un; tocar abre a aba Preços filtrada: último/menor = só aquele, média = os 5 últimos, com aviso e "Mostrar todos os N preços ›"); abas **Cadastro** (padrão) · **Preços · N** (todos; cada linha com data, valor, R$/L, qtd, local, "comprei" e **Repetir**; tocar edita) · **Receitas · N** (`receitasQueUsamItem`). Na aba Cadastro cada linha (categoria, medida de referência, densidade ou "1 un = X g", regra de custo, observação) abre um **painel de edição só daquela informação** embaixo da linha (Cancelar/Salvar; grava direto e repinta). Tudo é redesenhado por `pintar()` com um único ouvinte de clique em `#iv-dyn`. + Preço, Repetir, editar preço e + Lista abrem seus formulários com `{voltarItemId, voltarTab}` e **voltam à leitura** ao salvar/cancelar (`openPriceForm`, `openAdicionarALista`); o botão "← Item" da receita reabre na aba Receitas. *Edição* (`openItemForm`): Cancelar · título · Salvar (pequeno, laranja); foto 112 px + nome ("Trocar foto"); Categoria/Subcategoria em linhas com › (`<select>` invisível por cima, `ifSelRow`); Observação; "Medidas e conversões" recolhível (abas Peso/Volume/Contagem/Livre — Livre = sem restrição —, densidade ou "1 un = X g", textos de ajuda em "?" via `ifLblRow`); "Regra de custo" sempre visível; "Excluir item" ao fim. **Campos compartilhados**: construtores `ifCatHTML`, `ifMedidaHTML(item,{tabs,dens})`, `ifRegraHTML`, `ifObsHTML`; `ifBind(item,{marcar})` liga só os blocos presentes; `ifColetar(obj,item)` lê só os blocos presentes e devolve a mensagem de erro (ids `i-*`). Sem campo novo nem mudança de `DB_VERSION`.
- **Usado em receitas** (`receitasQueUsamItem`): calculado na hora, sem campo novo e sem store. `nivel` 0 = ingrediente direto (mostra as quantidades), 1 = por grupo de itens (o item é membro do grupo; mostra "via grupo X"), 2 = indireto por sub-receita ("via receita Y", qualquer profundidade, protegido contra ciclo). Receitas arquivadas aparecem esmaecidas e por último dentro do nível. Tocar abre `openReceitaView(receita, {voltarItemId})`, que mostra o botão "← Item" para voltar à leitura do item. O botão voltar do celular fecha a folha (volta à lista de Itens), não reabre o item.

## 11. Backup

- Arquivo `.json` completo (`app:'precario'`, `versao:3`, `stores`, `configuracoes`), nome com hora: `precario_backup_AAAA-MM-DD_HHhMM.json`.
- Exportação genérica: percorre `db.objectStoreNames` e todas as chaves `precario_*` do `localStorage`; nada é listado à mão.
- Importação: **apaga os dados atuais** e substitui pelos do backup, só dos stores que o banco conhece. Backups antigos (só categorias, itens, locais e preços) mantêm receitas, preparos e transformações atuais.
- Há também exportação/importação `.csv` só de preços (sem fotos).
- **Importar receitas (.json)** (v1_70, bloco `IMPORTAR RECEITAS` no `index.html`, prefixo `imp*`): só **soma**, nunca apaga (diferente do restaurar backup). Formato `{formato:'precario-receitas', versao:1, receitas:[{nome, descricao, categoria, subcategoria, tags[], equipamentos[], rendimento:{quantidade,unidade}, tempoMin, fonte, observacoes, ingredientes:[{secao,nome,quantidade,unidade,estado,observacao}], etapas:[texto|{texto,tempoMin}]}]}`. Fluxo: `impMontarPlano` (entradas ÚNICAS de item/unidade/estado/categoria; casou = nome normalizado igual ou equivalência lembrada; sugestão por similaridade de tokens, **nunca aplicada sozinha**) → tela de conferência (`impAbrirConferencia`, nada gravado) → `impExecutar` grava tudo numa única transação (falhou = nada muda). Item sem correspondência só é criado se o usuário escolher **"Cadastrar item…"** (v1_72): abre o formulário completo do item (`openItemForm(base, {sub:true, onSalvar})`, em sub-sheet por cima da conferência) já com nome, categoria dos itens novos e dimensão sugerida pela unidade; "Concluir cadastro" guarda o cadastro como **rascunho** em `e.alvo = {t:'novo', dados}` (nada é gravado; cancelar o formulário não muda nada; "Editar cadastro" reabre preenchido) e `impExecutar` cria o item com esses dados dentro da mesma transação. O botão em lote "Criar só com o nome" continua criando itens mínimos (`dados` ausente); "Ignorar" anota o ingrediente na observação da receita; unidade desconhecida → "sem unidade" guarda o texto original na observação; kg/L viram g/ml; receita com título já existente vem desmarcada; sub-receita não é importada; ingrediente genérico é reconhecido (ver seção 6). O botão "Copiar instruções para IA" (`impInstrucoesIA`) monta o prompt com as listas atuais de itens, unidades, estados e categorias, para a IA usar os mesmos nomes.
- `navigator.storage.persist()` está ativo; Wake Lock nativo funciona no preparo.

## 12. Fora de escopo (decidido)

- Receita → lista de compras automática.
- Snapshots e análises avançadas de custo.
- Backup criptografado.
- Implementar toda a especificação v2.0 de receitas (é referência, não meta).

## 13. Pendências conhecidas

- Lista de compras: total estimado, sugestão de melhor local / agrupar, repetir/duplicar lista (item avulso já existe desde a v1_74); atalho de volta do gráfico para a lista.
- Versionamento de receitas.
- Conversões un↔g, etapa B: sugerir média observada, nunca trocar sozinho.
- Variação de custo por estado (cru/cozido).
- Possível: aproximar a fonte dos metadados dos cards (12,5 px) da nota de rodapé (12 px); cards/listas e telas de edição ainda fora do padrão de leitura.

## 14. Armadilhas conhecidas

- Item de flex com `<img>` de foto real (JPEG redimensionado a até 640 px) usa a largura natural da imagem como mínimo: sem `min-width:0` a foto passa da proporção prevista e espreme o texto ao lado (visto no topo do formulário de preço, v1_76: `.pf-foto`). Testar telas com foto real, não com imagem minúscula.

- O hook de "unpushed" pode reclamar quando o ref remoto local não atualiza: `git fetch origin <branch>:refs/remotes/origin/<branch>`.
- O celular já abriu o app via `content://`; por isso o HTML único é mantido.
- Chrome instalado como PWA: após publicar, o service worker só atualiza se `CACHE` mudou.

## 15. Como atualizar este documento

Ao fechar uma versão que altere esquema, helpers, regras de custo ou padrões de UI, atualizar a seção correspondente no mesmo commit.
