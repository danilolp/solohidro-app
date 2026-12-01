# Delimitação da comunidade de Cajazeiras e locação do poço

Elaboração SoloHidro em 01/12/2026, por fotointerpretação. Coordenadas em SIRGAS 2000. As posições locais (E, N), em metros, contam a partir do marcador "Cajazeiras" informado pelo cliente: 4°52'07,11"S, 37°29'56,12"O (lat −4,868642; lon −37,498922).

## Método

- **Imagem.** Esri World Imagery, zooms 16, 17 e 18 (~0,6 m/pixel no zoom 18; o zoom 19 não existe para a área). Mosaicos montados a partir dos tiles públicos do serviço: https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer
- **Fontes que não puderam ser usadas.**
  - OpenStreetMap (Overpass) e o FTP do IBGE (setores censitários de 2022): o servidor derrubou a conexão vinda do ambiente.
  - Microsoft Global ML Building Footprints (https://minedbuildings.z5.web.core.windows.net/global-buildings/dataset-links.csv): o arquivo do quadkey 211001230 termina em lon −37,66 e lat −4,80, portanto não cobre Cajazeiras.
- **Polígono.** Vetorizado manualmente sobre uma grade de 100 m, contornando a área edificada contínua com margem de ~20–40 m além das últimas casas.
- **Contagem de edificações.** Feita por segmentação de cor dos telhados (cerâmica e fibrocimento claro) no mosaico do zoom 18, só dentro do polígono. É uma estimativa de ordem de grandeza (cálculo próprio): a segmentação perde telhados sob árvores e funde telhados geminados.

## Resultado da delimitação

- **Forma.** Povoado linear ao longo da estrada vicinal de direção WNW–ESE que atravessa o marcador. O trecho contínuo vai de E −1.945 a E +640 m, cerca de 2,6 km.
- **Área.** ≈ **56,7 ha**; perímetro ≈ 6,96 km.
- **Trechos.**
  - *Núcleo principal* (E −600 a +640). É o mais denso, com ruas transversais, cemitério, quadra coberta, praça e um conjunto institucional murado.
  - *Trecho central linear* (E −1.300 a −600), com casas ao longo da estrada.
  - *Trecho oeste* (E −1.945 a −1.300). É um aglomerado denso ao longo da estrada que pode ter nome próprio; **confirmar com a Prefeitura se faz parte de Cajazeiras**.
- **Fora da delimitação.** Uma edificação isolada com galpão e cerca de árvores em E ≈ −2.050 / N ≈ +500, provavelmente sede de fazenda.
- **Edificações.** 336 manchas de telhado detectadas dentro do polígono. Pela área, isso equivale a **≈ 400–520 edificações**: 265 no núcleo, 129 no trecho central e 130 no trecho oeste. O número é compatível com as "mais de 400 famílias" da SDA (ver comunidade_abastecimento.md).
- **Poços do SIAGAS.** 18 poços cadastrados estão dentro do polígono, todos rasos (≤ 80 m).

## Feições identificadas (posição local aproximada)

| Feição | Posição (E, N) |
|---|---|
| Cemitério | −250 a −190 / +50 a +128 |
| Conjunto institucional murado (provável escola) | +168 a +265 / +80 a +186; duas edificações e pátio de terra ao norte |
| Quadra coberta (telhado metálico branco) | ≈ −322 / +78 |
| Praça / campo | ≈ +70 / +35 |
| Placas solares | −368 a −333 / −82 a −118. Possivelmente a usina solar do Projeto São José citada em comunidade_abastecimento.md |
| Laje de concreto com cobertura clara | ≈ −300 / −160. Possível instalação do sistema de água comunitário; **confirmar em campo** |
| Vias de terra | uma sai da praça para o norte (E ≈ +12); outra sai da estrada para o norte a leste do núcleo (E ≈ +455) |

## Critérios de locação (boa prática adotada pela SoloHidro, não norma)

1. **Afastamento de fossas e edificações ≥ 30 m.** Na prática, buscou-se ≥ 70 m, porque o povoado não tem rede de esgoto.
2. **Afastamento do cemitério ≥ 200 m.**
3. **Cavidades naturais a ≥ 250 m.** A Resolução CONAMA 347/2004 adota 250 m como área de influência provisória de cavidades. Há registro de "Grutas das Cajazeiras" em calcário Jandaíra, com localização desconhecida; exige eletrorresistividade 2D e consulta ao CANIE/CECAV.
4. **Canteiro de sondagem.** Área plana e livre de ≥ 30 × 40 m para sonda rotativa, lagoas de lama e tubulação, com acesso de caminhão a partir de via existente.
5. **Proximidade do núcleo, da rede elétrica e da futura reservação**, para reduzir a adutora.
6. **Terreno público, ou passível de doação e desapropriação** sem conflito.
7. **Fora de área agrícola com aplicação de agrotóxicos e de baixadas inundáveis.** Há um riacho intermitente ~0,6 km ao sul (geologia_anp_cajazeiras.md).

## Locações avaliadas

| Locação | Posição local (E, N) | Coordenadas (SIRGAS 2000) | Casa mais próxima | Cemitério | Estrada principal | Poço SIAGAS mais próximo | Avaliação |
|---|---|---|---|---|---|---|---|
| **L1 (recomendada)** | +390 / −10 | 4°52'07,44"S 37°29'43,46"O (−4,868732; −37,495406) | ~115 m | ~583 m | ~120 m (acesso pela via de terra a 65 m) | ~79 m (2300030969, 40 m, irrigação) | Clareira plana e aberta na borda leste do núcleo, fora da área edificada. Maior afastamento de fontes de contaminação e espaço amplo para o canteiro. Terreno provavelmente particular: o entorno tem poços de irrigação do "Sítio Cajazeiras", o que pede doação ou desapropriação |
| **L2 (alternativa 1)** | +228 / +168 | 4°52'01,64"S 37°29'48,72"O (−4,867123; −37,496866) | ~70 m | ~420 m | ~222 m (acesso por rua lateral) | ~166 m | Pátio de terra dentro do conjunto institucional murado (provável escola). Terreno provavelmente público e já cercado. Canteiro apertado (~35 × 85 m) e obra de 45–90 dias conflitante com o uso escolar, por isso só serve se executada em recesso e com isolamento |
| **L3 (alternativa 2)** | −20 / +265 | 4°51'58,48"S 37°29'56,77"O (−4,866245; −37,499102) | ~110 m | ~218 m (no limite do critério) | ~262 m (a ~30 m da via de terra que sai da praça) | ~250 m | Caatinga ao norte do núcleo, a mais central das três. Exige supressão de vegetação e fica no limite do afastamento do cemitério |

## Pendências para confirmar a locação em campo

- Titularidade do terreno e anuência. O Assentamento Campos Verdes é vizinho (comunidade_abastecimento.md).
- Ausência de cavidades e dolinas: eletrorresistividade 2D ou GPR na praça e consulta ao CANIE.
- Cota por GNSS. As estimativas atuais vão de 14,5 m (DEM calibrado, geologia_anp_cajazeiras.md) a ~22 m (poços nivelados da COGERH, pocos_entorno_cajazeiras.md).
- Viabilidade de rede trifásica junto à Enel CE.
- Posição do reservatório elevado e traçado da adutora até a rede de distribuição.
- Identificação da laje de concreto (≈ −300 / −160) e do sistema de água comunitário existente.

## Arquivo para Google Earth

`Cajazeiras - delimitacao e locacao do poco.kml`, na mesma pasta. Contém o polígono da comunidade, L1–L3, o cemitério, o conjunto institucional, as placas solares, o raio de 200 m do cemitério e os poços rasos do SIAGAS (pasta oculta).
