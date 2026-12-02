# Rodada 2: verificação legal pelos textos integrais (outorga SRH/COGERH, Portaria GM/MS 888/2021, COEMA 07/2019), poço profundo de abastecimento público em Aracati-CE

> **Nota de método (dez/2026).** Esta rodada só confirma, corrige ou acrescenta ao arquivo `exigencias_legais.md`. Marcação usada: **[CONFIRMADO]**, **[CORRIGIDO]**, **[NOVO]** e **[NÃO VERIFICADO]**.
> **O que foi lido na íntegra:** Decreto 33.559/2020 (PDF do DOE hospedado pela COGERH), Resolução CONERH 08/2017 (DOE), IN SEFAZ 152/2025 (UFIRCE 2026), FAQ do Outorga Online e página "Outorga" da COGERH, e o Guia do Ministério da Saúde de 2024, que reproduz as tabelas dos Anexos 2, 9 e 11 da norma de potabilidade.
> **O que continuou inacessível:**
> - **SRH e SEMACE:** todas as páginas de srh.ce.gov.br e semace.ce.gov.br redirecionam (301) para www.ce.gov.br/srh/ e www.ce.gov.br/semace/. O servidor www.ce.gov.br não envia o certificado intermediário "Amazon RSA 2048 M01", e o download desse intermediário foi negado pelo controle de permissões da sessão. Por isso continuam sem leitura do texto integral a Portaria 282/SRH/2024, a COEMA 07/2019 e a lista de municípios habilitados da SEMACE.
> - **DOU e BVS-MS:** www.in.gov.br e bvsms.saude.gov.br bloqueiam a sessão no firewall F5 ("Request Rejected").
> - **COGERH:** portal.cogerh.com.br envia o intermediário errado. A cadeia foi completada com o intermediário oficial da GlobalSign e a verificação TLS foi mantida.

## 1. Decreto 33.559/2020 e Portaria SRH 282/2024: outorga de obra (perfuração) e outorga de uso de água subterrânea

### Takeaway
O texto integral do **Decreto nº 33.559, de 29/04/2020** (DOE Série 3, Ano XII, nº 088, de 29/04/2020) corrige três pontos das notas anteriores:
1. **Dispensa:** a de 2.000 L/h vale só para **abastecimento humano de pequenos núcleos populacionais dispersos no meio rural** (art. 7º, II). Não existe "uso insignificante" geral de 2.000 L/h.
2. **Rito:** a **construção de poço** fora dos "sistemas estratégicos" segue **análise sumária** (art. 19, §4º), e não necessariamente o rito ordinário. O decreto se contradiz no art. 22, e a FAQ da COGERH generaliza o rito ordinário para todas as obras.
3. **Taxas:** a tabela vigente é a **Resolução CONERH 08/2017**, que revogou a CONERH 02/2013. A outorga de obra de **um poço tubular custa 53 UFIRCE** (≈ R$ 333,83 em 2026), e não 20 UFIRCE.

A outorga de uso para abastecimento humano por poço (90 UFIRCE) está confirmada. A prefeitura não está entre os isentos.

### Cited Findings
**Identificação e data do decreto [CORRIGIDO]**
- O cabeçalho do DOE diz "DECRETO Nº33.559, de 29 de abril de 2020", publicado no "DIÁRIO OFICIAL DO ESTADO | SÉRIE 3 | ANO XII Nº088 | FORTALEZA, 29 DE ABRIL DE 2020". Ele regulamenta os arts. 6º a 13 da Lei 14.844/2010. — [Decreto 33.559/2020 (PDF do DOE, COGERH)](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- A data "29/05/2020" que aparece na FAQ e na página "Outorga" da COGERH está errada. O próprio link da FAQ aponta para o DOE de 29/04/2020 (`do20200429p01.pdf`). — [COGERH – FAQ Outorga Online](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/); [COGERH – Outorga](https://portal.cogerh.com.br/outorga-2/)
- O art. 36 revoga expressamente os Decretos 31.076 e 31.077, ambos de 12/12/2012. — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)

**Artigos sobre a outorga de obra (perfuração) [NOVO, com artigos exatos]**
- **Art. 11:** a outorga de execução de obras ou serviços de interferência hídrica é concedida a empreendimentos que alterem o regime, a quantidade ou a qualidade dos recursos hídricos, "sem prejuízo das demais formas de licenciamento ambiental". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 12, I:** estão sujeitas à outorga de obra as interferências "caracterizadas por barramentos, travessias de corpos hídricos, aduções, diques de proteção ou recondução de leito, **construção de poços** e desassoreamento". O **art. 13** lista o que independe de outorga de obra (pontes, bueiros, obras de captação, adução e distribuição de águas **superficiais**). Não há isenção de outorga de obra para poços, qualquer que seja a vazão. — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 15:** não se concede outorga de obra "nas áreas estabelecidas em Portaria pela autoridade outorgante". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 19 (ritos):**
  - §1º: a análise ordinária vale para outorga preventiva e de uso em fontes "que integrem os sistemas estratégicos", definidos em Portaria.
  - §2º: a análise ordinária vale para outorga de obra de "**barragem e passagem molhada**".
  - §4º: "Caberá análise sumária nos requerimentos de outorga de execução de obras e/ou serviços de interferência hídrica **para construção de poços**, no caso da fonte subterrânea não integrar os sistemas estratégicos".
  - — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 22:** "Os pedidos de outorga para execução de obras e/ou serviços de interferência hídrica, requeridos por pessoas físicas e jurídicas, submeter-se-ão à análise de rito ordinário, devendo apresentar [...] **projeto referente à intervenção em recursos hídricos, elaborado por profissional legalmente habilitado**." Esse texto conflita com o art. 19, §4º. — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 24:** dispensa a análise ordinária quando o projeto foi acompanhado, fiscalizado e aprovado por órgão do Sistema Estadual de Recursos Hídricos (SRH, COGERH, SOHIDRA, FUNCEME), mediante declaração ou parecer desse órgão. — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- A FAQ da COGERH (atualizada em 07/04/2025) diz que "o rito ordinário abrangerá os sistemas estratégicos e outorgas para obras e/ou serviço de interferência hídrica (veja mais detalhes na Portaria nº 282/SRH/CE de 14/11/2024". — [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)
- Uma apresentação da COGERH na oficina PROGESTÃO/ANA de águas subterrâneas (nov/2025), lida só em trecho de busca, diz que a Portaria 282/SRH/CE declara as fontes que integram os sistemas estratégicos e que "a análise sumária será efetuada nas outorgas de construção de poços". — [ANA/PROGESTÃO – COGERH (nov/2025)](https://progestao.ana.gov.br/destaque-superior/eventos/oficinas-de-intercambio-1/aguas-subterraneas-1/oficina-aguas-subterraneas-novembro-de-2025/8-quesado_cogerh_ce.pdf) **[trecho de busca; PDF não aberto]**

**Artigos sobre a outorga de direito de uso [NOVO/CORRIGIDO]**
- **Art. 5º:** a outorga de direito de uso é autorização "com prazo de vigência entre **10 (dez) e 35 (trinta e cinco) anos**". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 6º:** estão sujeitos à outorga, entre outros, "I – derivação ou captação [...] inclusive **abastecimento público**" e "II – extração de água de aquífero para consumo final". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 10, I:** o abastecimento humano é a 1ª prioridade de outorga. — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 21, parágrafo único, II:** para água subterrânea, no rito ordinário, o referencial quantitativo "poderá consistir: a) na **vazão nominal do teste de produção do poço**; ou b) na capacidade de recarga do aquífero, estabelecida no estudo [...] do potencial hidrogeológico". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 26:** o rito sumário se baseia em estudo de capacidade do manancial ou na **declaração de suficiência hídrica** do requerente. O §2º, VI, inclui no rito sumário a "outorga de direito de uso cuja fonte seja **poço** que esteja fora dos sistemas estratégicos". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 27:** a renovação deve ser pedida "até o último dia de vigência", e a outorga continua vigente enquanto a renovação pedida a tempo não for decidida. — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 30:** permite suspensão ou extinção sem indenização. Hipóteses relevantes: II, não utilização por 3 anos consecutivos; VI, **superexplotação de aquíferos**; VII, indeferimento ou cassação da licença ambiental; VIII, não pagamento da tarifa de cobrança. — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 34:** pendências não resolvidas em até **30 dias** levam ao arquivamento do processo. — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)

**Dispensa [CORRIGIDO]**
- **Art. 7º:** independem de outorga:
  - "I – os usos de caráter residencial e unifamiliar";
  - "II – a extração de água destinada, exclusivamente, ao abastecimento humano de pequenos núcleos populacionais dispersos no meio rural, cujo consumo seja até a vazão de 2.000 litros por hora";
  - "III – as acumulações, captações e derivações consideradas insignificantes [...] mediante proposição dos CBH ou do órgão outorgante, aprovados pelo CONERH";
  - IV – o reúso pelo mesmo usuário para o mesmo fim;
  - V – captações em estuários até a linha de influência da maré.
  - — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 7º, §1º:** os usos não sujeitos à outorga "serão cadastrados". A FAQ confirma que mesmo o uso isento exige pedido no Outorga Online: "O requerente receberá um documento reconhecendo o uso como isento de outorga". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf); [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)

**Documentos exigidos [CORRIGIDO]**
- **Art. 16 a 18:** os pedidos são feitos por formulários de caracterização. Os requerimentos são "**declaratórios**", e o requerente deve apresentar o comprovante de pagamento dos emolumentos (art. 18, parágrafo único). — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- FAQ: "Para a construção de poços, **não é necessária a apresentação de documentos**, deve-se observar o preenchimento de todos os campos contidos no formulário digital." Para a outorga de uso, a declaração de suficiência hídrica é feita no próprio formulário, e o requerente "pode anexar projetos ou documentos". — [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)
- Página "Outorga" da COGERH: "No caso do manancial ser de água subterrânea **não é obrigatório a apresentação do Teste de Vazão de poços**, porém é necessário Declarar a Suficiência Hídrica". — [COGERH – Outorga](https://portal.cogerh.com.br/outorga-2/)
- Dados que o formulário de abastecimento humano pede: "quantidade de habitantes". O titular deve ser o usuário da água, com o CPF/CNPJ do titular, e não o responsável técnico. — [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)

**Condicionantes: medição e tubo-guia [CORRIGIDO/NOVO]**
- **Art. 20:** "As obras para captação de águas subterrâneas em **aquíferos considerados estratégicos** deverão ser dotadas de dispositivos que permitam a coleta de água, medições de nível, vazão e volume captado". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- **Art. 33** (obrigações do outorgado):
  - V – "preservar as características físicas e químicas das águas subterrâneas";
  - VI – "custear, instalar e operar estações e equipamentos hidrométricos, encaminhando [...] os dados [...] na forma estabelecida no ato de outorga";
  - VII – cumprir os prazos de início e conclusão das obras, sob pena de revogação.
  - — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- O decreto não menciona "tubo-guia" nem fixa um prazo de 6 meses. Essas condições vêm do próprio ato de outorga, como no exemplo COMARES de 2022 já citado no arquivo anterior.

**Taxas (emolumentos) [CORRIGIDO]**
- A **Resolução CONERH nº 08/2017**, de 24/11/2017 (DOE Série 3, Ano IX, nº 226, de 05/12/2017, republicada por incorreção), fixa a tabela vigente. Seu **art. 6º revoga** as Resoluções CONERH 02/2013, 03/2013 e 01/2017. A FAQ da COGERH (2025) confirma que o custo é "definido pela resolução CONERH nº 08/2017". — [CONERH 08/2017 (DOE, COGERH)](https://portal.cogerh.com.br/wp-content/uploads/2023/08/resolucao-n-082017.pdf); [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)
- Anexo Único da CONERH 08/2017, itens que interessam ao projeto:
  - item 5.1.1, "Obras de explotação de água subterrânea – Tubular – Um poço": **53 UFIRCE**;
  - item 5.1.2, bateria de poços: 88 UFIRCE;
  - item 1.1.1.1.1, "Abastecimento humano – Público e Privado – Subterrâneo – Poço": **90 UFIRCE**;
  - item 1.1.1.1.2, bateria de poço: 126 UFIRCE;
  - item 1.1.2, comunidades rurais com menos de 1.000 habitantes: 00;
  - item 7, transferência: 70 UFIRCE.
  - A tabela vale para "solicitação e renovação". — [CONERH 08/2017](https://portal.cogerh.com.br/wp-content/uploads/2023/08/resolucao-n-082017.pdf)
- **Art. 3º (isenções, só para outorga de direito de uso):** abastecimento de comunidades rurais com menos de 1.000 habitantes; tanque-rede até 100 m³; irrigação até 5 ha; dessedentação até 50 BEDA; e pedidos da SRH, COGERH, SOHIDRA e FUNCEME. **Prefeituras não estão na lista.** — [CONERH 08/2017](https://portal.cogerh.com.br/wp-content/uploads/2023/08/resolucao-n-082017.pdf)
- **Art. 4º:** o DAE usa o código de receita **7544**. Isso diverge do código 8478 citado no anexo COGERH de 2020 do arquivo anterior. Na prática, o Outorga Online gera o DAE automaticamente. — [CONERH 08/2017](https://portal.cogerh.com.br/wp-content/uploads/2023/08/resolucao-n-082017.pdf)
- A **UFIRCE 2026 é R$ 6,29872**, pela IN SEFAZ nº 152, de 12/12/2025 (DOE Série 3, Ano XVII, nº 237, de 16/12/2025, p. 51), com efeitos a partir de 1º/01/2026. — [COGERH – Novo valor da UFIRCE 2026 (DOE)](https://portal.cogerh.com.br/wp-content/uploads/2026/01/NOVO%20VALOR%20DA%20UFIRCE_2026.pdf) **[CONFIRMADO]**

**Fluxo no Outorga Online e prazos [NOVO]**
- Para o poço, a FAQ diz: "se você quer usar água subterrânea, primeiro precisa solicitar a outorga para construir o poço". Dois ou mais poços na mesma propriedade formam uma "bateria de poços" e podem ser pedidos juntos. — [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)
- Passos da outorga de obra:
  1. criar conta gratuita no Outorga Online;
  2. clicar em "Nova solicitação";
  3. informar as coordenadas da interferência;
  4. escolher a categoria "Outorga de obras ou Serviços hídricos";
  5. escolher a modalidade "Obras de interferência hídrica";
  6. escolher a finalidade "Poços/Água subterrânea".
- Passos da outorga de uso: categoria "Outorga de direito de uso", modalidade "Captação...", finalidade "Abastecimento humano". — [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)
- Tempo médio: "pode variar de **2 a 7 dias úteis**", contado do pagamento ou da isenção do DAE. No rito sumário, a emissão é automática depois da confirmação do pagamento. — [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)
- Renovação: o sistema avisa 1 ano antes e de novo cerca de 30 dias antes do vencimento. As taxas da renovação seguem as mesmas regras dos pedidos novos. A autenticidade da portaria pode ser verificada pelo QR Code. — [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)
- Contato do atendimento de outorga: (85) 98897-9658 e atendimento.outorga@cogerh.com.br. — [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/)
- O desativamento de poço é pedido por "Lacre de poço": desistência da outorga, fotos e ofício para fiscalizacao@cogerh.com.br. — [COGERH – Lacre de poço](https://portal.cogerh.com.br/wp-content/uploads/2025/03/lacre-de-poco.pdf)

### Inferences
- Taxas em 2026 pela CONERH 08/2017:
  - outorga de obra de um poço tubular: 53 × 6,29872 = **R$ 333,83**;
  - outorga de uso para abastecimento humano por poço: 90 × 6,29872 = **R$ 566,88**;
  - total ≈ R$ 900,71.
  - Isso substitui a estimativa anterior de ≈ R$ 126 para a obra. O Outorga Online gera o valor exato.
- Um poço municipal de abastecimento urbano ou distrital **não se enquadra** na dispensa do art. 7º, II (que é só para núcleos rurais dispersos até 2.000 L/h). Não há resolução do CONERH sobre uso insignificante (art. 7º, III) entre os textos lidos. **Toda construção de poço exige outorga de obra** (art. 12, I), sem limiar de vazão.
- Sobre o rito: se a fonte não estiver na lista de sistemas estratégicos da Portaria 282/2024, o art. 19, §4º, e a apresentação da COGERH de 2025 indicam **rito sumário** para o poço, com prazo de dias. Se estiver, o rito é **ordinário**, com análise de disponibilidade pelo art. 21 (vazão do teste de produção ou recarga do aquífero) e com os dispositivos de medição e amostragem do art. 20.
- Mesmo quando o sistema não exige documentos, convém anexar ao pedido no Outorga Online:
  - o projeto do poço com ART (art. 22 exige "projeto [...] elaborado por profissional legalmente habilitado" quando o rito é ordinário);
  - depois da obra, o relatório final com o teste de bombeamento, que dá o referencial do art. 21, II, "a".
  - O pedido é declaratório (art. 18), e informação falsa gera responsabilidade do titular, que é a Prefeitura.
- A análise de água não é exigida pela outorga. Ela é exigida pela vigilância sanitária (Portaria 888, ver seção 3).
- No caderno de encargos, a medição deve ter base no art. 33, VI (equipamentos hidrométricos a cargo do outorgado). O tubo-guia e o prazo de instalação devem ser tratados como prováveis condicionantes do ato, como no exemplo COMARES, e não como exigência do decreto.

### Gaps
- **Portaria nº 282/SRH/CE, de 14/11/2024: texto integral NÃO LIDO.** Ela está hospedada em www.ce.gov.br/srh/, inacessível por falha de cadeia TLS. O link da FAQ rotulado "Portaria 282" aponta, na verdade, para o arquivo `Portaria-No-2003-SRH-CE-de-24-de-Setembro-de-2021.pdf` ([link SRH](https://www.srh.ce.gov.br/wp-content/uploads/sites/90/2022/02/Portaria-No-2003-SRH-CE-de-24-de-Setembro-de-2021.pdf)). Provavelmente é a portaria anterior de sistemas estratégicos, mas também não foi lido. Ficam sem confirmação:
  - os artigos da 282/2024 sobre o rito ordinário;
  - a lista de sistemas e aquíferos estratégicos;
  - a forma como a portaria resolve o conflito entre o art. 19, §4º, e o art. 22 do decreto.
- O decreto não fixa a validade da **outorga de obra**. Ela é definida no ato (o exemplo de 2022 dá 10 anos). Não achei norma que fixe esse prazo.
- Não vi o formulário digital "Poços/Água subterrânea" do Outorga Online, que exige login. Não sei quais campos técnicos ele pede (profundidade, diâmetro, método, ART).
- A divergência do código de receita do DAE (7544 na CONERH 08/2017 contra 8478 no anexo de 2020) não foi resolvida.

## 2. Regra estadual específica para poços na Bacia Potiguar / aquífero Açu, ou zoneamento em Aracati/Icapuí

### Takeaway
No que foi lido, **não há regra estadual específica** para a Bacia Potiguar, o aquífero Açu ou Aracati/Icapuí. O Decreto 33.559/2020 dá à SRH instrumentos para restringir por portaria:
- art. 8º, III: proibição de outorga de uso em sistemas definidos por Portaria;
- art. 15: proibição de outorga de obra em áreas definidas por Portaria;
- arts. 19 a 21: sistemas e aquíferos "estratégicos", com rito ordinário e medição obrigatória;
- art. 30, VI: suspensão por superexplotação.

Saber se o Açu em Aracati está na lista da Portaria 282/2024 continua **[NÃO VERIFICADO]**.

### Cited Findings
- Art. 8º, III: "Não se concederá outorga [...] em sistemas hídricos estabelecidas por Portaria pela autoridade outorgante." Art. 15: idem para outorga de obra "nas áreas estabelecidas em Portaria". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- Art. 7º, §2º: quando a soma dos usos isentos atingir 10% da disponibilidade do sistema, o órgão pode exigir outorga do conjunto. Art. 30, VI: suspensão ou extinção por "superexplotação de aquíferos". — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- Art. 20: aquíferos "considerados estratégicos" exigem dispositivos de coleta e de medição de nível, vazão e volume. — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- Uma reportagem diz que a lista de fontes estratégicas (com exemplos como Castanhão, Orós e Cinturão das Águas, ao todo 25 fontes) foi atualizada por portaria da SRH "no fim de agosto". O ano não aparece no trecho, e não se sabe se a lista inclui aquíferos. — [Diário do Nordeste](https://diariodonordeste.verdesmares.com.br/ceara/castanhao-oros-e-cinturao-veja-como-funciona-a-liberacao-da-agua-de-25-fontes-estrategicas-no-ce-1.3687440) **[trecho de busca; página não aberta]**
- Nenhuma das páginas lidas da COGERH (FAQ, Outorga, Lacre) menciona restrição para Aracati, Icapuí, Bacia Potiguar, Açu ou Jandaíra. — [COGERH FAQ](https://portal.cogerh.com.br/perguntas-frequentes-do-sistema-de-outorga-online/); [COGERH – Outorga](https://portal.cogerh.com.br/outorga-2/)

### Inferences
- O enquadramento do ponto deve ser confirmado por escrito com a COGERH (atendimento.outorga@cogerh.com.br) antes do pedido: perguntar se o aquífero Açu ou Jandaíra em Aracati integra os sistemas estratégicos da Portaria 282/2024 ou alguma área de vedação dos arts. 8º, III, e 15. A resposta define o rito (sumário ou ordinário) e torna obrigatórios os dispositivos do art. 20. No orçamento, vale prever já de saída o hidrômetro, o tubo-guia/piezômetro e a torneira de amostragem.
- Continuam válidas as conclusões da rodada 1 sobre a gestão compartilhada CE/RN (Projeto Chapada do Apodi): não há ato vinculante que obrigue consulta ao IGARN.

### Gaps
- A lista de sistemas e aquíferos estratégicos (Portaria 282/2024 e a anterior, 2003/2021) não foi lida, porque www.ce.gov.br está inacessível.
- Não encontrei portaria da SRH com vedação de área (art. 15) para o litoral leste ou o Baixo Jaguaribe.

## 3. Portaria GM/MS 888/2021 (hoje Anexo XX da PRC nº 5/2017): limites para água de consumo humano

### Takeaway
A norma vigente é o **Anexo XX da Portaria de Consolidação GM/MS nº 5/2017**, com a redação da **Portaria GM/MS 888/2021** e a alteração da **Portaria GM/MS 2.472/2021**. Os VMP abaixo vêm das tabelas dos Anexos 9 e 11 reproduzidas no Guia oficial do Ministério da Saúde (2024). O texto do DOU e da BVS não pôde ser aberto (firewall).

| Parâmetro | VMP | Anexo do Anexo XX (PRC 5/2017) |
|---|---|---|
| Cloreto | 250 mg/L | Anexo 11 (organoléptico) |
| Fluoreto | 1,5 mg/L | Anexo 9 (risco à saúde) |
| Nitrato (como N) | 10 mg/L | Anexo 9 (+ art. 39) |
| Nitrito (como N) | 1 mg/L | Anexo 9 (+ art. 39) |
| Sólidos dissolvidos totais | 500 mg/L | Anexo 11 |
| Dureza total | 300 mg/L | Anexo 11 |
| Ferro | 0,3 mg/L (até 2,4 mg/L se complexado, conforme o §1º) | Anexo 11 |
| Manganês | 0,1 mg/L (até 0,4 mg/L se complexado, conforme o §1º) | Anexo 11 |
| Sódio | 200 mg/L | Anexo 11 |
| Turbidez | 5 uT no sistema; para água subterrânea pós-desinfecção, 1,0 uT em 95% das amostras e 5,0 uT no restante | Anexos 11 e 2 |

### Cited Findings
- O MS informa que o padrão de potabilidade está "definido no Anexo XX da Portaria de Consolidação GM/MS n.º 5 [...] alterado pela Portaria GM/MS n.º 888, de 4 de maio de 2021, e pela Portaria GM/MS n.º 2.472, de 28 de setembro de 2021", e que esse anexo "permanece vigente". — [MS – Curso Vigiagua, Módulo III, Aula 1 (2ª ed., 2025)](https://www.gov.br/saude/pt-br/composicao/svsa/saude-ambiental/vigiagua/formacao-continuada/apostilas/modulo-iii-qualidade-da-agua-para-consumo-humano-aula-1-padrao-de-potabilidade-2a-edicao.pdf)
- Quadro 4 do Guia MS (Anexo 9, substâncias inorgânicas): Fluoreto **1,5 mg/L**; Nitrato (como N) **10 mg/L**; Nitrito (como N) **1 mg/L**. Também: Arsênio 0,01; Bário 0,7; Urânio 0,03 mg/L. A nota (3) remete ao art. 39. — [MS – Guia para implementação da norma de qualidade da água para consumo humano (2024), p. 53](https://www.gov.br/saude/pt-br/centrais-de-conteudo/publicacoes/guias-e-manuais/2024/guia-para-implementacao-da-norma-de-qualidade-da-agua-para-consumo-humano.pdf)
- Quadro 7 do Guia MS (Anexo 11, padrão organoléptico): Cloreto **250 mg/L**; Dureza total **300 mg/L**; Ferro **0,3 mg/L**; Manganês **0,1 mg/L**; Sódio **200 mg/L**; Sólidos dissolvidos totais **500 mg/L**; Turbidez **5 uT**. Também: Sulfato 250; Alumínio 0,2; Amônia (como N) 1,2; Cor aparente 15 uH; Zinco 5 mg/L. — [Guia MS 2024, p. 61](https://www.gov.br/saude/pt-br/centrais-de-conteudo/publicacoes/guias-e-manuais/2024/guia-para-implementacao-da-norma-de-qualidade-da-agua-para-consumo-humano.pdf)
- **Art. 38, §1º** (citado no Guia logo após o art. 38): ferro e manganês podem superar os VMP do Anexo 11 se "I – [...] estejam complexados com produtos químicos comprovadamente de baixo risco à saúde [...]; e II – as concentrações de ferro e manganês não ultrapassem **2,4 e 0,4 mg/L**, respectivamente". Em outro trecho, o Guia cita o mesmo dispositivo como "§1º do art. 36". Há, portanto, uma inconsistência interna no Guia. — [Guia MS 2024, pp. 61–62](https://www.gov.br/saude/pt-br/centrais-de-conteudo/publicacoes/guias-e-manuais/2024/guia-para-implementacao-da-norma-de-qualidade-da-agua-para-consumo-humano.pdf)
- **Art. 39:** "A soma das razões das concentrações de nitrito e nitrato e seus respectivos VMPs [...] não deve exceder 1", sem prejuízo dos VMP individuais. **Art. 36:** conformidade com os Anexos 9 e 10. O §1º do art. 36 diz que a fluoretação deve observar o Anexo XXI da PRC 5/2017, sem ultrapassar o VMP do Anexo 9. **Art. 37:** triagem radiológica de 0,5 Bq/L (alfa total) e 1,0 Bq/L (beta total), com coleta semestral. — [MS – Aula 1](https://www.gov.br/saude/pt-br/composicao/svsa/saude-ambiental/vigiagua/formacao-continuada/apostilas/modulo-iii-qualidade-da-agua-para-consumo-humano-aula-1-padrao-de-potabilidade-2a-edicao.pdf)
- Turbidez (Quadro 3 do Guia, Anexo 2): "Pós-desinfecção (para águas subterrâneas): 1,0 uT em 95% das amostras. 5,0 uT no restante das amostras mensais coletadas", com frequência semanal. — [Guia MS 2024](https://www.gov.br/saude/pt-br/centrais-de-conteudo/publicacoes/guias-e-manuais/2024/guia-para-implementacao-da-norma-de-qualidade-da-agua-para-consumo-humano.pdf); [MS – Aula 1, Tabela 1](https://www.gov.br/saude/pt-br/composicao/svsa/saude-ambiental/vigiagua/formacao-continuada/apostilas/modulo-iii-qualidade-da-agua-para-consumo-humano-aula-1-padrao-de-potabilidade-2a-edicao.pdf)
- Interpretação de resultados (MS, Aula 3): fluoreto acima de 1,5 mg/L "não atende"; cloro residual livre entre 0,2 e 5,0 mg/L nos pontos de SAA e SAC. — [MS – Aula 3 (2ª ed., 2025)](https://www.gov.br/saude/pt-br/composicao/svsa/saude-ambiental/vigiagua/formacao-continuada/apostilas/modulo-iii-qualidade-da-agua-para-consumo-humano-aula-3-interpretacao-dos-resultados-das-analises-de-qualidade-da-agua-para-consumo-humano-2a-edicao.pdf)
- Na revisão de 2020, os valores da norma anterior (Portaria MS 2.914/2011) eram SDT 1.000 mg/L e dureza 500 mg/L; a norma de 2021 adotou 500 e 300 mg/L. — [MS – Documento de contextualização da revisão (2020)](https://www.gov.br/saude/pt-br/acesso-a-informacao/participacao-social/consultas-publicas/2020/arquivos/Documentodecontextualizaosobreoprocessodereviso.pdf) **[valores antigos vistos só em trecho de busca]**

### Inferences
- Nitrato "como N" de 10 mg/L equivale a cerca de 44 mg/L de NO₃⁻ (fator 62/14; cálculo meu). O laudo deve informar a base usada (N ou NO₃⁻).
- O limite de **SDT de 500 mg/L** (antes 1.000) e o de **sódio de 200 mg/L** são os mais propensos a restringir água de aquífero sedimentar ou carbonático próximo ao litoral (Açu/Jandaíra). O mesmo vale para **ferro**, com a possibilidade de chegar a 2,4 mg/L só se o ferro estiver complexado (art. 38, §1º). O projeto deve prever análise completa (Anexos 9 e 11) logo após o teste de bombeamento.

### Gaps
- Não li o texto do DOU (in.gov.br) nem da BVS (inclusive a republicação de 24/05/2021). Os dois foram bloqueados por firewall. Os valores vêm do Guia oficial do MS (2024), que reproduz as tabelas. Recomendo conferir uma vez no DOU antes de citar no projeto.
- Não verifiquei o conteúdo exato da Portaria GM/MS 2.472/2021. Pelo título, ela altera o Anexo XX, mas não sei se alterou algum desses VMP. O Guia de 2024, posterior a ela, traz os valores da tabela acima.

## 4. COEMA 07/2019: enquadramento do SAA, licença do poço e órgão licenciador em Aracati

### Takeaway
O texto integral da COEMA 07/2019 **não pôde ser relido**, porque a SEMACE redireciona para www.ce.gov.br, inacessível. O enquadramento do arquivo anterior fica mantido, mas **[NÃO VERIFICADO]** nesta rodada: SAA com simples desinfecção, código 27.03, PPD baixo, impacto local em qualquer porte.

**[NOVO]** Há duas mudanças relevantes em 2025:
- a **Lei Estadual nº 19.240, de 02/05/2025**, fixou critérios para os municípios exercerem o licenciamento;
- a **Resolução COEMA nº 4, de 03/07/2025**, atualizou a COEMA 07/2019 para se adequar a essa lei. Ela exige equipe mínima de servidores efetivos, sistema informatizado e **ato formal do COEMA atestando a habilitação** do órgão municipal.

Por isso, a competência do IQUAMA depende de Aracati ter esse ato de habilitação. Isso não foi confirmado, e o caso fica mais sensível pela operação do MPCE de 2025.

### Cited Findings
- O decreto de outorga não substitui o licenciamento. A outorga de obra é concedida "sem prejuízo das demais formas de licenciamento ambiental" (art. 11). Ela "não dispensará, nem prejudicará outras formas de controle e licenciamento específicos, inclusive os afetos a saneamento básico e controle ambiental" (art. 32, parágrafo único). — [Decreto 33.559/2020](https://portal.cogerh.com.br/wp-content/uploads/2020/04/decreto_outorga_04_4040.pdf)
- A **Resolução COEMA nº 4/2025** (03/07/2025) altera a COEMA 07/2019 para adequá-la à **Lei Estadual nº 19.240/2025**. Segundo a SEMACE, é uma "atualização", e não uma mudança da essência da norma. — [LegisWeb – COEMA 4/2025](https://www.legisweb.com.br/legislacao/?id=481689); [SEMACE – notícia (03/07/2025)](https://www.semace.ce.gov.br/2025/07/03/com-nova-atualizacao-coema-reforca-criterios-para-o-licenciamento-ambiental-municipal/) **[trechos de busca; páginas não abertas]**
- Pela análise de um escritório de advocacia (fonte secundária), a Lei 19.240/2025 e a COEMA 4/2025 exigem dos municípios um número mínimo de servidores efetivos de nível superior, sistema informatizado e ato formal do COEMA atestando a habilitação. Os órgãos já estruturados teriam 180 dias, contados da publicação da lei, para se adequar, prorrogáveis uma vez. — [R. Amaral Advogados](https://ramaral.com/ambiental/atualizacao-da-resolucao-coema-no-07-2019-novos-parametros-para-o-licenciamento-ambiental-municipal/) **[trecho de busca]**
- A COEMA 9/2024 alterou só os códigos 09.04, 28.01, 28.02 e 28.04 do Anexo I. A data da COEMA 07/2019 aparece como 12/09/2019 (LegisWeb) e como 25/09/2019 (SEMACE, provável data de publicação no DOE Série 3, Ano XI, nº 182). — [LegisWeb – COEMA 7/2019](https://www.legisweb.com.br/legislacao/?id=382797); [LegisWeb – COEMA 9/2024](https://www.legisweb.com.br/legislacao/?id=463053) **[trechos de busca]**
- MPCE, maio/2025: operações em Aracati miraram servidores municipais suspeitos de fraudar licenciamentos ambientais e licitações. A reportagem registra que o MP entende que o município não poderia licenciar, cabendo a atribuição à SEMACE. — [MPCE – nota da operação](https://mpce.mp.br/operacoes-do-mp-em-aracati-miram-servidores-publicos-municipais-suspeitos-de-fraudar-licenciamentos-ambientais-e-licitacoes/); [O Povo (07/05/2025)](https://www.opovo.com.br/noticias/ceara/aracati/2025/05/07/aracati-e-alvo-de-operacao-sobre-fraudes-em-licenciamentos-ambientais-servidores-sao-suspeitos.html) **[trechos de busca]**

### Inferences
- Contando 180 + 180 dias a partir de 02/05/2025, o prazo de adequação teria terminado por volta do fim de abril de 2026. Isso supõe que a contagem comece na data da lei. Se assim for, em dez/2026 o IQUAMA só licencia validamente se houver **ato do COEMA habilitando Aracati**. Recomenda-se pedir à SEMACE uma **declaração ou certidão sobre a habilitação de Aracati** e protocolar onde ela indicar. Se Aracati não estiver habilitada, o licenciamento do SAA (cód. 27.03) é feito pela SEMACE em caráter supletivo.
- Quanto ao poço em si: nada nos textos lidos nesta rodada muda a conclusão anterior. O poço não aparece como tipologia autônoma; licencia-se o SAA, e a obra hídrica fica coberta pela outorga de obra da SRH. Como a COEMA 07/2019 e a 4/2025 não puderam ser relidas, isso continua **[NÃO VERIFICADO]** no texto integral.

### Gaps
- Não li o texto integral da COEMA 07/2019, da COEMA 4/2025, da Lei 19.240/2025 nem a lista da SEMACE de municípios com órgão licenciador. Todos estão em www.ce.gov.br/semace/, inacessível.
- Não confirmei se o COEMA emitiu ato de habilitação para Aracati/IQUAMA, nem o desfecho da investigação do MPCE.
- A alteração "COEMA nº 3 de 14/06/2026", citada na rodada 1 a partir do LegisWeb, continua sem verificação.
