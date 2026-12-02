# Rodada 2 — Dados primários SIAGAS/SGB e diagnósticos CPRM no entorno do sítio "Cacimba Funda" (Mata Fresca, Aracati-CE)

Sítio: lat -4,86215 / long -37,45840 (UTM 24S ≈ E 670.949 / N 9.462.378).

Nota de método (vale para todo o documento):
- Nesta rodada os servidores do SGB estavam acessíveis. O SIAGAS foi consultado em **01/12/2026** pela "Pesquisa por Área" ([pesquisa_coordenada.php](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)), com retângulo lat -4,68 a -5,04 e long -37,28 a -37,64 (≈ ±20 km em torno do sítio). A busca retornou **733 pontos** em Aracati, Icapuí, Jaguaruana (CE) e Mossoró, Baraúna, Tibau, Grossos (RN). A lista completa foi exportada em CSV pelo próprio SIAGAS. Distância e rumo de cada ponto até o sítio foram acrescentados por cálculo próprio (haversine). O arquivo foi salvo em `research_notes/Poço profundo Cacimba Funda Aracati/siagas_pocos_raio20km_2026-12-01.csv`.
- Perfis litológicos, dados construtivos, testes e química vêm da **ficha individual** de cada poço (`https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=<código>`), lida em 01/12/2026. Datas entre parênteses são as do próprio registro (teste, coleta ou perfuração).
- Distâncias e rumos são **cálculo próprio**. Cotas, níveis e vazões são os valores do SIAGAS, sem correção.
- Muitos poços de irrigação próximos foram cadastrados pela COGERH a partir de processos de outorga (nome "…//COCAS…//"). Nesses registros a data de perfuração aparece como "01/01/1900", ou seja, **desconhecida**. Em geral eles têm teste (NE/ND/Q), mas não têm perfil litológico nem química.

## 1. Poços do SIAGAS mais próximos do sítio: profundidade, aquífero, perfil, níveis, vazão, qualidade e construção

### Takeaway
Há **3 poços com 500–560 m a menos de 3 km do sítio**: dois da Agropecuária Vitamais (500 m, NE 83–92 m, ND 122–124 m, Q 125–126 m³/h, teste de 2019) e o da COPAN (560 m). Num raio de 5–8 km há mais 6 poços de irrigação de 340–667 m, com NE de 107–137 m e Q de 50–256 m³/h (2017–2018). Nenhum desses poços próximos tem perfil litológico ou química no SIAGAS.

Os perfis completos que permitem fixar a estratigrafia estão a 10–17 km:
- **ao sul**, nos poços MAISA/CPRM (Barreiras até 15–70 m; Jandaíra até 183–336 m, com cavernas; Açu até 640–805 m; embasamento a 645–670 m);
- **a leste**, na Fazenda Famosa (perda total de circulação de 42 a 280 m; arenitos Açu até 686–851 m);
- **a oeste e noroeste** (Bernardo Marinho e área Petrobras), onde a bacia é mais rasa: Jandaíra até 62–80 m e embasamento a 360–441 m.

A água do Açu é boa nos poços MAISA ao sul (CE 558–712 µS/cm). Na Fazenda Famosa, a leste, ela é **variável a salobra** (CE 550 a 4.650 µS/cm). O sistema raso Barreiras/Jandaíra junto ao sítio é salobro (CE 1.350–1.824 µS/cm; dureza 330–560 mg/L).

### Cited Findings

#### 1.1 Estatística do entorno (exportação SIAGAS de 01/12/2026; contagens por cálculo próprio)
- Raio de 5 km: **134 pontos** (125 em Aracati, 4 em Baraúna, 3 em Mossoró, 2 em Tibau). Por profundidade: <40 m = 23; 40–80 m = 95; 80–150 m = 8; 150–300 m = 0; >300 m = 3. Os 37 poços com condutividade (CE) medida ficam entre **1.350 e 2.670 µS/cm** (mediana ≈ 1.550); nenhum tem CE < 750 µS/cm. Uso declarado mais comum: irrigação (78 pontos) — [SIAGAS, pesquisa por área](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)
- Raio de 10 km: **333 pontos**, 11 deles com >300 m (NE mediano 112 m, mín. 83 e máx. 137 m; Q mediana 246 m³/h). Nos poços de 40–80 m, o NE mediano é 22 m e a Q mediana 62 m³/h. Entre os 97 poços com CE: 2 abaixo de 750 µS/cm, 80 entre 750 e 2.300, 15 acima de 2.300 (máx. 14.800) — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)
- Raio de 15 km: 433 pontos (61 com ≥100 m; 31 com ≥200 m). Raio de 20 km: 599 pontos (45 com ≥200 m; o mais profundo tem 1.061 m) — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)
- No campo "Formação", 660 dos 733 pontos estão sem preenchimento. Entre os preenchidos: Jandaíra 43, Açu 9, "Juro-Cretáceo" 6, Grupo Apodi 4, Barreiras 1 e cristalino 3 — [SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)

#### 1.2 Poços profundos (>300 m) mais próximos — lado CE, até ~8 km

| Código SIAGAS | Local / proprietário | Dist. / rumo | Prof. (m) | NE / ND (m) | Q (m³/h) | Q esp. (m³/h/m) | Data do teste | Observações |
|---|---|---|---|---|---|---|---|---|
| [2300030987](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030987) | Cacimba Funda / Agropecuária Vitamais | 1,8 km E | 500 | 92 / 124 | 126 | 3,94 | 14/11/2019 (contínuo) | Diâmetros de perfuração: 12" (0–15 m), 10" (15–43), 8" (43–70). Boca 8". Sem perfil, filtros ou química. Data de perfuração desconhecida. **Tem as mesmas coordenadas do poço 2300030985 (70 m, NE 12,88, Q 92): possível duplicidade ou erro de cadastro** |
| [2300031031](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031031) | Cacimba Funda / Vitamais | 1,8 km N | 500 | 83,44 / 122,15 | 125 | 3,23 | 14/11/2019 | Boca 8". Sem perfil nem química |
| [2300012805](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012805) | COPAN / Grupo J. Macedo (ARA/CE/021) | 3,0 km NNW | 560 | — | 14 | — | cadastro CPRM 14/08/1998 | Boca 9". Abastecimento múltiplo. Sem NE, perfil nem química |
| [2300031056](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031056) | Faz. Palmares / Brazil Melon | 5,3 km NE | 642,41 | 107,63 / 135,85 | 250 | 8,86 | 09/08/2018 | Diâmetro 8" de 0 a 30 m |
| [2300031053](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031053) | Sítio Cajazeiras / Frutanor | 5,4 km WNW | 485,5 | 137,17 / 209,73 | 250 | 3,45 | 04/10/2018 | — |
| [2300031003](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031003) | Faz. Flamengo / Agrícola Famosa | 6,6 km E | 663 | 130,15 / 147,28 | 249,8 | 14,58 | 05/09/2017 | Boca 6" |
| [2300031020](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031020) | Faz. Flamengo / Agrícola Famosa | 7,7 km E | 667 | 126,7 / 142,2 | 256,2 | 16,53 | 05/09/2017 | Perfuração 12" de 0 a 33,5 m e 8" de 33,5 a 62 m |
| [2300012799](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012799) | Cajazeiras / J. Maurício P. de Oliveira (ARA/CE/014) | 7,3 km WNW | 466 | — | — | — | 13/08/1998 | "Não instalado" no recenseamento CPRM 1998 |
| [2300031276](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031276) | Sítio Cajazeiras – DT Mata Fresca / Frutanor | 7,5 km WNW | 340 | 116,79 / 180,3 | 50,8 | 0,80 | 20/09/2018 | Baixa produtividade |
| [2600000485](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000485) | Faz. São Romão I, Mossoró-RN ("9MO-MO") | 5,0 km SSE | 711 | — | — | — | perfurado em 1981 (Petrobras) | Nenhum dado além da profundidade |
| [2300031040](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031040) | Flamengo / Agrícola Famosa | 11,3 km ENE | 750 | 140,86 / 149,4 | 99,35 | 11,63 | 10/04/2018 | — |

Fonte de todas as linhas: ficha SIAGAS do código indicado (consulta em 01/12/2026).

#### 1.3 Poços com perfil litológico/estratigráfico completo (10–17 km) — base para prever a coluna no sítio

**Ao sul e sudeste (MAISA/CPRM, Mossoró e Baraúna-RN, bacia mais espessa)**
- [2600000433](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000433) — 4MO-28-RN "União" (MAISA), 9,9 km SSE, cota 55 m. Perfurado pela CPRM (rotativo) em 30/01/1984 até **668 m**.
  - Estratigrafia: Barreiras 0–51; **Jandaíra 51–248** (calcário 54–57; **intervalo com cavernas 57–230**; calcário 230–248); **Açu 248–662** (folhelho intercalado com arenito 248–494; arenito intercalado com folhelho 494–665); "Juro-Cretáceo" (folhelho) 662–668.
  - Aquífero poroso **confinado, topo 467 / base 662**.
  - Construção: revestimento 20" de 15,5 a 57 m e 9" de 57 a 490 m; filtros espiralados 9" em 490–515 e 563–636 m; cimentação de 0 a 490 m; pré-filtro de 490 a 668 m.
  - Teste (04/04/1995): **NE 88, ND 133, Q 246 m³/h**, Q esp. 5,47.
  - Química: **CE 580 µS/cm**, pH 7,4, Ca 150, Cl 85,2, dureza 160, Mg 10,6, alcalinidade 130 mg/L.
- [2600000481](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000481) — MSA-02-RN / Apodi P-15 (MAISA), 10,7 km S, cota 52 m. Perfurado pela CONTEP (rotativo) em 31/03/1993 até **684,5 m**.
  - Estratigrafia: Barreiras 0–36; **Jandaíra 36–214**; **Açu 214–684,5**. Aquífero confinado, topo 214.
  - Construção: perfuração 36" até 48,5 m, 27 1/4" até 140 m, 20" até 473,7 m, 17 1/2" até 678 m. Revestimentos de aço sem costura: 24" (48–140 m), 16" (140–470 m), 8 5/8" de 470 m em diante. Filtros "super-weld" 9 1/8" em 484–496, 513–519, 535–597 e 614–659 m. Cimentação até 470 m; pré-filtro de areia de 1–2 mm de 470 a 684,5 m.
  - Teste de 24 h (01/03/1995): **NE 133, ND 178, Q 361 m³/h**, Q esp. 8,02.
  - Química: **CE 570 µS/cm**, pH 7,4, Ca 120, Cl 85,2, dureza 151,8, alcalinidade 180 mg/L.
- [2600000454](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000454) — 4MO-02-RN, 11,0 km SSE, cota 40 m. CPRM, 1973, **677,5 m**.
  - Estratigrafia: Barreiras 0–15; Jandaíra 15–240 (**cavernas 21–105**); Açu 240–670,5 (arenito/folhelho 240–510; arenito grosso 510–670,5); **rocha cristalina 670,5–677,5**. Aquífero com topo 531 e base 670,5.
  - Construção: filtro 6" de 539 a 676 m; cimentação de 0 a 539 m.
  - Teste (31/10/1981): NE registrado 0, ND 22,54, Q 56 m³/h. Situação em 1995: abandonado.
- [2600000444](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000444) — 4MO-27-RN "Pomar", 12,9 km SSE, cota 56 m. CPRM, 1983, **736 m**.
  - Estratigrafia: Barreiras 0–55; Jandaíra 55–266 (**perda de circulação 94–232**); Açu 266–736 (folhelho/argilito/arenito fino 266–576; arenito de granulometria crescente para a base 576–736). Aquífero com topo 603.
  - Construção: filtro 583,5–666,7 m; cimentação de 0 a 570 m.
  - Teste de 3 h (04/10/2004): NE 112,3, ND 114,27, Q 9,6.
  - Química: CE 647 µS/cm, Cl 92,3, dureza 182,6 mg/L.
- [2600000457](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000457) — 4MO-35-RN "Pauliceia", 14,2 km SSE. CPRM, 1988, 780 m.
  - Estratigrafia: Jandaíra 0–336; Açu 336–780. Filtro 497–661,5 m.
  - Teste (22/08/1988): NE 77,8, ND 81,5, Q 9. CE 656 µS/cm (02/11/2003).
- [2600000414](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000414) — 4MO-01-RN, 15,0 km SSW. CPRM, 1973, 648,9 m.
  - Litologia: areia argilosa 0–6; calcários com **cavernas 15–70**; calcários e argilas até 195; folhelho com arenito 195–501; arenito médio 501–645; **Pré-Cambriano 645–648,9**. A coluna de formações registra Jandaíra 15–240 e Açu 240–648.
  - Teste (20/04/1979): NE 38,2, Q 50.
- [2600000478](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000478) — 9REAL-1-RN / P-17, 13,8 km SSW, 1994, 681 m.
  - Estratigrafia: Barreiras 0–42; Jandaíra 42–228; Açu 228–681 (aquífero com topo 442).
  - Construção: filtro inox 8" de 420,5 a 670 m.
  - Teste (01/05/1995): NE 107, Q 270. Química: CE 565 µS/cm, Cl 85,2, dureza 151,8.
- [2600000477](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000477) — Aroeira / P-18, 15,5 km SSW, 1994, 636 m.
  - Estratigrafia: Barreiras 0–35,2; Jandaíra 35,2–183,2; Açu 183,2–636. Filtro 415–630 m.
  - Teste (01/04/1995): NE 125, ND 191, Q 293. Química: CE 680 µS/cm, Cl 170,4, dureza 242.
- [2600000482](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000482) e [2600000483](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000483) — Angico I e II, 12,4–12,7 km SW/SSW, 622 e 568,5 m (1987).
  - Filtros: 417,5–621 m e 387–545 m.
  - Testes: NE 107 / ND 136 / Q 89 (01/03/1995) e NE 51,1 / ND 87,12 / Q 180 (30/11/1987).
  - Química: CE 558 e 608 µS/cm; Cl 120,7 e 106; dureza 191,4 e 145,2.
- [2600000446](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000446) — 4MO-16 "Pedra Preta", 17,1 km SSE, 1979, 742 m.
  - Estratigrafia: Barreiras 0–26; Jandaíra 26–305; Açu 305–740.
  - Teste (05/03/1995): NE 98, ND 135, Q 150. Química: CE 612 µS/cm, Cl 78,1.
- [2600000442](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000442) — 4MO-21, 17,6 km S, 1981, **1.061 m**.
  - Estratigrafia: Jandaíra 0–299; Açu 299–805; "Juro-Cretáceo" 805–1.061. Filtro 620–700 m.
  - NE 110 m (27/07/1995).
- [2600000431](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000431) — 4MO-03, 16,9 km S, 1973, 685 m. Jandaíra 0–186; Açu 186–685. Filtro 560–683 m.
  - Teste (10/12/1973): **NE 31,15**, ND 42,2, Q 34,26.
- [2600000480](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000480) — MSA-01 "Montana", 15,5 km S, 698 m. Barreiras 0–70; Jandaíra 70–292; Açu 292–698.
  - O teste (01/03/1995: NE 133, ND 178, Q 361) é **idêntico ao do MSA-02**, o que sugere cópia de dados.

**A leste (Fazenda Famosa, Icapuí-CE / Tibau-RN)**
- [2300036585](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300036585) — "PT 2.0" da Agrícola Famosa, 11,8 km E. Perfurado (rotativo) em 10/11/1993 até **686 m**. O código [2300032893](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032893) tem as mesmas coordenadas, perfil e teste (683 m): é a mesma obra cadastrada duas vezes.
  - Perfil: argilito 0–31; arenito grosso 31–42; **42–280 m "rocha intemperizada e decomposta — intervalo perfurado sem retorno de lama"** (perda total de circulação, compatível com o Jandaíra cárstico); folhelhos com níveis de calcarenito e arenito 280–353; alternância de arenito fino-médio de matriz calcífera e folhelho 353–485; arenito com folhelho 485–542; arenito médio-grosso 542–595; **arenito grosso conglomerático 595–686**.
  - Filtros de aço com costura 7" em 463–478 e 526–686 m.
  - Teste (05/08/2016): **NE 128,23, ND 148,49, Q 180 m³/h**, Q esp. 8,89.
- [2300021787](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300021787) — Faz. Famosa / Sítio Gravier, 11,7 km E. Perfurado (rotativo) em 10/08/1993 até 682 m.
  - Construção: filtros em 463–476, 526–554, 566–580 e 592–682 m; **cimentação de 0 a 463 m**; pré-filtro de 463 a 682 m.
  - Teste (18/12/2007): NE 99,9, ND 125, Q 180.
  - Química (22/06/2007): **CE 2.000 µS/cm**, pH 7,2, **Cl 430,1**, resíduo seco 1.300, **dureza 545**, Ca 285,4, Mg 140,8, Na 167, HCO₃ 183,8 mg/L.
  - Filtros e cimentação coincidem com os do poço anterior; pode ser a mesma obra, com ~200 m de diferença de coordenadas.
- [2600023496](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600023496) — HE847, Faz. Famosa, Tibau-RN, 11,2 km E. Perfurado pela Azevedo & Travassos em 20/02/2003 até **840 m**.
  - Teste escalonado (20/02/2003): NE 100,73, ND 121,19, Q 163. CE **2.360** µS/cm (18/10/2003).
- [2600023499](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600023499) — HE850, 13,2 km E, 800 m (2003). NE 104,87, ND 124,34, Q 120. CE **550** µS/cm (18/10/2003).
- [2600023495](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600023495) — HE846, 11,8 km E, 851 m (2003, Cia. Potiguar de Perfuração). Não instalado. NE 56, Q 26. CE **4.650** µS/cm.
- [2600003608](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600003608) — 4GR-02-RN, "Fazenda Famosa (Mata Fresca)", Tibau, 11,6 km E, cota 47 m. Perfurado pela Petrobras (rotativo) em 06/06/1983 até 706 m. A formação é registrada só como "Açu 0–706" (sem detalhe).
  - Construção: revestimento inox 9 5/8" de 0 a 108 m, 6 1/2" de 98 a 497 m e 4" de 497 a 599 m; filtro 599,4–704,8 m; cimentação de 0 a 494 m e de 498 a 590 m.
  - Teste de 6 h (24/02/1992): **NE 49,1, ND 56,62, Q 42,35**, Q esp. 5,63.

**A oeste e noroeste (borda/Plataforma de Aracati e área Petrobras/Fazenda Belém; bacia rasa)**
- [2300022007](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300022007) — 4JA-01-CE (CPRM), Assentamento Bernardo Marinho/Serra Dantas, 10,4 km WSW. Perfurado (rotativo) em 09/08/1977 até 380 m.
  - Estratigrafia: **Jandaíra 0–80; Açu 80–360; Complexo Gnáissico-Migmatítico 360–380**.
  - Litologia: calcários com siltito 1,5–73; siltitos, arenitos finos e argilas 73–244; **arenito grosso quartzoso 244–276, 288–293 e 299–329**; arenito conglomerático 335–344; argila avermelhada 344–360; cristalino decomposto 360–371; embasamento 371–380.
  - Construção: filtros 5 1/2" em 243,6–274,9, 289,8–294,8 e 301,2–344 m.
  - Teste (08/09/1977): **surgente ("S"), vazão livre 28,7 m³/h**, ND 16,95, Q 100 m³/h, Q esp. 5,9.
  - Situação em 21/08/2009: parado.
- [2300005273](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005273) — Lagoa do Mato (Petrobras, ARA/CE/089), 12,2 km NW. Perfurado pela SOHIDRA (rotopneumático) em 23/01/1997 até 233 m.
  - Litologia: marga/calcarenito 0–78,5; arenito intercalado com calcarenito 78,5–165; arenito e arenito/argilito 165–233.
  - Construção: filtros inox 4" em 162–179 e 190,8–224,7 m; cimentação de 0 a 162 m.
  - Teste (28/01/1999): NE 116, ND 140, **Q 2 m³/h** (Q esp. 0,083).
  - Química (23/08/1999): **CE 1.577**, **pH 10,1**, odor **sulfídrico**, Cl 394, **Fe 3,16**, Mn 0,35, Na 195, K 181, NO₃ 22,2, NO₂ 4,89, dureza 25 mg/L.
- [2300031297](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031297) — Cidade da Esperança (Petrobras, ARA/CE/122), 17,1 km NW. Perfurado em 29/09/1997 até 441 m.
  - Litologia: calcarenito 0–64; argilito com arenito 64–136; **arenitos finos a grossos, calcíferos, porosidade fechada a regular, 136–429**; **rocha metamórfica (embasamento) 429–441**.
  - Construção: filtro 225–324 m.
  - Teste (25/01/2014): NE 134,53, ND 177,16, **Q 7,7** (Q esp. 0,18).
- Outros poços Petrobras a NW/NNW, todos de baixa vazão:
  - [2300032907](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300032907) — 348 m, 17,4 km NNW: NE 138,73 / ND 176,29 / Q 19,4 (31/01/2014).
  - [2300030938](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300030938) — 293 m, 21 km NW: NE 63,75 / ND 158,13 / Q 7,27 (2014).
  - [2300009530](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300009530) — "Belém", 470 m, 15,9 km NNW: CE 641 µS/cm, resíduo seco 417 mg/L (13/08/1998).
- [2600000479](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600000479) — "Fronteira" (MAISA), Baraúna, 11,8 km WSW. Perfurado pela CONTEP em 16/05/1993 até 378 m.
  - Estratigrafia: **Jandaíra 0–62; Açu 62–378**.
  - Construção: filtros 9 1/8" em 254–263, 274,5–279,7, 291,5–334,9 e 340–359,4 m; cimentação de 0 a 230 m.
  - Teste (01/04/1995): NE 74, ND 191, **Q 313 m³/h**, Q esp. 2,68. Química: CE 712 µS/cm, pH 7.

#### 1.4 Poços rasos e médios junto ao sítio (sistema Barreiras/Jandaíra)
- [2300001933](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300001933) — ARA0038, Cacimba Funda, **0,1 km S** do sítio. 24 m, perfurado em 1981 (SOEC/Departamento de Minas).
  - Litologia: "argila plástica" de 0 a 24 m. Filtro 21–24 m.
  - Teste (18/08/1981): NE 10, ND 10,7, Q 8,3.
- [2300019137](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300019137) — SOHIDRA 02/2000, Cacimba Funda (Sisar), 0,5 km ENE. 40 m, percussão, 11/01/2000.
  - Litologia: silte argiloso 0–10; areia média-grossa 10–16; **calcário Jandaíra 16–30**; calcário fragmentado 30–40.
  - Construção: filtros de PVC geomecânico 6" em 8–12 e 20–28 m.
  - Teste (08/02/2000): NE 6, ND 6,9, Q 14,4.
  - Química (19/02/2000): **CE 1.739**, pH 7,51, Cl 208, **dureza 560**, Ca 136, Mg 52,8, Na 90, NO₃ 7,14, SO₄ 29,6, Fe 0,05, alcalinidade 279 mg/L.
- [2300019503](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300019503) — Posto Fiscal de Mata Fresca (SEFAZ), 1,8 km SSE. 65 m, SOHIDRA, 18/06/2002.
  - Litologia: calcário de 0 a 65 m. Filtros em 25–29, 33–41, 45–49 e 53–57 m.
  - Teste (07/07/2002): NE 22, ND 26, Q 8,8.
  - Química (18/07/2002): **CE 1.350**, STD 675, Cl 235,8, dureza permanente 329,9, Na 103,5, Mg 76,6, NO₃ 4,1, Fe 0.
  - O poço anterior no mesmo local, [2300004744](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300004744) (60 m, 1994), tinha NE 24,1, ND 46,5 e Q 2,2.
- Bateria Vitamais (2019), 1,2–2,0 km NE/E:
  - [2300031012](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031012) — 100 m: NE 46,5, ND 61,7, Q 76.
  - [2300031011](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031011) — 100 m: NE 44,5, ND 59,86, Q 78.
  - [2300031000](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031000) — 104 m: NE 14,51, ND 33,67, Q 81.
  - Poços de 50–70 m: NE 8,75–12,9, Q 41–93 m³/h.
  - Fonte da lista: [exportação SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php).
- [2300031038](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031038) — Frutanor, 4,7 km WNW, 100 m.
  - Litologia: calcário decomposto 0–28; calcário 28–50; **calcário fraturado 50–100**.
  - Teste (05/03/2017): NE 34,84, ND 36,84, Q 75, **Q esp. 37,5**.
- Fazenda Flamengo (Agrícola Famosa), ~4 km E: poços de 62–70 m com NE ≈ 26 m e Q de 82–149 m³/h (2015–2017) — [exportação SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php)
- Recenseamento CPRM de 1998 no entorno (ARA/CE/004–089), poços de 19–85 m:
  - CE entre 1.350 e 2.670 µS/cm;
  - [2300005275](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300005275) (53 m, 1,3 km SW): CE 1.547, resíduo seco 1.005 mg/L (15/08/1998);
  - [2300012804](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300012804) (85 m, 3,6 km NW): CE 1.824, resíduo seco 1.186 mg/L (14/08/1998).
- [2600024230](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2600024230) — Assentamento São Romão (Mossoró), 6,4 km SSE, 150 m: **CE 10.300 µS/cm** (05/11/2003).
- Localidades citadas no pedido:
  - "Fazenda Retiro Grande" aparece a 18–23 km NNW (Icapuí/Aracati), com poços de 75–134 m e CE 1.630–2.690 µS/cm. Exemplo: [2300006093](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300006093), 134 m, NE 76, ND 96,2.
  - Nenhum ponto chamado "Volta" ou "Córrego de Areia" aparece no retângulo de ~20 km.
  - "Córrego Mossoró" (RN, 3,5–6,6 km S/SW) tem poços de 40–100 m com CE 1.438–2.160 µS/cm.
  - Fonte: [exportação SIAGAS](https://siagasweb.sgb.gov.br/layout/pesquisa_coordenada.php).

### Inferences
- **Coluna provável no sítio** (certeza média para a ordem das camadas, baixa para as cotas). Os perfis mostram espessamento forte de W/NW para S/E. A base do Jandaíra passa de 62–80 m (Fronteira, Bernardo Marinho, Lagoa do Mato) para 183–336 m (MAISA) e ~280 m (Famosa). O embasamento passa de 360–441 m (Bernardo Marinho, Cidade da Esperança) para 645–670 m (4MO-01, 4MO-02), e não foi atingido até 686–851 m a leste. O sítio fica entre esses grupos de poços. Estimativa:
  - Barreiras/cobertura: 0 a ~10–30 m. Junto ao sítio, o calcário aparece a 16 m (SOHIDRA 2000) e o poço ARA0038 registra argila até 24 m.
  - Jandaíra cárstico/fraturado: até **~100–250 m**. Poços de 100 m a 1–5 km continuam no calcário.
  - Formação Açu: de ~100–250 m até **~450–650 m ou mais**. A parte superior é pelito-arenosa; os arenitos produtivos e mais limpos estão na metade inferior. Por analogia, os filtros devem ficar entre ~300 e ~650 m: MAISA filtrou 417–700 m, Famosa 463–686 m e Fronteira (a oeste) 254–359 m.
  - Embasamento: ~400–650 m. Os poços de 500 e 560 m a menos de 3 km do sítio não têm perfil que confirme essa profundidade.
- **Nível estático atual no Açu**: provavelmente **~85–140 m**. Os poços de 500–667 m a 1,8–8 km tiveram NE de 83–141 m em 2017–2019. ND de ~120–150 m para Q de 125–256 m³/h.
- **Declínio regional**: NE de 31–38 m nos anos 1970 (4MO-03, 4MO-01), surgência em 1977 a 10 km WSW (Bernardo Marinho), NE de 74–133 m em 1995 e de 83–141 m em 2016–2019. Isso equivale a ~80–100 m de queda em ~45 anos (≈2 m/ano; cálculo próprio). Os poços comparados não são os mesmos, mas a tendência é coerente. Não contar com surgência.
- **Vazão**: os poços modernos de irrigação a E/NE (Flamengo, Palmares, Famosa) têm Q esp. de 8,9–16,5 m³/h/m. Os de Cacimba Funda e Cajazeiras ficam em 3,2–3,9 m³/h/m. A NW, na área Petrobras (Lagoa do Mato, Cidade da Esperança, Cajazeiras 340 m), caem para 0,08–0,8 m³/h/m. Para o sítio, a referência mais próxima (Vitamais, 500 m) indica ~125 m³/h com ND ~123 m. Uma vazão de projeto de 50–120 m³/h é plausível (certeza baixa a média).
- **Qualidade do Açu**: os poços MAISA ao sul, com filtros abaixo de ~400 m e cimentação longa, têm CE de 558–712 µS/cm, Cl de 78–170 mg/L e dureza de 145–242 mg/L (STD estimado ≈ 350–460 mg/L; inferência a partir da CE). Na Fazenda Famosa, a leste, a CE varia de 550 a 4.650 µS/cm, com Cl 430 e dureza 545 num poço de 682 m (2007). Isso mostra que **o Açu pode ser salobro localmente**, seja por mistura com o Jandaíra (perda de circulação até 280 m; possível falha na cimentação), seja por camadas salinizadas. O Açu superior raso a NW (Lagoa do Mato, filtros 162–225 m) tem Fe, H₂S, pH 10 e NO₃ elevados. Nenhum poço profundo a menos de 10 km do sítio no lado CE tem química no SIAGAS; o dado é indispensável no furo-piloto.
- **Riscos construtivos documentados**: perda total de circulação no Jandaíra (42–280 m na Famosa; 94–232 m no Pomar), cavernas de 15 a 230 m nos poços MAISA e intervalos de folhelho mole e pastoso no Açu superior. As soluções usadas na região foram: revestimento de superfície de grande diâmetro (20–24" até 57–140 m), revestimento intermediário de 16" até ~470 m, cimentação contínua até o topo dos filtros (0–463/490 m), filtros de 8 5/8"–9 5/8" e pré-filtro de areia de 1–2 mm.

### Gaps
- Os poços de 500 m da Vitamais (1,8 km) e o de 560 m da COPAN (3 km) **não têm no SIAGAS perfil litológico, posição de filtros, química nem data de perfuração**. São as referências mais importantes e devem ser pedidas diretamente ao proprietário e à COGERH (processos de outorga 07495921/2019 e ARA/CE/021). Há ainda suspeita de duplicidade de coordenadas no 2300030987.
- Nenhum poço profundo (>200 m) a menos de 10 km do sítio no lado CE tem análise química no SIAGAS. Também não há valores de F⁻, Fe, Mn ou NO₃ do Açu próximo; só os poços distantes de Lagoa do Mato e Famosa têm esses parâmetros.
- Datas de perfuração dos poços de outorga COGERH: desconhecidas ("01/01/1900").
- O GeoSGB não foi consultado: o SIAGAS bastou para a lista de poços.
- O registro "Sítio Grave" ([2300031296](https://siagasweb.sgb.gov.br/layout/detalhe.php?ponto=2300031296), 441 m, NE 9 / ND 11,61 / Q 18, 2015) é incoerente com os níveis do Açu e não foi usado. Pode ser erro de cadastro ou captação rasa.

## 2. Diagnósticos CPRM (recenseamento de 1998) de Aracati e Icapuí — números relevantes

### Takeaway
Os dois PDFs da CPRM (setembro de 1998) foram lidos na íntegra (10 páginas cada). Eles trazem só estatísticas municipais: não têm tabela por poço, e a planilha de pontos d'água citada no sumário não está no arquivo. Também não diferenciam o Jandaíra: tudo é tratado como "Formação Barreiras".

- **Aracati**: 193 pontos (188 tubulares), vazão média adotada de 3,9 m³/h; entre os poços tubulares amostrados, ~52% salobra e ~26% salgada.
- **Icapuí**: 48 tubulares, Q média de 3,8 m³/h, ~38% com água salgada.

Os dados poço a poço desse recenseamento estão no SIAGAS (nomes ARA/CE/0xx, coletas de 13–18/08/1998) e foram usados na seção 1.

### Cited Findings
- Aracati, autoria e data: Vieira, Feitosa & Benvenuti (org.), CPRM, Fortaleza, setembro de 1998. O trabalho de campo começou em julho de 1998 — [CPRM, Diagnóstico do Município de Aracati](https://rigeo.sgb.gov.br/bitstream/doc/15783/1/Rel_Aracati.pdf)
- Aracati, contagem: **193 poços**, sendo 188 tubulares (91 públicos e 97 privados) e 5 amazonas (4 públicos e 1 particular). Por domínio: 16 em "rochas cristalinas" e 177 no domínio sedimentar (Formação Barreiras). As conclusões dizem "173 dos 188" tubulares no Barreiras — [CPRM Aracati](https://rigeo.sgb.gov.br/bitstream/doc/15783/1/Rel_Aracati.pdf)
- Aracati, situação dos tubulares — [CPRM Aracati](https://rigeo.sgb.gov.br/bitstream/doc/15783/1/Rel_Aracati.pdf):
  - públicos: 11 abandonados, 14 desativados, 51 em uso, 15 não instalados (57% em uso; 12% paralisados definitivamente; 31% passíveis de funcionamento);
  - privados: 1 abandonado, 16 desativados, 70 em uso, 10 não instalados (73% / 1% / 26%).
- Aracati, oferta: com Q média de **3,9 m³/h** (estatística de 203 poços entre o rio Acaraú e Icapuí, SRH-CE 1992), os 121 tubulares em uso produziriam **471,9 m³/h** (198,9 públicos e 273,0 privados). Recuperar os 55 parados acrescentaria 214,5 m³/h (+45%; +24% só com os públicos). Segundo a CAGECE, 90% da população urbana era atendida por **35 poços tubulares com adução de 200 m³/h** — [CPRM Aracati](https://rigeo.sgb.gov.br/bitstream/doc/15783/1/Rel_Aracati.pdf)
- Aracati, qualidade: classes por STD (doce 0–500, salobra 500–1.500, salgada >1.500 mg/L) — [CPRM Aracati](https://rigeo.sgb.gov.br/bitstream/doc/15783/1/Rel_Aracati.pdf)
  - tubulares em uso: **18 doce, 41 salobra e 18 salina** (salobra ≈ 53%);
  - desativados + não instalados: 4 salobra, 4 doce, 2 salgada;
  - os 3 amazonas amostrados tinham água doce;
  - conclusão geral: ~52% salobra e ~26% salgada.
- Aracati, hidrogeologia: o Barreiras é descrito como aquitarde de baixa permeabilidade, desenvolvido localmente; as dunas produzem 5–10 m³/h; os aluviões são pouco explorados. O relatório recomenda avaliar dessalinização em poços parados por salinidade — [CPRM Aracati](https://rigeo.sgb.gov.br/bitstream/doc/15783/1/Rel_Aracati.pdf)
- Aracati, área: 1.132 km²; cartas Parajuru (SB.24-X-A-III), Aracati (SB.24-X-A-VI) e Areia Branca (SB.24-X-B-IV). Os sedimentos da Chapada do Apodi (Mesozoico) ocorrem na porção sudeste do município, onde fica o sítio — [CPRM Aracati](https://rigeo.sgb.gov.br/bitstream/doc/15783/1/Rel_Aracati.pdf)
- Icapuí: **48 poços tubulares** (35 públicos e 13 particulares), todos no domínio sedimentar (Grupo Barreiras) — [CPRM, Diagnóstico do Município de Icapuí](https://rigeo.sgb.gov.br/server/api/core/bitstreams/76a66609-d684-43bd-8141-0772a3a9cbcd/content)
  - públicos: 8 abandonados, 7 desativados, 15 em uso, 5 não instalados;
  - privados: 2 abandonados, 2 desativados, 9 em uso.
- Icapuí, oferta: com Q média de **3,8 m³/h**, os 24 em uso produziriam 91,2 m³/h; recuperar os parados acrescentaria 53,2 m³/h (+58%) — [CPRM Icapuí](https://rigeo.sgb.gov.br/server/api/core/bitstreams/76a66609-d684-43bd-8141-0772a3a9cbcd/content)
- Icapuí, qualidade: — [CPRM Icapuí](https://rigeo.sgb.gov.br/server/api/core/bitstreams/76a66609-d684-43bd-8141-0772a3a9cbcd/content)
  - tubulares em uso: 5 doce, 5 salobra e 3 salina;
  - desativados e não instalados: 100% salina;
  - conclusão: "cerca de 38% de poços com água salgada";
  - recomendação de proteção sanitária em todos os poços.

### Inferences
- Os diagnósticos de 1998 descrevem o sistema raso (até ~85 m). Em Aracati, só o poço COPAN (560 m) e o de Cajazeiras (466 m, não instalado) do recenseamento são profundos. A classificação "Barreiras" do relatório inclui, na prática, poços no calcário Jandaíra: os perfis SOHIDRA junto ao sítio mostram calcário a partir de 0–16 m.
- A predominância de água salobra (CE 1.350–2.670 µS/cm nos poços ARA/CE do entorno, 1998) confirma que um poço público de qualidade precisa isolar o Barreiras/Jandaíra e captar o Açu.

### Gaps
- A planilha de dados por fonte (apêndice) e o "Mapa de Pontos D'Água" (anexo) não estão no PDF do RIGeo; o arquivo tem só o texto. Os dados individuais foram recuperados via SIAGAS.
- Os relatórios não citam o distrito de Mata Fresca nem Cacimba Funda, e não trazem profundidade média por domínio nem NE.

## 3. Relatórios SGB/CPRM sobre a Bacia Potiguar no Ceará: topo do Açu, embasamento e potenciometria perto do sítio

### Takeaway
O documento SGB mais útil foi o **"Projeto Fazenda Belém – Relatório Final"** (CPRM, Recife, 1987), um serviço de sondagem para a Petrobras. Ele registra o **embasamento cristalino a 351–409 m** em quatro poços do campo Fazenda Belém (CE) e **óleo nos últimos metros testemunhados**. Isso confirma, junto com os poços SIAGAS a W/NW (embasamento a 360–441 m), que a bacia é rasa na Plataforma de Aracati e se aprofunda para S/E (embasamento a 645–670 m ou mais).

O relatório RIMAS/SGB de 2012 sobre o Açu é regional e trata da borda de afloramento no RN. Não traz topo do Açu nem mapa potenciométrico perto do sítio. Não foi localizado nenhum mapa potenciométrico do Açu para a porção cearense próxima.

### Cited Findings
- **Projeto Fazenda Belém (1987)**: contrato Petrobras/CPRM nº 056/PR/86, executado de 18/09/1986 a 10/03/1987. Perfuração com testemunhagem em 8 poços de três campos: Fazenda Belém (4), Estreito (1) e Rio Panon (3). O "Campo de Fazenda Belém, no Estado do Ceará", fica "a 60 km da cidade de Mossoró, na margem da estrada Mossoró–Fortaleza". Os poços já tinham revestimento Petrobras de 9 5/8" com sapata entre ~61 e 73 m. Valores lidos visualmente no PDF digitalizado (sem camada de texto) — [RIGeo, Projeto Fazenda Belém](https://rigeo.sgb.gov.br/handle/doc/3809):
  - 7-FZB-435-CE: testemunhagem de 322,00 a 409,70 m; embasamento cristalino a partir de 405,50 m;
  - 7-FZB-436-CE: testemunhagem de 312,25 a 403,85 m; perfuração até 409 m; embasamento a partir de 403,00 m;
  - 7-FZB-434-CE: testemunhagem de 321 a 410 m; embasamento a 409,00 m;
  - 7-FZB-438-CE: testemunhagem de 243,50 a 355,55 m; embasamento a 351,00 m.
- O mesmo relatório informa que, pela "presença de óleo nos últimos metros testemunhados", foi preciso aprofundar o poço em 8 1/2" para formar câmara de decantação. Os objetivos eram dados para estudo de reservatório. O anexo traz só um mapa de localização em escala regional, sem coordenadas dos poços — [RIGeo, Projeto Fazenda Belém](https://rigeo.sgb.gov.br/handle/doc/3809)
- **RIMAS – Relatório diagnóstico do Aquífero Açu (SGB, 2012)** — [RIGeo doc/22232](https://rigeo.sgb.gov.br/handle/doc/22232):
  - a Formação Açu tem camadas de até 1.000 m, mergulho suave para norte e espessura média de 500 m em subsuperfície;
  - o aquífero Açu (porção inferior, arenosa) tem espessura média de 150 m na faixa de afloramento; é livre ali (Q média 10 m³/h) e chega a 200 m³/h quando confinado ou semiconfinado;
  - o fluxo é de sul para norte, rumo ao mar; pode haver drenança ascendente ou descendente entre Açu e Jandaíra conforme as cargas;
  - em Mossoró (1996), 68 poços extraíam 45,9 × 10⁶ m³/ano, com sustentabilidade estimada em 20 anos "à custa de níveis dinâmicos profundos, entre 130 e 205 m".
- RIMAS 2012: dos 9 piezômetros do Açu, o mais próximo do sítio é o de **Jaguaruana – Sítio Açude do Coelho** (-4,905/-37,695; ~26 km W, cálculo próprio). A tabela do relatório não traz NE nem profundidade dele — [RIGeo doc/22232](https://rigeo.sgb.gov.br/handle/doc/22232)

### Inferences
- **Topo do Açu e espessura útil**: na área Petrobras (W/NW do sítio), Açu e embasamento são rasos. A seção sedimentar total é de 350–440 m, e o Açu arenoso fica em ~136–429 m (Cidade da Esperança) ou ~80–360 m (Bernardo Marinho). Ao sul (MAISA), o Açu vai de ~185–335 m até 640–805 m. O sítio fica ~15 km a SE da base Petrobras e a ~10 km da MAISA. Projetar topo do Açu entre ~100 e 250 m e embasamento entre ~400 e 650 m (certeza baixa). Um poço de **~500 m**, como os da Vitamais a 1,8 km, provavelmente atravessa a maior parte do Açu sem atingir o embasamento. Isso precisa ser confirmado por perfilagem.
- **Hidrocarbonetos**: há óleo pesado na base da seção (~350–410 m) na Fazenda Belém. Se o sítio estiver na zona de transição para a parte mais espessa da bacia, a cota equivalente pode estar mais funda. A perfilagem do furo-piloto deve verificar indícios de óleo antes de posicionar os filtros (inferência).
- **Potenciometria**: na falta de mapa, os NE de 2016–2019 a 1,8–11 km (83–141 m abaixo da superfície, cotas não informadas) são a melhor referência local.

### Gaps
- Não foram lidos o **Mapa Hidrogeológico do Brasil – folha Jaguaribe SB.24** (2010; [RIGeo doc/10969](https://rigeo.sgb.gov.br/handle/doc/10969)) nem a carta hidrogeológica SB.24 de 2015 ([RIGeo doc/16585](https://rigeo.sgb.gov.br/handle/doc/16585)). Ambos são de escala 1:1.000.000 e pouco úteis para o ponto.
- O "Mapa hidrogeológico do Ceará" em escala de detalhe não foi localizado no RIGeo.
- Faltam as coordenadas dos poços 7-FZB-434/435/436/438-CE. Seriam necessárias para medir a distância até o sítio e exigem consulta à ANP/BDEP.
- Não há mapa potenciométrico publicado do Açu na porção cearense perto do sítio nas fontes SGB consultadas.
