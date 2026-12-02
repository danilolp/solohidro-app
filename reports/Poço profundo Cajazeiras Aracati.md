# Cajazeiras pede um poço enxuto no Açu

O poço municipal de Cajazeiras (4°52'07,11"S, 37°29'56,12"O; **UTM 24S SIRGAS 2000 E 666.453 / N 9.461.671**; cota ≈ 14,5 m) deve captar o **aquífero Açu confinado, nos arenitos limpos da metade inferior da formação**. Todo o sistema raso (cobertura e calcário Jandaíra) precisa ficar isolado por revestimento de aço cimentado até a base do selo pelítico, prevista a ~290 m (faixa de 250–340 m). A comunidade é um povoado linear de ~2,6 km, com ≈ 400–520 edificações, no distrito de Mata Fresca. Hoje ela se abastece no Jandaíra, que tem vazão de sobra mas água **salobra e dura**: CE de 1.318–1.450 µS/cm, resíduo seco de 857–955 mg/L e dureza de até 515 mg/L, fora do padrão de potabilidade. As duas notas de pesquisa divergem sobre a coluna. Conciliadas, e com as profundidades convertidas em cotas, Cajazeiras fica ~30 m mais rasa do que sugerem os poços Frutanor do tabuleiro. A recomendação é **orçar 460 m de poço, com furo-piloto perfilado até 500 m**. No cenário raso o poço termina em ~350–380 m; no profundo, em ~500–520 m. Para ~1.160–1.600 habitantes em 20 anos, a demanda é de **~15 m³/h (4,2 L/s) em 16 h/dia**, de quatro a sete vezes menos que os 60–100 m³/h previstos para Cacimba Funda. Isso reduz diâmetros e potência: câmara de aço de 10¾", liner de 5–5½" com filtros inox e bomba de 6" de ~14–17 kW (19–23 cv). Não reduz, porém, a profundidade da câmara, que fica em ~240 m. Quem a governa é o nível estático do Açu, de ≈ 105–125 m em 2026 e em queda de ~2 m/ano. O polígono oficial da ANP, enfim lido, põe Cajazeiras **fora do campo de Fazenda Belém, a 11,0 km da borda**, e Cacimba Funda a 12,4 km. Isso corrige a estimativa de "5–15 km" do estudo anterior. O caminho legal repete o de Cacimba Funda: outorgas de obra (R$ 333,83) e de uso (R$ 566,88) na SRH/COGERH, licença do sistema no IQUAMA ou na SEMACE e autorização sanitária. Há quatro diferenças práticas: a isenção da taxa de uso é improvável, um decreto estadual de 2026 reforça as exigências para o licenciamento municipal, existe registro de "Grutas das Cajazeiras" a localizar e o terreno pede negociação de titularidade. A locação recomendada é **L1 (4°52'07,44"S, 37°29'43,46"O)**, uma clareira na borda leste do núcleo; L2 e L3 são as alternativas. A maior incerteza de custo continua geológica, porque não há perfil abaixo de 104 m a menos de 6 km. A forma mais barata de reduzi-la é obter as fichas completas dos poços Frutanor de 340 m e de 485,5 m, a 3,7–5,1 km.

## 1. Fundo de vale sobre calcário, no lado delgado dos lineamentos de Tiradentes e Juremal

### Localização e cota: o modelo de terreno calibrado vence a interpolação

O ponto fica no extremo sudeste de Aracati, no distrito de Mata Fresca. Os cadastros de outorga da COGERH no SIAGAS chamam a área de "Sítio Cajazeiras – DT Mata Fresca" ([SIAGAS 2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276)). Ele está a **4,55 km a WSW de Cacimba Funda** (rumo 261° a partir de Cacimba Funda) e a cerca de 58 km da sede, segundo a Prefeitura ([Prefeitura de Aracati](https://aracati.ce.gov.br/informa/121/assentamento-campo-verde-recebe-52-kits-de-fog-es-)). As coordenadas UTM vêm de conversão própria (pyproj, EPSG 4674 → 31984). O pedido trazia N 9.461.660, 11 m ao sul do valor convertido.

A divisa CE/RN passa a **2,6 km ao sul** na base do IBGE de 2005 usada pela ANA ([ANA, RF Vol. III, Fig. 4.73](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20III%20-%20Hidrogeologia.pdf)) e a 3,7 km no Mapa Geológico do Ceará ([CPRM, RIGeo doc/2355](https://rigeo.sgb.gov.br/handle/doc/2355)). O SIAGAS registra um poço de Baraúna-RN a 2,72 km SSE ([SIAGAS 2600013648](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600013648)), o que favorece a leitura mais próxima.

As notas divergem na cota do terreno.

**Leitura 1: ≈ 14,5 m (faixa de 14–16 m).** O modelo Copernicus GLO-30 dá **16,2 m** no ponto ([Copernicus DEM, tile S05 W038](https://copernicus-dem-30m.s3.amazonaws.com/Copernicus_DSM_COG_10_S05_00_W038_00_DEM/Copernicus_DSM_COG_10_S05_00_W038_00_DEM.tif)). Como é um modelo de superfície, foi calibrado com 7 poços de cota nivelada da COGERH. Nesses poços o modelo fica de +0,6 a +2,5 m acima do nivelado, com média de +1,7 m ([COGERH 2009, Tab. 4.1](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)).

**Leitura 2: ≈ 22 m (faixa de 20–26 m).** Vem da interpolação de dois poços nivelados a leste, sem considerar o relevo: COG/ARA/0014, com 22,26 m a 1,59 km, e COG/ARA/0012, com 21,03 m a 2,65 km. Usa também as cotas de 26–30 m dos poços da MAISA, a 7,6–10 km SW.

**Prevalece a primeira leitura.** O modelo foi calibrado com esses mesmos poços e marca 23,1 m e 23,5 m sobre eles. Ou seja, reproduz o terreno a leste e mostra o ponto **num fundo de vale E-W a 13–18 m**, ~7 m abaixo deles. Ele também confere com a cota SIAGAS do poço Fronteira (26 m no cadastro, 25,9 m no modelo; [SIAGAS 2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479)).

Um indício aponta na direção contrária. Os poços de irrigação a 0,25–0,31 km declararam em 2018 NE de 15,0–16,5 m ([SIAGAS 2300030968](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030968); [SIAGAS 2300030969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030969)). Com 14,5 m de cota, a carga do carste ali seria de ≈ 0 a −2 m, contra +5 a +7 m nos poços da COGERH de 2008. A diferença pode ser um cone local criado pelos 41 poços de irrigação num raio de 2 km, ou a cota pode ser alguns metros maior; só o nivelamento GNSS resolve. O efeito no projeto é pequeno: ±7,5 m nas cargas e no NE e nada perceptível na coluna, cuja incerteza é de ±50–75 m.

### Plataforma de Aracati, em transição para o domínio espesso

O ponto está na **Plataforma de Aracati da Bacia Potiguar emersa**, onde o embasamento é pouco falhado e "geralmente recoberto por sedimentos do Aptiano e Cretáceo Superior" ([ANP, Sumário Geológico Potiguar](https://www.gov.br/anp/pt-br/rodadas-anp/rodadas-concluidas/concessao-de-blocos-exploratorios/14a-rodada-licitacoes-blocos/arquivos/areas-oferta/sumario-potiguar.pdf)). Em Fazenda Belém, o Açu assenta diretamente sobre o embasamento, sem seção rifte ([Braga Jr., Melo & Diniz Filho, 2017](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725)).

As feições locais que importam são as **Falhas de Tiradentes e de Juremal**, mapeadas por eletrorresistividade no Projeto Chapada do Apodi ([ANA, Vol. III, Figs. 4.72–4.73](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20III%20-%20Hidrogeologia.pdf)). Nos mapas georreferenciados, elas terminam no limite norte da área estudada: Tiradentes a 8,2 km SSW de Cajazeiras e Juremal a 12,1 km S. Prolongadas em linha reta (cálculo próprio), as duas deixam Cajazeiras e Cacimba Funda em posições diferentes:

| Lineamento prolongado | Cajazeiras | Cacimba Funda |
|---|---|---|
| Tiradentes (N52–63°E) | **2,7–4,1 km a NW**, mesmo lado de 4JA-01 (~4,0 km) e Fronteira (~2,7 km) | 0,5–2,7 km a NW |
| Juremal (N15–25°E) | **2,3–4,3 km a W** | praticamente sobre a linha (1,9 km a E a 0,5 km a W) |

Os prolongamentos são extrapolações de 8–12 km além do fim mapeado. A certeza é baixa sobre o traço e média sobre o lado relativo, porque os perfis medidos confirmam o contraste. Nos mapas da ANA, a Jandaíra tem 56–183 m a W de Juremal e 373–436 m a E. A figura Petrobras/COGERH dá ≈ 120–150 m de Jandaíra na coluna de Cajazeiras, 4–6 km ao sul, contra ≈ 200–300 m mais a leste ([COGERH 2009, Fig. 4.2](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)).

**Cajazeiras está numa zona de transição com afinidade ao domínio delgado W/NW** (certeza média). A coluna é mais delgada que a de Cacimba Funda, mas a Jandaíra é mais espessa que no 4JA-01. Nos valores absolutos, os mapas da ANA (feitos com SEV) superestimam a Jandaíra a E de Juremal: indicam 373–436 m onde os poços MSA-02 e MSA-01 mediram 178–222 m. Por isso, **para espessuras prevalecem os perfis de poço**, e os mapas valem como indicador de tendência e da posição dos degraus.

Um subproduto vale para o estudo anterior. Cacimba Funda fica sobre o prolongamento de Juremal, o lineamento que separa Jandaíra delgada de Jandaíra espessa. Isso explica em parte por que sua coluna foi projetada mais espessa (inferência de certeza baixa, a testar com TDEM transversal).

### Unidade aflorante: cobertura NQc delgada sobre Jandaíra sub-aflorante

No Mapa Geológico do Ceará 1:500.000, Cajazeiras **e também Cacimba Funda** caem na unidade **NQc**: "coberturas sedimentares de espraiamento aluvial (inclui capeamentos de planaltos e coluviões holocênicas): sedimentos argilo-arenosos e areno-argilosos" ([CPRM, Mapa Geológico do Ceará](https://rigeo.sgb.gov.br/bitstreams/537e1d3e-9b70-45cb-9760-934fadd6a71a/download)). Não caem no Grupo Barreiras. A atribuição veio da cor do PDF vetorial, georreferenciado pela malha, porque o shapefile do GeoSGB estava inacessível; a certeza é média-alta.

A Jandaíra (K2apj) aflora a ~6,3 km W/WSW, na região de Bernardo Marinho. As fichas dos poços a 2–3 km mostram a sequência sob a cobertura:

| Poço | Distância | Calcário decomposto | Calcário | Calcário fraturado/fragmentado |
|---|---|---|---|---|
| [SIAGAS 2300030982](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030982) | 2,0 km | 0–15 m | 15–45 m | **45–80 m** (fundo) |
| [SIAGAS 2300030999](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030999) | 2,75 km | 0–20 m | 20–48 m | **48–100 m** |
| [SIAGAS 2300031001](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031001) | 2,9 km | 0–18 m | 18–52 m | **52–104 m** |

O poço Vila Cajazeiras, a 2,72 km W, tem arenito fino com argila de 0 a 18 m e calcário de 18 a 46 m ([SIAGAS 2300021784](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300021784)).

O relevo, visto no modelo de terreno (cálculo próprio), é de vale raso E-W descendo para leste. Os interflúvios ficam 15–35 m acima do fundo, e o tabuleiro sobe a 45–57 m a 3,5–9 km ao norte, rumo a Fazenda Belém. Um riacho intermitente passa ~0,6 km ao sul. Não há dunas: os eólicos só aparecem a ≳ 20 km, na costa. Pode haver alguns metros de aluvião argiloso, sem mapeamento.

**O risco cárstico é médio.** Na perfuração, é alto o risco de perda de circulação e de cavidades entre ~45 e 150 m. Na superfície, o risco de abatimento é baixo a médio. Em Fazenda Belém, o contato Barreiras/Jandaíra é "fortemente irregular e ruiniforme", com pontos suscetíveis a abatimento ([Stein et al., 2010](https://aguassubterraneas.abas.org/asubterraneas/article/download/22890/15036/82809)). Ao sul, os poços da MAISA e da CPRM cortaram cavernas de 15 a 230 m ([SIAGAS 2600000433](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000433); [SIAGAS 2600000414](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000414)). Na resolução de 30 m não aparece nenhuma depressão fechada, mas em carste os fundos de vale podem coincidir com zonas de dissolução.

### O polígono da ANP põe Fazenda Belém a 11 km

O polígono oficial do campo foi lido numa cópia da exportação do WFS da ANP (camada `CAMPOS_PRODUCAO_SIRGAS`, instantâneo de 14/11/2024), publicada com o arquivo de requisição original ([ANP, shapefiles](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/dados-tecnicos/shapefile-de-dados); [cópia InfoAmazonia no GitHub](https://github.com/InfoAmazonia/unid_geojornalismo/tree/HEAD/2025_03-reservas_petroleo/data-raw/campos)). Três verificações validam a cópia. A área calculada, de 307,47 km², confere com os 307,51 km² do Plano de Desenvolvimento ([ANP, PD Fazenda Belém 2025](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/desenvolvimento-e-producao/pd/belem.pdf/@@download/file)). O número do contrato confere. E os cinco poços FZB com coordenadas publicadas, assim como os poços d'água da Petrobras em Cidade da Esperança, caem dentro do polígono.

| Ponto | Dentro do campo? | Distância à borda (cálculo próprio) | Rumo da borda |
|---|---|---|---|
| **Cajazeiras** | **não** | **11,04 km** | 320° |
| **Cacimba Funda** | **não** | **12,36 km** | 0° |

Nenhuma parte do campo fica a menos de 10 km de Cajazeiras. A 12 km há só 1,4 km² do campo, e a 15 km, 34,2 km². O poço de petróleo com coordenada publicada mais próximo é o 3-FZB-73-CE, a 12,9 km ([Braga Jr. et al., 2017](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725)). As tabelas públicas de poços da ANP de 2019–2023 não contêm nenhum poço do Ceará ([ANP, pocos-publicos-2023.csv](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/arquivos/arquivos-acervo-de-dados-tecnicos/pocos-publicos-2023.csv)).

**Isso substitui a estimativa do relatório de Cacimba Funda**, que situava aquele ponto "provavelmente fora, a 5–15 km da borda SE", com certeza baixa a média. Agora Cacimba Funda está fora, a 12,4 km, com certeza alta para o instantâneo de 2024.

O campo tem 71 injetores e descarta a água produzida "em subsuperfície" ([ANP, PD 2025](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/desenvolvimento-e-producao/pd/belem.pdf/@@download/file)). Tudo isso fica a mais de 11 km. A interferência direta do campo em Cajazeiras é baixa, e o cone regional do Açu se explica mais pelos irrigantes vizinhos (seção 3).

O risco de óleo é baixo, mas não nulo. Os contatos óleo/água no Açu são inclinados e podem se estender por até 31 km ([Gushiken & Siqueira, 2008](https://aguassubterraneas.abas.org/asubterraneas/article/download/23407/15493)). Por isso continua valendo parar acima do Açu-1 e fazer fluorescência na calha.

## 2. Coluna prevista: arenitos limpos a ~290 m, embasamento perto de 470 m

### Por que as duas notas divergiam e o que prevalece

Não há perfil litológico abaixo de 104 m a menos de 6 km. Os três poços profundos de Cajazeiras, de 340 m, 466 m e 485,5 m a 3,7–5,1 km, não têm no SIAGAS nenhum perfil, filtro ou química ([SIAGAS 2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053); [SIAGAS 2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276); [SIAGAS 2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799)). As duas notas interpolaram, portanto, entre os mesmos perfis distantes e chegaram a colunas diferentes.

A nota geológica propôs Jandaíra até 100–150 m, arenitos até 350–460 m, embasamento a 380–520 m e poço de 420–480 m. A nota de poços propôs Jandaíra até 100–180 m, topo dos arenitos a 300–380 m, embasamento a 420–550 m e poço de 480–520 m.

A divergência tem três causas.

**A primeira é a cota.** Os poços Frutanor de 340 m e de 485,5 m ficam no tabuleiro, a ≈ 44–47 m (modelo de terreno corrigido), ~30 m acima de Cajazeiras. A nota de poços transpôs as profundidades deles sem converter em cotas. Convertidas, o fundo do poço de 485,5 m está na cota ≈ −437 m, o que equivale a ~452 m de profundidade em Cajazeiras se as camadas forem horizontais. O fundo do poço de 340 m está a ≈ −296 m, ou ~310 m em Cajazeiras.

**A segunda é o peso do mapa Petrobras/COGERH.** Para a Jandaíra ele acerta com ±10–15 m. No 4JA-01, a figura dá ≈ 60–90 m, e o perfil mede a base a 73–80 m. No MSA-02, a figura dá ≈ 190 m, e o perfil mede 178 m. Para o Açu, o mesmo mapa superestima a espessura em 80–100 m no setor oeste ([COGERH 2009, Fig. 4.2](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf); [SIAGAS 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007)). Serve, portanto, para a base da Jandaíra, mas não para o embasamento.

**A terceira é a leitura do poço de 340 m.** Ele tem capacidade específica de 0,80 m³/h/m, contra 3,45 m³/h/m do de 485,5 m. Se os arenitos limpos começassem na mesma cota do 4JA-01 (−222 m), o poço de 340 m teria atravessado ~75 m deles e renderia como o 4JA-01, que deu 5,9 m³/h/m em 1977. Como rende quatro vezes menos que o vizinho, os arenitos limpos provavelmente começam mais fundo ali, entre as cotas ≈ −250 e −320 m, ou o poço foi mal completado.

**Prevalecem três critérios.** Primeiro, os perfis medidos, comparados em cota. Segundo, o mapa Petrobras, mas só para a Jandaíra. Terceiro, os mapas da ANA e o Açu do mapa Petrobras, apenas como tendência. A tabela compara as três versões:

| Elemento | Nota geológica | Nota de poços | **Coluna de trabalho** | O que decide |
|---|---|---|---|---|
| Cota do terreno | 14,5 m | ~22 m | **14,5 m** | modelo de terreno calibrado (seção 1) |
| Base da Jandaíra | 100–150 m (~120) | 100–180 m | **100–160 m (~125)** | piso: calcário até 104 m a 2–3 km, com terreno a 20–38 m; teto: mapa Petrobras |
| Topo dos arenitos limpos (base do selo) | 220–300 m (~260) | 300–380 m | **250–340 m (~290)** | baixa produtividade do poço de 340 m, cujo fundo está a cota −296 m |
| Base dos arenitos / topo do Açu-1 | 350–460 m (~400) | ~450–500 m | **400–460 m (~440)** | poço de 485,5 m produtivo até a cota ≈ −437 m |
| Embasamento | 380–520 m (~440) | 420–550 m | **380–520 m (~470)** | 4JA-01 a −338 m; sedimento até ≤ −437 m a 3,65 km N |
| Poço | 420–480 m | 480–520 m; furo-piloto de 520 m | **orçar 460 m; furo-piloto de 500 m** | conciliação acima |

### Coluna de trabalho

Síntese própria. As profundidades contam a partir do terreno, com cota de 14,5 m; o furo-piloto substituirá a tabela.

| Unidade | Topo (m) | Base (m) | Central (m) | Litologia esperada | Função | Certeza |
|---|---|---|---|---|---|---|
| Cobertura NQc (colúvio e espraiamento aluvial; calcário decomposto) | 0 | 0–20 | ~10 | areia fina avermelhada, argila, calcário alterado | aquitarde ou aquífero pobre; revestir a boca | média |
| Formação Jandaíra | 0–20 | **100–160** | ~125 | calcários, calcarenitos e dolomitos; zona fraturada e cárstica a ~45–150 m; siltito na base | aquífero livre, salobro e duro; perda de circulação | média |
| Açu superior pelítico/heterolítico (Açu-4 ± Açu-3 superior) | 100–160 | **250–340** | ~290 | siltitos marrons micáceos, argilitos verdes, folhelhos, arenitos finos calcíferos | **selo a cimentar** em toda a espessura | baixa-média |
| **Açu inferior arenoso (Açu-3/Açu-2): alvo** | 250–340 | **400–460** | ~440 | arenitos grossos quartzosos e conglomeráticos, como no 4JA-01 entre 244 e 344 m; risco de arenitos calcíferos "fechados" | aquífero confinado | baixa |
| Açu basal (Açu-1; argila avermelhada e arenito basal) | 400–460 | 380–520 | — | argila avermelhada, como no 4JA-01 entre 344 e 360 m | **não penetrar** | baixa |
| Embasamento (gnaisse-migmatito, topo alterado ~10 m) | **380–520** | — | ~470 | — | fora do alcance útil | baixa |

Os perfis de referência ficam fora do raio de 6 km.

O **4JA-01-CE, a 6,0 km WSW**, foi perfurado pela CPRM em 1977. Tem Jandaíra até 80 m e siltitos, argilas e arenitos finos de 73 a 244 m. Os arenitos grossos quartzosos e conglomeráticos aparecem em 244–276, 288–293, 299–329 e 335–344 m, e o cristalino a 360 m ([SIAGAS 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007)).

**Fronteira, a 7,6 km SW**, tem Jandaíra até 62 m e filtros de 254 a 359 m ([SIAGAS 2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479)).

**Cidade da Esperança, a 15,6 km NNW**, atravessa arenitos calcíferos de "porosidade fechada a regular" até o embasamento, a 429 m ([SIAGAS 2300031297](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031297)).

Em Fazenda Belém, a coluna média publicada é Açu-4 pelítico (70 m, "aquiclude"), Açu-3 (100 m), Açu-2 (80 m) e Açu-1 (120 m). O topo pelítico do Açu-1 isola os arenitos com óleo da base ([Braga Jr. et al., 2017](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725)).

O poço Campos Verdes, a 6,8 km, registra "Grupo Barreiras 0–150 m", em areia argilosa cinza-escura ([SIAGAS 2300022000](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022000)). É incompatível com todos os vizinhos e foi descartado como provável erro de descrição.

### Três cenários e uma profundidade de orçamento

| Cenário | Analogia | Base da Jandaíra (m) | Sapata intermediária / topo dos arenitos (m) | Filtros (m) | Embasamento (m) | Poço final (m) | Julgamento |
|---|---|---|---|---|---|---|---|
| Raso | 4JA-01 e Fronteira, corrigidos pela cota | ~95–110 | ~240–260 | ~260–340 | ~360–400 | **~350–380** | possível |
| **Central** | interpolação em cota entre 4JA-01 e Frutanor 485,5 m | ~125 | ~290 | ~310–430 | ~470 | **~430–460** | mais provável |
| Profundo | Frutanor 485,5 m, ARA/CE/014 e COPAN; mapa Petrobras | ~150–180 | ~340–380 | ~380–500 | > 500 | **~500–520** | menos provável |

**Recomendação de orçamento.** Orçar 460 m de perfuração e completação, com **furo-piloto de 8½" até 500 m**. O furo-piloto para antes se a perfilagem mostrar Açu-1, embasamento ou indício de óleo. A fiscalização pode estendê-lo até 520 m se ainda houver arenito limpo sem sinal de base. O edital deve ter **preço unitário por metro** e contingência de +60 m para o cenário profundo. No cenário raso, a mesma estrutura de preços devolve ~80–100 m de crédito.

A demanda é pequena (seção 5), e isso tem uma consequência de projeto. Cajazeiras não precisa atravessar todo o pacote arenoso: precisa de 40–60 m de filtro bem posicionado logo abaixo de um selo bem cimentado. Se o piloto mostrar arenitos limpos e resistivos já entre 300 e 400 m, o poço pode ser completado em ~400 m.

## 3. Carste salobro em cima, Açu doce e despressurizado embaixo

### Jandaíra: vazão de sobra, água fora do padrão

Num raio de 2 km, os poços de 40–80 m têm **NE mediano de 15,3 m** (n = 24; 9,3–35,8 m) e **vazão mediana de 64 m³/h** (n = 26; 5–130 m³/h), com testes de 2008–2019 ([SIAGAS, pesquisa por área](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)). As capacidades específicas a 2–3 km variam de dezenas a centenas de m³/h/m. Mas a heterogeneidade é a de um carste: dois poços de 85–88 m a 4,5 km deram NE 14 m com 110 m³/h e NE 41 m com 12 m³/h ([SIAGAS 2300031063](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031063); [SIAGAS 2300031064](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031064)).

O problema é a qualidade. Num raio de 5 km, os poços com menos de 80 m (n = 31) têm CE mediana de 1.449 µS/cm e quartis de 1.397–1.730 µS/cm. Dez poços do núcleo da comunidade, amostrados em 14/08/1998, deram CE de **1.318–1.450 µS/cm** e resíduo seco de 857–942 mg/L ([SIAGAS 2300013142](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013142); [SIAGAS 2300012942](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012942)). O poço de 45 m da Prefeitura, no trecho oeste da comunidade, mediu 1.373 µS/cm e **892,45 mg/L** em 2009 ([SIAGAS 2300012937](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012937)). A única análise completa é a do poço Vila Cajazeiras, de 2008: **Cl 226,8 mg/L, dureza 515 mg/L** e resíduo seco 955,5 mg/L ([SIAGAS 2300021784](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300021784)). Os valores mais altos a até 1,5 km chegam a 1.922 e 2.670 µS/cm ([SIAGAS 2300013154](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013154)). **Não há nenhuma medida de CE posterior a 2009** num raio de 10 km.

Os VMP são de 500 mg/L para o STD, 300 mg/L para a dureza, 250 mg/L para o cloreto e 200 mg/L para o sódio ([MS, Guia da norma de qualidade da água, 2024](https://www.gov.br/saude/pt-br/centrais-de-conteudo/publicacoes/guias-e-manuais/2024/guia-para-implementacao-da-norma-de-qualidade-da-agua-para-consumo-humano.pdf)). Contra eles, a água rasa de Cajazeiras tem **quase o dobro do STD permitido e 1,7 vez a dureza**. O problema da comunidade é de qualidade, não de quantidade, e é o mesmo sistema Barreiras/Jandaíra de Cacimba Funda.

### Açu: confinado, ~100 m abaixo do carste e em queda

A carga do sistema raso é de **+5 a +7 m** nos poços da COGERH a 1,6–2,7 km E (2008) ([COGERH 2009, Tab. 4.1–4.2](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)). A do Açu foi medida nos poços Frutanor em 2018 e é de **≈ −73 m** no poço de 340 m (NE 116,79 m, terreno ~44 m) e **≈ −90 m** no de 485,5 m (NE 137,17 m, terreno ~47 m) (cálculo próprio; [SIAGAS 2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276); [SIAGAS 2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053)). Entre os dois sistemas há, portanto, um **gradiente vertical descendente de ~80–95 m**: qualquer falha de cimentação drena água salobra e dura para o poço.

As notas divergiam também no nível. A nota de poços aplicou a cota de 22 m e os NE do tabuleiro diretamente a Cajazeiras e chegou a carga de −95 a −115 m. A nota de demanda adotou NE ≥ 140 m. Em termos de carga, o correto é **NE ≈ 88–105 m em Cajazeiras em 2018** e **≈ 105–120 m em 2026**, mantido o declínio regional de ~2 m/ano. Com a cota de 22 m, os valores sobem cerca de 7 m. O valor de 140 m fica como envoltória conservadora para dimensionar a bomba.

O declínio histórico é coerente com o de Cacimba Funda. Em 1977, o 4JA-01 era **surgente**, com vazão livre de 28,7 m³/h ([SIAGAS 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007)). Com as cotas do SIAGAS, as cargas foram de −21 m em Angico II (1987), −48 m em Fronteira (1995), −81 m em Angico I (1995) e −73 a −90 m nos poços Frutanor (2018) ([SIAGAS 2600000483](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000483); [SIAGAS 2600000482](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000482)). São ~100 m de queda em 40 anos, medidos em poços diferentes.

A produtividade do Açu varia em uma ordem de grandeza:

| Poço | Capacidade específica (m³/h/m) | Transmissividade (Logan, cálculo próprio) |
|---|---|---|
| Frutanor 340 m | **0,80** | ~23 m²/d |
| Frutanor 485,5 m | **3,45** | ~100 m²/d |
| Vitamais, junto a Cacimba Funda | 3,2–3,9 | — |
| Fronteira (1995) | 2,68 | — |
| Angico II (1987) | 5,0 | — |
| Açu aflorante a W (Perereca, Meri Pobo) | **0,1–0,3** | — |

Fontes: [SIAGAS 2300031031](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031031); [SIAGAS 2300031969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031969); [SIAGAS 2300032070](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032070).

Para 15 m³/h, mesmo 0,3 m³/h/m daria um rebaixamento de ~50 m, que a câmara proposta absorve. **O risco de vazão é baixo para a demanda de Cajazeiras.** O risco relevante é o de qualidade.

### Qualidade esperada: doce se bem isolado, com quatro pontos de atenção

No setor W/SW, os poços do Açu dão água doce:

| Poço | Distância | CE (µS/cm) | Outros parâmetros |
|---|---|---|---|
| Serra Dantas, 154 m | 10,8 km W | **342** | pH 8,8; 32,6 °C |
| Fronteira | 7,6 km SW | 712 | pH 7 |
| Angico II | 9,8 km SSW | 608 | Cl 106; dureza 145 mg/L |
| Angico I | 10,2 km S | 558 | Cl 120,7; dureza 191 mg/L |
| Vila Nova | 18,2 km SSW | 560 | Cl 78; dureza 136 mg/L |

Fontes: [SIAGAS 2300022828](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022828); [SIAGAS 2600000484](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000484).

Em Fazenda Belém, o Açu é "bicarbonatada-cloretada – sódica", com Na de 131,8–205 mg/L e Cl de 45–154 mg/L ([Braga Jr. et al., 2017](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725)). Na Chapada do Apodi, o STD mediano é de 495 mg/L, o pH vai de 7,2 a 8,4 e "nenhum teor de ferro foi detectado" ([ANA, Vol. IV](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20IV%20-%20Hidrogeoquimica%20e%20Vulnerabilidade.pdf)). No Baixo Jaguaribe, o Açu tem "as menores concentrações de STD" e água "no geral adequada para potabilidade" ([Nascimento et al., RAS](https://aguassubterraneas.abas.org/asubterraneas/article/download/30035/19430)).

A expectativa para o Açu inferior bem isolado em Cajazeiras é de **CE ≈ 450–750 µS/cm, STD ≈ 300–550 mg/L, Cl 50–200 mg/L e dureza abaixo de 200 mg/L** (certeza média). Talvez a água seja até mais doce que em Cacimba Funda. Os pontos de atenção são quatro.

**Sódio e STD perto do VMP.** Em Fazenda Belém, o Na chega a 205 mg/L.

**Fe, Mn e H₂S no Açu superior.** O poço Lagoa do Mato, a 10,1 km NNW, tem filtros em 162–225 m e deu só 2 m³/h. A água mostrou pH 10,1, odor sulfídrico, Fe 3,16 mg/L, Mn 0,35 mg/L, Cl 394 mg/L e K 181 mg/L ([SIAGAS 2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273)). O pH alto com alcalinidade baixa, o K elevado, a cor e a turbidez num poço cimentado de 0 a 162 m sugerem contaminação por calda de cimento e desenvolvimento deficiente (interpretação própria). O Fe, o Mn e o H₂S, porém, indicam meio redutor possível nos arenitos calcíferos do Açu superior.

**Mistura com o carste**, cuja água tem CE de ≈ 1.400 µS/cm. O caso didático é o poço P02 da CAERN em Baraúna, com STD de 1.508 mg/L, desativado "por apresentar problemas de rompimento no revestimento" ([ANA, Vol. IV](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20IV%20-%20Hidrogeoquimica%20e%20Vulnerabilidade.pdf)).

**Temperatura de ≈ 36–42 °C** nos filtros a 250–450 m (cálculo próprio). Parte de 27–28 °C na superfície e do gradiente de 33,65 ± 6,90 °C/km do bloco oeste do Ceará ([SBGf, 11º CISBGf](https://sbgf.org.br/mysbgf/eventos/expanded_abstracts/11th_CISBGf/1899_evt_6year_2009.pdf)).

### Problemas conhecidos

| Problema | Evidência | Relevância em Cajazeiras |
|---|---|---|
| Declínio do Açu e fim do artesianismo | surgente em 1977; carga de −73 a −90 m em 2018; ~2 m/ano | define a câmara (~240 m) |
| Carste na perfuração | calcário fraturado a 45–104 m a 2–3 km; cavernas de 15–230 m ao sul | perda de circulação; risco de lama e cimento no poço de irrigação vizinho à L1 |
| Salinização por falha de cimentação | P02 da CAERN; gradiente descendente de ~80–95 m | principal risco de qualidade |
| Fe, Mn, H₂S e pH alto no Açu superior | Lagoa do Mato (1999) | filtrar só no Açu inferior |
| Interferência de irrigantes no Açu | Frutanor de 250 m³/h a 3,7 km; ~550 m³/h nominais somando Frutanor e Vitamais a 3,6–6,3 km | margem no NE; teste com observação |
| Água morna | 36–42 °C | materiais; refrigeração do motor |
| Óleo | campo a 11 km; contatos inclinados | baixo; parar acima do Açu-1 |
| Queda de bomba profunda | em Tibau, a bomba do poço da CAERN caiu a 380 m em 2020 e o abastecimento parou ([Rio Grande em Dia](https://www.riograndeemdia.com.br/2021/01/sonda-sera-utilizada-para-resgatar.html)) | cabo de segurança; câmara que permita pescaria |

## 4. Sessenta e sete poços rasos e nenhum profundo a menos de 3,6 km

A exportação do SIAGAS de 01/12/2026, centrada em Cajazeiras, devolveu 715 pontos ([SIAGAS, pesquisa por área](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)). As contagens por raio são estas:

| Raio | Pontos | Distribuição por profundidade | Observação |
|---|---|---|---|
| **2 km** | **67** (66 tubulares e 1 amazonas) | 9 com menos de 40 m; 52 de 40–80 m; 1 de 80 m; **nenhum entre 150 e 300 m e nenhum com 300 m ou mais** | 41 de irrigação; 32 "bombeando" |
| 5 km | 137 | 4 com 300 m ou mais | os quatro ficam a N, NNW e NE, a 3,6–4,9 km |
| 10 km | 259 | 11 com 300 m ou mais | — |
| 20 km | 602 | — | campo "Formação" vazio em 546 dos 602 |

O poço municipal será o **primeiro poço público profundo da comunidade**. O único poço público num raio de 5 km é o da Prefeitura: 45 m, CE 1.373 µS/cm ([SIAGAS 2300012937](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012937)).

| Código SIAGAS | Local / proprietário | Dist. / rumo | Prof. (m) | NE / ND (m) | Q (m³/h) | Q esp. (m³/h/m) | Teste | Observação |
|---|---|---|---|---|---|---|---|---|
| [2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053) | Sítio Cajazeiras / Frutanor | 3,65 km N | 485,5 | 137,17 / 209,73 | 250 | 3,45 | 04/10/2018 | sem perfil; outorga 5971520/2018 |
| [2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799) | ARA/CE/014 (particular) | 4,33 km NNW | 466 | — | — | — | "não instalado" em 1998 | situação atual desconhecida |
| [2300012805](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012805) | COPAN / Grupo J. Macedo | 4,33 km NE | 560 | — | 14 | — | "fechado" em 1998 | sem perfil |
| [2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276) | DT Mata Fresca / Frutanor | 4,94 km NNW | 340 | 116,79 / 180,30 | 50,8 | **0,80** | 20/09/2018 | outorga 5971792/2018 |
| [2300031031](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031031) | Cacimba Funda / Vitamais | 5,18 km ENE | 500 | 83,44 / 122,15 | 125 | 3,23 | 14/11/2019 | sem perfil |
| [2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007) | 4JA-01-CE (CPRM) | 6,01 km WSW | 380 | surgente / 16,95 | 100 | 5,9 | 1977 | **perfil completo** |
| [2600000485](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000485) | São Romão I, 9MO-MO (Petrobras) | 7,50 km ESE | 711 | — | — | — | 1981 | perfil a pedir ao BDEP |
| [2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479) | Fronteira / MAISA | 7,64 km SW | 378 | 74 / 191 | 313 | 2,68 | 1995 | cimentação de 0 a 230 m; CE 712 |
| [2300031056](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031056) | Faz. Palmares / Brazil Melon | 9,51 km ENE | 642 | 107,63 / 135,85 | 250 | 8,86 | 2018 | — |
| [2600000483](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000483) | Angico II / MAISA | 9,83 km SSW | 568,5 | 51,1 / 87,12 | 180 | 5,0 | 1987 | aço 13⅜" e cimentação de 0 a 302 m; filtro 387–545 m |
| [2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273) | Lagoa do Mato / Petrobras | 10,11 km NNW | 233 | 116 / 140 | 2 | 0,083 | 1999 | Açu superior; Fe e H₂S |
| [2600000482](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000482) | Angico I / MAISA | 10,21 km S | 622 | 107 / 136 | 89 | 3,07 | 1995 | cimentação de 0 a 404 m; CE 558 |

Três leituras saem do inventário.

**Os vizinhos profundos estão no tabuleiro, a norte e a leste.** Somadas, as vazões de teste da Frutanor e da Vitamais chegam a **~550 m³/h** a 3,6–6,3 km (cálculo próprio). As vazões reais de operação são desconhecidas. Para dar ordem de grandeza, fez-se um cálculo próprio pela solução de Theis. Usou-se T ≈ 100 m²/d e S entre 10⁻⁴ e 10⁻³, porque não há valor regional publicado. Nessas condições, o poço Frutanor de 250 m³/h, operado continuamente por um ano, rebaixaria **~9–20 m** em Cajazeiras. O poço da Prefeitura, de 15 m³/h, rebaixaria ~1 m ou menos na Frutanor. Cajazeiras sofre o cone, mas não o agrava.

**Os poços produtivos com água doce seguem o mesmo padrão construtivo.** Fronteira, Angico I e II e Vila Nova têm aço de 13⅜"–16" e **cimentação contínua da superfície até 230–404 m**. Abaixo disso vêm os filtros de 6"–9⅝" e o pré-filtro até o fundo ([SIAGAS 2600000484](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000484)). O 4JA-01, de 1977, **não serve de modelo**. Tem pré-filtro de 6 a 119 m, em frente ao calcário, e cimentação só de 119 a 219 m ([SIAGAS 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007)).

**O cadastro tem falhas que pesam.** O ARA/CE/014 é de pessoa física e não tem teste nem química; nada indica que seja poço comunitário. O código ARA/CE/006 do poço da Prefeitura reaparece no sufixo de um poço amazonas de irrigação. O poço 2300031038 e o 2300030998 têm perfis e testes idênticos. E todos os profundos a menos de 7 km estão sem química.

O cadastro da COGERH confirma que, num raio de 12 km, todos os poços nivelados são rasos (≤ 101 m) e representam o sistema Jandaíra. O plano só traça fluxo para esse sistema, predominante para N-NE ([COGERH 2009](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)).

## 5. Alvo: o Açu inferior a ~460 m, para 15 m³/h

**O aquífero-alvo é o Açu confinado, nos arenitos limpos do Açu-3/Açu-2, abaixo do selo pelítico cimentado.** O Jandaíra não serve: daria água com STD e dureza acima do VMP, o que hoje já acontece. O Açu superior heterolítico também não: rende pouco e traz o risco de Fe, Mn e H₂S de Lagoa do Mato. O memorial deve registrar essa comparação.

### Demanda: ~15 m³/h, quatro a sete vezes menos que em Cacimba Funda

A população da comunidade não está fechada. A SDA fala em "mais de 400 famílias" ([SDA, 27/03/2023](https://www.sda.ce.gov.br/2023/03/27/o-sitio-que-eu-vendi-para-me-manter-o-projeto-sao-jose-me-ajudou-a-comprar-de-volta-comemora-agricultor-beneficiario-da-iniciativa-do-governo-do-ceara/); trecho de busca). Um caderno da ALECE traz para Cajazeiras um par "376 | 345", de rótulo ilegível ([ALECE, Caderno do Baixo Jaguaribe](https://www.al.ce.gov.br/download-file/270480); trecho de busca). A delimitação por imagem (seção 9) contou **≈ 400–520 edificações**, o que confirma a ordem de grandeza das "400 famílias".

O cálculo usa o padrão estadual de SAA rural: 100 L/hab.dia, 25% de perdas, 16 h/dia de bombeamento e horizonte de 20 anos ([Secretaria das Cidades, Padrão SAA rural](https://www.cidades.ce.gov.br/wp-content/uploads/sites/12/2020/09/PADRAO-DE-PROJETOS-E-OBRAS-RURAIS-SAA-VERSAO-01.pdf); trecho de busca). Usa também 2,9 moradores por domicílio ([IBGE Cidades](https://www.ibge.gov.br/cidades-e-estados/ce/aracati.html)), K1 = 1,2 e crescimento de 0,69–1,0% a.a. (cálculo próprio):

| Cenário | População hoje | População em 20 anos | Dia de maior consumo em 20 anos (m³/d) | Vazão em 16 h (m³/h) |
|---|---|---|---|---|
| A – "376" como pessoas | 376 | 431–459 | 69–73 | 4,3–4,6 |
| B – 376 famílias × 2,9 | 1.090 | 1.251–1.330 | 200–213 | 12,5–13,3 |
| **C – 400 famílias × 2,9 (base)** | **1.160** | **1.331–1.415** | **213–227** | **13,3–14,2** |
| D – 400 famílias × 4 (padrão estadual) | 1.600 | 1.836–1.952 | 294–312 | 18,4–19,5 |

A **vazão de projeto recomendada é de 15 m³/h (4,2 L/s) em 16 h/dia, ou ~240 m³/d**. Ela cobre os cenários B e C e quase todo o D. A bomba deve ser selecionada para 15–20 m³/h. Qualquer cenário passa dos 2.000 L/h da dispensa de outorga ([Decreto 33.559/2020, art. 7º, II](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)).

O mesmo raciocínio afeta o estudo anterior. Mesmo o sistema regional que somasse Cajazeiras, Cacimba Funda e Mata Fresca pediria **~30–50 m³/h** (estimativa proporcional grosseira). Isso está abaixo dos 60–100 m³/h fixados para Cacimba Funda, que foram fixados sem dado de demanda. **Convém revisar a vazão de projeto de Cacimba Funda** à luz desse número.

### Isolado, regional ou Água Doce: a escolha que fixa os diâmetros

| Opção | Configuração | Atende | A favor | Contra |
|---|---|---|---|---|
| 1. Poço isolado em Cajazeiras | ~460 m; câmara de 10¾"; bomba de 6" | 15 m³/h, expansível a ~30–40 m³/h com bomba de 8" | autonomia; sem adutora; vira o segundo polo de um sistema regional | custo de poço profundo para pouca água |
| 2. Regional com um só poço em Cacimba Funda | poço de ~500 m em Cacimba Funda + adutora de ~4,2 km (L1 a Cacimba Funda, em linha reta) | 30–50 m³/h | um só poço profundo; demanda maior junto ao poço; Vitamais com 3,2–3,9 m³/h/m a 1,8 km | ponto único de falha; adutora; a isenção da taxa de uso cai |
| 3. Regional com dois poços interligados | Cacimba Funda + Cajazeiras | 30–50 m³/h com reserva | redundância contra queda de bomba | dois poços profundos |
| 4. Programa Água Doce | osmose inversa num poço raso existente + chafariz | ≥ 10 L/pessoa.dia de água de beber (~12–16 m³/d) | rápido e barato; usa poço existente | não resolve a água encanada; rejeito; manutenção de membranas |

**A escolha entre sistema isolado e regional não é geológica.** O que decide é o custo de ~4–5 km de adutora contra o de um segundo poço de ~460 m, e o valor da redundância. Essa escolha precisa ser feita **antes do projeto básico**, porque define o diâmetro da câmara: 10¾" aceita bomba de 8" até ~40–50 m³/h; 13⅜" acomoda os 60–100 m³/h de Cacimba Funda.

Recomenda-se projetar Cajazeiras como **poço autônomo de 15 m³/h com câmara de 10¾"** e testá-lo até ~30–40 m³/h. É a escolha sem arrependimento. Atende a comunidade. Serve de segundo polo e de reserva se Cacimba Funda for ligada por adutora. E custa pouco a mais que uma câmara de 8⅝". A outorga de uso pode ser pedida pela vazão nominal do teste ([Decreto 33.559/2020, art. 21](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)). Como a taxa é fixa por poço (90 UFIRCE), outorgar acima da demanda não custa mais na taxa.

O **Programa Água Doce** é ponte, não substituto. O sistema tem poço, dessalinizador de osmose inversa, chafariz com água clorada e "reservatório e tanque de contenção para o concentrado" ([MIDR, Programa Água Doce](https://www.gov.br/mdr/pt-br/assuntos/seguranca-hidrica/programa-agua-doce/sistemas-de-dessalinizacao/sistema-de-dessanilizacao)). O pedido passa pela SRH/CE ([SRH/CE, Água Doce](https://www.srh.ce.gov.br/agua-doce-saiba-como-solicitar-o-programa-para-sua-comunidade/); trecho de busca).

A água rasa de Cajazeiras, com ~900–950 mg/L, é fácil de dessalinizar, embora a dureza de 515 mg/L limite a recuperação por incrustação. O tamanho do tanque de evaporação depende do uso (cálculo próprio, com evaporação de 8,71 mm/dia medida pela Embrapa ([Embrapa, rejeitos da dessalinização](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/132898/1/AproveitamentodosRejeitosdaDessalinizacao.pdf))):

| Uso | Permeado (m³/d) | Recuperação | Concentrado (m³/d) | Tanque de evaporação |
|---|---|---|---|---|
| Só água de beber | 12–16 | 50% | 12–16 | ~0,15 ha |
| Só água de beber | 12–16 | 18,5% (caso Embrapa) | ~55–70 | ~0,6–0,8 ha |
| Abastecimento pleno | 150–250 | 50–75% | 50–250 | 0,6–2,9 ha (inviável) |

O papel do Água Doce é, portanto, garantir água potável para beber durante os 12–24 meses de estudo, licenciamento e financiamento do poço profundo. Depois, serve de reserva se o Açu decepcionar em qualidade.

### Níveis, câmara e bomba

| Etapa | Valor | Base |
|---|---|---|
| Carga do Açu em 2018 | −73 a −90 m | poços Frutanor, em cota |
| NE em 2026 (adotado) | **105–125 m**; envoltória de 140 m | cota de 14,5 m; ~2 m/ano; interferência |
| Rebaixamento a 15 m³/h | 6–25 m (até ~50 m com 0,3 m³/h/m) | Q esp. de 0,8–3,45 m³/h/m, com perdas no poço |
| ND em 2046 | **~150–190 m** (envoltória ~205 m) | +~40 m de declínio em 20 anos |
| Crivo da bomba | **~200 m**, com folga para descer a 220–230 m | ND + submergência ≥ 15 m |
| Câmara de bombeamento (aço 10¾") | **até ≥ 240 m**; coincide com o revestimento intermediário, cuja sapata fica a ~290–300 m | — |
| Altura manométrica | 200–250 m | ND + reservatório elevado + perdas |
| Potência | **13,6–17,0 kW (19–23 cv)** a 15 m³/h; 18–23 kW a 20 m³/h | rendimento de 60% |
| Energia | ~80–90 MWh/ano nas condições de 2046 | 16 h/dia |

Todos os valores são cálculo próprio.

Em Cacimba Funda, a projeção era de 90–100 kW. Em Cajazeiras, a carga de ~15–17 kW provavelmente dispensa a média tensão com subestação própria, que só se impõe acima de ~75 kW (inferência a confirmar com a Enel CE ([Enel CE, norma de fornecimento](https://www.eneldistribuicao.com.br/ce/documentos/CNC-OMBR-MAT-18-0125-EDCE.pdf); trecho de busca)). Ainda assim exige **rede trifásica**, que não foi confirmada no local.

Hoje o ND fica 40 m acima do de 2046. Por isso, um inversor de frequência permite operar desde já a bomba dimensionada para o fim do horizonte. A vazão menor não encurta a câmara: só estreita o tubo.

### Riscos e mitigação

| Risco | Evidência | Mitigação |
|---|---|---|
| Arenitos mais fundos que o previsto | cenário profundo: selo até 340–380 m | furo-piloto até 500 m (extensível a 520 m); contingência de +60 m |
| Arenitos mais rasos | 4JA-01: arenitos a 244 m | preço unitário por metro; completar em ~350–400 m |
| Perda de circulação e cavernas | calcário fraturado a 45–104 m; cavernas a 15–230 m ao sul | condutor até calcário são; lama com LCM ou ar/espuma; cimentação em estágios |
| Lama e cimento invadirem o poço de irrigação vizinho da L1 (79 m) | carste conectado | acordo prévio com o proprietário; monitorar turbidez e nível nesse poço |
| Salinização por mistura | gradiente descendente de ~80–95 m; P02 da CAERN | cimentação contínua até a base do selo, verificada por perfil de temperatura ou CBL |
| Fe, Mn, H₂S; Na e STD no limite | Lagoa do Mato; Na de Fazenda Belém | filtros só no Açu inferior; desenvolver até estabilizar turbidez e pH; análise completa; espaço para aeração e filtração |
| NE em queda e interferência | ~2 m/ano; Frutanor rebaixando ~9–20 m (Theis) | câmara até ≥ 240 m; datalogger; teste com poço de observação |
| Água a 36–42 °C | gradiente geotérmico | aço e inox; motor especificado para água morna; camisa de refrigeração |
| Óleo | campo a 11 km | parar acima do Açu-1; fluorescência UV na calha |
| Queda da bomba | Tibau, 2020 | cabo de segurança; folga de pescaria na câmara de 10¾" |

### O que muda em relação a Cacimba Funda

| Item | Cacimba Funda | Cajazeiras |
|---|---|---|
| Cota | ~15 m | ~14,5 m (fundo de vale) |
| Posição estrutural | sobre o prolongamento de Juremal | 2,3–4,3 km a W de Juremal; transição para o domínio delgado |
| Base da Jandaíra | 100–250 m | 100–160 m |
| Embasamento | ~500–650 m | 380–520 m (~470) |
| Profundidade de orçamento / furo-piloto | 500 m / 550–600 m | **460 m / 500 m** |
| Vizinho profundo mais próximo | Vitamais, 500 m, a 1,8 km | Frutanor, 485,5 m, a 3,65 km |
| NE de projeto | 95–130 m | 105–125 m (envoltória de 140 m) |
| Vazão de projeto | 60–100 m³/h (sem dado de demanda) | **15 m³/h** (demanda calculada) |
| Câmara / produção | 13⅜" / liner de 6⅝" em furo de 12¼" | **10¾" / liner de 5–5½" em furo de 9⅞"** |
| Bomba / potência | 8" / 90–100 kW | **6" / 14–17 kW** |
| Distância ao campo FZB | "5–15 km" → **12,4 km** (corrigido) | **11,0 km** |
| Isenção da taxa de uso | possível | improvável (> 1.000 hab.) |
| Cavidades | sem registro | "Grutas das Cajazeiras" a localizar |
| Terreno | junto a poços da SOHIDRA e do Sisar | particular ou institucional; assentamento vizinho |

## 6. Projeto construtivo: a mesma blindagem, com diâmetros menores

### O que as normas exigem e o que falta conferir

A ABNT NBR 12212 (projeto) está na edição de 09/2017 ([Target, NBR 12212:2017](https://normas.com.br/visualizar/genius-faq/5381/conforme-nbr12212-de-09-2017-projeto-de-poco-tubular-para-captacao-de-agua-subterranea-procedimento)). A NBR 12244 trata da construção; a edição vigente não foi confirmada ([Target, NBR 12244](https://www.normas.com.br/visualizar/abnt-nbr-nm/6214/nbr12244-poco-tubular-construcao-de-poco-tubular-para-captacao-de-agua-subterranea)). **Nenhuma das duas foi lida em texto integral.** Os parâmetros abaixo vêm de fontes secundárias convergentes e devem ser conferidos na norma antes de entrar no memorial:

| Tema | Parâmetro | Fonte |
|---|---|---|
| Teste de produção | ≥ 24 h de bombeamento contínuo em rocha sedimentar | [CPRM, Testes de Bombeamento](https://rigeo.cprm.gov.br/bitstream/doc/16635/1/Testes_Bombeamento_Pocos_Tubulares.pdf) |
| Teste escalonado | 24–48 h; etapas de 3–7 h | [ANA, 2019](https://progestao.ana.gov.br/destaque-superior/eventos/oficinas-de-intercambio-1/outorga/sao-luis-2019/pocos-para-captacao-das-aguas-subterraneas_ana_-fabricio-cardoso.pdf) |
| Pré-filtro | colocação paulatina, em anel contínuo | [ORSE ES00266](https://orse.cehop.se.gov.br/esp/ES00266.pdf) |
| Cimentação | 48 h sem serviço depois de cimentar | [ORSE ES00266](https://orse.cehop.se.gov.br/esp/ES00266.pdf) |
| Anular de cimentação | **≥ 50 mm** | [ORSE ES00264](https://orse.cehop.se.gov.br/esp/ES00264.pdf) |
| Pré-filtro e alinhamento | granulometria pelas curvas das amostras; gabarito de 12 m | [ORSE ES00264](https://orse.cehop.se.gov.br/esp/ES00264.pdf) |

Ficam por conferir a profundidade mínima da cimentação sanitária, a verticalidade, o teor de areia, a dose de cloro e o conteúdo do relatório final.

### Perfil construtivo conceitual para Cajazeiras

O perfil segue a mesma lógica de Cacimba Funda: **isolar e verificar antes de perfurar o aquífero.** Muda o calibre. A tabela é síntese própria, ancorada nos análogos regionais e na prática geral; não é exigência normativa verificada. Os diâmetros comerciais e o *drift* dos tubos devem ser conferidos com fabricantes.

| Fase | Intervalo | Perfuração | Revestimento | Anular | Função |
|---|---|---|---|---|---|
| 1. Condutor | 0 a ~25–30 m (até calcário são; os vizinhos têm calcário decomposto até 15–28 m) | 24" | aço 18⅝" | cimentado até a superfície | conter a cobertura e o topo ruiniforme do carste |
| 2. Intermediária (isolamento + câmara) | 0 até a base do selo: **orçar 300 m** (cenário raso 240–260; profundo 340–380); **nunca acima de 240 m** | 16" (lama com LCM ou ar/espuma no carste, 45–150 m) | **aço 10¾"** (API 5L/5CT ou ASTM A53; peso compatível com broca de 9⅞") | **cimentação contínua da sapata à superfície** (~67 mm de anular), de baixo para cima pela sapata ou por tremonha; centralizadores; estágios ou cesta nas zonas de perda; verificação por temperatura ou CBL | isolar o Jandaíra e o Açu superior; alojar bomba de 6" (ou de 8" no cenário regional) |
| 3. Furo-piloto | sapata até **500 m** | 8½", lama bentonítica ou polimérica | — | — | perfilagem e amostragem; definir fundo e filtros |
| 4. Produção | sapata até a profundidade final (**orçar 460 m**) | alargamento em 9⅞" | liner de **5–5½"**: aço liso + **filtros inox wire-wrap** (40–60 m em 2–4 seções), decantação de 6–12 m, topo sobreposto 15–20 m dentro do 10¾", com selo | pré-filtro calibrado até 10–20 m acima do filtro superior; selo de areia fina ou bentonita | captar o Açu inferior; segunda barreira contra o Açu superior |

O conjunto 5–5½" em furo de 9⅞" deixa ~55 mm de pré-filtro por lado, abaixo dos ~75 mm da regra geral de Driscoll. Há precedente local com anular menor: o 4JA-01 usou filtros de 5½" (ranhura 0,75 mm) em furo de 8½" e testou 100 m³/h ([SIAGAS 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007)). Se a fiscalização quiser mais anular ou o projeto adotar a opção regional, há duas saídas. A primeira é alargar sob a sapata com alargador (*underreamer*) para ~12" e descer liner de 6⅝". A segunda é voltar ao conjunto de Cacimba Funda: intermediária 17½"/13⅜", produção 12¼"/6⅝" e bomba de 8".

A velocidade axial no liner de 5½" fica em ~0,3 m/s a 15 m³/h e em ~0,9 m/s a 40 m³/h, ambas aceitáveis (cálculo próprio).

A prática regional mais comum é outra: uma coluna telescópica única, descida depois de perfurar até o fundo. Fronteira, por exemplo, tem 16" até 247 m, redução e 8⅝" com filtros abaixo, cimentação de 0 a 230 m e pré-filtro até o fundo ([SIAGAS 2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479)). Essa solução é aceitável e mais barata em manobras. O defeito é que só se verifica a cimentação depois de perfurar o aquífero, com o carste ainda aberto. Pelo valor da integridade do selo em Cajazeiras, prefere-se a solução em duas etapas.

### Materiais, pré-filtro e cimentação

O PVC geomecânico reforçado tem limite de fabricante de **300 m** ([AECweb/GeoTigre](https://www.aecweb.com.br/produto/geotigre/25336)), e seu uso fundo é minoria na prática ([ABAS, art. 22255](https://aguassubterraneas.abas.org/asubterraneas/article/download/22255/14600/80308)). Com o liner entre ~285 e 460 m e água a 36–42 °C, o poço deve usar **aço nos trechos lisos e inox AISI 304/316L nos filtros**. As transições aço/inox pedem isolamento dielétrico, e o índice de Langelier deve ser calculado com a análise do piloto.

O pré-filtro e a ranhura saem das curvas granulométricas da calha. Pela prática geral, ainda não verificada na norma: D30 do pré-filtro de 4 a 6 vezes o da formação, Cu ≤ 2,5 e ranhura que retenha ~90% do pré-filtro. As referências regionais são a ranhura de 0,75 mm do 4JA-01 e de Fronteira e a areia de 1–2 mm do MSA-02.

Centralizadores vão nas extremidades de cada seção filtrante e a cada ~12–18 m na coluna lisa (prática de mercado). Sem eles não se garantem os 50 mm de cimento.

A cimentação é o item que decide a qualidade da água. Deve ir **até a base do selo, e não só até a base do Jandaíra**, porque o Açu superior heterolítico é a fonte provável de Fe, Mn e H₂S. É o que fizeram os poços que dão água doce: Fronteira até 230 m, Angico II até 302 m e Angico I até 404 m.

### Perfilagem, desenvolvimento, testes e acabamento

**Perfilagem.** O furo-piloto deve ser perfilado com raios gama, resistividade curta e longa (ou indução), SP, cáliper e temperatura ([Bento, UFAM](https://tede.ufam.edu.br/bitstream/tede/3256/1/Disserta%c3%a7%c3%a3o%20-%20Fab%c3%adola%20Tavares%20Bento.pdf)). Na resistividade, a água salgada aparece como condutora ([USP, perfilagem](https://edisciplinas.usp.br/pluginfile.php/5222684/mod_resource/content/1/AulaPerfilagem-Renato-USP-2018.pdf)).

**Calha.** Amostrar a cada 2 m e em cada mudança litológica, com **fluorescência UV**.

**Filtros.** Filtrar só intervalos de gama baixo e resistividade alta, a 1–2 m dos contatos com argila. Qualquer indício de hidrocarboneto define o fundo do poço.

**Verificação da cimentação.** Depois de cimentar, correr perfil de temperatura ou CBL para documentar o topo e a continuidade do cimento.

**Desenvolvimento.** Desenvolver até a água sair limpa e o **pH e a turbidez estabilizarem**. É a lição de Lagoa do Mato.

**Testes.** Recomenda-se teste escalonado em 4 etapas de 3–4 h (por exemplo, 10, 20, 30 e 40 m³/h) e teste contínuo de 48 h a ~25–30 m³/h, para que a outorga cubra crescimento. A recuperação deve durar 24 h ou ir até 90% do rebaixamento. Durante o teste, medir CE e temperatura.

**Observação do carste.** O poço de irrigação de 40 m a 79 m da L1 ([SIAGAS 2300030969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030969)) pode servir de observador. Se não reagir ao bombeamento do Açu, o isolamento está demonstrado. Se o proprietário autorizar, medir também o nível num poço Frutanor profundo, o que permitiria obter o coeficiente de armazenamento que falta à região.

**Refrigeração do motor.** A vazão pequena numa câmara larga cria um problema de projeto. A 15 m³/h, a velocidade da água junto a um motor de 6" num tubo de 10¾" fica em ~0,12 m/s (cálculo próprio). Isso está abaixo dos ~0,15 m/s que os fabricantes costumam exigir, valor não verificado nesta pesquisa, e a água está a 36–42 °C. Especificar **camisa de refrigeração** e motor para água morna.

**Desinfecção.** A prática usual de ~50 mg/L de cloro livre por 12–24 h não foi verificada na norma.

**Acabamento.** Laje sanitária, tampa, tubo-guia, hidrômetro, torneira de amostragem, datalogger de nível e cabo de segurança. Atendem a obrigação de "custear, instalar e operar estações e equipamentos hidrométricos" ([Decreto 33.559/2020, art. 33, VI](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)).

## 7. Caminho legal: o de Cacimba Funda, com quatro ajustes

### As etapas não mudam

O regulamento de outorga é o **Decreto nº 33.559/2020**. A construção de poços exige **outorga de obra** (art. 12, I), sem limiar de vazão. O uso exige **outorga de uso**, válida por 10 a 35 anos (art. 5º), com o abastecimento humano em 1ª prioridade (art. 10, I) ([Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)). Fora dos sistemas estratégicos cabe rito sumário (arts. 19, §4º, e 26, §2º, VI). A Portaria 282/SRH/2024, citada na FAQ da COGERH, não foi lida ([COGERH, FAQ Outorga Online](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)).

As taxas são as da **Resolução CONERH 08/2017**: 53 UFIRCE pela obra e 90 UFIRCE pelo uso em abastecimento humano por poço ([CONERH 08/2017](https://portal.cogerh.com.br/wp-content/uploads/2023/08/resolucao-n-082017.pdf)). Com a UFIRCE de 2026 a R$ 6,29872 ([COGERH, UFIRCE 2026](https://portal.cogerh.com.br/wp-content/uploads/2026/01/NOVO%20VALOR%20DA%20UFIRCE_2026.pdf)), são **R$ 333,83 + R$ 566,88**.

O poço não é licenciado sozinho: licencia-se o sistema de abastecimento (SAA), código 27.03 da **COEMA 07/2019** ([COEMA 07/2019](https://www.semace.ce.gov.br/wp-content/uploads/sites/46/2019/09/Resolu%C3%A7%C3%A3o-Coema-07-de-2019.pdf)). Para saneamento rural, a **COEMA 12/2022** prevê licença por adesão e compromisso ([LegisWeb, COEMA 12/2022](https://www.legisweb.com.br/legislacao/?id=436819)).

A perfuradora precisa de responsável técnico geólogo ou engenheiro de minas. O art. 14 da Resolução CONFEA 218/1973 dá ao engenheiro de minas atribuição em captação de água subterrânea ([CREA-MT](https://www.crea-mt.org.br/portal/perfuracao-de-poco-tubular-profundo-quem-pode/)).

A contratação segue a Lei 14.133/2021: estudo técnico preliminar (art. 18), projeto básico (art. 6º, XXV) e SINAPI obrigatório se houver recurso federal (art. 23, §2º) ([Lei 14.133/2021](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14133.htm)). A composição SEINFRA C4764, para poço de 100 m em PVC, não serve para um poço de 460 m ([SEINFRA-CE C4764](https://sin.seinfra.ce.gov.br/site-seinfra/siproce/onerada/html/C4764.html?a=1698149950449)).

Para fornecer água, a Prefeitura precisa da autorização da vigilância sanitária e do cadastro no SISAGUA ([Portaria GM/MS 888/2021](https://vigilanciasanitaria.prefeitura.rio/wp-content/uploads/sites/84/2023/05/Portaria-GM-MS-no-888_2021-Qualidade-agua-para-consumo-humano.pdf)).

| Etapa | Órgão | Base | Custo 2026 |
|---|---|---|---|
| 1. Estudo técnico preliminar, estudo hidrogeológico, projeto básico e orçamento | Prefeitura e projetista (ART) | Lei 14.133, arts. 6º, 18 e 23 | ART |
| 2. Consulta sobre sistema estratégico, rito e área vedada | COGERH | Decreto 33.559, arts. 8º, 15, 19 e 20 | — |
| 3. Outorga de obra | SRH/COGERH (Outorga Online) | art. 12, I | 53 UFIRCE = R$ 333,83 |
| 4. Licença do SAA (cód. 27.03; adesão se rural) | IQUAMA, se habilitado; senão SEMACE | COEMA 07/2019 e 12/2022 | não apurado |
| 5. Licitação da perfuradora | Prefeitura | Lei 14.133; DN CONFEA 59/1997 | — |
| 6. Perfuração, testes e relatório final | perfuradora (ART por poço) | NBR 12212/12244; projeto | orçamento |
| 7. Outorga de uso | SRH/COGERH | arts. 5º, 21 e 26 | 90 UFIRCE = R$ 566,88 |
| 8. Hidrometria e tubo-guia | Prefeitura | arts. 20 e 33, VI | — |
| 9. Autorização sanitária e SISAGUA | Secretaria Municipal de Saúde | Portaria 888/2021 | — |

### O que muda em Cajazeiras

**(a) A isenção da taxa de uso provavelmente não se aplica.** A CONERH 08/2017 isenta comunidades rurais com menos de 1.000 habitantes ([CONERH 08/2017](https://portal.cogerh.com.br/wp-content/uploads/2023/08/resolucao-n-082017.pdf)). As "400 famílias" e as 400–520 edificações apontam para ~1.100–1.600 pessoas. Convém orçar a taxa e pedir a isenção só se os setores censitários de 2022 ou o cadastro e-SUS da UBS mostrarem menos de 1.000 pessoas no núcleo atendido. Num sistema regional, a isenção cai de vez.

**(b) O licenciamento municipal ganhou norma nova.** Segundo trechos de busca não lidos na íntegra, o **Decreto Estadual nº 37.387/2026** regulamenta a Lei 19.240/2025. Ele exige sistema de gestão ambiental, sistema informatizado e "no mínimo 3 (três) servidores públicos efetivos" ([LegisWeb, Decreto 37.387/2026](https://www.legisweb.com.br/legislacao/?id=496644); [Demarest](https://www.demarest.com.br/estado-do-ceara-regulamenta-o-licenciamento-ambiental-municipal/)). A data do decreto aparece como 03/06/2026 numa fonte e como publicação em 08/06/2026 na outra; é preciso conferir no DOE. A página da SEMACE lista Aracati como município licenciador desde 2019, mas parece desatualizada ([SEMACE](https://www.semace.ce.gov.br/licenciamento-ambiental/municipios-com-orgao-licenciador/)). O IQUAMA continua publicando licenças em 2026 ([IQUAMA](https://iquama.aracati.ce.gov.br/publicacaoambiental)). Em 2025, o MPCE fez operação contra fraudes em licenciamentos de Aracati ([MPCE](https://mpce.mp.br/operacoes-do-mp-em-aracati-miram-servidores-publicos-municipais-suspeitos-de-fraudar-licenciamentos-ambientais-e-licitacoes/)). A recomendação continua sendo pedir à SEMACE uma **certidão sobre a habilitação de Aracati** e protocolar onde ela indicar.

**(c) Cavidades naturais entram na pauta.** Uma reportagem local descreve "Grutas das Cajazeiras" em Aracati, com estalactites e morcegos, sem coordenadas ([Sinal News](https://sinalnews.com.br/na-rota-do-turismo-expedicao-pelo-interior-do-ceara-revela-as-belezas-ocultas-das-grutas-das-cajazeiras/)). Pode ser um homônimo. Se houver cavidade a menos de 250 m da obra, da praça ou da adutora, entra a área de influência provisória da **CONAMA 347/2004** ([LegisWeb, CONAMA 347/2004](https://www.legisweb.com.br/legislacao/?id=100790)). O CANIE só é consultado com login no SICAE ([ICMBio, CANIE](https://www.gov.br/icmbio/pt-br/assuntos/centros-de-pesquisa/cavernas/cadastro-nacional-de-informacoes-espeleologicas/canie)).

**(d) Terreno e vegetação.** A L1 fica provavelmente em terreno particular, o que pede doação, desapropriação ou servidão. A L2 está num conjunto institucional. A L3 exige supressão de caatinga, a autorizar no licenciamento. O Assentamento Campos Verdes fica junto à comunidade ([Prefeitura de Aracati](https://aracati.ce.gov.br/informa/121/assentamento-campo-verde-recebe-52-kits-de-fog-es-); trecho de busca). Qualquer obra em área de assentamento pede anuência do órgão fundiário e da associação.

**Duas pendências do estudo anterior se resolvem ou se mantêm.** A ANP deixa de ser pendência: o ponto está fora do campo, a 11 km, e nada indica interface com o operador além da consulta de boa prática sobre a unidade de descarte. A divisa CE/RN, a ~2,6–3,7 km, mantém a boa prática de inventariar poços dos dois lados e declarar a captação no Açu confinado. A outorga é estadual, porque as águas subterrâneas são bens dos Estados ([Constituição Federal, art. 26, I](https://www.planalto.gov.br/ccivil_03/constituicao/constituicao.htm)).

## 8. Lacunas e investigações: os perfis da Frutanor valem mais que a geofísica

### Onde as notas divergiam e o que prevaleceu

| Tema | Versões em conflito | O que prevalece | Incerteza que resta |
|---|---|---|---|
| Cota do terreno | 14,5 m (modelo de terreno calibrado) × ~22 m (interpolação de poços da COGERH) | **14,5 m** (14–16 m): o modelo foi calibrado nos mesmos poços e marca o fundo de vale | NE raso de 15–16 m sugere carga ≈ 0; nivelamento GNSS |
| Coluna e profundidade | Jandaíra até 100–150 m, poço de 420–480 m × Jandaíra até 100–180 m, poço de 480–520 m | **Jandaíra até 100–160 m; selo até 250–340 m; embasamento a 380–520 m; poço de 460 m; furo-piloto de 500 m**, com profundidades convertidas em cota | ±50–75 m |
| NE do Açu em Cajazeiras | 87–105 m (2018) × carga de −95/−115 m × NE ≥ 140 m | **105–125 m em 2026**; 140 m como envoltória | NE atual não medido |
| Campo de Fazenda Belém | Cacimba Funda "a 5–15 km"; Cajazeiras "provavelmente fora" | **fora: 11,0 km (Cajazeiras) e 12,4 km (Cacimba Funda)**, polígono oficial de 2024 | revisão posterior do polígono |
| Unidade aflorante | Cacimba Funda: mapa não consultado | **NQc** nos dois pontos | shapefile GeoSGB |
| Falha de Tiradentes em relação a Cacimba Funda | 2–3 km a SE do ponto | 0,5–2,7 km a SE; Cacimba Funda sobre o prolongamento de Juremal | traço não verificado |
| Divisa CE/RN | 2,6 km (IBGE 2005) × 3,7 km (CPRM 2003) | < ~2,7 km (poço do RN a 2,72 km SSE) | malha vigente do IBGE |
| Vazão de projeto | Cacimba Funda: 60–100 m³/h | Cajazeiras: **15 m³/h**; regional: 30–50 m³/h | população oficial |

### Investigações recomendadas, por custo-benefício

| Prioridade | Investigação | O que resolve |
|---|---|---|
| 1 | Fichas completas (perfil, filtros, cimentação, química) dos poços Frutanor 2300031053 e 2300031276, junto à empresa e à COGERH (processos 5971520/2018 e 5971792/2018); situação do ARA/CE/014 e do COPAN; medida de NE e CE com autorização | topo dos arenitos, sapata intermediária e qualidade a menos de 5 km |
| 2 | Decisão entre sistema isolado e regional; população oficial (setores censitários de 2022, e-SUS da UBS, ligações do Sisar) | vazão, diâmetros e isenção |
| 3 | Nivelamento GNSS de L1–L3 e dos poços Frutanor profundos | cargas e cotas da coluna |
| 4 | Verificação do sítio: eletrorresistividade 2D ou GPR na praça; consulta ao CANIE/CECAV; localização das "Grutas das Cajazeiras"; titularidade; viabilidade trifásica com a Enel | locação definitiva |
| 5 | Perfil composto do poço Petrobras de São Romão I (711 m, 7,5 km ESE) no BDEP; consulta à 3R RNCE sobre a unidade de descarte | topos de formação num poço profundo próximo |
| 6 | Inventário de campo num raio de 2–5 km, dos dois lados da divisa | NE, CE e interferência atuais |
| 7 | TDEM (300–600 m) transversal aos prolongamentos de Juremal e Tiradentes, calibrado no 4JA-01 ou num poço Frutanor ([SGB, eletrorresistividade Potiguar](https://rigeo.sgb.gov.br/bitstream/doc/10564/9/potiguar_eletrorresistividade.pdf)) | base da Jandaíra e degraus; só vale se o item 1 falhar |
| 8 | Furo-piloto perfilado como etapa contratual, com ponto de decisão | fundo e filtros |
| 9 | Análise completa da água do teste: Portaria 888, Fe, Mn, F⁻, NO₃⁻/NO₂⁻, Na, H₂S, STD, radioatividade e Langelier; BTEX opcional | potabilidade, tratamento e materiais |
| 10 | Consultas formais à COGERH (Portaria 282/2024), à SEMACE (habilitação e Decreto 37.387/2026) e ao INCRA ou IDACE | rito, órgão licenciador e terreno |
| 11 | Leitura integral das NBR 12212/12244 | parâmetros normativos |

O item 1 vem antes da geofísica por uma razão simples. O poço de 485,5 m a 3,65 km N fica quase no mesmo meridiano de Cajazeiras ([SIAGAS 2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053)) e, se tiver perfil, substitui toda a interpolação deste relatório. A TDEM, ao contrário, precisa de calibração em poço conhecido e sofre ruído dos poços revestidos vizinhos ([US EPA](https://www.epa.gov/node/168369)).

## 9. Delimitação da comunidade e locação do poço: L1 na borda leste do núcleo

### Povoado linear de 2,6 km e ~56,7 ha

A delimitação foi feita por fotointerpretação de imagens Esri World Imagery nos zooms 16–18, com ~0,6 m/pixel ([Esri World Imagery](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer)). OpenStreetMap e setores censitários do IBGE estavam inacessíveis, e a base Microsoft de edificações não cobre a área. O polígono foi vetorizado à mão sobre grade de 100 m, com margem de 20–40 m além das últimas casas.

Cajazeiras é um **povoado linear ao longo da estrada vicinal WNW-ESE** que passa pelo marcador. Tem **~2,6 km contínuos** (de 1.945 m a W até 640 m a E do marcador), **≈ 56,7 ha** e 6,96 km de perímetro (área e perímetro conferidos por recálculo próprio). Divide-se em três trechos:

| Trecho | Posição em relação ao marcador | Características | Edificações estimadas |
|---|---|---|---|
| Núcleo principal | de 600 m a W até 640 m a E | o mais denso; ruas transversais, cemitério, quadra coberta, praça e conjunto institucional murado | ~265 |
| Trecho central | de 1.300 m a 600 m a W | casas ao longo da estrada | ~129 |
| Trecho oeste | de 1.945 m a 1.300 m a W | aglomerado denso; abriga o poço da Prefeitura (ARA/CE/006); pode ter nome próprio, **a confirmar com a Prefeitura** | ~130 |

A segmentação de telhados achou 336 manchas, o que equivale a **≈ 400–520 edificações**. Dezoito poços do SIAGAS caem dentro do polígono, todos rasos (≤ 80 m).

Feições úteis ao projeto:

| Feição | Posição em relação ao marcador | Observação |
|---|---|---|
| Cemitério | ~190–250 m a W, 50–128 m ao N | — |
| Conjunto institucional murado | 168–265 m a E, 80–186 m ao N | provável escola; a Prefeitura lista a E.E.F. Moisés Marques e a UBS em Cajazeiras ([Prefeitura de Aracati](https://aracati.ce.gov.br/unidadeeducacao.php?id=60); trecho de busca) |
| Placas solares | ~330–370 m a W, ~80–120 m ao S | podem ser a usina do Projeto São José, que estava em licitação em 11/2025 ([SDA](https://www.sda.ce.gov.br/2025/11/18/projeto-sao-jose-garante-energia-solar-para-fortalecer-producao-agricola-em-aracati/)); data da imagem desconhecida |
| Laje coberta | ~300 m a W, ~160 m ao S | possível instalação do sistema de água comunitário; **confirmar em campo** |

O arquivo `Cajazeiras - delimitacao e locacao do poco.kml`, na pasta de notas do projeto, traz para o Google Earth o polígono, as feições, o raio de 200 m do cemitério, L1–L3 e os poços rasos.

### Critérios de locação

Os critérios são de boa prática adotada no estudo, e não de norma.

**Afastamento sanitário.** Pelo menos 30 m de fossas e edificações; buscaram-se ≥ 70 m, porque não há rede de esgoto. Pelo menos 200 m do cemitério.

**Cavidades.** Pelo menos 250 m de cavidades naturais, a área de influência provisória da CONAMA 347/2004.

**Canteiro e logística.** Área plana e livre de ≥ 30 × 40 m para a sonda rotativa, as lagoas de lama e a tubulação, com acesso de caminhão. Proximidade do núcleo, da rede elétrica e da futura reservação.

**Terreno.** Público, ou passível de doação ou desapropriação sem conflito.

**Contaminação e cheia.** Fora de área com aplicação de agrotóxicos e de baixadas inundáveis.

As três candidatas ficam a 270–390 m do marcador e a 240–500 m umas das outras. **Para a geologia, são equivalentes**: a incerteza da coluna, de ±50–75 m, é muito maior que qualquer variação lateral nessa escala. A escolha é sanitária, fundiária e logística. A única exceção é o levantamento de cavidades, que pode eliminar uma delas.

### Três locações avaliadas

| Locação | Coordenadas SIRGAS 2000 | UTM 24S (cálculo próprio) | Posição em relação ao marcador | Casa mais próxima | Cemitério | Acesso | Poço SIAGAS mais próximo | Avaliação |
|---|---|---|---|---|---|---|---|---|
| **L1 (recomendada)** | **4°52'07,44"S 37°29'43,46"O** (−4,868732; −37,495406) | E 666.843 / N 9.461.660 | 390 m a E, 10 m ao S | ~115 m | ~583 m | estrada a ~120 m; via de terra a 65 m | 79 m (2300030969, 40 m, irrigação) | clareira plana fora da área edificada, 59 m além do polígono; maior afastamento de fontes de contaminação; canteiro amplo. Terreno provavelmente particular, no entorno de irrigação |
| **L2 (alternativa 1)** | 4°52'01,64"S 37°29'48,72"O (−4,867123; −37,496866) | E 666.681 / N 9.461.838 | 228 m a E, 168 m ao N | ~70 m | ~420 m | rua lateral; estrada a ~222 m | ~166 m | pátio do conjunto murado (provável escola); terreno provavelmente público e cercado. Canteiro apertado (~35 × 85 m) e obra de 45–90 dias que conflita com o uso escolar: só em recesso e com isolamento |
| **L3 (alternativa 2)** | 4°51'58,48"S 37°29'56,77"O (−4,866245; −37,499102) | E 666.433 / N 9.461.936 | 20 m a W, 265 m ao N | ~110 m | **~218 m** (no limite) | via de terra da praça a ~30 m; estrada a ~262 m | ~250–290 m | caatinga ao norte do núcleo, a mais central; exige supressão de vegetação e fica no limite do afastamento do cemitério |

A **L1 é recomendada** porque combina o maior afastamento sanitário com o melhor canteiro. Fica a ~4,2 km do ponto de Cacimba Funda, o que serve a uma adutora futura.

Sua peculiaridade é o poço de irrigação de 40 m a 79 m ([SIAGAS 2300030969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030969)), que bombeava 40 m³/h em 2018. Nas perdas de circulação no carste, lama e cimento podem chegar a ele. Isso exige acordo prévio com o proprietário. O mesmo poço é o observador ideal para provar o isolamento no teste de bombeamento. Como a L1 está no fundo de vale e cercada por cultivos, falta verificar em campo o critério de cheia e o de agrotóxicos.

A L2 resolve o terreno, mas troca o problema fundiário por um conflito de uso: uma sonda rotativa com lagoas de lama dentro de uma escola. A L3 é a mais central, mas o licenciamento terá de tratar a supressão de vegetação, e o afastamento do cemitério fica sem margem.

### Pendências para fixar a locação em campo

**Terreno.** Confirmar a titularidade e obter a anuência ou a doação, considerando o Assentamento Campos Verdes vizinho.

**Cavidades.** Descartar cavidades e dolinas com eletrorresistividade 2D ou GPR na praça e consultar o CANIE.

**Cota.** Nivelar por GNSS. As estimativas vão de 14,5 m a ~22 m, e o modelo varia de 11 a 23 m num raio de 250 m.

**Energia.** Obter da Enel CE a viabilidade de rede trifásica.

**Reservação e adutora.** Definir o reservatório elevado e o traçado da adutora até a rede.

**Sistema existente.** Identificar a laje coberta e o sistema comunitário atual, que provavelmente vem do Projeto São José e talvez esteja filiado ao Sisar BBJ ([Secretaria das Cidades, 2017](https://www.cidades.ce.gov.br/2017/05/18/cagece-instala-modulos-sanitarios-em-comunidades-do-sisar/); trecho de busca).

**Trecho oeste.** Confirmar com a Prefeitura se ele pertence a Cajazeiras.

**Poço vizinho da L1.** Acertar com o proprietário do poço de irrigação o monitoramento durante a perfuração e o teste.

## Conclusão

O que distingue Cajazeiras de Cacimba Funda não é a geologia: as duas ficam a 4,5 km, no mesmo sistema Jandaíra salobro sobre Açu despressurizado. É a escala. A comunidade precisa de 15 m³/h, mas o custo de um poço no Açu é dominado pelo que não encolhe com a vazão. A profundidade fica em ~460 contra ~500 m. A cimentação continua longa, até ~290 m, e a câmara continua a ~240 m por causa do nível em queda. Perfilagem e testes também não mudam. Só o calibre, o aço e a bomba diminuem. Por isso a decisão de maior valor não está no projeto construtivo. Está antes dele: definir se o poço será isolado ou parte de um sistema regional, e obter, a custo quase nulo, os perfis que a Frutanor já tem. A câmara de 10¾" testada a 30–40 m³/h é a resposta sem arrependimento a essa indefinição, e o Água Doce é a ponte para a comunidade beber água potável enquanto ela não se resolve.

A pesquisa também deixou uma lição de método, que vale para os dois estudos. Profundidades de poços vizinhos só são comparáveis em cota. Os poços Frutanor estão no tabuleiro, ~30 m acima de Cajazeiras, e transpor suas profundidades sem essa correção engordou a coluna e o NE. O mesmo cuidado reduziu a incerteza sobre o campo de petróleo, que passou de uma faixa de 5–15 km a uma distância medida de 11–12 km. Por fim, a locação recomendada converte um risco em instrumento. O poço de irrigação a 79 m da L1, que pode sofrer com a lama na perfuração, é também o observador que vai provar, no teste, que o selo isola o Açu do carste. Essa prova é o que realmente garante a qualidade da água para a Prefeitura.
