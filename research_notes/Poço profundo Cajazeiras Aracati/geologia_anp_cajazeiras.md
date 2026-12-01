# Geologia, estratigrafia e contexto petrolífero – comunidade de Cajazeiras (Mata Fresca, Aracati-CE): aquífero-alvo e coluna esperada para poço profundo municipal

**Ponto:** 4°52'07,11"S / 37°29'56,12"O (-4,868642 / -37,498922), SIRGAS 2000.

**Coordenadas UTM (cálculo próprio, pyproj):**
- UTM 24S SIRGAS 2000 (EPSG:4674 → 31984): **E 666.453 / N 9.461.671**. O pedido trazia N 9.461.660; a diferença é de 11 m.
- UTM 24S SAD69 (EPSG:29194), usado para ler os mapas da ANA: **E 666.491 / N 9.461.711**.
- Cacimba Funda (CF) fica a 4,55 km, a ENE do ponto.

**Situação em 01/12/2026.** Este estudo parte do relatório e das notas de Cacimba Funda e não refaz o que já está lá.

**Nota de método e acesso (vale para todo o documento):**
1. **Polígono ANP.**
   - Continuam bloqueados nesta sessão:
     - o WFS oficial `gishub.anp.gov.br` (ENOTFOUND/403, inclusive via WebFetch);
     - o GeoMaps;
     - a CDP.
   - O polígono do campo foi lido numa **cópia da exportação oficial do WFS** (`CAMPOS_PRODUCAO_SIRGAS`, SHAPE-ZIP). A cópia está publicada no GitHub pela InfoAmazonia e traz o `wfsrequest.txt` original da ANP. Pelo cabeçalho do .dbf, é um instantâneo de **14/11/2024**.
   - Três verificações validam a cópia:
     - área calculada de 307,47 km², contra 307,51 km² no PD;
     - contrato 480000037959712, igual ao 48000.003795/97-12 do PD;
     - os 5 poços FZB com coordenadas de Braga Jr. et al. (2017) e os 5 poços d'água da Petrobras em Cidade da Esperança caem **dentro** do polígono.
2. **Figuras ANA/COGERH.** Foram lidas nos PDFs já baixados na rodada de Cacimba Funda e georreferenciadas pela grade UTM:
   - ANA, Figs. 4.72/4.73: escala 1:100.000, SAD69, erro de leitura de ±0,5 km;
   - COGERH, Fig. 4.2: figura de baixa resolução (≈ 4,5 px/km), erro de ±2 km.
3. **Cota.** Vem do modelo Copernicus GLO-30. Ele é um modelo de superfície (DSM), por isso foi calibrado com 7 poços de cota nivelada da COGERH.
4. **Distâncias e rumos** são cálculo próprio (haversine ou UTM). Partem da exportação SIAGAS de 01/12/2026 da rodada anterior e das fichas SIAGAS relidas nesta rodada.
5. **Arquivos salvos nesta pasta:**
   - `anp_campos_producao_recorte40km_snapshot2024-11-14.geojson`: polígonos ANP a até 40 km;
   - `anp_fazenda_belem_vertices_sirgas_utm24s.csv`: 322 vértices do polígono de Fazenda Belém;
   - `fig_ANA2010_4-73_isopacas_Acu_Cajazeiras_anotado.png` e `fig_ANA2010_4-72_isopacas_Jandaira_Cajazeiras_anotado.png`: figuras ANA com os pontos e os prolongamentos de falha plotados;
   - `fig_CPRM2003_mapa_geologico_CE_recorte_Cajazeiras.png`.

---

## 1. Posição de Cajazeiras em relação à Falha de Tiradentes (e Juremal) e às isópacas de Jandaíra e Açu – domínio delgado (W/NW), espesso (S/E) ou transição?

### Takeaway
Cajazeiras fica **fora** (≈ 11 km ao N) das áreas cobertas pelos mapas de isópacas da ANA e da Petrobras/COGERH. Fica, porém, **a NW do prolongamento da Falha de Tiradentes**, a 2,7–4,1 km dele, a mesma posição estrutural dos poços "delgados" 4JA-01 e Fronteira. Fica também **a W do prolongamento da Falha de Juremal**, a 2,3–4,3 km. Cacimba Funda, ao contrário, cai praticamente **sobre** o prolongamento de Juremal.

Nos mapas, as isópacas engrossam bruscamente de W para E justamente entre as colunas de Cajazeiras e de CF. **Classificação:** zona de **transição com afinidade ao domínio W/NW (delgado)**, certeza **média**. É mais delgado que CF, mas a Jandaíra é mais espessa que em 4JA-01.

### Cited Findings
**ANA (2010), Vol. III, Fig. 4.73 (isópacas da Formação Açu) e Fig. 4.72 (isópacas da Jandaíra)** — [ANA/Proágua, Projeto Chapada do Apodi, RF Vol. III Hidrogeologia, p. 141–142](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20III%20-%20Hidrogeologia.pdf)
- Características dos mapas: escala 1:100.000, SAD69, fuso 24, data de dezembro/2009. A legenda traz "Falhas mapeadas pela eletrorresistividade": Falha da Maisa, **Falha de Juremal** e **Falha de Tiradentes**.
- Classes de isópacas:
  - Açu: 200–250, 251–300, 301–350, 351–400, 401–450, 451–500, 501–550 e 551–600 m;
  - Jandaíra: 56–119, 120–183, 184–246, 247–309, 310–372, 373–436, 437–499 e 500–562 m.
- **Leitura georreferenciada própria:**
  - Limite norte da área de estudo: Cajazeiras está ≈ 11 km a NNE do ponto mais próximo desse limite. Os dois sítios ficam **fora** da área mapeada.
  - **Falha de Tiradentes (NE-SW):** atravessa Quixeré–Baraúna e termina no limite norte em ≈ E 662.000 / N 9.454.800 (SAD69), junto aos pontos A47/Sev 43 e à localidade "Tiradentes 2". Esse término fica **8,2 km a SSW de Cajazeiras** (rumo 213°). O segmento final tem direção N52–63°E.
  - **Falha de Juremal (NNE-SSW no trecho norte):** passa por 9-MOP-25-RN e termina no limite em ≈ E 665.600 / N 9.449.600, **12,1 km ao S de Cajazeiras**. O trecho final tem direção N15–25°E.
  - **Isópacas do Açu no limite norte (Fig. 4.73):**
    - a W de Juremal: 251–300 m junto ao término de Tiradentes (Sev 43, A47) e 301–350 m em A44, A45 e Sev 47;
    - a E de Juremal: 351–400 m em A43 e Sev 45 e 401–450 m em Montana e Lajedo.
  - **Isópacas da Jandaíra no limite norte (Fig. 4.72):**
    - a W de Juremal: 56–119 m a NW de Tiradentes, depois 120–183 m em Sev 47 e A44, e 184–246 m junto a Juremal;
    - **a E de Juremal: 373–436 m** em A43, Sev 45, Montana e Lajedo.
- Método das isópacas e Tabelas 4.56/4.57: as áreas e espessuras "foram estimadas por setor a partir dos mapas das figuras 4.72 e 4.73". A espessura média da Jandaíra por setor vai de **100 a 444 m**, crescendo de W para E — mesmo documento, p. 140.

**COGERH (2009), Fig. 4.2, isópacas Jandaíra (0–300 m) e Açu (200–550 m) "baseado em publicação da Petrobrás"** — [COGERH, Plano de Gestão Participativa dos Aquíferos da Bacia Potiguar, p. 93](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)
- A borda norte da figura fica em N ≈ 9.456.000–9.458.000, ou seja, **4–6 km ao S** dos sítios (leitura própria, ±2 km). Poços Petrobras plotados: 9-MOC-1-RN, 9-MOP-25-RN, 9-BA-1-RN, 1-SMO-1-RN, 1-REC-1-RN e 1-PR-1-CE.
- Amostragem própria de cor (matiz) na borda norte, de baixa precisão:

  | Coluna (E, SAD69) | Jandaíra (m) | Açu (m) |
  |---|---|---|
  | 656–663 mil | ≈ 60–120 | ≈ 355–410 |
  | **666,5 mil (coluna de Cajazeiras)** | **≈ 120–150** | **≈ 440–520** |
  | 669–671 mil (coluna de CF) | ≈ 110–190 | ≈ 450–530 |
  | 674–678 mil | ≈ 200–300 | ≈ 500–550 |

  O gradiente máximo (isolinhas NNE-SSW) passa entre E 663 e 671 mil.
- **Calibração com perfis medidos (cálculo próprio):**
  - Em 4JA-01, a figura dá Jandaíra ≈ 60–90 m, o que confere com a base medida a 73–80 m. Já o Açu da figura (≈ 360–385 m) fica ≈ 80–100 m acima do medido (280 m, de 80 a 360 m).
  - No MSA-02, a figura dá Jandaíra ≈ 190 m, contra 178 m medidos (36–214 m).
  - **O mapa Petrobras/COGERH superestima o Açu no setor W.**

**Perfis medidos, por domínio, com distância e rumo a partir de Cajazeiras (cálculo próprio)** — fichas SIAGAS ([4JA-01, 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007); [Fronteira, 2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479); [MSA-02, 2600000481](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000481); [4MO-28, 2600000433](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000433); [4MO-01, 2600000414](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000414); [Aroeira, 2600000477](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000477)):
- **Domínio delgado, a NW de Tiradentes:**
  - 4JA-01, a 6,0 km (243°): base da Jandaíra a 80 m, embasamento a 360 m;
  - Fronteira, a 7,6 km (232°): base da Jandaíra a 62 m; Açu não atravessado até 378 m.
- **Domínio espesso, a SE de Tiradentes e/ou a E de Juremal:**
  - Angico II e Angico I, a 9,8–10,2 km (190–201°): filtros entre 387 e 621 m;
  - MSA-02, a 11,2 km (153°): base da Jandaíra a 214 m;
  - 4MO-28, a 11,9 km (134°): base da Jandaíra a 248 m;
  - 4MO-01, a 13,0 km (187°): base da Jandaíra a 240 m, embasamento a 645 m;
  - Aroeira, a 13,2 km (192°): base da Jandaíra a 183,2 m.

**Poços rasos com perfil a 2–3 km de Cajazeiras (calcário a ≥ 100 m):**
- [2300030998](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030998), Frutanor, 2,3 km WNW, 100 m: calcário decomposto 0–28; calcário 28–50; **calcário fraturado 50–100**. Teste de 05/03/2017: NE 34,84 m, Q 75 m³/h, Qe 37,5 m³/h/m.
- [2300030999](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030999), 2,75 km W, 100 m: calcário decomposto 0–20; calcário 20–48; **fraturado 48–100**. Qe 320 m³/h/m.
- [2300031001](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031001), 2,9 km W, 104 m: calcário decomposto 0–18; calcário 18–52; **calcário fragmentado 52–104**. Qe 615 m³/h/m.
- [2300030982](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030982), 2,0 km W, 80 m: calcário 0–80, fraturado a partir de 45 m. Qe 341 m³/h/m.
- [2300031038](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031038), 2,8 km N, 100 m: calcário 0–100. Perfil e teste são **idênticos** aos do 2300030998, o que indica provável cadastro duplicado.
- [2300031036](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031036), 2,8 km N: areia fina vermelha 0–16; calcário 16–28; argila amarela 28–34; calcário 34–50.

### Inferências
- **Posição estrutural (cálculo próprio):**

  | Lineamento (prolongado) | Cajazeiras | Cacimba Funda |
  |---|---|---|
  | Tiradentes, direção N52–63°E | **2,7–4,1 km a NW** | 0,5–2,7 km a NW |
  | Juremal, direção N15–25°E | **2,3–4,3 km a W** | de 1,9 km a E até 0,5 km a W (sobre a linha) |

  Na mesma métrica, 4JA-01 fica ≈ 4,0 km e Fronteira ≈ 2,7 km a NW da linha de Tiradentes. Os prolongamentos são **extrapolações geométricas** de 8–12 km além do fim mapeado. Certeza baixa quanto ao traço; média quanto ao lado relativo, porque os perfis medidos confirmam o contraste delgado/espesso dos dois lados.
- **Domínio:** transição, mais próxima do domínio W/NW. Certeza média. Três observações sustentam isso:
  1. Lado estrutural igual ao de 4JA-01 e Fronteira.
  2. Mapa Petrobras na coluna de Cajazeiras com Jandaíra ≈ 120–150 m, metade do valor a E de CF.
  3. Os poços de 80–104 m a 2–3 km ainda estão em calcário. A base da Jandaíra está **abaixo da cota ≈ -80 m** (terreno de 20 m menos 100 m), enquanto em 4JA-01 está a ≈ -51 a -58 m. Há, portanto, espessamento gradual para NE/E, coerente com o mergulho suave da Jandaíra "em direção ao Oceano Atlântico" ([Stein et al., 2010](https://aguassubterraneas.abas.org/asubterraneas/article/download/22890/15036/82809)).
- **Diferença em relação a CF:** os dois sítios estão a só 4,55 km, mas CF fica sobre o prolongamento de Juremal, o lineamento que nos mapas da ANA separa Jandaíra de 120–246 m (W) de Jandaíra de 373–436 m (E). Isso explica, em parte, por que a coluna de CF foi projetada mais espessa. É uma inferência de certeza baixa e deve ser testada com TDEM ou SEV transversais ao lineamento.
- **Conflito de fontes:** os valores absolutos das isópacas ANA (baseadas em SEV) para a Jandaíra a E de Juremal (373–436 m) superam o medido no MSA-02 (178 m) e no MSA-01 (222 m). Para espessura, **prevalecem os perfis de poço**; os mapas servem como indicador de tendência e de posição dos degraus.

### Gaps
- Nenhum mapa de isópacas ou estrutural cobre o próprio ponto. A ANA para ≈ 11 km ao S, e a figura COGERH/Petrobras, 4–6 km ao S.
- Não foi possível obter o mapa de eletrorresistividade da ANA com as SEVs mais próximas (A43–A47, Sev 43/45/47). O relatório SGB de eletrorresistividade da Bacia Potiguar cobre outra área, Upanema–Afonso Bezerra/RN ([SGB, potiguar_eletrorresistividade.pdf](https://rigeo.sgb.gov.br/bitstream/doc/10564/9/potiguar_eletrorresistividade.pdf)).
- Os traços de Tiradentes e Juremal a N do limite da área ANA não foram verificados em campo nem por geofísica.

---

## 2. Coluna estimada em Cajazeiras (cobertura, Jandaíra, Açu pelítico superior, Açu arenoso inferior, Açu-1, embasamento)

### Takeaway
A coluna esperada é mais rasa que a de CF:
- cobertura delgada de 0 a ~10 m (até 20 m);
- **Jandaíra cárstico até ~120 m** (faixa de 100–150 m);
- **Açu superior pelítico até ~260 m** (220–300 m);
- **arenitos do Açu inferior até ~400 m** (350–460 m);
- **embasamento a ~440 m** (380–520 m).

Para CF, o relatório projetou Jandaíra até ~150 m (100–250 m) e embasamento a 500–650 m. Em Cajazeiras, o poço de orçamento é de **~420–480 m**, contra ~500 m em CF. A certeza é baixa nas cotas e média na ordem das camadas.

### Cited Findings
**Perfis de referência (distância e rumo a partir de Cajazeiras, cálculo próprio):**

| Poço (fonte) | Dist./rumo | Terreno DEM (m) | Base cobertura/Jandaíra (m) | Açu pelítico/heterolítico (m) | Arenitos limpos / filtros (m) | Embasamento (m) |
|---|---|---|---|---|---|---|
| 4JA-01-CE Bernardo Marinho ([SIAGAS 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007)) | 6,0 km WSW (243°) | 21,8 | solo 0–1,5; calcário com siltito até 73; "Jandaíra 0–80" | siltitos marrons micáceos, arenito fino calcífero e argilas 73–244 | arenito grosso quartzoso 244–276, 288–293, 299–329; conglomerático 335–344; argila avermelhada 344–360; filtros 243,6–344 | **360** (decomposto 360–371) |
| Fronteira/MAISA ([SIAGAS 2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479)) | 7,6 km SW (232°) | 25,9 | Jandaíra 0–62 | — | filtros 254–359,4 | > 378 |
| Campos Verdes ([SIAGAS 2300022000](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022000)) | 6,8 km WNW (287°) | 29,8 | "Grupo Barreiras 0–150: areia argilosa… cor cinza escuro" | — | filtro 120–150 | — |
| Lagoa do Mato ARA/CE/089, Petrobras ([SIAGAS 2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273)) | 10,1 km NNW (334°) | 67 | marga/calcarenito 0–78,5 | arenito intercalado com calcarenito 78,5–165 | arenito 165–233; filtros 162–179 e 190,8–224,7; cimentação 0–162 | — |
| Cidade da Esperança ARA/CE/122, Petrobras ([SIAGAS 2300031297](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031297)) | 15,6 km NNW (339°) | 56 | calcarenito 0–64 | argilito verde com arenito 64–136 | arenitos finos a grossos **calcíferos, "porosidade fechada" a regular**, 136–429; filtro 225–324 | **429** |
| Piezômetros FZB ([Stein et al., 2010](https://aguassubterraneas.abas.org/asubterraneas/article/download/22890/15036/82809)) | ≈ 14,3 km NNW (342°) | ~65–70 | Barreiras 9–19; Jandaíra com 58–76 de espessura | topo do Açu ≈ 85–90 em folhelhos marrons | — | — |
| 7-FZB-434/435/436/438-CE ([CPRM, Projeto Fazenda Belém, 1987](https://rigeo.sgb.gov.br/handle/doc/3809)) | dentro do campo (≥ 11 km) | — | — | — | óleo nos últimos metros testemunhados | **351–409** |

- Coluna média de Fazenda Belém: Açu-4 com 70 m (pelítico, "aquiclude"), Açu-3 com 100 m, Açu-2 com 80 m e Açu-1 com 120 m. O aquífero corresponde a Açu-2 + Açu-3, e o topo pelítico do Açu-1 isola os arenitos com óleo da base — [Braga Jr., Melo & Diniz Filho, 2017](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725).

**Poços profundos perto de Cajazeiras, todos sem perfil, filtros ou química no SIAGAS:**
- [2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053), Sítio Cajazeiras/Frutanor, **3,65 km N** (0°), DEM 48,9 m:
  - profundidade de **485,5 m**, boca de 8";
  - teste de 04/10/2018: NE 137,17 m, ND 209,73 m, Q 250 m³/h, Qe 3,445 m³/h/m;
  - outorga COGERH 5971520/2018.
- [2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276), Sítio Cajazeiras/DT Mata Fresca/Frutanor, **4,94 km NNW** (337°), DEM 45,7 m:
  - profundidade de **340 m**;
  - teste de 20/09/2018: NE 116,79 m, ND 180,3 m, Q 50,8 m³/h, **Qe 0,8 m³/h/m**.
- [2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799), ARA/CE/014, Cajazeiras/J. Maurício P. de Oliveira, 4,33 km NNW (331°):
  - profundidade de **466 m**;
  - "Não instalado" no recenseamento de 1998; sem dados.
- [2300012805](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012805), COPAN, 4,33 km NE (42°): 560 m, Q 14 m³/h.
- Vitamais: 500 m a 5,2 km ENE e a 6,3 km E ([2300031031](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031031); [2300030987](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030987)).

**Poços rasos junto ao ponto (≤ 1 km, recenseamento de 1998 e outorgas COGERH)** — [exportação SIAGAS, pesquisa por área](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php):
- Profundidades de 30–80 m: [ARA/CE/034](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013142) com 40 m a 0,10 km; [ARA/CE/032](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012943) com 80 m a 0,19 km; [ARA/CE/029](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012831) com 60 m a 0,33 km.
- NE de 9–17,5 m nas outorgas de 2014–2019 (poços de 30–50 m).
- Poços Frutanor de 60–65 m a 0,6–0,8 km:
  - [2300030957](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030957): NE 35,76 m, Q 84 m³/h, Qe 38,9 m³/h/m (27/02/2014);
  - [2300030958](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030958): NE 26 m, Q 75 m³/h, Qe 150 m³/h/m.
- Nenhum desses poços passa de 80 m. Num raio de 3 km, nenhum ponto SIAGAS tem 150 m ou mais (cálculo próprio sobre 91 pontos).

### Inferências
**Coluna estimada em Cajazeiras** (síntese própria; profundidades a partir do terreno, cota ≈ 14–16 m; ver Q4):

| Unidade | Topo (m) | Base (m) | Central (m) | Litologia esperada | Função | Certeza |
|---|---|---|---|---|---|---|
| Cobertura (NQc: colúvio/espraiamento aluvial; areia fina avermelhada, argila; calcário decomposto) | 0 | 0–20 | ~10 | areia fina, argila plástica, calcário alterado | aquitarde ou aquífero pobre | média |
| Formação Jandaíra (calcários e calcarenitos; siltitos e folhelhos intercalados; zona fraturada e cárstica, nos poços vizinhos entre 45 e 104 m) | 0–20 | **100–150** | ~120 | calcário, calcarenito, dolomito; siltito marrom na base | aquífero livre, salobro e duro; perda de circulação | média (o piso de ≥ 95 m é bem suportado; o teto de 150 m vem do mapa Petrobras) |
| Açu superior pelítico/heterolítico (Açu-4 ± Açu-3 superior) | 100–150 | **220–300** | ~260 | siltitos marrons micáceos, argilitos verdes, folhelhos, arenitos finos calcíferos | **selo** a isolar | baixa-média |
| **Açu inferior arenoso (Açu-3/Açu-2) – alvo** | 220–300 | **350–460** | ~400 | arenitos grossos quartzosos e conglomeráticos (tipo 4JA-01 244–344 m); risco de arenitos calcíferos "fechados" (tipo Cidade da Esperança) | aquífero confinado | baixa |
| Açu basal (Açu-1: argila avermelhada / arenito basal) | 350–460 | 380–520 | — | argila avermelhada (4JA-01, 344–360 m) e arenito basal | não penetrar | baixa |
| Embasamento cristalino (gnaisse-migmatito, topo decomposto ~10 m) | **380–520** | — | ~440 | — | fora do alcance útil | baixa |

**Como a coluna foi montada (cálculo próprio):**
- **Base da Jandaíra:**
  - Nos poços Frutanor a 2–3 km W e N, o calcário continua até 80–104 m, com terreno a 20–38 m. A base está, portanto, abaixo das cotas -62 a -80 m, o que dá **≥ 77–95 m** de profundidade em Cajazeiras se a base for horizontal.
  - Em 4JA-01 a base está a -51/-58 m; no mapa Petrobras, a ≈ 120–150 m na coluna de Cajazeiras, 6 km ao S.
  - Daí a faixa de **100–150 m**.
- **Topo dos arenitos limpos:**
  - Em 4JA-01, a seção pelítica tem 171 m (73–244 m). Em Fazenda Belém, o Açu-4 tem 70 m; em Cidade da Esperança, os argilitos vão de 64 a 136 m.
  - Somando 100–170 m de pelitos à base da Jandaíra, o topo dos arenitos fica a **≈ 220–300 m**.
- **Embasamento:**
  - Em 4JA-01, a 6 km, está na cota -338 m. Com espessamento para E/NE, chega a ≈ -370/-500 m em Cajazeiras, ou seja, **≈ 380–520 m** de profundidade.
  - O poço de 485,5 m a 3,65 km N, com terreno de ~47 m, chega à cota ≈ -437 m com Qe de 3,45, o que sugere sedimento até ≳ 450 m ali, se não tocou o embasamento.
  - O mapa Petrobras corrigido em -90 m dá ≈ 470–550 m a 6 km S.
- **Peso dos dois poços Frutanor:**
  - O de 340 m (4,94 km NNW) tem Qe 0,8, quatro vezes menos que o de 485,5 m (Qe 3,45). É o mesmo padrão já visto em CF: **completações que alcançam o Açu inferior rendem mais**.
  - Para a Prefeitura, isso aponta um poço que chegue a **≈ 420–480 m**, parando acima do Açu-1 ou do embasamento, que devem ser definidos por perfilagem num furo-piloto.
- **Nível estático esperado no Açu (cálculo próprio):**
  - As cargas de 2018 são ≈ -88/-90 m no poço de 485,5 m (terreno ~47 m; NE 137,17) e ≈ -73 m no de 340 m (terreno ~44 m; NE 116,79).
  - Isso dá **NE ≈ 87–105 m** em Cajazeiras em 2018, provavelmente 100–120 m em 2026, se o declínio regional de ~2 m/ano do relatório de CF continuar.
  - Em 1977, o 4JA-01 era **surgente**, com vazão livre de 28,7 m³/h ([SIAGAS 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007)).
- **Comparação com CF.** Em Cajazeiras, a base da Jandaíra deve ficar ≈ 30–100 m mais rasa e o embasamento ≈ 60–150 m mais raso. Com isso:
  - o revestimento cego e cimentado até a base do selo fica em ≈ 220–300 m, contra 200–350 m em CF;
  - a profundidade total cai cerca de 20–80 m.

### Gaps
- Não há perfil litológico a menos de 6 km. Os três poços de 340–485,5 m a 3,6–4,9 km (Frutanor, ARA/CE/014) não têm perfil nem filtros no SIAGAS. São **a informação mais valiosa e barata** e devem ser pedidos à Frutanor e à COGERH (processos de outorga 5971520/2018 e 5971792/2018).
- Não há geofísica (TDEM/SEV) no ponto. A espessura do selo e o topo dos arenitos têm incerteza de ±50–75 m.
- O poço Campos Verdes registra "Grupo Barreiras 0–150" com areia argilosa cinza-escura. Isso é incompatível com os vizinhos, que têm calcário a partir de 0–20 m, e provavelmente é erro de descrição; o dado não foi usado.

---

## 3. Campo de Fazenda Belém: Cajazeiras está dentro ou fora do polígono da ANP? Distâncias, poços FZB, poços de água, injeção e descarte

### Takeaway
Cajazeiras está **FORA** do polígono da área de desenvolvimento de Fazenda Belém, a **11,0 km** da borda mais próxima (rumo 320°). Cacimba Funda também está fora, a **12,4 km** da borda (rumo 0°). Isso **substitui** a estimativa anterior de "5–15 km", que tinha certeza baixa-média; a nova tem certeza **alta** para o instantâneo de 14/11/2024.

Nenhuma parte do campo fica a menos de 10 km de Cajazeiras. Não há poço FZB publicado a menos de 12,9 km. Os 71 injetores e o descarte em subsuperfície estão dentro do campo, portanto a mais de 11 km.

### Cited Findings
**Polígono oficial (camada ANP `CAMPOS_PRODUCAO_SIRGAS`, via exportação WFS SHAPE-ZIP)** — [ANP, Shapefile de dados (link do WFS)](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/dados-tecnicos/shapefile-de-dados); cópia lida em [InfoAmazonia, unid_geojornalismo/2025_03-reservas_petroleo/data-raw/campos (GitHub)](https://github.com/InfoAmazonia/unid_geojornalismo/tree/HEAD/2025_03-reservas_petroleo/data-raw/campos). O `wfsrequest.txt` aponta para `https://gishub.anp.gov.br/geoserver/BD_ANP/ows?...typeName=BD_ANP%3ACAMPOS_PRODUCAO_SIRGAS...&outputFormat=SHAPE-ZIP`, e o .dbf é datado de 14/11/2024.

Atributos do registro de Fazenda Belém:

| Atributo | Valor |
|---|---|
| NOM_CAMPO | "FAZENDA BELÉM CE" |
| Operador | 3R RNCE S.A. |
| Contrato | 480000037959712 (Rodada 0) |
| Área (atributo) | 308 km² |
| Bacia | Potiguar |
| Etapa | Produção |
| Fluido | óleo |
| Descoberta / início | 28/03/1980 / 30/06/1980 |
| Ambiente | terra |

O mesmo operador e o mesmo contrato constam do [PD ANP 2025](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/desenvolvimento-e-producao/pd/belem.pdf/@@download/file).

**Geometria (cálculo próprio):**
- 322 vértices; área de **307,47 km²** em UTM 24S, contra 307,51 km² no PD.
- Extensão de lat -4,79205 a -4,62538 e lon -37,65659 a -37,43784, ou E 648.984–673.281 / N 9.470.155–9.488.574 (SIRGAS UTM 24S).
- A borda sul (N 9.470.155) fica ≈ 8,5 km ao N de Cajazeiras.

**Distâncias à borda (cálculo próprio, UTM 24S):**

| Ponto | Dentro? | Distância à borda | Ponto mais próximo da borda | Rumo |
|---|---|---|---|---|
| **Cajazeiras** | **não** | **11,04 km** | lat -4,79205 / lon -37,56284 (E 659.381 / N 9.470.155) | 320° |
| **Cacimba Funda** | **não** | **12,36 km** | lat -4,75039 / lon -37,45840 (E 670.976 / N 9.474.737) | 0° |

- Área do campo a até 10, 12, 15 e 20 km de Cajazeiras: **0**; 1,4; 34,2 e 151,4 km².

**Outros campos (mesma camada; distâncias de Cajazeiras / CF):**
- Icapuí (3R RNCE, 37 km²): 15,9 / 13,2 km;
- Mossoró: 32,7 / 32,2 km;
- Canto do Amaro: 33,5 / 31,5 km;
- Pajeú: 35,3 / 36,0 km;
- Serra Vermelha: 42,9 / 39,0 km.

**Validação, teste ponto-em-polígono (cálculo próprio):**
- Os poços 3-FZB-73, 7-FZB-72, 7-FZB-60, 7-FZB-31 e 3-FZB-14, com coordenadas em [Braga Jr. et al., 2017, Tab. 1](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725), caem **dentro** do polígono, a 0,3–2,4 km da borda.
- Os poços d'água da Petrobras em Cidade da Esperança ([2300031297](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031297), [2300032907](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032907), [2300032910](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032910), [2300030938](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030938), [2300037280](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300037280); 270–441 m) também caem **dentro**.

**Poços FZB e da Petrobras a até ~10–16 km de Cajazeiras (cálculo próprio):**
- Poços de petróleo com coordenadas publicadas, os mais próximos:
  - 3-FZB-73-CE: 12,9 km, rumo 313°;
  - 7-FZB-72-CE: 14,2 km;
  - 7-FZB-60-CE: 15,5 km;
  - 7-FZB-31-CE: 16,4 km;
  - 7-FZB-43-CE: 17,3 km;
  - 3-FZB-14-CE: 17,9 km.
  - Fonte: [Braga Jr. et al., 2017](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725).
  - **Nenhum fica a menos de 10 km.**
- Poços d'água da Petrobras ou associados:
  - **Lagoa do Mato ARA/CE/089** ([2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273)): 233 m, a 10,1 km NNW, fora do polígono, a 1,7 km da borda;
  - "Belém" ICP/CE/040 ([2300009530](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300009530)): 470 m, a 15,7 km N, fora, a 0,96 km da borda, CE 641 µS/cm;
  - Cidade da Esperança: 15,6–18,5 km, dentro do campo.
- Os poços 7-FZB-434/435/436/438-CE (CPRM, 1987) atingiram o embasamento a 351–409 m e mostraram óleo nos últimos metros. Não têm coordenadas publicadas, mas são poços de desenvolvimento, portanto dentro do campo ([RIGeo doc/3809](https://rigeo.sgb.gov.br/handle/doc/3809)).
- As tabelas públicas de poços da ANP de 2019 a 2023 somam 852 poços e **não contêm nenhum poço do CE**; os mais próximos listados são de Canto do Amaro/RN, a ≥ 38 km ([ANP, pocos-publicos-2023.csv](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/arquivos/arquivos-acervo-de-dados-tecnicos/pocos-publicos-2023.csv) e equivalentes de 2019–2022).

**Injeção e descarte:**
- PD 2025: 973 poços perfurados, 262 produtores e **71 injetores** (03/2025). A recuperação usa "injeção de água e a injeção de vapor", e a água vai da ETA "para os geradores de vapor e/ou para o descarte em subsuperfície" — [ANP, PD 2025](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/desenvolvimento-e-producao/pd/belem.pdf/@@download/file).
- PD 2016: "a água é reinjetada no campo ou utilizada para geração de vapor" — [ANP, PD 2016](https://www.gov.br/anp/pt-br/assuntos/exploracao-e-producao-de-oleo-e-gas/desenvolvimento-e-producao/pd/fazenda_belem-rn.pdf).
- A captação de água no Açu (Açu-2/3) para vapor se consolidou nos anos 1990, com rebaixamento de até ~110 m nos poços de captação — [Braga Jr. et al., 2017](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725).

### Inferências
- **Fora do campo, com certeza alta**: o resultado é robusto a erros de vários quilômetros, porque a margem é de 11 km.
- **Interferência direta do campo em Cajazeiras: baixa.**
  - A captação, a injeção e o descarte ficam ≥ 11 km ao N/NW. Os poços de captação conhecidos estão a 15,5–16,4 km.
  - O cone de rebaixamento do Açu é **regional**, como já concluído para CF (Vitamais, Frutanor e Famosa). Os NE de 117–137 m dos poços Frutanor de 2018 vizinhos de Cajazeiras mostram que os irrigantes próximos pesam mais que o campo.
  - Certeza média.
- **Óleo:** fora do campo, o risco de encontrar óleo no Açu-1 é baixo, mas não nulo. Os contatos óleo/água no Açu são inclinados e extensos (até 31 km, segundo [Gushiken & Siqueira, 2008](https://aguassubterraneas.abas.org/asubterraneas/article/download/23407/15493)). Mantém-se a recomendação de parar acima do Açu-1 e perfilar. Certeza média.
- **Cacimba Funda:** a distância de 12,4 km à borda corrige o relatório anterior, que dizia 5–15 km. A afirmação "provavelmente fora" passa a "fora".

### Gaps
- A camada de poços da ANP (`POCOS_SIRGAS`, `Pocos_Publicos`, `Pocos_Confidenciais` no gishub) e a CDP/BDEP continuam inacessíveis. Não foi possível listar poços exploratórios antigos (1-/3-/4-) eventualmente situados **fora** do polígono a menos de 10 km, nem a posição dos 71 injetores e dos poços de descarte.
- O instantâneo é de 14/11/2024. Uma revisão posterior do ring-fence, por exemplo no PD de 05/2025, não pôde ser checada no WFS ao vivo; o PD 2025 mantém os 307,51 km².
- Não se sabe em que unidade é feito o descarte em subsuperfície. Isso deve ser perguntado ao operador (3R RNCE, grupo Brava) e à ANP.

---

## 4. Unidade aflorante e terreno em Cajazeiras (mapa CPRM 1:500.000, cota, risco cárstico, dunas e aluviões)

### Takeaway
No Mapa Geológico do Ceará 1:500.000, Cajazeiras (e também CF) cai na unidade **NQc: coberturas sedimentares de espraiamento aluvial e coluviões**, e não no Grupo Barreiras. Essa cobertura é delgada sobre o **calcário Jandaíra sub-aflorante**: nos poços a 2–3 km, há calcário decomposto a partir de 0–20 m.

O ponto está num **fundo de vale raso, de direção E-W**, com **cota de ≈ 14–16 m** (central ~14,5 m), 15–35 m abaixo dos interflúvios. A Jandaíra aflora (K2apj) a ≈ 6,3 km a W/WSW. Não há dunas. Aluvião pode existir, mas não está mapeado e seria delgado. O risco cárstico é **médio**: perda de circulação e cavidades entre 0 e 150 m.

### Cited Findings
**Mapa Geológico do Estado do Ceará 1:500.000** (Cavalcante et al., 2003, CPRM) — [RIGeo doc/2355](https://rigeo.sgb.gov.br/handle/doc/2355); [PDF do mapa](https://rigeo.sgb.gov.br/bitstreams/537e1d3e-9b70-45cb-9760-934fadd6a71a/download)
- **Georreferenciamento próprio**: graticule de 1° = 504,24 pt, projeção geográfica.
- A cor no ponto (RGB 228/199/84) coincide com a de **NQc**: "Coberturas sedimentares de espraiamento aluvial (inclui capeamentos de planaltos e coluviões holocênicas): sedimentos argilo-arenosos e areno-argilosos, de tons alaranjado… certos locais, cascalhosos e laterizados na base (geralmente, o cimento é argiloso e ferruginoso) / fluvial".
- CF cai na mesma unidade.
- Unidades da legenda pertinentes à área:
  - **K2apj**, Formação Jandaíra: "calcários esbranquiçados, homogêneos, em parte litográficos e ritmicamente intercalados com margas friáveis; intercalações de folhelhos, siltitos…";
  - **K2apa**, Formação Açu: "arenitos cinzentos e avermelhados, de granulação fina a média localmente conglomeráticos, interestratificados com siltitos cinzentos… calcíferos ou não e folhelhos cinza-escuros e amarronzados";
  - **ENb**, Grupo Barreiras indiviso;
  - **Q2a**, aluviões;
  - **Qd/Q2e**, eólicos litorâneos.
- **Distâncias medidas no mapa (cálculo próprio):**
  - polígono K2apj mais próximo: **≈ 6,3 km W/WSW** de Cajazeiras, na região de Bernardo Marinho; para CF, ≈ 10,9 km;
  - eólicos Q2e/Qd: só na costa de Icapuí/Ibicuitaba, a **≳ 20 km**;
  - uma drenagem intermitente (traço azul) passa **≈ 0,6 km ao S** do ponto e segue para E, rumo a CF e Mata Fresca;
  - a divisa CE/RN fica ≈ 3,7 km ao S nesse mapa. Na base IBGE 2005 da [ANA, Fig. 4.73](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20III%20-%20Hidrogeologia.pdf), fica ≈ 2,6 km ao S (leitura própria). As bases divergem.

**Cota do terreno:**
- Modelo: [Copernicus DEM GLO-30, tile S05 W038](https://copernicus-dem-30m.s3.amazonaws.com/Copernicus_DSM_COG_10_S05_00_W038_00_DEM/Copernicus_DSM_COG_10_S05_00_W038_00_DEM.tif) (DSM).
- **Valor no ponto: 16,2 m**, com 11–23 m num raio de 250 m e 10,7–31 m num raio de 1 km.
- Calibração contra 7 poços de cota nivelada da [COGERH (2009), Tab. 4.1](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf):
  - o DSM fica +0,6 a +2,5 m acima do nivelado, com média de **+1,7 m** (cálculo próprio);
  - exemplos: COG/ARA/0014 (22,26 nivelado, 23,1 DSM), COG/ARA/0012 (21,03; 23,5), COG/ARA/0003 (15,19; 17,1), COG/ARA/0105 (11,57; 14,1);
  - **cota estimada em Cajazeiras: ≈ 14,5 m (14–16 m).**
- Poços nivelados mais próximos:
  - **COG/ARA/0014**, a 1,54 km E: cota 22,26 m, 79,03 m de profundidade, NE 16,10 m, Q 100 m³/h, carga de 6,16 m em 03/10/2008;
  - COG/ARA/0012, a 2,61 km E: cota 21,03 m, 60 m, NE 14,95 m.
  - Fonte: [COGERH 2009, Tab. 4.1/4.2](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf).
- **Relevo (DSM, grade de 500 m, cálculo próprio):**
  - vale E-W com fundo a 13–18 m, descendo para E (11–12 m a 1–2 km E/SE);
  - encostas a 30–35 m a ±2 km N/S e tabuleiro a 45–57 m a 3,5–9 km N, rumo a Fazenda Belém;
  - nenhuma depressão fechada visível na resolução de 30 m.

**Indícios de carste e de cobertura nos poços vizinhos** (fichas SIAGAS citadas na Q1):
- calcário decomposto de 0 a 15–28 m;
- calcário fraturado ou fragmentado de 45–52 m até 80–104 m;
- capacidades específicas muito altas, de 37 a 615 m³/h/m;
- em [2300031036](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031036), areia fina vermelha de 0 a 16 m e argila amarela de 28 a 34 m.

Em Fazenda Belém, o contato Barreiras/Jandaíra é "fortemente irregular e ruiniforme", com pontos suscetíveis a abatimentos identificados pela Petrobras — [Stein et al., 2010](https://aguassubterraneas.abas.org/asubterraneas/article/download/22890/15036/82809). Ao S (MAISA/CPRM), há cavernas de 15 a 230 m — [SIAGAS 2600000433](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000433); [SIAGAS 2600000414](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000414).

### Inferências
- **Unidade aflorante (certeza média-alta):** NQc delgado, de 0 a ~10–20 m, formado por colúvio e espraiamento argilo-arenoso, sobre Jandaíra sub-aflorante. O Barreiras (ENb), propriamente dito, não está mapeado no ponto.
- **Aluvião (certeza baixa):** por estar no fundo de vale, o ponto pode ter alguns metros de sedimento aluvial-coluvial argiloso. Isso não muda a coluna profunda, mas recomenda-se revestimento de boca e selo sanitário. **Dunas: ausentes**, com certeza alta.
- **Risco cárstico (certeza média):**
  - **Na perfuração:** é alto o risco de perda total ou parcial de circulação e de cavidades na zona fraturada (≈ 45–150 m). Convém prever revestimento de superfície e, se preciso, cimentação por estágios.
  - **Na superfície:** o risco de colapso é baixo a médio. Não há depressões fechadas na escala de 30 m, mas fundos de vale em carste podem coincidir com zonas de dissolução. A praça da sonda deve ser inspecionada (GPR/eletrorresistividade rasa) se houver dolina ou sumidouro local.
- **Cota para projeto:** adotar ≈ 14,5 m até o nivelamento GNSS. Ela é ≈ 0,5–2,5 m menor que a de CF (DSM de 17,1 m, cota de ~15 m).

### Gaps
- O shapefile GeoSGB (Litoestratigrafia CE) não foi consultado, porque `geoportal.sgb.gov.br` está bloqueado. A atribuição NQc vem da cor do PDF vetorial, com certeza média-alta.
- Não há nivelamento no próprio ponto. O DSM inclui vegetação e edificações.
- Não há inventário de dolinas ou cavidades para o distrito de Mata Fresca. O mapa de feições cársticas da ANA (Figs. 4.75–4.76) não cobre o ponto.

---

## 5. Qualidade esperada da água do Açu no domínio W/NW (Fe, Mn, H₂S, pH, salinidade, temperatura)

### Takeaway
Se o poço for bem isolado, o Açu inferior do setor W/NW deve dar água **doce, sódica bicarbonatada-cloretada**:
- CE ≈ 340–720 µS/cm;
- STD ≈ 220–550 mg/L;
- pH 7–8,8;
- dureza baixa.

Os riscos de qualidade concentram-se em quatro situações:
1. **Açu superior ou heterolítico de baixa vazão** (Lagoa do Mato, 10 km NNW): Fe 3,16 mg/L, Mn 0,35 mg/L, pH 10,1 e odor sulfídrico. Isso provavelmente foi agravado por desenvolvimento deficiente e por contaminação por cimento.
2. **Sódio próximo de 200 mg/L.**
3. **Mistura com a Jandaíra**, que tem CE de ≈ 1.320–1.450 µS/cm em Cajazeiras.
4. **Temperatura de ≈ 36–42 °C** nos filtros.

A certeza é média para a salinidade e baixa para Fe/Mn/H₂S.

### Cited Findings
**Açu no setor W/NW (fichas SIAGAS; distância e rumo a partir de Cajazeiras, cálculo próprio):**

| Poço | Distância / rumo | Profundidade / filtros | Química | Teste |
|---|---|---|---|---|
| Serra Dantas CAG/JAG0040, Assentamento Bernardo Marinho I ([2300022828](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022828)) | 10,8 km W (268°) | 154 m | **CE 342 µS/cm, pH 8,8, temperatura 32,6 °C, resíduo seco 222 mg/L** | NE 56 m, Q 15 m³/h (2008) |
| Campos Verdes ([2300022000](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022000)) | 6,8 km WNW | 150 m; filtro 120–150 m | CE 683 µS/cm, resíduo seco 444 mg/L (21/08/2009) | Q 7 m³/h, Qe 0,2 |
| Fronteira/MAISA ([2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479)) | 7,6 km SW | filtros 254–359 m | CE 712 µS/cm, pH 7 | Q 313 m³/h (1995) |
| "Belém" ICP/CE/040 ([2300009530](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300009530)) | 15,7 km N | 470 m | CE 641 µS/cm, resíduo seco 417 mg/L (1998) | — |

**Lagoa do Mato, ARA/CE/089, Petrobras** ([2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273)), a 10,1 km NNW:
- Construção: 233 m; filtros 162–179 e 190,8–224,7 m; cimentação de 0 a 162 m.
- Teste: Q 2 m³/h, Qe 0,083 m³/h/m.
- Química de 23/08/1999:
  - CE 1.577 µS/cm, **pH 10,1, odor sulfídrico**, cor 150, turbidez 32 uT;
  - **Fe 3,16 mg/L, Mn 0,35 mg/L**;
  - Na 195 mg/L, **K 181 mg/L**, Cl 394 mg/L;
  - NO₃ 22,2 mg/L, **NO₂ 4,89 mg/L**;
  - alcalinidade 74 mg/L, dureza 25 mg/L, SO₄ 11 mg/L, oxigênio consumido 15 mg/L.

**Fazenda Belém (9 poços no Açu)** — [Braga Jr. et al., 2017, Tab. 3](https://aguassubterraneas.abas.org/asubterraneas/article/download/28674/18725):
- Na 131,8–205 mg/L, Cl 45–154 mg/L, HCO₃ 228–352 mg/L;
- tipo "bicarbonatada-cloretada – sódica";
- STD estimado de ≈ 320–590 mg/L (cálculo próprio da rodada anterior).

**Chapada do Apodi (12 poços no Açu)** — [ANA, RF Vol. IV](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20IV%20-%20Hidrogeoquimica%20e%20Vulnerabilidade.pdf):
- STD com mediana de 495 mg/L;
- pH de **7,2 a 8,4**;
- "Nenhum teor de ferro foi detectado".

**Baixo Jaguaribe** — Nascimento et al., [RAS 35(1), DOI 10.14295/ras.v35i1.30035](https://aguassubterraneas.abas.org/asubterraneas/article/download/30035/19430):
- Açu, n = 3: pH médio 7,77, Cl 181 mg/L, dureza total 95 mg/L, STD 539 mg/L.
- Jandaíra, n = 7: pH 7,83, Cl 222 mg/L, dureza total 809 mg/L, STD 1.028 mg/L.
- Os autores escrevem que "o aquífero Açu as águas apresenta as menores concentrações de STD" e que é do tipo "Bicarbonato-sódico, de origem continental meteórica… no geral adequadas para potabilidade".
- No perfil do Baixo Jaguaribe, o Açu tem 80–180 m, "sobreposta em até 80 metros pela formação Jandaíra".

**Sistema raso em Cajazeiras, para comparação** ([exportação SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php); fichas [2300013142](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013142), [2300012943](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012943), [2300012831](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012831), [2300013148](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013148)):
- Poços de 30–80 m a ≤ 1 km, coletados em 14/08/1998: **CE 1.318–1.450 µS/cm** e resíduo seco de 898–933 mg/L.
- Mais longe, ARA/CE/040 (60 m, 1,4 km) tem CE 1.922 µS/cm e resíduo seco 1.249 mg/L; ARA/CE/046 (42 m, 1,5 km) tem CE 2.670 µS/cm.

**Temperatura:** o gradiente geotérmico no bloco oeste do Ceará é de 33,65 ± 6,90 °C/km — [SBGf, 11º CISBGf](https://sbgf.org.br/mysbgf/eventos/expanded_abstracts/11th_CISBGf/1899_evt_6year_2009.pdf). Serra Dantas registrou 32,6 °C a 154 m ([SIAGAS 2300022828](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022828)).

### Inferências
- **Salinidade (certeza média):**
  - No Açu inferior bem isolado, espera-se CE ≈ 450–750 µS/cm, STD ≈ 300–550 mg/L, Cl ≈ 50–200 mg/L e dureza < 150 mg/L CaCO₃.
  - O Na pode chegar a ~200 mg/L, no limite do valor máximo permitido (VMP).
  - O STD pode ficar perto do limite de 500 mg/L.
  - No setor W, a água tende a ser até mais doce que em CF: CE 342–712 contra 558–712 µS/cm ao S de CF.
- **Fe/Mn/H₂S/pH (certeza baixa):**
  - A assinatura de Lagoa do Mato combina pH 10,1 com alcalinidade de só 74 mg/L, K 181 mg/L (K > Na/1,1), NO₂ de 4,89 mg/L, cor de 150 e turbidez de 32, num poço cimentado de 0 a 162 m que só deu 2 m³/h. Esse conjunto é típico de **contaminação por calda de cimento e de desenvolvimento deficiente**, ou de água estagnada em meio redutor, e não necessariamente da água de formação (interpretação própria).
  - Mesmo assim, o odor sulfídrico e o Fe/Mn apontam **condições redutoras possíveis nos arenitos calcíferos "fechados"** do Açu superior e médio do setor NW (Lagoa do Mato e Cidade da Esperança). Isso pode ser reforçado pela proximidade da área com óleo, por redução de sulfato com hidrocarbonetos (hipótese; certeza baixa).
- **Recomendações para o projeto:**
  1. Posicionar os filtros nos arenitos grossos limpos do Açu inferior, e não no intervalo heterolítico.
  2. Desenvolver o poço até estabilizar turbidez e pH.
  3. Prever análise de Fe, Mn, H₂S/sulfeto, pH, Na, F⁻, NO₃/NO₂ e STD no teste de vazão.
  4. Deixar espaço no projeto para aeração/filtração de Fe/Mn, caso seja necessário.
- **Temperatura (cálculo próprio):** com 27–28 °C na superfície e 33,65 °C/km, os filtros a 250–450 m teriam **≈ 36–42 °C**. É coerente com os 32,6 °C a 154 m em Serra Dantas e com os 40–45 °C estimados para CF a 350–500 m. Isso afeta a escolha de materiais (PVC aditivado com limite de temperatura) e da bomba.
- **Salinização por mistura:** a coluna rasa em Cajazeiras tem CE ≈ 1.400 µS/cm, e hoje o Açu tem carga ≈ 85–100 m abaixo da do carste. Assim, qualquer falha de cimentação **drena água salobra e dura da Jandaíra para o poço**, o mesmo mecanismo descrito para CF e para o poço CAERN P02. A cimentação contínua até a base do selo (≈ 220–300 m), verificada por perfil (CBL), é o principal controle de qualidade. Certeza alta como boa prática.

### Gaps
- Nenhum poço no Açu a menos de 6 km de Cajazeiras tem química no SIAGAS: os de 340–485,5 m da Frutanor não têm análise.
- Não há dados de F⁻, As, B nem de isótopos no Açu do setor W/NW.
- Não há medição de H₂S nem de Eh além do odor registrado em Lagoa do Mato. As dissertações da UFC sobre o Açu e o Baixo Jaguaribe (repositorio.ufc.br) não puderam ser lidas, por bloqueio de rede.
- A química de Lagoa do Mato é de 1999 e de uma única coleta. Não se sabe se foi feita após desenvolvimento completo.
