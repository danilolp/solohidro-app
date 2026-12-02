# Poços existentes no entorno da comunidade de Cajazeiras (Aracati-CE): inventário SIAGAS/COGERH, perfis, níveis, testes e química

Sítio: comunidade "Cajazeiras", distrito de Mata Fresca, Aracati-CE. Coordenadas 4°52'07,11"S / 37°29'56,12"O (lat -4,868642 / long -37,498922, SIRGAS 2000; UTM 24S ≈ E 666.454 / N 9.461.660). Fica a 4,55 km WSW (rumo 261°) do sítio "Cacimba Funda" estudado antes.

Notas de método (valem para todo o documento):
- **SIAGAS consultado em 01/12/2026.** A "Pesquisa por Área" ([pesquisa_coordenada.php](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)) foi feita com retângulo lat -4,69 a -5,05 e long -37,32 a -37,68, centrado em Cajazeiras. Retornou **715 pontos**, exportados em CSV pelo próprio SIAGAS (rotina "Exportar resultado da pesquisa", formato CSV). **A exportação funcionou; não foi preciso reconstruir o inventário a partir do CSV antigo.**
- Arquivo salvo: `research_notes/Poço profundo Cajazeiras Aracati/siagas_pocos_cajazeiras_2026-12-01.csv`. Formato igual ao do CSV de Cacimba Funda: separador ";", vírgula decimal, colunas `dist_km` e `rumo` primeiro, ordenado por distância. Há uma coluna a mais, no fim: `cota_terreno` (cota do SIAGAS; só 45 dos 715 pontos têm valor diferente de zero).
- `dist_km` e `rumo` são **cálculo próprio**: haversine com R = 6.371,0088 km e rumo verdadeiro em 16 direções, a partir de Cajazeiras.
- Dos 715 pontos, **61 não estavam** no CSV antigo de Cacimba Funda (cálculo próprio). São quase todos da faixa oeste (Jaguaruana e oeste de Aracati/Baraúna).
- Para procurar poços profundos **além** dos 20 km a oeste, foi feita uma segunda pesquisa (lat -4,60 a -5,15; long -38,00 a -37,68), com 1.556 pontos em Jaguaruana, Quixeré, Russas, Itaiçaba, Aracati, Baraúna, Palhano e Limoeiro do Norte. A exportação do SIAGAS **corta em 1.000 linhas**, por isso a área foi dividida em três faixas de latitude. Esse arquivo auxiliar ficou só na área temporária (scratchpad) e não foi salvo no projeto.
- Perfis, dados construtivos, testes e química vêm da **ficha individual** de cada poço (`https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=<código>`), lida em 01/12/2026.
- Os poços de outorga cadastrados pela COGERH ("…//COCAS…//") têm data de perfuração "01/01/1900", ou seja, desconhecida. Seus valores de teste são os declarados na outorga.
- Proprietários pessoas físicas **não são nomeados** nestas notas. Empresas e órgãos públicos são.

## 1. Inventário SIAGAS centrado em Cajazeiras (exportação de 01/12/2026) e estatísticas do entorno

### Takeaway
Num raio de 2 km há **67 poços**, todos rasos: 52 de 40–80 m, 9 com menos de 40 m e só 1 de 80 m. A maioria é de irrigação ou "abastecimento múltiplo" no calcário Jandaíra, com NE mediano de ~15 m e vazão mediana de ~64 m³/h. **Não há nenhum poço com mais de 150 m a menos de 3,6 km.** Os 4 poços com 300 m ou mais dentro de 5 km ficam todos a N/NNW/NE, a 3,6–4,9 km: 485,5 m, 466 m, 560 m e 340 m. A água dos poços rasos a até 5 km é salobra: CE de 1.318 a 6.550 µS/cm, mediana 1.449 µS/cm.

### Cited Findings

#### 1.1 Contagens por raio (cálculo próprio sobre a exportação SIAGAS de 01/12/2026)
- Fonte de todas as contagens desta subseção: [SIAGAS, pesquisa por área](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php).
- **Raio de 2 km: 67 pontos**, todos em Aracati (66 tubulares e 1 amazonas).
  - Profundidade: <40 m = 9; 40–80 m = 52; 80–150 m = 1; 150–300 m = 0; ≥300 m = 0; sem profundidade = 5.
  - Uso: irrigação 41; abastecimento múltiplo 18; doméstico 5; vazio 3.
  - Situação: bombeando 32; equipado 27; não instalado 4; fechado 3.
  - Campo "Formação": vazio em 67 de 67.
- **Raio de 5 km: 137 pontos** (126 em Aracati, 8 em Baraúna, 3 em Mossoró).
  - Profundidade: <40 = 14; 40–80 = 97; 80–150 = 10; 150–300 = 0; ≥300 = 4; sem profundidade = 12.
  - Uso: irrigação 83; múltiplo 29; doméstico 9; vazio 8; doméstico/irrigação/animal 4; os demais 4.
  - Situação: bombeando 68; equipado 43; não instalado 9; fechado 5; parado 3; vazio 9.
- **Raio de 10 km: 259 pontos** (Aracati 202, Baraúna 32, Mossoró 21, Tibau 4).
  - Profundidade: <40 = 28; 40–80 = 174; 80–150 = 27; 150–300 = 3; ≥300 = 11; sem profundidade = 16.
  - Uso: irrigação 151; múltiplo 52; doméstico 15; doméstico/irrigação/animal 11; industrial 4; urbano 3; vazio 18.
- **Raio de 20 km: 602 pontos** (Aracati 276, Baraúna 109, Mossoró 104, Tibau 43, Icapuí 38, Jaguaruana 32).
  - Profundidade: <40 = 59; 40–80 = 298; 80–150 = 131; 150–300 = 33; ≥300 = 46; sem profundidade = 35.
  - Uso: irrigação 309; múltiplo 89; doméstico 40; doméstico/irrigação/animal 30; urbano 25; doméstico/animal 12; industrial 11; vazio 75.
  - Situação: bombeando 202; equipado 188; não instalado 40; parado 29; fechado 18; abandonado 16; obstruído 4; seco 4.
  - "Formação": vazio em 546 de 602. Entre os preenchidos: Jandaíra 30; Açu 9; Coberturas indiferenciadas 6; Juro-Cretáceo 4; Grupo Apodi 3; Pré-Cambriano 2; Complexo Gnáissico-Migmatítico 1; Barreiras 1.
- O ponto mais distante do retângulo fica a 27,75 km (canto). O poço do RN mais próximo está a **2,72 km SSE** (Baraúna, [2600013648](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600013648)). A divisa CE/RN passa, portanto, a menos de ~3 km ao sul de Cajazeiras (inferência a partir das coordenadas).

#### 1.2 Medianas de NE, ND e Q (cálculo próprio; Q = "vazão após estabilização")
- **Rasos (40–80 m)** — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php):
  - 2 km: NE mediano **15,3 m** (n = 24; 9,3–35,8); ND 16,4 m; Q **64 m³/h** (n = 26; 5–130). Os testes são de 2008–2019, a maioria de 2016–2019.
  - 5 km: NE 18,8 m (n = 55; 8,0–41,9); ND 19,5 m (n = 50); Q 74 m³/h (n = 58; 3–130).
  - 10 km: NE 20,6 m (n = 106); ND 25,8 m (n = 88); Q 61 m³/h (n = 108).
  - 20 km: NE 24,0 m (n = 193); ND 26,8 m (n = 148); Q 62,5 m³/h (n = 193).
- **Intermediários (80–150 m), 5 km**: NE 28,1 m (n = 8); Q 80 m³/h — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php).
- **Profundos (≥300 m)** — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php):
  - 5 km: só dois têm NE, ambos da Frutanor em 2018: **116,79 e 137,17 m** (mediana 127,0). ND 180,3 e 209,7 m. Q 50,8 e 250 m³/h. Q esp. 0,80 e 3,45 m³/h/m.
  - 10 km, todas as datas (1977–2019): NE mediano 87,7 m (n = 8; 0 = surgente, a 137,2); ND 129,9 m; Q 126 m³/h (n = 9; 14–313); Q esp. 3,69 m³/h/m (0,80–8,86).
  - **10 km, só testes de 2010 em diante** (n = 5): NE mediano **107,6 m** (83,4–137,2); ND 135,9 m; Q 126 m³/h (50,8–250); Q esp. 3,45 (0,80–8,86).
  - 20 km, todas as datas: NE mediano 100,3 m (n = 40); ND 129 m (n = 36); Q 110 m³/h (n = 40; 7,7–361); Q esp. 4,94 (0,18–16,53).
  - 20 km, testes de 2010 em diante (n = 13): NE mediano 128,2 m (9,0–140,9); Q 126 m³/h. Esse conjunto inclui a dupla 2300032893/2300036585 (mesma obra) e o registro incoerente "Sítio Grave" (NE 9 m).

#### 1.3 Condutividade (CE) dos poços rasos a até 5 km (cálculo próprio)
- **40–80 m, 5 km (n = 25)**: mín. 1.318, Q1 1.394, **mediana 1.449**, Q3 1.772, máx. 6.550 µS/cm.
  - Por classe: <750 = 0; 750–1.500 = 14; 1.500–2.300 = 9; ≥2.300 = 2. Os dois altos são 2.670 µS/cm a 1,48 km ESE ([2300013154](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013154), 42 m) e 6.550 µS/cm no Córrego Mossoró-RN, a 4,97 km SSE ([2600024422](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600024422)).
  - Datas das coletas: 16 de 1998 (recenseamento CPRM), 7 de 2003 (PRODEEM-RN), 1 de 2008 e 1 de 2009. **Não há CE posterior a 2009.**
  - Fonte: [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php).
- **Todos os poços com menos de 80 m, 5 km (n = 31)**: mediana 1.449 µS/cm; quartis 1.397 / 1.449 / 1.730 — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)
- 2 km: 14 valores, de 1.318 a 2.670 µS/cm (mediana 1.408); 12 deles ficam entre 1.318 e 1.449 — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)

#### 1.4 Poços profundos (≥150 m) num raio de 10 km de Cajazeiras

| Código SIAGAS | Local / proprietário | Dist./rumo (cálc. próprio) | Prof. (m) | Situação | Teste: NE / ND (m), Q (m³/h), Q esp. | CE (µS/cm) |
|---|---|---|---|---|---|---|
| [2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053) | Sítio Cajazeiras / Frutanor | 3,65 km N | 485,5 | bombeando (04/10/2018) | 137,17 / 209,73; 250; 3,445 (04/10/2018, contínuo) | — |
| [2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799) | Cajazeiras, ARA/CE/014 / particular (pessoa física) | 4,33 km NNW | 466 | **não instalado** (13/08/1998) | — | — |
| [2300012805](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012805) | COPAN / Grupo J. Macedo, ARA/CE/021 | 4,33 km NE | 560 | fechado (14/08/1998) | só "vazão" 14 | — |
| [2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276) | Sítio Cajazeiras – DT Mata Fresca / Frutanor | 4,94 km NNW | 340 | bombeando (20/09/2018) | 116,79 / 180,30; 50,8; 0,80 | — |
| [2300031031](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031031) | Cacimba Funda / Agropecuária Vitamais | 5,18 km ENE | 500 | bombeando | 83,44 / 122,15; 125; 3,23 (14/11/2019) | — |
| [2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007) | 4JA-01-CE, Bernardo Marinho / ERG | 6,01 km WSW | 380 | parado (21/08/2009) | surgente; ND 16,95; Q 100; 5,9 (1977) | — |
| [2300030987](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030987) | Cacimba Funda / Vitamais | 6,34 km E | 500 | bombeando | 92 / 124; 126; 3,94 (2019) | — |
| [2300022000](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022000) | Assentamento Campos Verdes | 6,84 km WNW | 150 | equipado (2009) | 25 / 60; 7; 0,2 (1999) | 683 |
| [2600000485](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000485) | Faz. São Romão I, 9MO-MO (Petrobras), Mossoró | 7,50 km ESE | 711 | — | — (1981; cota 24) | — |
| [2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479) | "Fronteira" / MAISA, Baraúna | 7,64 km SW | 378 | parado (2003) | 74 / 191; 313; 2,68 (1995) | 712 |
| [2600003898](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600003898) | Juremas, Baraúna | 9,34 km SSW | 160 | equipado (1995) | NE 24; Q 2 (1995); perfurado em 1945 | — |
| [2300031056](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031056) | Faz. Palmares / Brazil Melon | 9,51 km ENE | 642,41 | bombeando | 107,63 / 135,85; 250; 8,86 (2018) | — |
| [2600000483](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000483) | Angico II / MAISA, Baraúna | 9,83 km SSW | 568,5 | parado (2003) | 51,1 / 87,12; 180; 5,0 (1987) | 608 |
| [2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273) | Lagoa do Mato / Petrobras, ARA/CE/089 | 10,11 km NNW | 233 | equipado (1998) | 116 / 140; 2; 0,083 (1999) | 1.577 |
| [2600000482](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000482) | Angico I / MAISA, Baraúna | 10,21 km S | 622 | parado (2003) | 107 / 136; 89; 3,07 (1995) | 558 |

Fonte de todas as linhas: ficha SIAGAS do código indicado (consulta em 01/12/2026). Distâncias: cálculo próprio.

#### 1.5 Poços públicos ou comunitários junto a Cajazeiras
- O único poço com proprietário público a menos de 5 km é o [2300012937](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012937), da **Prefeitura Municipal de Aracati**, em Cajazeiras, a 1,51 km WNW.
  - 45 m, "equipado" em 22/08/2009, abastecimento múltiplo. Sem perfil nem teste.
  - CE 1.373 µS/cm e resíduo seco 892,45 mg/L (22/08/2009).
- O campo "nome" (ARA/CE/006) desse poço coincide com o sufixo de outro registro: o poço amazonas de irrigação [2300030964](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030964), "…//COCAS0277//ARA/CE/006". É uma inconsistência de cadastro — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)
- Os mais próximos de outros proprietários públicos são os de Cacimba Funda, a 5,1–5,5 km E:
  - SOHIDRA/Sisar, 40 m, CE 1.739 µS/cm — [2300019137](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300019137);
  - Posto Fiscal da SEFAZ, 65 m, CE 1.350 µS/cm — [2300019503](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300019503).

### Inferences
- Junto a Cajazeiras (≤2 km), a captação é **100% rasa (≤80 m) no sistema Barreiras/Jandaíra**. Um poço municipal profundo seria o primeiro poço público profundo da comunidade, e o poço profundo mais próximo dela (o atual fica a 3,65 km). Certeza alta.
- Os poços profundos que podem interferir estão a N/NNW/NE (3,6–5 km) e a E/ENE (5,2–6,3 km). Somadas, as vazões de teste da Frutanor e da Vitamais dão **~550 m³/h** (250 + 50,8 + 125 + 126; cálculo próprio). Certeza média: as vazões de operação reais são desconhecidas.
- A água rasa é **uniformemente salobra** (CE ~1.320–1.450 µS/cm no núcleo da comunidade). Não serve de alternativa para abastecimento sem tratamento. Certeza alta.

### Gaps
- Nenhum poço a menos de 10 km tem CE medida depois de 2009. Os valores de 1998 podem estar desatualizados.
- O campo "Formação" está vazio em todos os 137 pontos a até 5 km.
- A exportação SIAGAS limita-se a 1.000 linhas; para áreas maiores é preciso dividir a pesquisa (feito na faixa oeste).

## 2. Fichas detalhadas dos poços-chave (perfil, construção, teste e química)

### Takeaway
**Nenhum dos três poços profundos de Cajazeiras tem no SIAGAS perfil, filtros, cimentação ou química.** São eles:
- ARA/CE/014, 466 m: particular, "não instalado" em 1998, sem nenhum dado além da profundidade e da boca de 9";
- Frutanor, 485,5 m: NE 137 m, 250 m³/h;
- Frutanor, 340 m: NE 117 m, Q esp. 0,8.

Os perfis completos mais próximos estão a 6–10 km, em dois domínios diferentes:
- **domínio fino a W/SW** — 4JA-01 (Jandaíra até 80 m, arenitos grossos limpos de 244 a 344 m, embasamento a 360 m) e Fronteira (Jandaíra 0–62, filtros 254–359 m);
- **domínio espesso a S/SSW** — Angico I/II (568–622 m), com revestimento cego e cimentação até 302–404 m e filtros entre 387 e 621 m.

Junto à comunidade (2–3 km), os perfis de irrigação mostram **calcário de ~15–28 m até pelo menos 80–104 m**.

### Cited Findings

#### 2.1 ARA/CE/014 "CAJAZEIRAS" — [2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799), 466 m, 4,33 km NNW
- Proprietário: **particular, pessoa física** (nome na ficha). Não consta empresa, prefeitura nem órgão público — [SIAGAS 2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799)
- Dados da ficha — [SIAGAS 2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799):
  - natureza: poço tubular; uso declarado: abastecimento múltiplo;
  - UTM 664.335 E / 9.465.407 N; lat 04°50'05", long 37°31'05";
  - situação em **13/08/1998: "Não instalado"**;
  - profundidade final e útil 466 m; boca de 9" (228,6 mm);
  - cota "0", ou seja, não informada.
- Data de perfuração, perfurador, método, diâmetros, revestimentos, filtros, espaço anular, formação, litologia, aquífero, nível, teste e química estão **todos vazios** — [SIAGAS 2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799)
- O ponto aparece no recenseamento CPRM de agosto de 1998 (nomes ARA/CE/0xx). O relatório municipal dessa campanha não traz tabela por poço — [CPRM, Diagnóstico do Município de Aracati, 1998](https://rigeo.sgb.gov.br/bitstream/doc/15783/1/Rel_Aracati.pdf)
- Vizinhança — [exportação SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php):
  - o poço Frutanor de 340 m ([2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276)) está a 0,79 km;
  - o de 485,5 m ([2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053)) está a 2,13 km (cálculo próprio);
  - num raio de 0,4–1,2 km há 9 poços de irrigação de 60–72 m (Frutanor, "Sítio Cajazeiras – DT Mata Fresca"), com NE de 32,0–38,2 m em 2013–2018;
  - os pontos ARA/CE/015 e ARA/CE/016 ("Sítio Estrada Velha", 60 m, 0,76–1,19 km) também estavam "não instalados" em 1998.

#### 2.2 Sítio Cajazeiras / Frutanor — [2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053), 485,5 m, 3,65 km N
- Identificação: nome de outorga 5971520/2018//COCAS7698//; Frutanor Frutas do Nordeste Prod. e Comerc. Ltda.; irrigação — [SIAGAS 2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053)
- Localização: UTM 666.465 E / 9.465.305 N (lat 04°50'09", long 37°29'56"). **Está quase no mesmo meridiano de Cajazeiras.**
- Situação em 04/10/2018: bombeando. Perfuração "01/01/1900" (desconhecida). "Perfurador: COGERH" indica só a origem do cadastro.
- Construção: profundidade 485,5 m; boca de 8" (203,2 mm). Sem diâmetros, revestimento, filtros nem espaço anular.
- Teste de 04/10/2018, contínuo, não surgente: **NE 137,17 m, ND 209,73 m, Q 250 m³/h, Q esp. 3,445 m³/h/m**.
- Sem litologia, aquífero ou química.

#### 2.3 Sítio Cajazeiras – DT Mata Fresca / Frutanor — [2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276), 340 m, 4,94 km NNW
- Identificação: 5971792/2018//COCAS7647//; Frutanor; irrigação; UTM 664.525 E / 9.466.190 N; bombeando em 20/09/2018 — [SIAGAS 2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276)
- Construção: 340 m; boca de 8" a 0,7 m de altura.
- Teste de 20/09/2018, contínuo: **NE 116,79 m, ND 180,30 m, Q 50,8 m³/h, Q esp. 0,80 m³/h/m**.
- Sem perfil, filtros nem química.

#### 2.4 4JA-01-CE (CPRM), Assentamento Bernardo Marinho/Serra Dantas — [2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007), 380 m, 6,01 km WSW
- Identificação: proprietário ERG – Eng., Ind., Comércio e Agricultura; uso industrial; UTM 661.089 E / 9.458.946 N; cota não informada — [SIAGAS 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007)
- Perfuração: CPRM, rotativo, em 09/08/1977. Situação em 21/08/2009: **parado**.
- Diâmetros de perfuração: 12" de 0 a 104 m; 9" de 104 a 242 m; 8 1/2" de 242 a 380 m.
- Revestimento: 9 5/8" de 0 a 101,5 m. Tubo cego de 5 1/2" de 101,5 a 243,6 m e nos intervalos 274,87–289,8 e 294,8–301,21 m.
- Filtros de 5 1/2" (ranhura 0,75 mm): **243,6–274,87, 289,8–294,8 e 301,21–344 m**.
- Espaço anular: cimentação de 0 a 6 m; pré-filtro de 6 a 119 m; **cimentação de 119 a 219 m**; pré-filtro de 219 a 380 m.
- Formações: **Jandaíra 0–80 m; Açu 80–360 m; Complexo Gnáissico-Migmatítico 360–380 m**.
- Litologia:
  - solo calcário 0–1,5;
  - calcário branco argiloso fossilífero 1,5–5,5; calcário cinza-claro 5,5–11;
  - calcário cinza-escuro com argila margosa 11–52;
  - siltito 52–62; calcário argiloso com folhelho 62–73;
  - siltito micáceo com arenito fino, argila e folhelho verde 73–108;
  - arenito fino calcífero 108–119; argila 119–121;
  - siltito com argila, arenito fino e folhelho 121–175;
  - arenito fino quartzoso 175–186; argila avermelhada 186–191;
  - arenito fino com siltito e folhelho 191–227; siltito com folhelho roxo 227–244;
  - **arenito branco quartzoso grosso 244–276**; siltito e argila avermelhada 276–288;
  - **arenito grosso 288–293**; arenito fino com siltito 293–299;
  - **arenito grosso a conglomerático 299–329**; argila avermelhada 329–335;
  - **arenito conglomerático 335–344**;
  - argila avermelhada com arenito grosso e feldspato decomposto 344–360;
  - cristalino decomposto 360–371; embasamento 371–380.
- Teste de 08/09/1977 (24 h, sarilho): **surgente ("S"), vazão livre 28,7 m³/h**, ND 16,95 m, Q 100 m³/h, Q esp. 5,9 m³/h/m.
- Sem química.
- A ficha classifica o aquífero como "fissural, topo 360 / base 380", o que contradiz a posição dos filtros (243–344 m) e parece erro de cadastro (inferência).

#### 2.5 "Fronteira" / MAISA, Baraúna-RN — [2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479), 378 m, 7,64 km SW
- Identificação: FRONTEIRA (01) DO078/PRODEEM; MAISA – Mossoró Agro Ind. S/A; irrigação; **cota 26 m**; UTM 660.384 E / 9.456.992 N — [SIAGAS 2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479)
- Perfuração: CONTEP, rotativo, em 16/05/1993. Situação em 21/11/2003: parado.
- Diâmetros de perfuração: 36" de 0 a 36 m; 20" de 36 a 248 m; 17 1/2" de 248 a 375 m; 12" de 375 a 378 m.
- Revestimento: **aço sem costura 16" de 35,34 a 247,47 m**; redução de 10" em 247,47–251,22 m; tubo cego de 8 5/8" em 251,22–254, 263,24–274,49, 279,69–291,53, 334,93–340 e 359,35–372,07 m.
- Filtros "super-weld" galvanizados de 9 1/8" (ranhura 0,75 mm): **254–263,24, 274,49–279,69, 291,53–334,93 e 340–359,35 m**.
- Espaço anular: **cimentação de 0 a 230 m**; pré-filtro de 230 a 378 m. Boca de 16".
- Formações: **Jandaíra 0–62 m; Açu 62–378 m**. Aquífero poroso confinado. Sem descrição litológica.
- Teste de 01/04/1995 (24 h): **NE 74 m, ND 191 m, Q 313 m³/h, Q esp. 2,68 m³/h/m**.
- Química: **CE 712 µS/cm, pH 7** (sem data).

#### 2.6 Angico II / MAISA, Baraúna-RN — [2600000483](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000483), 568,5 m, 9,83 km SSW
- Identificação: ANGICO II (P-12)/DO516/PRODEEM; **cota 30 m**; UTM 662.894 E / 9.452.558 N — [SIAGAS 2600000483](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000483)
- Perfuração: CORNER Perfuração de Poços S.A., rotativo, em 30/11/1987. Situação em 2003: parado.
- Diâmetros de perfuração: 35" de 0 a 35 m; 24" de 35 a 45 m; 18 1/2" de 45 a 70 m; **17 1/2" de 70 a 312 m**; 15" de 312 a 568,5 m.
- Revestimento: aço sem costura **13 3/8" de 0 a 302 m**; 9 5/8" cego de 302 a 387,37 m.
- Filtro: **9 5/8" de 387,37 a 545,46 m**.
- Espaço anular: **cimentação de 0 a 302 m**; pré-filtro de 302 a 568,5 m.
- Sem perfil litológico nem formações.
- Teste de 30/11/1987 (24 h, rebaixamento): **NE 51,1 m, ND 87,12 m, Q 180 m³/h, Q esp. 5,0 m³/h/m**.
- Química: **CE 608 µS/cm**, pH 7, Ca 110, Cl 106, dureza total 145,2, Mg 35,2 e alcalinidade total 170 mg/L.
  - O par Ca 110 / dureza 145,2 é incoerente se Ca estiver expresso como Ca²⁺. Provavelmente é Ca em CaCO₃ (inferência).

#### 2.7 Angico I / MAISA, Baraúna-RN — [2600000482](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000482), 622 m, 10,21 km S
- Identificação: ANGICO 1 (P-11); **cota 26 m**; UTM 664.739 E / 9.451.648 N — [SIAGAS 2600000482](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000482)
- Perfuração: CORNER, rotativo, em 09/07/1987. Situação em 2003: parado.
- Diâmetros de perfuração: 32" de 0 a 18 m; 26" de 18 a 31 m; 17 1/2" de 31 a 622 m.
- Revestimento: aço sem costura **13 3/8" de 0 a 297,49 m**; 9 5/8" cego de 297,49 a 417,53 m.
- Filtro: espiralado de perfil trapezoidal galvanizado, **9 5/8", de 417,53 a 620,97 m**.
- Espaço anular: **cimentação de 0 a 404 m**; pré-filtro de 404 a 622 m.
- Sem perfil.
- Teste de 01/03/1995 (24 h, bomba submersa): **NE 107 m, ND 136 m, Q 89 m³/h, Q esp. 3,07 m³/h/m**.
- Química: **CE 558 µS/cm**, pH 7,3, Ca 148, Cl 120,7, dureza 191,4, Mg 43,4 e alcalinidade 170 mg/L.

#### 2.8 Lagoa do Mato / Petrobras (ARA/CE/089) — [2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273), 233 m, 10,11 km NNW
- Perfuração: SOHIDRA, rotopneumático, em 23/01/1997. Equipado em 18/08/1998 — [SIAGAS 2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273)
- Diâmetros de perfuração: 9 7/8" de 0 a 162 m; 6" de 162 a 233 m.
- Revestimento: 6" de 0 a 162,04 m.
- Filtros: inox de 4" com rosca e luva (ranhura 0,5 mm) em **162,04–179 e 190,78–224,7 m**; tubo cego inox de 4" em 179–190,78 m.
- Espaço anular: cimentação de 0 a 162 m; pré-filtro de 162 a 233 m.
- Litologia: **marga/calcarenito 0–78,5**; arenito intercalado com calcarenito 78,5–165; arenito 165–184; arenito com argilito 184–195; arenito 195–225; arenito com argilito 225–233.
- Teste de 28/01/1999 (18 h): **NE 116, ND 140, Q 2 m³/h**, Q esp. 0,083.
- Química (amostra 4682/99, coleta de 23/08/1999):
  - CE **1.577 µS/cm**; **pH 10,1**; cor 150 PtCo; turbidez 32 NTU; **odor sulfídrico**;
  - Ca 8, Mg 1,2, **Na 195, K 181**, **Cl 394**, SO₄ 11, alcalinidade 74, dureza 25 mg/L;
  - **Fe total 3,16**, **Mn 0,35**, NO₃ 22,2, **NO₂ 4,89**, oxigênio consumido 15, Y 0,09 mg/L.
- O pH de 10,1 foi reconferido na ficha em 01/12/2026 — [SIAGAS 2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273)

#### 2.9 Poços rasos comunitários de Cajazeiras (recenseamento CPRM de 14–15/08/1998) e outorgas vizinhas
Os ARA/CE/024 a 040 abaixo são de **proprietários particulares (pessoas físicas)**; o ARA/CE/046 é da empresa Agrícola Cajazeiras Ltda. Nenhum tem perfil, filtros, revestimento ou teste completo. A química de 1998 traz apenas CE e resíduo seco. Fonte de cada linha: a ficha do código.

| Código | Nome | Dist./rumo | Prof. (m) | Boca | Uso / situação (14/08/1998) | CE (µS/cm) / resíduo seco (mg/L) |
|---|---|---|---|---|---|---|
| [2300012811](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012811) | ARA/CE/028 | 0,28 WSW | 40 (perf. 07/1998) | 6" | múltiplo / **não instalado** | — |
| [2300012831](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012831) | ARA/CE/029 | 0,33 WSW | 60 | 6" | doméstico / equipado | 1.382 / 898 |
| [2300012941](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012941) | ARA/CE/030 | 0,19 SW | 40 | 6" | múltiplo / equipado | 1.405 / 913 |
| [2300012942](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012942) | ARA/CE/031 | 0,19 SSW | 40 | 6" | múltiplo / equipado; Q 10 m³/h | 1.448 / 941 |
| [2300012943](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012943) | ARA/CE/032 | 0,19 SSW | **80** | 6" | doméstico / equipado | 1.435 / 933 |
| [2300013141](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013141) | ARA/CE/033 | 0,15 SSE | 35 | 9" | múltiplo / **fechado** | — |
| [2300013142](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013142) | ARA/CE/034 | 0,10 E | 40 | 6" | múltiplo / equipado | 1.427 / 927 |
| [2300013143](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013143) | ARA/CE/035 | 0,35 SE | 40 | 6" | múltiplo / equipado | 1.424 / 926 |
| [2300013144](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013144) | ARA/CE/036 | 0,26 ESE | 40 | 6" | doméstico / **não instalado** | — |
| [2300013145](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013145) | ARA/CE/037 | 0,28 E | 40 | 6" | doméstico / **fechado**; Q 5 m³/h | — |
| [2300013146](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013146) | ARA/CE/038 | 0,36 ESE | 32 | 9" | múltiplo / equipado; Q 10 m³/h | 1.450 / 942 |
| [2300013147](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013147) | ARA/CE/039 | 0,32 ESE | 40 | 6" | múltiplo / equipado | — |
| [2300012810](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012810) | ARA/CE/027 | 0,58 W | 40 | 5" | doméstico / equipado | 1.318 / 857 |
| [2300012824](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012824) | ARA/CE/026 | 0,74 W | 40 | 6" | múltiplo / equipado | 1.380 / 897 |
| [2300012808](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012808) | ARA/CE/024 | 0,78 WNW | 40 (perf. 1995) | 6" | múltiplo / equipado | 1.375 / 894 |
| [2300012809](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012809) | ARA/CE/025 | 0,84 W | 30 | — | irrigação / equipado | 1.428 / 928 |
| [2300013148](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013148) | ARA/CE/040 | 1,40 NE | 60 (perf. 12/1997) | — | irrigação / não instalado | 1.922 / 1.249 |
| [2300013154](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013154) | ARA/CE/046 (Agrícola Cajazeiras Ltda.) | 1,48 ESE | 42 (perf. 09/1993) | — | irrigação / equipado | **2.670 / 1.735** (15/08/1998) |

- **Bateria da Agrícola Cajazeiras Ltda.**: 7 poços de irrigação de 42 m (ARA/CE/046 a 052), todos "equipados" em 1998, a 1,48–1,78 km ESE/SE. Só o ARA/CE/046 tem CE: 2.670 µS/cm, o valor mais alto a até 2 km. É a única empresa com nome "Cajazeiras" no cadastro; nenhuma fonte a liga à Frutanor — [SIAGAS 2300013154](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013154); [exportação SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)
- Outorgas COGERH junto à comunidade (fichas de 2018). Todas com boca de 6", sem perfil nem química:
  - [2300030968](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030968): 40 m, 0,25 km E, irrigação, bombeando. Teste de 28/08/2018: **NE 16,50, ND 18,13, Q 35 m³/h**, Q esp. 21,47 — [SIAGAS 2300030968](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030968)
  - [2300030969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030969): 40 m, 0,31 km E, irrigação, bombeando. Teste de 28/08/2018: **NE 15,00, ND 17,01, Q 40 m³/h**, Q esp. 19,9 — [SIAGAS 2300030969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030969)
  - [2300030957](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030957): Frutanor, ARA/CE/107, 60 m, 0,62 km SSW, boca de 8". Teste de 27/02/2014: NE 35,76, ND 37,92, Q 84 m³/h — [SIAGAS 2300030957](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030957)
  - Outros 40 m a 0,4–0,6 km W/WSW ([2300030965](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030965), [2300030966](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030966), [2300030967](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030967), [2300030970](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030970)): testes de 2014–2019 com NE de 10,8–17,6 m e Q de 30–40 m³/h.

#### 2.10 Perfis rasos de irrigação a 2–3 km (a melhor evidência local do Jandaíra)
- [2300030982](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030982) (outorga 1660986/2017), 80 m, 2,04 km WNW — [SIAGAS 2300030982](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030982):
  - calcário decomposto 0–15; calcário 15–45; **calcário fraturado 45–80**;
  - teste de 02/03/2017: NE 21,5, ND 21,77, Q 92.
- [2300030999](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030999), 100 m, 2,75 km WNW — [SIAGAS 2300030999](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030999):
  - calcário decomposto 0–20; calcário 20–48; **calcário fraturado 48–100**;
  - revestimento de PVC geomecânico 6" de 0 a 20 m;
  - teste de 04/03/2017: NE 20,7, ND 20,95, Q 80,1.
- [2300031001](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031001), 104 m, 2,88 km WNW — [SIAGAS 2300031001](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031001):
  - calcário decomposto 0–18; calcário 18–52; **calcário fragmentado 52–104**;
  - revestimento de PVC 6" de 0 a 18 m;
  - teste de 03/03/2017: NE 22, ND 22,13, Q 80.
- [2300031038](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031038), 100 m, **2,79 km N** — [SIAGAS 2300031038](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031038):
  - calcário decomposto 0–28; calcário 28–50; **calcário fraturado 50–100**;
  - revestimento de PVC 6" de 0 a 30 m;
  - teste de 05/03/2017: NE 34,84, ND 36,84, Q 75.
  - O [2300030998](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030998) (2,32 km WNW) tem perfil, revestimento e teste idênticos: provável cópia de dados entre registros.
- [2300021784](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300021784), "Vila Cajazeiras – Agropecuária Aracati", 50 m, 2,72 km W, perfurado em 01/04/2008 — [SIAGAS 2300021784](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300021784):
  - arenito fino inconsolidado com argila 0–18; **calcário amarelado 18–46**; argila preta 46–50;
  - teste de 02/05/2008: NE 11,49, ND 11,5, Q 48;
  - química de 24/04/2008: **CE 1.470**, resíduo seco 955,5, **Cl 226,78**, **dureza 515**, HCO₃ 168,13, Mg 58,65, Na 58,26, K 28,93 e alcalinidade 168,13 mg/L.
- [2300031063](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031063) e [2300031064](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031064), "Mata Fresca/Cajazeiras", 85 e 88 m, a 4,5–4,6 km NNE. Testes de 27/09/2019: NE 14 / Q 110 e NE 41 / Q 12. A variação mostra a heterogeneidade do carste — [SIAGAS 2300031063](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031063); [SIAGAS 2300031064](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031064)

#### 2.11 Poços profundos a oeste (Jaguaruana, Quixeré, Baraúna W) que não estavam no CSV antigo, e perfis W/SW de referência
- **4JA-02-CE, Fazenda Serra Dantas (Jaguaruana)** — [2300040855](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300040855), **328,16 m, 19,29 km WSW** (novo):
  - perfurado pela CPRM em 09/03/1980; situação registrada "bombeando" (data de 1980); proprietário e uso não informados;
  - diâmetros de perfuração: 12 1/4" de 0 a 150 m; 8 5/8" de 150 a 328,16 m;
  - revestimento de 9 5/8" de 0 a 138,46 m; 5 1/2" de 138,4 a 218 m; **filtro de 6" de 218 a 326,82 m**; o material declarado em todos é "plástico geomecânico";
  - teste de 09/03/1980 (24 h): **NE 10 m, ND 56 m, Q 90 m³/h, Q esp. 1,96 m³/h/m**;
  - sem litologia nem química.
  - Fonte: [SIAGAS 2300040855](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300040855)
- **Faz. Meri Pobo (Jaguaruana)** — [2300032070](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032070), 200 m, 16,70 km WNW (novo):
  - irrigação; boca de 6";
  - teste de 23/08/2018: NE 25,9, ND 106,43, Q 23,29 m³/h, Q esp. 0,289;
  - sem perfil.
  - Fonte: [SIAGAS 2300032070](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032070)
- **Fazenda Perereca / Meri Pobo Agropecuária (Jaguaruana)**, poços de 150–168 m a 15,8–19,5 km W. Os perfis mostram o **Açu aflorante, sem calcário**: argilito vermelho, folhelho cinza-esverdeado e "arenito fino, branco, com matriz calcítica" alternados desde a superfície até 150–168 m.
  - [2300031969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031969), 150 m — [SIAGAS 2300031969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031969):
    - teste de 14/10/2016: NE 42,6, ND 139,2, Q 13,66, Q esp. 0,141;
    - química de 05/10/2016: **CE 920**, STD 577,5, Cl 134,6, Na 110, K 15, Mg 33,4, Ca 9,5, Fe 0,01, NO₃ 0,01, SO₄ 18,6 e alcalinidade 214,5 mg/L;
    - a dureza declarada (23,9 mg/L) é incoerente com Mg 33,4 mg/L (inferência).
  - [2300032029](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032029), 150 m — [SIAGAS 2300032029](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032029):
    - teste de 04/10/2016: NE 20,31, ND 142,15, Q 12,38, Q esp. 0,10;
    - química: **CE 726**, HCO₃ 186,7, Cl 111,9, dureza 161,2, Na 86, Mg 23,7, Ca 25,5, NO₃ 1,55 e NO₂ 0,19 mg/L.
  - [2300031979](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031979), 168 m — [SIAGAS 2300031979](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031979):
    - teste de 24/11/2016: NE 38,43, ND 142,07, Q 16,5;
    - química: CE 868, Cl 139, Na 102, dureza 189,1 mg/L.
  - [2300031994](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031994), 150 m: NE 38,22, ND 116,12, Q 24 (03/02/2017) — [SIAGAS 2300031994](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031994)
- **Assentamento Campos Verdes** — [2300022000](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022000), 150 m, 6,84 km WNW:
  - perfurado pela Terra Perfurações Ltda. (rotativo) em 01/11/1999, com 12" até 150 m;
  - revestimento de PVC geomecânico 6" de 1 a 120 m; filtro de 120 a 150 m; pré-filtro em todo o anular, de 0 a 150 m (**sem cimentação**);
  - formação registrada como "Grupo Barreiras" de 0 a 150 m: "areia argilosa, inconsolidada, fina a grossa, com pedregulhos de quartzo, cinza-escuro";
  - teste de 01/11/1999: NE 25, ND 60, Q 7, Q esp. 0,2;
  - CE 683 µS/cm e resíduo seco 443,95 mg/L (21/08/2009).
  - Fonte: [SIAGAS 2300022000](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022000)
- **Serra Dantas – Assentamento Bernardo Marinho I** (CAG/JAG0040) — [2300022828](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022828), 154 m, 10,84 km W:
  - perfurado pela GEOPLAN (rotativo) em 2007;
  - teste de 2008: NE 56, Q 15;
  - química de 2008: **CE 342 µS/cm**, pH 8,8, temperatura 32,6 °C, resíduo seco 222,3 mg/L.
  - Fonte: [SIAGAS 2300022828](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022828)
- **CPRM-MI-20-13-CE, Bom Sucesso (Quixeré)** — [2300023097](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300023097), 364,5 m, 36,82 km WSW (fora do retângulo de ±20 km):
  - Ministério da Integração Nacional; **cota 160 m**; perfurado pela Hidroingá Poços Artesianos Ltda. (rotativo) em 27/08/2013;
  - diâmetros de perfuração: 26" de 0 a 11 m; 17 1/2" de 11 a 157 m; 12 1/2" de 157 a 364,5 m;
  - revestimento de aço sem costura 10" de 0 a 146,92 m; cego de 6" em 146,92–212,82, 258,32–282,4 e 288,9–300,94 m; câmara de 6" de 346,44 a 364,5 m;
  - **filtros inox espiralados de 6" em 212,82–258,32, 282,4–288,9 e 300,94–346,44 m**;
  - cimentação de 0 a 182,82 m; pré-filtro de 182,82 a 364,5 m;
  - formações: **Barreiras 0–10; Jandaíra 10–64; Açu 64–358; granito 358–364,5**;
  - litologia: calcarenitos e argilitos pastosos 10–64; argilito pastoso 64–72; arenitos muito finos bem selecionados 72–206; argilito 206–212; arenito fino 212–260; argilito com folhelho 260–284; arenito 284–289; argilito 289–300; arenito médio/fino 300–320; **arenito grosso mal selecionado 320–346**; argilito 346–352; arenito grosso 352–358;
  - aquífero poroso de 72 a 358 m;
  - teste de 29/08/2013 (24 h 50 min): **NE 126,2, ND 168,45, Q 39, Q esp. 0,92**;
  - química de 04/04/2014: **CE 898,6 µS/cm**, **STD 540**, Cl 190, Na 84,4, HCO₃ 183,2, Ca 63,2, Mg 21,6, dureza 246,5, SO₄ 19,1, NO₃ 1,4, **Fe 0,005**, Mn 0,003, turbidez 0,1 NTU.
  - Fonte: [SIAGAS 2300023097](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300023097)
- Outros profundos a W/SW (novos, sem perfil) — [exportação SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php):
  - Lagoa Vermelha, Jaguaruana, 276 m, 32,3 km WSW ([2300031530](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031530)): NE 106,75, ND 184,45, Q 52 (25/10/2019).
  - Bom Sucesso / Cia. Industrial de Cimento Apodi, 356,7 m e 210 m, 35,9–36,5 km WSW ([2300034865](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300034865), [2300034868](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300034868)): NE 130,83 e 102,74; Q 38,6 e 40 (2014–2015).
  - Assentamento Catingueira, Baraúna, 570 m, 37,9 km SW ([2600013544](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600013544)): só a profundidade.
  - Fazenda Olinda, Quixeré, 307 m, 53,8 km WSW ([2300035561](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300035561)): NE 190, Q 9,08 (2019).
  - Na faixa de 1.556 pontos a oeste de -37,68° só há **6 poços com 200 m ou mais**.
- **Perfis SW/SSW de referência (já no CSV antigo):**
  - **4MO-04-RN / MAISA (Baraúna)** — [2600000417](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000417), 517 m, 18,42 km SSW, cota 72:
    - perfurado pela CPRM em 13/01/1974;
    - formações: **Jandaíra 0–192** (calcário 0–15; **cavernas 15–89**; calcário 89–155; argila 155–167; calcário 167–192); **Açu 192–516,5** (argila areno-siltosa 192–408; **arenito grosso 408–516,5**); **rocha cristalina a 516,5 m**;
    - revestimento de 9 5/8" de 0 a 89 m e de 5 1/2" de 89 a 417 m; filtro de 6" de 417 a 517 m; cimentação até 399–417 m;
    - teste de 13/01/1974: NE 28, ND 33,8, Q 38;
    - abandonado em 1995.
    - O [2600001287](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600001287) (517 m, CPRM 1974, NE 28, a ~160 m) é provavelmente a mesma obra.
    - Fonte: [SIAGAS 2600000417](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000417)
  - **Vila Nova (P-13) / MAISA** — [2600000484](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000484), 532 m, 18,18 km SSW, cota 28:
    - perfurado pela CORNER em 17/03/1988;
    - revestimento de 9 5/8" até 285 m e de 6" de 285 a 372,32 m; **filtro espiralado de 6" de 372,32 a 519,02 m**; **cimentação de 0 a 354 m**;
    - teste de 01/04/1995: NE 111, ND 168, Q 193, Q esp. 3,39;
    - química: CE 560, pH 7,5, Cl 78,1, dureza 136,4 mg/L.
    - Fonte: [SIAGAS 2600000484](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000484)
  - Assentamento Tiradentes, Baraúna, 385 m, 17,0 km SW ([2600013600](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600013600)): perfurado em 20/05/2003; nenhum outro dado.
- **COPAN / Grupo J. Macedo (ARA/CE/021)** — [2300012805](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012805), 560 m, 4,33 km NE: "fechado" em 14/08/1998; boca de 9"; só "vazão 14"; sem perfil. **São Romão I (9MO-MO, Petrobras 1981)** — [2600000485](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000485), 711 m, 7,50 km ESE: cota 24; sem dados.

### Inferences
- **Projeto construtivo de referência para Cajazeiras.** Os poços do Açu que produzem água doce (CE 558–712 µS/cm) na faixa de 6–18 km têm todos o mesmo padrão: revestimento de aço de grande diâmetro (13 3/8"–16") e **cimentação contínua da superfície até 230–404 m**; filtros de 6"–9 5/8" só abaixo disso; pré-filtro até o fundo. Isso vale para Fronteira, Angico I e II e Vila Nova. Certeza alta para o padrão; média para transpô-lo a Cajazeiras.
- **A completação profunda rende mais em Cajazeiras.** O poço de 340 m (Q esp. 0,8) rende **~4 vezes menos** que o de 485,5 m (3,45) a 2,1 km. Pela aproximação de Logan (T ≈ 1,22·Q/s), as transmissividades seriam de **~23 m²/d** no de 340 m e **~100 m²/d** no de 485,5 m (cálculo próprio). Duas leituras são possíveis:
  - os arenitos limpos ficam abaixo de ~340 m nesse setor; ou
  - o poço de 340 m tem filtros mal posicionados ou em pelitos.
  
  Certeza baixa a média.
- **ARA/CE/014 não é, pelos dados do SIAGAS, um poço público ou comunitário.** É de pessoa física, estava "não instalado" em 1998 e não tem teste nem química. Fica a 0,8 km do poço Frutanor de 340 m e no meio da bateria de irrigação Frutanor de 60–72 m. Duas hipóteses não confirmadas:
  - ter sido incorporado mais tarde ao sistema da Frutanor (certeza baixa);
  - ser apenas uma obra abandonada.
  
  Nenhuma fonte confirma a situação atual.
- **Aquífero raso de Cajazeiras:** o calcário Jandaíra começa a 15–28 m, sob alteração ou arenito argiloso, e continua até pelo menos 80–104 m em todos os perfis a 2–3 km. Tem vazões altas (75–92 m³/h, Q esp. de dezenas a centenas de m³/h/m), mas água salobra e dura (CE 1.318–1.470; dureza 515 mg/L; Cl 227 mg/L). Certeza alta.
- **Açu a W.** A 11–16 km W, nas áreas de afloramento ou subafloramento do Açu sem Jandaíra, a água do Açu raso é doce a pouco salobra (CE 342–920 µS/cm), mas a produtividade é baixa (Q esp. 0,1–0,3). Isso indica que a borda oeste do Jandaíra passa entre Cajazeiras e ~11–15 km a W, provavelmente perto do 4JA-01 e de Campos Verdes, a 6–7 km. Certeza média.

### Gaps
- Faltam perfil litológico, posição de filtros, cimentação, química e data de perfuração dos poços 2300031053 (485,5 m), 2300031276 (340 m), 2300012799 (466 m) e COPAN (560 m). Podem ser pedidos à Frutanor, à COGERH (processos 5971520/2018 e 5971792/2018) e ao Grupo J. Macedo.
- A situação atual do ARA/CE/014 (perfurado? equipado? tamponado?) não foi encontrada em nenhuma fonte pública.
- Os poços Angico I/II e Vila Nova não têm descrição litológica no SIAGAS; o topo dos arenitos só é inferido pela posição dos filtros.
- A ficha do 4JA-02-CE não traz litologia e declara material "plástico geomecânico" para uma obra de 1980, o que é duvidoso.
- Um documento da ABRAFRUTA (assets.ippc.int) que, segundo o buscador, lista uma fazenda "Cajazeiras" e menciona poços cedidos a comunidades **não pôde ser lido**: o host está bloqueado na rede da sessão. A relação com a Frutanor não foi verificada.

## 3. Cadastro COGERH (Plano de Gestão Participativa dos Aquíferos da Bacia Potiguar): cotas, NE, cargas e a cota de Cajazeiras

### Takeaway
O poço COGERH mais próximo é o **COG/ARA/0014, a 1,6 km E**: cota nivelada **22,26 m**, 79 m de profundidade, NE 16,10 m, carga 6,16 m em 03/10/2008. O COG/ARA/0012, a 2,65 km E, tem cota 21,03 m e carga 6,08 m. Esses valores e as cotas SIAGAS dos poços MAISA a 7,6–10 km SW/S (26–30 m) dão uma **melhor estimativa de cota para Cajazeiras de ~22 m (faixa de 20 a 26 m)**. Todos os poços COGERH num raio de 12 km são rasos (≤101 m) e representam o sistema Jandaíra/Barreiras. O cadastro não tem poço do Açu perto de Cajazeiras.

### Cited Findings
- **Método do levantamento.** As cotas foram medidas por levantamento geodésico com GNSS LEICA CS900, processado no LEICA GEO Office 5.0 no **datum SAD69, zona 24M**, com o modelo geoidal **MAPGEO 2004** (IBGE) para a cota final — [COGERH, Plano de Gestão Participativa dos Aquíferos da Bacia Potiguar](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)
- A Tabela 4.1 ("Resultado do levantamento planialtimétrico e dados hidráulicos") traz código, município, UTM N/E, profundidade informada, NE, ND, Q e cota. A Tabela 4.2 ("Dados de nível estático e da carga hidráulica dos poços… em 2008") traz NE, carga H e data — [COGERH, Bacia Potiguar](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)
- Poços COGERH a até ~15 km de Cajazeiras. Distâncias e rumos são cálculo próprio a partir das UTM SAD69, sem conversão para SIRGAS (diferença da ordem de dezenas de metros). Fonte de todas as linhas: [COGERH, Tab. 4.1 e 4.2](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf).

| Código COGERH | UTM E / N (SAD69) | Dist./rumo | Prof. inf. (m) | NE (m) | Q (m³/h) | Cota (m) | Carga H (m) / data |
|---|---|---|---|---|---|---|---|
| COG/ARA/0014 | 668.026 / 9.461.875 | 1,59 km E | 79,03 | 16,10 | 100 | **22,26** | 6,16 (03/10/2008) |
| COG/ARA/0012 | 669.102 / 9.461.686 | 2,65 km E | 60,00 | 14,95 | — | **21,03** | 6,08 (03/10/2008) |
| COG/ARA/0003 | 671.042 / 9.462.158 | 4,61 km E | 24,12 | 9,50 | — | 15,19 | 5,69 (03/10/2008) |
| COG/ARA/0006 | 671.829 / 9.460.883 | 5,43 km E | 45,76 | 21,09 | — | 26,20 | 5,11 (03/10/2008) |
| COG/ARA/0005 | 672.208 / 9.460.642 | 5,84 km E | 44,99 | 22,11 | — | 29,56 | 7,45 (03/10/2008) |
| COG/ARA/0043 | 672.343 / 9.462.833 | 6,00 km E | 40,00 | 20,19 | 40 | 25,90 | 5,71 (02/10/2008) |
| COG/ARA/0105 | 674.015 / 9.465.351 | 8,41 km ENE | 30,00 | 6,08 | — | 11,57 | 5,49 (23/10/2008) |
| COG/ARA/0110 | 675.377 / 9.465.274 | 9,63 km ENE | — | 5,90 | — | 10,18 | 4,28 (23/10/2008) |
| COG/JAG/0041 | 655.614 / 9.465.513 | 11,50 km WNW | 75,00 | 13,03 | — | **36,89** | **23,86** (16/12/2008) |
| COG/ARA/0115 | 677.022 / 9.466.740 | 11,73 km ENE | 60,00 | 5,25 | — | 10,43 | 5,18 (23/10/2008) |
| COG/ARA/0117 | 677.171 / 9.467.030 | 11,99 km ENE | 39,80 | 7,60 | — | 12,95 | 5,35 (23/10/2008) |
| COG/JAG/0044 | 655.978 / 9.468.974 | 12,78 km NW | — | 1,87 | — | 25,94 | **24,07** (16/12/2008) |
| COG/ARA/0118 | 678.026 / 9.468.435 | 13,41 km ENE | 101,40 | 4,25 | 30 | 10,68 | 6,43 (23/10/2008) |
| COG/JAG/0042 | 652.476 / 9.466.069 | 14,66 km WNW | 75,00 | 17,48 | — | 21,56 | 4,08 (16/12/2008) |

- O texto do plano informa que, nas áreas aflorantes, a carga calculada (cota menos NE) representa uma única unidade aquífera: no Jandaíra, "porque não se tem notícia de poços suficientemente profundos para atingir a Formação Açu". Por falta de poços no Açu aflorante, o plano apresenta mapa de fluxo **só para o sistema Jandaíra**, com fluxo predominante para **N-NE** — [COGERH, Bacia Potiguar](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)
- O cadastro do plano soma 784 poços na porção cearense da bacia, 123 deles em Aracati — [COGERH, Bacia Potiguar vol. 1](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Bacia-Potiguar-1.pdf)
- Cotas do SIAGAS nos poços profundos a até ~10 km (só 4 de 259 pontos a até 10 km têm cota) — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php):
  - Fronteira: **26 m** (7,64 km SW);
  - Angico II: **30 m** (9,83 km SSW);
  - Angico I: **26 m** (10,21 km S);
  - São Romão I: **24 m** (7,50 km ESE);
  - Juremas: 121 m (9,34 km SSW) — valor isolado e incompatível com os vizinhos de 26–30 m, provável erro.
- Sem cota no SIAGAS (campo "0"): 2300031053, 2300031276, 2300012799, 4JA-01 e todos os ARA/CE de Cajazeiras — [fichas SIAGAS](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053)

### Inferences
- **Melhor estimativa de cota em Cajazeiras: ≈ 22 m, faixa de 20 a 26 m** (certeza média; erro provável de ±5 m). A base são os dois pontos nivelados mais próximos (22,26 e 21,03 m, a 1,6–2,7 km E). Para leste a cota cai para 15 m (Cacimba Funda) e para ~10–13 m (ENE). Para S/SW sobe a 26–30 m (MAISA). A WNW chega a 37 m (JAG/0041).
- **Carga do sistema raso em Cajazeiras: ≈ +5 a +7 m** (cálculo próprio). Vem de duas fontes coerentes: a COGERH de 2008 (6,1–6,2 m a 1,6–2,7 km) e as outorgas de 2018 junto à comunidade (NE 15,0–17,6 m com cota ~22 m).
- **Carga do Açu em Cajazeiras.** Com cota ≈ 22 m e NE de 116,8–137,2 m (Frutanor, 2018), a carga seria **≈ −95 a −115 m** (cálculo próprio). Isso dá um **gradiente vertical descendente de ~100 m** entre o Jandaíra salobro e o Açu.
  - Consequência: qualquer falha de cimentação ou poço mal construído leva água do Jandaíra para baixo, para o Açu.
  - Certeza alta para o sentido; média para a magnitude, porque o NE pode estar afetado pelo bombeamento vizinho e a cota é estimada.
- **Evolução histórica da carga do Açu** (cálculo próprio com as cotas SIAGAS):
  - 4JA-01, 1977: surgente, carga acima do terreno;
  - Angico II, 1987: −21 m (30 − 51,1);
  - Fronteira, 1995: −48 m (26 − 74);
  - Angico I, 1995: −81 m (26 − 107);
  - Cajazeiras, 2018: −95 a −115 m.
  
  São poços diferentes, mas a tendência de queda de ~100 m em 40 anos é coerente com a já descrita para Cacimba Funda. Certeza média.
- Cargas de ~24 m em JAG/0041 e JAG/0044, a 11–13 km WNW, contra ~4–6 m em JAG/0042 e nos poços de Aracati, sugerem um alto potenciométrico raso a W/NW, coerente com fluxo para N-NE. Certeza baixa: a diferença pode refletir aquíferos diferentes (Açu aflorante × Jandaíra).

### Gaps
- O plano da COGERH não tem coluna "aquífero" nas Tabelas 4.1–4.2. Os anexos lidos não trazem perfil dos poços próximos. A atribuição ao Jandaíra é inferência.
- Não foi possível consultar um MDE (SRTM/ASTER): o serviço api.opentopodata.org está bloqueado na rede da sessão. A cota de Cajazeiras deve ser confirmada por nivelamento GNSS, como fez a COGERH.
- Não há medida de NE do Açu na própria comunidade nem série temporal de níveis do Açu nos poços próximos.

## 4. O que os poços dizem sobre a base do Jandaíra, o topo dos arenitos limpos do Açu e o embasamento em Cajazeiras

### Takeaway
Cajazeiras fica na **transição** entre dois domínios:
- **domínio W/SW raso** — 4JA-01 a 6 km WSW: Jandaíra até 80 m, arenitos limpos de 244 a 344 m, embasamento a 360 m. Fronteira a 7,6 km SW: Jandaíra 0–62 m, filtros 254–359 m, embasamento abaixo de 378 m;
- **domínio espesso a S/SSW e E** — Angico, Vila Nova, 4MO-04 e Vitamais: cimentação até 302–404 m, filtros de 372 a 621 m, embasamento a 516 m no 4MO-04.

Os poços de Cajazeiras apontam para uma coluna **mais espessa que a de Bernardo Marinho**: calcário até ≥100 m a 2–3 km; um poço de 485,5 m com 250 m³/h a 3,6 km N; e o poço de 340 m pouco produtivo. Estimativa (certeza baixa):
- **base do Jandaíra a ~100–180 m**;
- **topo dos arenitos limpos produtivos a ~300–380 m**;
- **embasamento a ~420–550 m**.

### Cited Findings
- Domínio W/SW raso — [SIAGAS 2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007); [SIAGAS 2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479):
  - 4JA-01 (6,0 km WSW): calcário até 73 m; Jandaíra até 80 m; pelitos com arenitos finos de 73 a 244 m; arenitos grossos quartzosos e conglomeráticos em 244–276, 288–293, 299–329 e 335–344 m; embasamento a 360 m (alterado até 371 m);
  - Fronteira (7,6 km SW): Jandaíra 0–62 m; Açu de 62 m até o fundo (378 m); cimentação até 230 m; filtros de 254 a 359 m.
- **Domínio intermediário NW** — [SIAGAS 2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273); [SIAGAS 2300031297](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031297) (Cidade da Esperança, lida na rodada anterior):
  - Lagoa do Mato (10,1 km NNW): marga/calcarenito até 78,5 m; arenito com calcarenito até 165 m; arenitos até 233 m (fundo);
  - Cidade da Esperança (15,6 km NNW): calcarenito até 64 m; argilito/arenito até 136 m; arenitos calcíferos até 429 m; embasamento a 429 m.
- **Domínio espesso S/SSW** — [SIAGAS 2600000483](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000483); [SIAGAS 2600000482](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000482); [SIAGAS 2600000484](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000484); [SIAGAS 2600000417](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000417):
  - Angico II (9,8 km SSW): 568,5 m; revestimento cego e cimentação até 302 m; cego até 387 m; filtro 387–545 m;
  - Angico I (10,2 km S): 622 m; cimentação até 404 m; cego até 417,5 m; filtro 417,5–621 m;
  - Vila Nova (18,2 km SSW): cimentação até 354 m; filtro 372–519 m;
  - 4MO-04 (18,4 km SSW): Jandaíra 0–192 m (cavernas 15–89 m); argila areno-siltosa 192–408 m; **arenito grosso 408–516,5 m**; cristalino a 516,5 m.
- **Domínio espesso S/SE** (nota anterior): MAISA, com Jandaíra até 183–336 m, Açu até 640–805 m e embasamento a 645–670 m — [SIAGAS 2600000433](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000433); [SIAGAS 2600000414](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000414)
- **Cajazeiras e arredores** — [SIAGAS 2300030999](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030999); [SIAGAS 2300031001](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031001); [SIAGAS 2300031038](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031038); [SIAGAS 2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053); [SIAGAS 2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276); [SIAGAS 2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799); [SIAGAS 2300012805](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012805); [SIAGAS 2300031031](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031031):
  - calcário até 100–104 m (fundo) nos poços de 2,8–2,9 km WNW e N;
  - poços de 485,5 m (3,65 km N, Q esp. 3,45) e 340 m (4,94 km NNW, Q esp. 0,8);
  - ARA/CE/014 de 466 m (4,33 km NNW);
  - COPAN de 560 m (4,33 km NE);
  - Vitamais de 500 m (5,2–6,3 km E/ENE, Q esp. 3,2–3,9).
- **Borda ocidental do Jandaíra** — [SIAGAS 2300031969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031969); [SIAGAS 2300031979](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031979); [SIAGAS 2300023097](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300023097):
  - na Fazenda Perereca (Jaguaruana, 15,8–19,5 km W) não há calcário: o Açu (arenito fino com matriz calcítica e argilito vermelho) vai da superfície até 150–168 m;
  - em Bom Sucesso (Quixeré, 36,8 km WSW, cota 160): Jandaíra 10–64 m; Açu 64–358 m, com arenitos grossos só em 320–358 m; granito a 358 m.
- **Isópacas regionais** (ANA, Projeto Chapada do Apodi). A estimativa por setor (Tab. 4.57) dá ao Açu espessura média de 302–351 m no setor A2 – Mata Fresca. Os poços do Açu em Baraúna, "que se encontram na Plataforma de Aracati", têm 500–600 m. O mapa de isópacas (Fig. 4.73) cobre só o lado RN do projeto e não abrange Cajazeiras — [ANA/COGERH, RF Vol. III – Hidrogeologia](https://portal.cogerh.com.br/wp-content/uploads/2018/10/Volume%20III%20-%20Hidrogeologia.pdf)

### Inferences
- **Base do Jandaíra em Cajazeiras: ~100–180 m** (certeza baixa a média). O mínimo de ~100 m vem dos poços de irrigação de 2–3 km, que terminam em calcário fraturado a 100–104 m. O Jandaíra engrossa de W para E/S: 62–80 m em Fronteira e no 4JA-01, a 6–8 km W/SW; 192 m no 4MO-04; 183–336 m na MAISA. Cajazeiras está mais perto do domínio W, mas já com ≥100 m de calcário.
- **Topo dos arenitos limpos (Açu inferior): ~300–380 m** (certeza baixa). Há três argumentos:
  - **(a)** no 4JA-01 os arenitos grossos começam a 244 m, logo abaixo de ~165 m de pelitos e arenitos finos (80–244 m). Somando a esse pacote a diferença de espessura do Jandaíra, o equivalente em Cajazeiras ficaria a ~265–345 m;
  - **(b)** o poço de 340 m, a 4,9 km NNW, rende pouco (Q esp. 0,8). Ou não alcançou o pacote de arenitos limpos, ou o tem pouco desenvolvido;
  - **(c)** o poço de 485,5 m a 3,65 km N rende 3,45 m³/h/m e os de 500 m da Vitamais 3,2–3,9 m³/h/m. A produção principal está, portanto, abaixo de ~340 m nesse setor.
  
  Nos poços do domínio espesso ao sul (Angico, Vila Nova, 4MO-04), os filtros começam a 372–418 m e os arenitos grossos a 408 m.
- **Embasamento: ~420–550 m** (certeza baixa).
  - O 4JA-01 dá 360 m e Cidade da Esperança 429 m; Fronteira não o atingiu até 378 m.
  - A 3,65 km N há um poço produtivo de 485,5 m, e outros de 466 m e 560 m a 4,3 km NNW/NE, o que sugere sedimentos até ≥450–480 m nesse setor (um poço de irrigação raramente avança mais de algumas dezenas de metros no cristalino).
  - Ao SSW o embasamento está a 516,5 m (4MO-04); não foi atingido até 622 m em Angico I.
  - O contraste de ≥100 m entre o 4JA-01 (360 m) e o setor N de Cajazeiras (≥480 m?), em ~7–8 km, é compatível com um degrau ou rampa de falha entre os dois. Esse degrau seria do tipo da Falha de Tiradentes já discutida para Cacimba Funda (certeza baixa).
- **Cenários para o furo-piloto de Cajazeiras** (síntese própria):
  - **raso (tipo 4JA-01/Fronteira)**: arenitos limpos a partir de ~250 m e embasamento a ~360–400 m; o poço pararia em ~380–400 m;
  - **intermediário (mais provável, tipo Frutanor 485,5 m)**: Jandaíra até ~120–150 m; Açu pelítico até ~300–350 m; arenitos até ~450–500 m; embasamento a ~470–550 m. O projeto seria de 480–520 m, com cimentação até ~300–350 m;
  - **espesso (tipo Angico)**: filtros a 390–620 m e cimentação até 300–400 m.
  
  Recomenda-se orçar furo-piloto até ~520 m, com perfilagem (raios gama, resistividade, SP) antes de definir revestimento e filtros. Certeza baixa a média.
- **Qualidade esperada.** No domínio cimentado até 230–404 m, a água do Açu é doce (CE 558–712 µS/cm; Cl 78–121 mg/L; dureza 136–191 mg/L). O Açu superior raso a NNW (Lagoa do Mato, filtros 162–225 m) tem Fe 3,16 mg/L, H₂S, Cl 394 mg/L e Na 195 mg/L. Os filtros devem ficar no Açu inferior, e a cimentação deve isolar o Jandaíra e o Açu superior. Certeza média.

### Gaps
- Não existe, em nenhuma fonte pública consultada, perfil litológico de poço a menos de 6 km de Cajazeiras com mais de 104 m de profundidade.
- O topo do Açu e do embasamento nos poços de 485,5 m (Frutanor), 500 m (Vitamais) e 560 m (COPAN) é desconhecido; é o dado de maior valor a obter.
- Perfis ANP dos poços da área Fazenda Belém/Lagoa do Mato não foram consultados neste levantamento (fora do escopo; ver notas ANP da rodada anterior).
- O traçado da falha ou degrau entre o domínio W raso e o domínio espesso não está mapeado na escala local: as isópacas da ANA não cobrem o lado CE junto a Cajazeiras.

## 5. Química e qualidade da água: Jandaíra × Açu no entorno de Cajazeiras

### Takeaway
O sistema raso (Barreiras/Jandaíra) de Cajazeiras é **salobro e duro**: CE de 1.318–1.470 µS/cm e resíduo seco de 857–955 mg/L no núcleo da comunidade; dureza de 515 mg/L e Cl de 227 mg/L em 2008. O **Açu inferior bem cimentado** é doce nos poços MAISA a 7,6–18 km SW/S (CE 558–712 µS/cm). Já o **Açu superior raso** tem problemas: Fe, Mn, H₂S e Cl altos a NNW, e Na/STD perto dos limites a W. **Nenhum poço profundo a menos de 7 km de Cajazeiras tem análise química no SIAGAS.**

### Cited Findings
- **Núcleo da comunidade, recenseamento CPRM de 14/08/1998**: CE de 1.318 a 1.450 µS/cm e resíduo seco de 857 a 942 mg/L em 10 poços de 30–80 m (ARA/CE/024 a 038) — fichas [2300013142](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013142), [2300012942](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012942), [2300012943](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012943), [2300012941](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012941), [2300012831](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012831), [2300013143](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013143), [2300013146](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013146), [2300012810](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012810), [2300012824](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012824), [2300012808](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012808)
- **Prefeitura, Cajazeiras, 45 m**: CE 1.373 µS/cm e resíduo seco 892,45 mg/L (22/08/2009) — [SIAGAS 2300012937](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012937)
- **Vila Cajazeiras, 50 m, 2,72 km W** (24/04/2008): CE 1.470, resíduo seco 955,5, Cl 226,78, dureza 515, Mg 58,65, Na 58,26, HCO₃ 168,13 mg/L — [SIAGAS 2300021784](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300021784)
- **Valores mais altos a até 1,5 km**: CE 1.922 µS/cm (resíduo seco 1.249) a 1,40 km NE e **2.670 µS/cm** (resíduo seco 1.735) a 1,48 km ESE (1998) — [SIAGAS 2300013148](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013148); [SIAGAS 2300013154](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300013154)
- **Açu inferior, domínio cimentado SW/S** — [SIAGAS 2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479); [SIAGAS 2600000483](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000483); [SIAGAS 2600000482](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000482); [SIAGAS 2600000484](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000484):
  - Fronteira: CE 712, pH 7;
  - Angico II: CE 608, Cl 106, dureza 145,2;
  - Angico I: CE 558, Cl 120,7, dureza 191,4, pH 7,3;
  - Vila Nova: CE 560, Cl 78,1, dureza 136,4, pH 7,5.
- **Açu a W, sem Jandaíra ou com Jandaíra fino** — [SIAGAS 2300022828](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022828); [SIAGAS 2300022000](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022000); [SIAGAS 2300031969](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031969); [SIAGAS 2300032029](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032029); [SIAGAS 2300023097](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300023097):
  - Serra Dantas (154 m): CE 342, pH 8,8;
  - Campos Verdes (150 m): CE 683, resíduo seco 444;
  - Perereca (150–168 m): CE 726–920, STD 577,5, Na 86–110, Cl 112–139;
  - Bom Sucesso (364,5 m): CE 898,6, STD 540, Cl 190, Na 84,4, Fe 0,005.
- **Açu superior a NNW (Lagoa do Mato, filtros 162–225 m)**: CE 1.577, odor sulfídrico, Fe 3,16, Mn 0,35, Cl 394, Na 195, K 181, NO₂ 4,89, cor 150 PtCo e turbidez 32 NTU (1999) — [SIAGAS 2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273)

### Inferences
- A água rasa de Cajazeiras excede os VMP de potabilidade adotados no relatório de Cacimba Funda (STD 500 mg/L; dureza 300 mg/L; [Portaria GM/MS 888/2021, cópia da Vigilância Sanitária Rio](https://vigilanciasanitaria.prefeitura.rio/wp-content/uploads/sites/84/2023/05/Portaria-GM-MS-no-888_2021-Qualidade-agua-para-consumo-humano.pdf)). O resíduo seco é de 857–955 mg/L e a dureza chegou a 515 mg/L ([SIAGAS 2300021784](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300021784)). Um poço municipal precisa captar o Açu inferior e isolar o Jandaíra. Certeza alta.
- O Açu de 150–365 m a W tem STD de 540–580 mg/L e Na de 84–110 mg/L, no limiar do padrão de STD. O Açu inferior cimentado ao sul é mais doce (CE ~560–710 µS/cm; STD estimado ≈ 360–460 mg/L, cálculo próprio com STD ≈ 0,65 × CE). Isso reforça filtros no Açu inferior. Certeza média.

### Gaps
- Não há química (nem CE) dos poços de 340–560 m num raio de 7 km de Cajazeiras. Também não há dados de F⁻, Fe, Mn ou NO₃ do Açu inferior próximo; os poços MAISA têm só CE, Cl, dureza, Ca, Mg e alcalinidade.
- Não há análise de água do Açu com data posterior a 2016 em nenhum poço a menos de 40 km a W de Cajazeiras.
