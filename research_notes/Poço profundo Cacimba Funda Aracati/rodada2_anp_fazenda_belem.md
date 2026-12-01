# Rodada 2 – ANP / Campo de Fazenda Belém e aquíferos Açu e Jandaíra: posição, estratigrafia e profundidade do Açu no sítio "Cacimba Funda" (Mata Fresca, Aracati-CE)

Ponto de estudo: -4,86215 / -37,45840. Em SIRGAS 2000 / UTM 24S, E 670.949 / N 9.462.378 (recalculado com pyproj, EPSG:4674 → 31984).

> **Método e acesso (ler antes de usar os números).** Nesta rodada, os documentos primários abaixo foram baixados e **lidos na íntegra**. As tabelas que estão em imagem foram renderizadas e lidas uma a uma.
> - ANP: Planos de Desenvolvimento (PD) de Fazenda Belém 2016 e 2025 e de Icapuí 2025.
> - Braga Júnior, Melo & Diniz Filho (2017), *Águas Subterrâneas* 31(3).
> - Stein et al. (2010), XVI CBAS. É o artigo que as notas anteriores chamavam de "ABAS 2008".
> - Gushiken & Siqueira (2008), XV CBAS.
> - Melo et al., artigo ABAS 23099.
> - ANA (2010), Projeto Chapada do Apodi, Volumes III (Hidrogeologia) e IV (Hidrogeoquímica). Ambos estão hospedados no portal da COGERH.
> - COGERH (2009), Plano de Gestão Participativa dos Aquíferos da Bacia Potiguar.
>
> **Acesso à COGERH.** O servidor `portal.cogerh.com.br` envia uma cadeia de certificados incorreta (intermediário "Alpha CA"). A leitura só foi possível acrescentando o intermediário correto da GlobalSign ("GCC R46 AlphaSSL CA 2025"), com a verificação TLS mantida ativa.
>
> **Continuam bloqueados pela política de rede (HTTP 403):**
> - `gishub.anp.gov.br`, o GeoServer WFS que é a única fonte publicada dos polígonos dos campos e do shapefile de poços;
> - `geomaps.anp.gov.br`;
> - `cdp.anp.gov.br`, a consulta pública de poços/BDEP;
> - `geoftp.ibge.gov.br`;
> - `diariodonordeste.verdesmares.com.br`.
>
> Por isso, **o polígono oficial do campo e os topos de formação dos poços ANP/BDEP não puderam ser obtidos**. A posição do sítio foi determinada sobre as figuras georreferenciadas (grade UTM) dos artigos e relatórios, com as incertezas indicadas.
>
> **Correções importantes às notas anteriores** (geologia_estratigrafia.md e aquiferos_qualidade.md):
> 1. O artigo ABAS 22890 é **Stein et al. (2010)**, do XVI CBAS, com dados de fevereiro e março de 2010. Não é "2008" nem "Carvalho Júnior et al. (2008)"; este último é só o crédito da figura estrutural.
> 2. O intervalo "Jandaíra 20–108 m", o "Açu aquífero > 200 m" e o "mergulho suave do Açu para SE" **não constam de Braga Jr. et al. (2017)**. Verifiquei o texto integral, sem ocorrência de "108", "mergulh" nem "200 m".
> 3. Os dados "carstificação forte a N e W", "poços de 60–120 m" e "até 200 m³/h" vêm do artigo ABAS 23099, que trata de **Baraúna-RN**, e não de Aracati nem de Fazenda Belém.
> 4. O sítio **não** está a 20–25 km da divisa com o RN. Na base IBGE 2005 usada pela ANA (2010), ele fica a **cerca de 2 km ao norte da linha CE/RN**.
> 5. O embasamento no sítio provavelmente é **mais profundo** que os 300–450 m estimados antes. A nova faixa é de cerca de 450–550 m, com certeza baixa (ver Q2).

## 1. O sítio está dentro ou ao lado do polígono do campo de Fazenda Belém (ou Icapuí)? De que lado do sistema de falhas de Areia Branca?

### Takeaway
O sítio fica **fora do conjunto de poços publicados e da área de estudo hidrogeológico de Fazenda Belém**. Ele está a 15–23 km a SSE dos poços da Petrobras com coordenadas publicadas e a 5,7 km do canto SE da área de estudo de Braga Jr. et al. (2017).
- **Provavelmente fica fora do polígono do campo** (307,51 km²), mas a menos de cerca de 5–15 km da sua borda SE. A certeza é **baixa a média**, porque o shapefile oficial não pôde ser lido.
- Está **fora** do campo de Icapuí (37,27 km², no município de Icapuí, 17–20 km a NE).
- Está sobre a **Plataforma de Aracati**, a **NW** do sistema de falhas de Areia Branca, a cerca de 38 km do traço generalizado da falha (certeza **média-alta** quanto ao lado; **baixa** quanto à distância exata).
- No mapa da ANA (2010), a ~11 km a SW, aparece uma falha NE-SW mapeada por eletrorresistividade, a "Falha de Tiradentes". O prolongamento retilíneo dela passaria a ~2–3 km a SE do sítio. É feição inferida, não mapeada no local.

### Cited Findings
**Campo de Fazenda Belém – PD ANP 2025** (Resolução de Diretoria nº 0254/2025, de 08/05/2025) — [ANP, PD Fazenda Belém (CE) 2025](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/desenvolvimento-e-producao/pd/belem.pdf/@@download/file):
- Contrato 48000.003795/97-12 (Rodada Zero). Operador e concessionário com 100%: **3R RNCE S.A.**
- Área de Desenvolvimento de **307,51 km²**, "na porção emersa da Bacia Potiguar, **entre os Municípios de Aracati, Icapuí e Jaguaruana**", a cerca de 160 km a SE de Fortaleza.
- Descoberta em 03/1980; produção desde 06/1980; término previsto em **2035**.
- Poços em 03/2025: **973 perfurados, 262 produtores e 71 injetores**.
- Reservatório: "arenitos fluviais albianos/cenomanianos da Formação Açu", porosidade de 23–25%, permeabilidade de 765–1.856 mD, óleo de **14 °API**.
- Mecanismos primários: gás em solução e influxo de água. Recuperação secundária e melhorada: **injeção de água e de vapor**.
- VOIP de 536,19 milhões de bbl; produção acumulada de 32,81 milhões de bbl (31/12/2024).
- A água separada na ETO-FZB vai à ETA e daí "para os geradores de vapor e/ou para o **descarte em subsuperfície**". O gás é ventilado.
- O PD **não traz** coordenadas do polígono nem a profundidade do reservatório.

**PD ANP 2016** (Resolução nº 670/2007) — [ANP, PD Fazenda Belém 2016](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/desenvolvimento-e-producao/pd/fazenda_belem-rn.pdf):
- Operador: Petrobras.
- Poços em 05/2016: 950 perfurados, 256 produtores e 69 injetores.
- Reservatório: "arenitos fluviais de idade albiana da Formação Açu", porosidade média de 25,6%, permeabilidade de 600–8.000 mD (média de 1.586 mD), óleo de 13 °API.
- Mecanismo de produção: "injeção cíclica de vapor". A água era "reinjetada no campo ou utilizada para geração de vapor".
- As diferenças em relação ao PD 2025 (°API e permeabilidade) refletem a atualização do operador; os dois documentos são oficiais.

**Campo de Icapuí – PD ANP 2025** (Resolução de Diretoria nº 0208/2025) — [ANP, PD Icapuí 2025](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/desenvolvimento-e-producao/pd/iicapui.pdf):
- Contrato 48000.003801/97-13. Operador: 3R RNCE S.A.
- Área de **37,27 km²**, "no município de Icapuí".
- Descoberta em 06/1996; produção até 2030.
- 12 poços perfurados e 3 produtores.
- Reservatório: arenitos fluviais albianos da Formação Açu, φ 22%, k de cerca de 587 mD, 13,5 °API. Sem recuperação secundária.
- A produção é levada de carreta para a ETO de Fazenda Belém.

**Polígonos oficiais.** A página "Shapefile de Dados" da ANP só disponibiliza "Campos de Produção" e o shapefile de poços pelo WFS `gishub.anp.gov.br/geoserver/BD_ANP` (camadas `CAMPOS_PRODUCAO_SIRGAS` e `POCOS_SIRGAS`) — [ANP – Shapefile de dados](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/dados-tecnicos/shapefile-de-dados); [ANP – Acervo de dados](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/dados-tecnicos/acervo-de-dados). Esse host está bloqueado nesta sessão.
- O shapefile da Rodada Zero no gov.br contém só blocos exploratórios. O ponto não cai em nenhum deles; o mais próximo, o BCE-5, fica a 20,3 km (teste ponto-em-polígono próprio) — [ANP r0-1998.zip](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/dados-tecnicos/dt/shapefile-dados/brc/r0-1998.zip).

**Braga Jr., Melo & Diniz Filho (2017)** — [RAS 31(3):222-242, PDF](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725) (DOI 10.14295/ras.v31i3.28674):
- A área de trabalho fica "no extremo noroeste da Bacia Potiguar, no litoral leste do Estado do Ceará, aproximadamente **36 km a SE da cidade de Aracati**, onde se encontra o campo de petróleo de Fazenda Belém" (p. 224).
- A Fig. 1 (p. 225) é um mapa em SIRGAS 2000 / UTM, MC 39°W, com a área de estudo e os poços da Petrobras e particulares. Calibrando a grade, a área de estudo vai de **E ≈ 654.900–670.200 e N ≈ 9.468.000–9.482.000** (cerca de 214 km²). A sede do campo fica em torno de E 661.200 / N 9.478.200, junto à CE-261/BR-304. A BR-304 segue para SE, rumo a Mossoró.
- As tabelas trazem as coordenadas de 21 poços:
  - Tabela 1 (p. 230): 9 poços FZB no Açu, com nível de 1981/82;
  - Tabela 2 (p. 231): 6 poços no Barreiras-Jandaíra;
  - Tabela 3 (p. 233): hidroquímica;
  - Tabela 4 (p. 234): poços de captação no Açu.
- Pelas coordenadas das tabelas, a distância do sítio aos poços publicados é (cálculo próprio):
  - 3-FZB-09-CE: **15,4 km**, az. 336°, o mais próximo;
  - 3-FZB-73-CE: 16,1 km;
  - 7-FZB-72-CE: 16,3 km;
  - poços de captação 7-FZB-31, 7-FZB-60 e 9-FZB-332: 17,0–17,5 km;
  - 3-FZB-06 e 7-FZB-58: cerca de 20,3 km.
  - O sítio fica a **5,7 km do canto SE da área de estudo**.
- Estrutura (p. 226 e Fig. 2): "a área de Fazenda Belém está situada na **Plataforma de Aracati** … limitada a **sudeste pela falha de Areia Branca**, que é o limite com o **Graben de Boa Vista**, e a nordeste pela Falha de Pescada, que é o limite com o Graben de Pescada/Arabaiana" (Gushikem et al., 2005).

**Stein et al. (2010)** — [XVI CBAS, ABAS 22890](https://aguassubterraneas.abas.org/asubterraneas/article/download/22890/15036/82809):
- "O campo de petróleo de Fazenda Belém está situado na Plataforma de Aracati, limitado a sudeste pela falha de Areia Branca e a noroeste pela falha de Pescada" (seção 4.1). Aqui a Pescada aparece a NW; em Braga Jr. aparece a NE.
- A área dos piezômetros fica "às margens da rodovia BR-304", em Aracati. A Fig. 1 (inset com grade UTM) a situa em **E ≈ 661.950–662.300 / N ≈ 9.475.050–9.475.600**, colada à BR-304. O datum não é informado.
- Isso fica a **cerca de 15,6 km a NNW do sítio**, ao longo do mesmo corredor da BR-304 (cálculo próprio).

**ANA (2010), Vol. III**, documento do Proágua/ANA hospedado pela COGERH — [Avaliação dos Recursos Hídricos Subterrâneos … Chapada do Apodi, RF Vol. III Hidrogeologia](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20III%20-%20Hidrogeologia.pdf):
- A área do projeto (2.538 km²) tem limite norte NW-SE. Nas Figs. 4.35 (p. 72) e 4.73 (p. 142), esse limite passa cerca de **12 km a SSE do sítio**, de modo que o sítio fica fora da área mapeada.
- Na Fig. 4.73, isópacas da Formação Açu em SAD69, a escala 1:100.000, a **"Falha de Tiradentes"** (NE-SW, mapeada por eletrorresistividade) termina no limite da área. A extremidade NE dela fica em torno de E 662.900 / N 9.455.000, isto é, **cerca de 11 km a SW do sítio** (leitura da figura, ±1 km).
- Nesse mapa, a **linha estadual CE/RN** passa cerca de **1,8 km ao sul do sítio**, que cai do lado Ceará. A Fig. 4.35 mostra o mesmo.

**COGERH (2009), Tabela 4.1 (p. 98)** — [COGERH – Plano de Gestão Participativa dos Aquíferos da Bacia Potiguar (2009)](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf):
- O poço **COG/ARA/0003**, a 0,27 km do sítio (N 9.462.158 / E 671.042, SAD69), está registrado como município de **Aracati**.
- Isso confirma que o ponto está em território cearense no cadastro estadual.

### Inferences
- **Dentro ou fora do campo (certeza baixa a média): provavelmente fora, mas próximo.** Há quatro argumentos:
  1. Todos os poços da Petrobras com coordenadas publicadas (água e petróleo) estão de 15 a 23 km a NW–NNW.
  2. A área de estudo da Petrobras/UFRN acaba a 5,7 km.
  3. O PD diz que o campo se estende a Jaguaruana, que fica a W/SW da área de estudo, e a Icapuí, a N/NE. Isso sugere que os ~307 km² se distribuem a W, N e NE do núcleo, e não a SE.
  4. 307,51 km² equivalem a um quadrado de cerca de 17,5 km de lado. Mesmo que o polígono se estenda um pouco para SE além do retângulo de Braga Jr., a margem de cerca de 6 km torna possível, mas não provável, que ele inclua o sítio.
- **Confirmação obrigatória:** abrir o GeoMaps ANP ou baixar a camada `CAMPOS_PRODUCAO_SIRGAS` (gishub) e testar o ponto E 670.949 / N 9.462.378. Também é preciso consultar o operador (3R RNCE / grupo Brava Energia) sobre poços, linhas, injetores e áreas de descarte num raio de 5 km. A incorporação da 3R à Brava Energia é conhecimento geral, não verificado nesta rodada.
- **Lado da falha (certeza média-alta):** o sítio está a NW (lado plataforma) do Sistema de Falhas de Areia Branca.
  - Na Fig. 2 de Braga Jr., com escala horizontal de cerca de 511 m/pixel, o ponto cai na borda sul do quadrado "Área de Trabalho", a **cerca de 38 km** a NW do traço desenhado da falha.
  - O mapa é muito generalizado (1:≈2,5 milhões), e a distância tem incerteza de ±10 km.
  - Mesmo assim, não há indício de que o sítio esteja dentro do rifte (Graben de Boa Vista).
- **Estrutura local:** a Falha de Tiradentes da ANA separa, a SE, Açu mais espesso (251–300 m) de Açu menos espesso (200–250 m) a NW.
  - Se ela se prolongar para NE, passaria a cerca de 2–3 km a SE do sítio. Isso é extrapolação geométrica, com certeza **baixa**.
  - É um motivo a mais para fazer geofísica (TDEM/SEV) antes de locar o poço, porque um degrau de falha pode mudar a espessura do Açu e do Jandaíra em poucos quilômetros.
- **Divisa CE/RN:** o sítio está a cerca de 2 km da linha estadual, na base IBGE 2005 da ANA. A outorga é estadual (SRH/COGERH no CE). Convém confirmar o limite na malha IBGE vigente, porque a divisa CE/RN nessa região tem histórico de contestação (conhecimento geral, não verificado aqui).

### Gaps
- O polígono oficial do campo de Fazenda Belém não foi lido. O WFS `gishub.anp.gov.br`, o GeoMaps e a CDP/BDEP estão bloqueados (403). É a pendência número 1 para confirmar a pergunta (a).
- Não há topos de formação dos poços ANP/BDEP. Pelas coordenadas de Braga Jr., os poços públicos mais próximos são 3-FZB-09-CE, 3-FZB-73-CE e 7-FZB-72-CE, a 15–16 km. Poços com prefixo "3-" (extensão) costumam ter perfil composto público. Pedir à ANP/CDP.
- Não foi possível ler a notícia "Agricultor que encontrou petróleo aguarda resposta da Semace…" (Diário do Nordeste, host bloqueado). O local e a profundidade desse achado de óleo em poço d'água no CE não foram verificados.

## 2. Profundidade dos topos de Jandaíra, Açu e embasamento perto do sítio

### Takeaway
A coluna medida mais próxima vem dos piezômetros de Stein et al. (2010), a cerca de 15,6 km a NNW, e da coluna média de Fazenda Belém (Braga Jr., 2017):
- Barreiras com 9–19 m;
- Jandaíra com 58–76 m;
- **topo do Açu (pelitos da Unidade Açu-4) a 85–90 m**;
- Açu-4 com cerca de 70 m de pelitos (aquitarde);
- **aquífero Açu = Unidades Açu-3 + Açu-2** (≈ 100 + 80 m);
- Açu-1 com cerca de 120 m, com o óleo na base;
- **embasamento a cerca de 420 m** (espessuras médias).

No sítio, o terreno é bem mais baixo: cerca de 15 m de cota, contra 45–80 m no tabuleiro de Fazenda Belém. Poços rasos próximos têm alta vazão até 79–101 m, o que indica Jandaíra cárstico até pelo menos essa profundidade. As isópacas regionais engrossam para SE. A melhor estimativa, com certeza **baixa**, é:
- Jandaíra de perto da superfície até **≈ 90–130 m**;
- pelitos Açu-4 até **≈ 160–210 m**;
- arenitos aquíferos Açu-3/Açu-2 até **≈ 330–400 m**;
- Açu-1 até o **embasamento a ≈ 450–550 m**.

### Cited Findings
**Coluna medida (Stein et al., 2010, Tabela 1 e seções 4.2 e 5.2)** — [ABAS 22890](https://aguassubterraneas.abas.org/asubterraneas/article/download/22890/15036/82809):

| Ponto | Prof. final (m) | Barreiras (m) | Jandaíra (m) | Açu penetrado (m) | Filtro (m) | NE em 24/02/2010 (m) |
|---|---|---|---|---|---|---|
| Pz1 | 90 | 15 | 74 | – | 75–81 | 62,84 |
| Pz2 | 85 | 19 | 66 | – | 75–84 | 63,27 |
| S3 | 100 | 11 | 75 | **14** | – | – |
| Pz4 | 67 | 9 | 58 | – | 58–66 | 61,08 |
| Pz5 | 82 | 14 | 68 | – | 76–80 | 64,59 |
| Pz6 | 86 | 9 | 76 | **1** | 74–80 | 61,21 |
| Pz7 | 83 | 11 | 72 | – | 74–80 | 63,56 |
| Pz8 | 89 | 15 | 74 | – | 80–86 | 65,87 |
| Pz9 | 86 | 18 | 68 | – | 77–86 | 65,58 |
| Pz10 | 84 | 11 | 73 | – | 75–83 | 63,94 |

- O texto diz: "entre os **86 e 100 metros** de profundidade ocorrem rochas dominantemente argilosas (folhelhos e argilitos) de coloração avermelhada e intercaladas com finas camadas arenosas". Diz também que "A Formação Açu foi interceptada no Pz1, cujo topo está à aproximadamente **90 metros**… folhelhos de coloração marrom avermelhada".
- A Jandaíra tem "espessura média de 70 metros", com calcários compactos a fraturados e intercalações de argilitos e folhelhos. A base é de folhelhos e argilitos cinza-esverdeados.
- O contato Barreiras/Jandaíra é "fortemente irregular e ruiniforme", com pináculos. Há pontos suscetíveis a **abatimentos** (colapsos) identificados por geofísica da Petrobras (2009).
- Estava previsto "um poço profundo (aproximadamente **300 metros**) captando águas do Aqüífero Açu".

**Coluna média de Fazenda Belém (Braga Jr. et al., 2017, Fig. 3, p. 227)**, com espessuras médias, da base para o topo:

| Unidade | Espessura média (m) |
|---|---|
| Embasamento pré-cambriano | – |
| Açu-1 (leques aluviais a fluviais; albiano) | **120** |
| Açu-2 (fluvial entrelaçado a meandrante) | **80** |
| Açu-3 (fluvial entrelaçado a meandrante) | **100** |
| Açu-4 (estuarino: argilitos, siltitos, arenitos finos) | **70** |
| Jandaíra | 20 |
| Barreiras | 20 |
| Quaternário (eólico) | 10 |

- Pela soma das espessuras médias, o embasamento fica a cerca de **420 m** (cálculo próprio).
- O Açu assenta "diretamente sobre o embasamento pré-cambriano", ou seja, sem seção rifte (p. 226) — [RAS 31(3)](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725).
- **Contradição interna.** A Fig. 3 dá 20 m médios para a Jandaíra, mas os piezômetros de Stein et al. mediram **58–76 m**. Para o projeto, prevalece o dado medido.

**Definição hidroestratigráfica (Braga Jr., p. 228):**
- O "Aquífero Açu … é composto pelas **Unidades Açu 2 e Açu 3**".
- "A base desse aquífero … corresponde aos termos pelíticos da porção superior da Unidade Açu 1, a qual **isola os arenitos portadores de hidrocarbonetos que ocorrem na porção basal dessa unidade**".
- "No topo do Aquífero Açu ocorre um pacote de **70 metros** de espessura de rochas pelíticas da Unidade Açu 4."
- Em 2016, a superfície potenciométrica rebaixada estava "apenas **12 m** em média acima do topo do aquífero" (p. 234).
- Combinando com a carga potenciométrica (CP) de 2016 de −74 a −92,6 m nos poços de captação, o topo do aquífero (Açu-3) fica em cota de cerca de **−86 a −105 m** na área de captação (cálculo próprio).

**Reservatório de óleo** — [Gushiken & Siqueira (2008), XV CBAS](https://aguassubterraneas.abas.org/asubterraneas/article/download/23407/15493):
- "Fazenda Belém … tem os reservatórios situados na **base da Unidade Açu-1**. Os campos de petróleo pesado **não estão associados ao principal aqüífero** da Formação Açu."
- Os campos de óleo pesado têm contato óleo/água inclinado (controle hidrodinâmico), que pode se estender "por comprimentos de até 31 km".
- Para óleo de 15 °API, "um decréscimo de um metro da elevação potenciométrica" desloca o contato óleo/água em 29 m.
- O "perfil tipo" da Fig. 2 (Jandaíra a ~150 m, zonas de óleo I/IA/II a 250–355 m) **não identifica o campo** e não é compatível com a Jandaíra rasa de Fazenda Belém, por isso não o usei.

**Cotas do terreno e poços d'água junto ao sítio** — COGERH (2009), Tabela 4.1 (nivelamento geodésico, SAD69) e Tabela 4.2 (níveis de 2008), [Plano de Gestão Participativa](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf). As distâncias são cálculo próprio, após conversão SAD69 → SIRGAS 2000.

| Poço | Dist. ao sítio | Prof. (m) | NE (m) | Q (m³/h) | Cota do terreno (m) | Carga H 2008 (m) |
|---|---|---|---|---|---|---|
| COG/ARA/0003 | 0,27 km | 24,12 | 9,50 | – | **15,19** | 5,69 |
| COG/ARA/0043 | 1,42 km | 40,00 | 20,19 | 40 (provável Q) | 25,90 | 5,71 |
| COG/ARA/0006 | 1,75 km | 45,76 | 21,09 | – | 26,20 | 5,11 |
| COG/ARA/0012 | 2,02 km | 60,00 | 14,95 | – | 21,03 | 6,08 |
| COG/ARA/0005 | 2,16 km | 44,99 | 22,11 | – | 29,56 | 7,45 |
| COG/ARA/0014 | 3,01 km W | **79,03** | 16,10 | **100** | 22,26 | 6,16 |
| COG/ARA/0105 | 4,2 km | 30,00 | 6,08 | – | 11,57 | 5,49 |
| COG/ARA/0118 | 9,3 km NE | **101,40** | 4,25 | 30 | 10,68 | 6,43 |

- A relação "Cota − NE = H" foi conferida para os poços listados, o que mostra que a "Cota" da Tabela 4.1 é a cota do terreno.
- **O relatório não informa o aquífero captado nem perfis litológicos.** Ele próprio registra "a ausência de informações relativas à conexão hidráulica… e dos perfis litológicos dos poços utilizados".

**Isópacas regionais:**
- **ANA (2010), Tabela 4.57 (p. 140).** Espessura média do Açu de 302–351 m nos dois subsetores da bacia do riacho Mata Fresca e de 405 m no Apodi. A "fração Quebradas" (pelítica) é de 0,34–0,5. — [ANA Vol. III](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20III%20-%20Hidrogeologia.pdf)
- **ANA (2010), Fig. 4.73 (p. 142).** Junto ao limite norte da área, cerca de 10–12 km a S/SSE do sítio, o Açu tem **≈ 350–450 m** de espessura.
- **ANA (2010), Tabela 4.56.** A Jandaíra tem média de 100–444 m nos setores da Chapada, engrossando para E e S.
- **ANA (2010), Tabela 4.19 (p. 52).** Os poços do Açu em Baraúna, "que se encontram na Plataforma de Aracati", têm **500–600 m**. Na região de Mossoró, que fica no gráben, têm 900–1.000 m.
- **COGERH (2009), Fig. 4.2 (p. 93)**, isópacas "baseadas em publicação da Petrobras", Chapada do Apodi, com limite norte em N ≈ 9.450.000, ou seja, cerca de 12 km ao sul do sítio. Junto à borda norte e a E 660–680k, a **Jandaíra tem ≈ 200–300 m e o Açu ≈ 450–550 m**. Os dois engrossam para E/SE, em direção ao RN e ao rifte — [COGERH 2009](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)
- Stein et al. (2010): os carbonatos Jandaíra têm "mergulho de baixa inclinação em direção ao Oceano Atlântico" (afirmação regional).

### Inferences
**1. Cotas de referência em Fazenda Belém** (cálculo próprio, certeza média):
- Terreno no setor dos piezômetros: cerca de 65–70 m. Esse valor sai do NE de 61–66 m somado à carga do Barreiras-Jandaíra de 2–6 m (Braga Jr., Tab. 2).
- Topo da Jandaíra: ≈ +50 a +60 m.
- Topo do Açu-4: ≈ −15 a −25 m.
- Topo do Açu-3 (aquífero): ≈ −86 a −105 m.
- Topo do Açu-1: ≈ −265 a −290 m.
- Embasamento: ≈ −385 a −410 m.

**2. O sítio está topograficamente bem mais baixo.** A cota é de **≈ 15 m** (COG/ARA/0003, a 270 m) e o entorno de 3 km tem 21–30 m. Logo, o Barreiras é delgado ou ausente e a Jandaíra está próxima da superfície, provavelmente erodida no topo. Certeza **média**.

**3. Indícios a favor de um Açu mais profundo no sítio** que a simples projeção horizontal de Fazenda Belém. Essa projeção daria topo do Açu-4 a cerca de 30–40 m e do Açu-3 a cerca de 100–120 m de profundidade. Os indícios contrários são três:
- Poços próximos de 79 m (Q = 100 m³/h) e 101 m (Q = 30 m³/h), com carga de 5–7,5 m. Esses valores são típicos do Barreiras-Jandaíra e incompatíveis com pelitos do Açu-4 nessa profundidade.
- As isópacas regionais (ANA e Petrobras) mostram Jandaíra e Açu engrossando para E/SE.
- A Falha de Tiradentes delimita Açu mais espesso a SE.

**4. Coluna estimada revisada para o sítio** (profundidades a partir do terreno, cota ≈ 15 m):

| Unidade | Topo (m) | Base (m) | Comentário | Certeza |
|---|---|---|---|---|
| Solo / Barreiras (± Quaternário) | 0 | 0–10 | Pode estar ausente; Jandaíra sub-aflorante | Baixa-média |
| Jandaíra (calcário cárstico; folhelhos na base) | 0–10 | **90–130** | Carste e fraturas com água; risco de cavernas e perda de circulação | Baixa |
| Açu-4 (pelitos; aquitarde/aquiclude, ~70 m) | 90–130 | **160–210** | Selo entre os dois sistemas; revestir e cimentar até a base | Baixa |
| Açu-3 + Açu-2 (**aquífero Açu**, ~180 m) | 160–210 | **330–400** | Alvo dos filtros | Baixa |
| Açu-1 (~120 m; topo pelítico, base com óleo no campo) | 330–400 | 450–520 | **Não penetrar** | Baixa |
| Embasamento cristalino | **≈ 450–550** | – | Fora do alcance útil | Baixa |

**5. Comparação com a estimativa anterior.** A estimativa anterior dava topo do Açu a 90–110 m e embasamento a 300–450 m.
- O topo do Açu (pelítico) pode até estar na mesma faixa, mas os **arenitos produtores começam cerca de 70 m abaixo** desse topo.
- O **embasamento provavelmente está mais fundo**.

**6. Implicação para o projeto.** Um poço Açu no sítio deve ter, para orçamento, **≈ 320–400 m**:
- revestimento cego cimentado do terreno até a base do Açu-4 (≈ 160–210 m);
- filtros só nos arenitos Açu-3/Açu-2 definidos por perfilagem (GR, resistividade, SP e cáliper);
- parada **acima** do topo pelítico do Açu-1.

Um furo-piloto com perfilagem é imprescindível. Certeza da faixa de profundidade: baixa.

### Gaps
- Faltam perfis de poços (água ou petróleo) com topos de formação a menos de 10 km. Os poços COGERH vizinhos não têm litologia.
- A cota do sítio é estimada (cota de 15,19 m num poço a 270 m). É preciso nivelar com GNSS.
- Não foi encontrado mapa estrutural (contorno do topo do Açu ou do embasamento) que cubra o próprio ponto. As isópacas da ANA e da Petrobras param cerca de 12 km ao sul, e as de Braga Jr. não foram publicadas.
- A extrapolação da Falha de Tiradentes até o sítio não foi verificada por geofísica.

## 3. Nível e declínio do Açu e qualidade da água perto de Fazenda Belém

### Takeaway
**Nível.** Antes da produção de óleo e da captação, o Açu de Fazenda Belém tinha carga de **30–39 m acima do nível do mar** (1981/82), com NE de 3,6–61 m. Era sistematicamente mais alta que a do Barreiras-Jandaíra.
- A captação para vapor nas Unidades Açu-2/Açu-3 se consolidou nos anos 1990. A partir daí, a carga caiu para **−61 a −81 m (2003–2014)** e até **−92,6 m (2016)** nos poços de captação, um rebaixamento de **até cerca de 110–120 m**.
- Em 2016, o nível estava em média só 12 m acima do topo do aquífero.
- No sítio, a cerca de 15–18 km desses poços, o rebaixamento é desconhecido. Na condição original, o Açu provavelmente seria **jorrante**, porque a cota do terreno é de ≈ 15 m. Hoje o nível pode estar perto da superfície ou dezenas de metros abaixo. Certeza baixa: precisa ser medido.

**Qualidade.** O Açu é água **doce, mole, bicarbonatada-cloretada sódica**, com STD estimado de cerca de 320–590 mg/L e Cl de 45–154 mg/L. Na Chapada, a mediana do STD é de 495 mg/L e não se detectou ferro. O Barreiras-Jandaíra é **salobro e duro**: CE média de 3.171 µS/cm, STD de 1.090–2.103 mg/L (2010) e dureza de 220–1.560 mg/L CaCO₃.

### Cited Findings
**Cargas originais do Açu (Braga Jr., Tabela 1, p. 230).** Dados de 1981/1982, de testes de bombeamento da Petrobras, em SIRGAS 2000:

| Poço | N | E | NE (m) | CP (m) |
|---|---|---|---|---|
| 3-FZB-73-CE | 9.470.468 | 657.042 | 3,6 | 34,4 |
| 7-FZB-72-CE | 9.474.162 | 659.764 | 11 | 35 |
| 7-FZB-58-CE | 9.479.359 | 659.787 | 20 | 30 |
| 7-FZB-60-CE | 9.476.158 | 660.974 | 27 | 35 |
| 7-FZB-16-CE | 9.478.149 | 661.791 | 25,8 | 31,2 |
| 7-FZB-31-CE | 9.477.736 | 662.976 | 25 | 39 |
| 3-FZB-06-CE | 9.481.370 | 663.906 | 29,6 | 38,4 |
| 3-FZB-14-CE | 9.479.570 | 667.194 | 61 | 36 |
| 7-FZB-43-CE | 9.477.762 | 660.188 | 21 | 31 |

Fonte: [RAS 31(3)](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725).

**Evolução da carga nos poços de captação (Tabela 4, p. 234)**, com CP original / 2003 / 2014 / 2016, em metros:

| Poço | CP original | 2003 | 2014 | 2016 | Situação em 2016 |
|---|---|---|---|---|---|
| 3-FZB-09 | – | −32,7 | −67,5 | – | – |
| 3-FZB-14 | 36,0 | −19,8 | −27,2 | – | – |
| 7-FZB-31 | 39,0 | −61,0 | −80,7 | −74,0 | parado há 3 meses |
| 7-FZB-55 | – | −53,7 | −59,8 | −39,7 | parado há 6 meses |
| 7-FZB-60 | 35,0 | – | −77,8 | −77,3 | produzindo |
| 7-FZB-85 | – | −12,3 | −17,1 | −1,8 | parado há 2 anos |
| 9-FZB-332 | – | −51,6 | −78,2 | **−92,6** | produzindo |

**Texto de Braga Jr. sobre o rebaixamento:**
- "rebaixamento da ordem de **até 110 m**, especificamente na região onde estão localizados os poços de captação neste aquífero" (p. 234).
- Em 2016, a superfície estava "apenas **12 m** em média acima do topo do aquífero, caracterizando uma reserva hídrica explotável, localmente, restrita". Em 2014, a distância era de 10 m (Guimarães Jr. et al., 2015).
- "a captação de água subterrânea no Aquífero Açu, nas Unidades Açu 2 e Açu 3, para a geração de vapor e injeção nos reservatórios de petróleo, se consolidou na década de 1990" (p. 229).
- Recomenda-se "a manutenção do acompanhamento das cargas potenciométricas e da qualidade das águas" (p. 241).

**Uso industrial da água:** "O projeto piloto de reuso da água produzida no Campo de Fazenda Belém permitiu eliminar a captação de **1800 m³/d** do aquífero" — [Gushiken & Siqueira (2008)](https://aguassubterraneas.abas.org/asubterraneas/article/download/23407/15493). Em 2025, o PD registra que a água tratada vai para os geradores de vapor e/ou para descarte em subsuperfície — [ANP PD 2025](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/desenvolvimento-e-producao/pd/belem.pdf/@@download/file).

**Qualidade do Açu (Braga Jr., Tabela 3, p. 233; 9 poços, dados "originais"), em mg/L:**
- Na⁺ 131,8–205,0
- K⁺ 0–15
- Ca²⁺ 3,1–18,0
- Mg²⁺ 0–2,0
- Cl⁻ **45,0–154,0**
- HCO₃⁻ 228–352
- SO₄²⁻ 2,9–21,8

Cálculos próprios a partir desses dados:
- STD estimado (soma iônica − 0,49·HCO₃⁻, sem SiO₂): **≈ 320–590 mg/L**;
- dureza: **≈ 9–53 mg/L CaCO₃**.

O tipo é "**bicarbonatada-cloretada – sódica**". "O Aquífero Açu na região de Fazenda Belém é detentor de águas de boa qualidade físico-química e bacteriológica" (p. 228). A assinatura química **não mudou** entre os dados originais e 2004–2016 nos poços FZB-09, 14, 31, 60, 345, 55, 85, 331 e 332 (Fig. 8, p. 236) — [RAS 31(3)](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725).

**Açu na Chapada do Apodi (ANA, 2010, Vol. IV, seção 5.4.10)** — [ANA RF Vol. IV](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20IV%20-%20Hidrogeoquimica%20e%20Vulnerabilidade.pdf):
- STD com **mediana de 495 mg/L** em 12 poços (jan/2010).
- Foi descartado um valor anômalo de **1.508 mg/L** no poço CAERN P02 de Baraúna, "que se encontra desativado por apresentar problemas de **rompimento no revestimento**".
- "**Nenhum teor de ferro foi detectado** em amostras de água subterrânea do aquífero Açu."
- pH de 7,2–8,4.
- A ANA aponta que o Açu contém **paleoáguas**, sem evidência de recarga atual (citado por Braga Jr., p. 236).

**Qualidade do Barreiras-Jandaíra:**
- **Braga Jr., Tabela 3** (7 poços JAN):
  - Na⁺ 131,5–1.465
  - Ca²⁺ 53,5–437
  - Mg²⁺ 15,6–114,3
  - Cl⁻ **265–2.783**
  - HCO₃⁻ 78–355
  - SO₄²⁻ 19–281 mg/L
  - Cálculo próprio: STD estimado ≈ 645–5.270 mg/L e dureza ≈ 221–1.562 mg/L CaCO₃.
  - Tipo "cloretada-bicarbonatada – sódica-cálcica".
- **Stein et al. (2010), Tabela 2** (8 piezômetros, março de 2010) — [ABAS 22890](https://aguassubterraneas.abas.org/asubterraneas/article/download/22890/15036/82809):
  - CE de 2.482–3.700 µS/cm (média 3.171);
  - **STD de 1.090–2.103 mg/L** (média 1.673);
  - pH de 7,26–7,72;
  - classificadas como "ligeiramente salobras".
- **Nível do Barreiras-Jandaíra em Fazenda Belém:**
  - NE de **61–66 m** de profundidade nos piezômetros (2010);
  - cargas de 1998 de 2,2–6,3 m nos poços JAN (Braga Jr., Tab. 2). Os poços P-01 (Povoado das Baixas) e P-04 (Fazenda do Sandoval), com NE de 3–4 m, têm cargas de 33,0 e 26,5 m;
  - variação de só 2–4 m ao longo do período.

### Inferences
**Nível do Açu no sítio (certeza baixa):**
- Com terreno a ≈ 15 m e carga original regional de ≈ 30–39 m, o Açu provavelmente era **artesiano jorrante** no sítio antes de 1990. Isso supõe uma superfície original sem grande gradiente para SE, o que não foi verificado.
- O poço periférico 7-FZB-85, a cerca de 6–7 km do núcleo de captação, teve carga de −12 a −17 m em 2003–2014. Isso dá cerca de 45–50 m de rebaixamento em relação às cargas originais vizinhas, de ≈ 34–35 m.
- No sítio, a 15–18 km, o rebaixamento atual pode ser de **zero a algumas dezenas de metros**. O NE esperado vai de **jorrante a ≈ 30–40 m**.
- O projeto deve prever as duas situações: cabeça de poço com controle de surgência, e bomba que suporte nível dinâmico profundo.
- O 7-FZB-85 recuperou para −1,8 m depois de 2 anos parado. Isso mostra que o aquífero se recupera quando a captação cessa, e também que **o nível no sítio depende do regime de captação do operador**.

**Qualidade (certeza média):** o Açu deve atender à Portaria GM/MS 888/2021 com folga em Cl (<250 mg/L) e dureza. Os pontos de atenção são:
- STD perto do limite de 500 mg/L;
- sódio perto de 200 mg/L (um poço com 205 mg/L);
- possibilidade de Fe, que não foi medido em Fazenda Belém e não foi detectado na Chapada.

O Barreiras-Jandaíra local é salobro e duro, inadequado sem tratamento.

**Lição técnica:** o caso do poço CAERN de Baraúna (STD de 1.508 mg/L por revestimento rompido) mostra que a **integridade do revestimento e da cimentação** é o que mantém a água do Açu doce num poço que atravessa o Jandaíra salobro.

### Gaps
- Não há série de nível do Açu posterior a 2016 nem dados do operador atual (3R/Brava) sobre vazões captadas. A captação ainda existe? E o descarte em subsuperfície, é em que unidade?
- Não há dados de Fe, Mn, F⁻ e NO₃⁻ no Açu de Fazenda Belém. A Tabela 3 só traz íons maiores.
- Não se conhece a extensão espacial do cone de rebaixamento. Braga Jr. não publica mapas com isolinhas legíveis no texto (só visualizações 3D).

## 4. Barreiras-Jandaíra e Açu são hidraulicamente isolados nessa área?

### Takeaway
**Sim, na área de Fazenda Belém, segundo a evidência primária mais forte disponível.** Certeza **média-alta** para o núcleo do campo e **média** para o sítio, a 15 km. Há três evidências:
- As cargas originais do Açu (30–39 m) eram sistematicamente mais altas que as do Barreiras-Jandaíra (2–6 m nos poços JAN). Dois poços rasos a W, P-01 e P-04, têm 26,5–33 m (Tab. 2) e provavelmente não representam o carste.
- Um rebaixamento de cerca de 110 m no Açu **não alterou** as cargas do Barreiras-Jandaíra, que variaram 2–4 m.
- As fácies químicas são distintas e estáveis.

O selo é o pacote de **cerca de 70 m de pelitos da Unidade Açu-4**, somado aos folhelhos da base da Jandaíra.

Ressalvas:
- Hoje o gradiente vertical está **invertido**: a carga do Açu ficou 80–100 m abaixo da do Barreiras-Jandaíra. Isso cria potencial de drenança descendente por poços mal construídos ou por falhas.
- Em Icapuí, um estudo sugere contribuição do Jandaíra para o Açu.
- No sítio, a espessura e a continuidade do Açu-4 não foram medidas.

### Cited Findings
**Braga Jr. et al. (2017)** — [RAS 31(3)](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725):
- "originalmente esses dois sistemas aquíferos correspondiam a unidades hidroestratigráficas distintas, **hidraulicamente isoladas e submetidas a diferentes regimes de pressão**" (p. 231, Fig. 4).
- "O rebaixamento do nível estático verificado no Aquífero Açu… **não afetou** as cargas potenciométricas do Aquífero Barreiras-Jandaíra, nem tampouco a qualidade de suas águas" (p. 240–241).
- "O confinamento do Aquífero Açu se dá pela presença de um espesso pacote argiloso posicionado no topo da Formação Açu (**Unidade Açu 4**), que funcionaria como um **aquiclude**" (p. 241).
- Os autores registram que a queda localizada das cargas "poderia sugerir uma possível **drenança vertical descendente**". Mesmo assim, não constataram mudança química significativa (p. 241).
- Segundo a ANA (2010), Barreiras-Jandaíra e Açu "são suficientemente independentes do ponto de vista hidráulico para serem abordados de forma individual". O Açu é "semi-confinado a confinado… vários níveis aquíferos separados por camadas argilosas com função de **aquitardos internos**" (p. 232).

**Stein et al. (2010)** — [ABAS 22890](https://aguassubterraneas.abas.org/asubterraneas/article/download/22890/15036/82809):
- "Os domínios citados são separados por uma barreira hidráulica composta pelo componente argiloso do topo da Formação Açu e/ou pelos folhelhos da Formação Quebradas… Esse confinamento propicia ao Aqüífero Açu uma carga hidráulica maior do que a existente no Aqüífero Jandaíra" (seção 5.1).
- O Barreiras-Jandaíra é livre, com carga "virtual" definida por condutos cársticos interligados.

**Gushiken & Siqueira (2008):** os campos de óleo pesado "não estão associados ao principal aqüífero da Formação Açu". O óleo de Fazenda Belém fica na base do Açu-1, abaixo do aquífero Açu-2/3 e separado dele pelos pelitos do topo do Açu-1 — [XV CBAS](https://aguassubterraneas.abas.org/asubterraneas/article/download/23407/15493). Isso também está em Braga Jr., p. 228.

**Evidência contrária ou complementar.** Em Icapuí, Ca²⁺ e HCO₃⁻ nas águas do Açu sugerem percolação a partir do Jandaíra — [Ambi-Água (artigo sobre Icapuí), conforme nota anterior aquiferos_qualidade.md](https://www.ambi-agua.net/seer/index.php/ambi-agua/article/download/2519/4830). Não foi relido nesta rodada.

### Inferences
- **No sítio**, o isolamento natural é provável se o Açu-4 mantiver as dezenas de metros de pelitos observadas em Fazenda Belém. Certeza **média**, porque a espessura é extrapolada de 15 km e porque há possível influência estrutural (prolongamento da Falha de Tiradentes).
- **Para o projeto, o isolamento deve ser garantido construtivamente**, com certeza alta como boa prática:
  - revestimento cego e cimentação em toda a seção Barreiras-Jandaíra e Açu-4;
  - controle de qualidade da cimentação (CBL ou similar);
  - nenhum pré-filtro ou filtro acima da base do Açu-4.
- O gradiente atual (Açu abaixo do Barreiras-Jandaíra na área de captação) significa que um poço mal cimentado **drenaria água salobra e dura do Jandaíra para o Açu**. É o mesmo mecanismo do poço CAERN P02 de Baraúna.
- Se o Açu ainda for jorrante no sítio, a falha de cimentação produziria o fluxo inverso: perda de água do Açu para o carste.
- **Óleo:** o aquífero alvo (Açu-2/3) é estratigraficamente separado do reservatório de óleo (base do Açu-1). Ainda assim, como os contatos óleo/água são inclinados e sensíveis ao potenciométrico, convém **parar o poço acima do Açu-1**. A perfilagem também deve buscar indícios de hidrocarboneto. Certeza média.

### Gaps
- Não há medida da espessura e da continuidade do Açu-4 no sítio nem perfis de poços próximos que atravessem o Açu.
- Não foram obtidos dados isotópicos ou de traçadores que testem a drenança na área. Stein et al. previam traçadores, mas os resultados não foram localizados.
- O estudo de Icapuí (Ambi-Água), que contradiz parcialmente o isolamento, não foi relido na íntegra nesta rodada.
