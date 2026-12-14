# UPA 01 · UMF I · FLONA Jatuarana: mapa para desenho de estradas

Mapa interativo (arquivo único, `index.html`) com árvores de corte e remanescentes 2 (estrela, só visualização), filtro de espécies e por nome comercial/vulgar, APPs, UTs, SRTM e ferramenta de desenho de traçado com corredor de 300 m e volume por espécie.

## Publicar no GitHub Pages
1. Crie um repositório e envie `index.html` e este `README.md` para a raiz.
2. Em **Settings → Pages**: *Source* = *Deploy from a branch*, *Branch* = `main`, pasta `/ (root)`.
3. O endereço sai em `https://<usuario>.github.io/<repositorio>/`.

## Observações
- Tudo roda no navegador; os traços desenhados ficam salvos no próprio navegador (localStorage) e podem ser exportados em GeoJSON/KML.
- Fundos Satélite/Mapa precisam de internet; SRTM e "Sem fundo" funcionam offline.
- Atenção: a página contém coordenadas, espécie e volume de cada árvore do inventário. GitHub Pages é público.

## Lista completa

`arvores_corte_remanescente2_upa01.xlsx`: todas as árvores de corte e remanescente 2 do inventário (consolidado V3AM), com filtro por nome comercial e nome vulgar. Link de download no painel "Árvores" do mapa.

## Projeção de remanescentes (juntar UTs)

Painel "Projeção de remanescentes · IPÊ" (só IPÊ ROXO e IPÊ AMARELO, nome comercial): marque UTs (ou digite `1-4, 7`) para tratá-las como uma só unidade de manejo. A regra é a da planilha (R2 por UT + espécie) aplicada à junta: densidade = indivíduos acima do DMC ÷ área sem APP; "Pouco abundante"/"Rara" retêm todas; "Normal" retém o maior entre % mínimo × indivíduos e piso × área; ficam as de menor DAP. O mapa destaca o que muda (círculo verde = passa a Corte, estrela vermelha = passa a Rem. 2), há sugestão de UTs vizinhas, busca das melhores junções de vizinhas (até N UTs) e exportação em Excel. Com uma UT só, a projeção reproduz exatamente o estado atual. É simulação: não altera os dados.

## Estradas desenhadas: salvamento e trabalho em duas pessoas

Os traços ficam no navegador e são gravados em `estradas_upa01.json` (botão Token + "Salvar no GitHub"). O salvamento **mescla** com o que já está no GitHub em vez de sobrescrever: linhas que só a outra pessoa mexeu vêm do GitHub, as suas ficam suas, e se as duas pessoas criarem o mesmo nome (ex.: P19) a sua é renumerada. Se as duas alterarem a mesma linha, vale a deste navegador e o aviso mostra qual. A página confere o GitHub a cada 60 s e ao voltar para a aba, e mostra um aviso quando chega alteração de outra pessoa. Nenhum commit é criado se nada mudou de verdade.

## Árvores sem coordenada

O inventário consolidado tem 4 árvores sem latitude/longitude (3 de Corte, 17,2 m³, e 1 de Rem. 2). Elas estão na planilha, mas não aparecem no mapa, então o mapa soma 14.370 de corte (94.476 m³) contra 14.373 (94.494 m³) do inventário.

## UT redesenhada (projeção de ipê com UTs não inteiras)

Na seção **Projeção de remanescentes · IPÊ**, o botão **Desenhar UT** permite traçar no mapa uma UT nova que pegue só parte de UTs vizinhas (clique nos vértices; duplo clique ou Enter conclui a parte; dá para desenhar várias partes; arraste os vértices para ajustar, clique direito apaga). O desenho fica salvo no navegador.

- **Árvores:** só entram as de dentro do desenho. Árvores sem coordenada e indivíduos da planilha (sem posição) entram na proporção da área de cada UT dentro do desenho.
- **Área efetiva:** soma, por UT de origem, de (fração da UT dentro do desenho × área da UT sem APP da planilha `UT_UPA01_area_APP.xlsx`). Isso supõe a APP distribuída de modo uniforme dentro de cada UT. Se você tiver a área exata do SIG, digite em **Área efetiva** (ha). A parte do desenho fora de qualquer UT entra sem desconto de APP.
- **Regra:** a mesma da junção de UTs inteiras (planilha: 15% ou 4 árv./100 ha, o que for maior), aplicada ao desenho como se fosse uma UT; o cenário de ipê Rem. 1 e o Excel da projeção também valem para o desenho.
- **Várias UTs redesenhadas:** **+ Nova UT** começa outra UT (cada uma com as próprias partes, área efetiva e resultado); os botões **UT 1, UT 2…** trocam a UT ativa, e **Apagar esta UT** remove a ativa. Quando há duas ou mais, uma tabela mostra a área efetiva e os ipês para corte de cada uma e o total. Se dois desenhos se sobrepõem, as árvores da sobreposição contam nos dois. Excel e KML saem da UT ativa.
- **Ganho (resumo simples):** o painel mostra primeiro um quadro verde com o **ganho** em árvores de corte e m³ (ipê com nome vulgar ipê que hoje é remanescente e passa a corte), com "hoje → com o desenho". Para várias UTs desenhadas há o mesmo quadro somando todas e uma tabela UT | ha | Hoje | Novo | Ganho. A tabela por espécie fica recolhida em **Ver por espécie**.
- **Ver todas as árvores que viraram Corte:** marque **Ver no mapa todas as árvores que viraram Corte** (abaixo da lista de UTs). O mapa mostra, em verde e com o número da UT desenhada, as árvores que hoje são Rem. 2 e passam a Corte em **qualquer** UT desenhada (não só a ativa), e um resumo diz quantas são, quantos m³ e quantas têm nome vulgar ipê. Toque numa árvore para ver em qual UT ela muda; **Enquadrar** ajusta o mapa em cima delas. Respeita o filtro de espécies.
- **Grudar nas UTs (snapping):** ligado por padrão. Ao desenhar ou arrastar um vértice, ele cola no canto de UT mais perto (ou, se não houver canto, na borda), e também nos vértices do próprio desenho. Um círculo azul mostra onde vai grudar. Segure **Alt** para desligar na hora, ou desmarque a caixa.
- **KML da projeção:** o botão **Baixar KML da projeção** gera um arquivo para Google Earth/QGIS com o contorno (UT redesenhada ou UTs juntadas) e os ipês em pastas por classe: passa a Corte, passa a Rem. 2, Corte e Rem. 2 sem mudança e, se o cenário estiver ligado, os Rem. 1 usados. Cada ponto traz espécie, CAP, DAP, volume e a classe hoje → projetada.
- Um desenho que coincide com uma UT (ou com uma junção) inteira reproduz exatamente o resultado da projeção por UTs inteiras.

### Salvar todas as UTs projetadas (arquivos e GitHub)

Quando há ao menos uma UT redesenhada, aparece o bloco **Salvar todas as UTs projetadas** (abaixo da tabela de UTs). Ele trata **todas** as UTs desenhadas, cada uma calculada com a própria área efetiva (diferente do Excel e do KML da projeção, que saem só da UT ativa).

- **Arquivos:** `uts_projetadas_UPA01.geojson` (contornos; guarda área efetiva, UTs de origem e corte hoje → projetado), `uts_projetadas_UPA01.kml` (Google Earth/QGIS) e `arvores_selecionadas_UTs_projetadas_UPA01.xlsx`.
- **Excel das árvores:** aba *Resumo por UT*, aba *Árvores selecionadas* (uma linha por UT × árvore: UT redesenhada, UT de origem, faixa, nº da árvore, espécie, nome vulgar, se o nome vulgar é ipê, DAP, CAP, altura, volume, classe hoje, classe projetada, se muda, longitude e latitude) e aba *Parâmetros*. Árvores sem coordenada e árvores que caem em duas UTs sobrepostas ficam marcadas na coluna Observação.
- **Abrir GeoJSON salvo:** carrega de volta os contornos (acrescenta às UTs atuais, ou substitui se a caixa estiver marcada) e recalcula tudo.
- **Salvar no GitHub:** envia os 3 arquivos para a pasta `projetadas/` do repositório pela API de conteúdo do GitHub (arquivo que já existe é atualizado). O **token** é digitado na hora, fica só na memória da página (não é guardado nem vai para o código) e só é enviado para `api.github.com`. Use um token *fine-grained* restrito a este repositório com permissão **Contents: leitura e escrita**. O repositório é público, então os arquivos enviados também ficam públicos.
