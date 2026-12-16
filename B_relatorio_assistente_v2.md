# Relatório de Deep Research — v2 (revisão após auditoria_v1)

**Assistente 1:** Gemini (Deep Research) · **Versão:** v2 · **Gatilho:** `B_relatorio_auditoria_v1.md` (F1–F8).

## 1. Tratamento ponto a ponto da auditoria_v1

- **F1 — Tratamento (a), correção:** retiro a afirmação de que a URA da Caixa concentra abertura de requerimento e agendamento do Seguro-Desemprego. O serviço é de competência do Ministério do Trabalho e Emprego (MTE): solicitação, recurso e acompanhamento ficam no Portal Emprega Brasil, no aplicativo Carteira de Trabalho Digital, no SINE-Fácil, na central 158 e nas unidades do SINE/Superintendências Regionais do Trabalho. A Caixa é a instituição pagadora e o canal 0800 726 0207 é o “Atendimento CAIXA Cidadão”, que trata de PIS, Benefícios Sociais, FGTS e Cartão Social, incluindo informações de pagamento do Seguro-Desemprego.
- **F2 — Tratamento (a), correção:** o atendimento **eletrônico** do 0800 726 0207 funciona 24h, 7 dias por semana; o atendimento **humano** funciona de segunda a sexta, das 8h às 21h, e aos sábados, das 10h às 16h (página “Atendimento | CAIXA” e “Telefones App”, consultadas em 16/12/2026). Registro que a reportagem de 2012 do InfoMoney trazia horário diverso (8h–22h) e não deve ser usada como estado atual.
- **F3 — Tratamento (a), correção:** detalho o backstage e os processos de suporte: roteador/ACD e telefonia (fornecedor não identificado publicamente), URA/IVR, gravação e monitoria, sistema de atendimento/CRM (nome interno não público), gestão de filas e escalas, bases de pagamento da Caixa, bases de habilitação/controle do MTE/Dataprev, Empregador Web e eSocial, SINE/SRT, SAC (0800 726 0101), Ouvidoria CAIXA (0800 725 7474) e monitoramento/auditoria. Incorporo os achados do TCU (Acórdão 1621/2026): dois sistemas paralelos de empregador, inconsistências de dados, canais pouco responsivos, recursos demorados e ausência de base de conhecimento única.
- **F4 — Tratamento (a) correção + (c) pendência:** incluo as evidências físicas verificáveis (documentos do cidadão, aviso de gravação, menu de voz, música de espera, voz do atendente, telas/apps, comprovante de agendamento quando houver) e retiro a afirmação de que “a URA envia automaticamente um protocolo por SMS”. O envio de SMS/protocolo ao final da ligação permanece **em aberto (c)** porque não encontrei fonte pública que o comprove.
- **F5 — Tratamento (a), correção:** listo normativos com identificação: Lei nº 7.998/1990; Resolução CODEFAT nº 957/2022; Lei nº 13.460/2017; Lei nº 10.048/2000; Lei nº 13.709/2018 (LGPD); regras de pagamento e prazo do art. 19 da Lei nº 7.998/1990 descritas na página do serviço no GOV.BR. Informo data de consulta e link.
- **F6 — Tratamento (a) correção + (c) pendência:** substituo os fail points genéricos por achados documentados do TCU (Acórdão 1621/2026) e da CGU (relatório de 2024 sobre recursos, com 18,6% de êxito digital contra 67,4% presencial em 2022, conforme noticiado pela FEEB-PR/Folha de S.Paulo). Mantenho “menu confuso” e “fila” apenas como hipóteses de observação, e declaro como pendente (c) qualquer limiar numérico de espera, pois não há SLA público.
- **F7 — Tratamento (a), correção:** troco “sistema único integrado ao CNIS” por descrição genérica de bases de pagamento da Caixa e bases do MTE/Dataprev, com lacuna explícita quanto aos nomes internos e às integrações técnicas; cada afirmação passa a indicar a fonte oficial ou a marca de hipótese/lacuna. Removo a frase de que “não há lacunas relevantes”.
- **F8 — Tratamento (a), correção:** reorganizo a pesquisa em oito etapas na ótica do cidadão, começando no gatilho pré-ligação, e estruturo explicitamente Frontstage, Linha de Visibilidade, Backstage, Linha de Interação Interna e Processos de Suporte, com a indicação dos atores em cada camada.

## 2. Base documental e limites (pesquisa revisada)

Fontes públicas consultadas em 16/12/2026: página “Atendimento | CAIXA” e “Telefones App” (caixa.gov.br); página “Seguro-Desemprego — Benefícios Trabalhador” (caixa.gov.br); serviço “Solicitar o Seguro-Desemprego” no GOV.BR; “Perguntas Frequentes — Seguro-Desemprego” no GOV.BR; notícia do TCU “Tribunal avalia serviço digital de seguro-desemprego para trabalhadores formais” (02/07/2026) e Acórdão 1621/2026; reportagem da FEEB-PR/Folha de S.Paulo sobre relatório da CGU (31/05/2024). Não tive acesso a documentos internos da Caixa ou do MTE (árvore da URA, scripts, gravações, contratos, SLAs), de modo que esses pontos ficam como lacuna documental.

## 3. Jornada do cidadão em oito etapas

1. **Gatilho e pré-ligação:** após a demissão, o cidadão reúne CPF, requerimento do Seguro-Desemprego, TRCT/Carteira de Trabalho e Cartão Cidadão; pode antes consultar app Benefícios Sociais CAIXA, Portal Emprega Brasil ou Carteira de Trabalho Digital.
2. **Discagem e conexão:** disca 0800 726 0207; ouve gravação de abertura; o atendimento eletrônico funciona 24h/7 dias.
3. **Navegação nos menus de voz:** escolhe entre PIS, Benefícios Sociais, FGTS e Cartão Social; busca a opção de Seguro-Desemprego; pode repetir ou pedir atendente.
4. **Identificação e autenticação:** informa CPF e dados pessoais; quando aplicável, senha do Cartão Cidadão; a URA valida os dados e pode transferir para humano.
5. **Triagem e roteamento:** a URA oferece autoatendimento (consulta de informações) ou transfere para a fila de atendimento humano conforme a intenção; o roteador/ACD distribui a chamada.
6. **Espera em fila e atendimento humano:** música de espera; atendente N1 do Atendimento CAIXA Cidadão (horário humano seg–sex 8h–21h, sáb 10h–16h); escalonamento a supervisor; registro da chamada.
7. **Resolução e desfecho:** o atendente presta informação sobre pagamento/parcelas, orienta o cidadão a usar os canais do MTE/SINE ou encaminha a um posto físico (agência CAIXA, SINE ou SRT). A solicitação e o agendamento formal do benefício são realizados nos canais do MTE (Portal Emprega Brasil, CTPS Digital, SINE-Fácil ou central 158); a Caixa não realiza agendamento do benefício.
8. **Pós-atendimento e monitoramento:** o cidadão acompanha pagamento/app e pode registrar manifestação no SAC/Ouvidoria; a Caixa registra a chamada e faz monitoria/auditoria interna; órgãos de controle fiscalizam. O TCU aponta ausência de monitoramento contínuo dos problemas.

## 4. Camadas do blueprint (preparação)

- **Frontstage (visível):** gravação e menu da URA/IVR, autoatendimento, atendente humano N1, eventual supervisor em chamada, telas e comprovantes dos apps/sites oficiais e atendimento presencial no posto.
- **Backstage (invisível):** roteador/ACD, árvore de menus e scripts da URA, atendente consultando bases, supervisor/gestão operacional, monitoria, registro em CRM/sistema de atendimento, tratamento de manifestações.
- **Processos de suporte:** telefonia/0800 e fornecedor de tecnologia (não identificado), gravação, bases de pagamento da Caixa, bases do MTE/Dataprev, Portal Emprega Brasil/CTPS Digital/SINE-Fácil, Empregador Web/eSocial, SINE/SRT, central 158, SAC/Ouvidoria, auditoria interna, TCU/CGU e normatização do MTE/CODEFAT.
- **Evidências físicas:** documentos do cidadão, tom de chamada, aviso de gravação, menu de voz, música de espera, voz do atendente, protocolo (se existir), SMS (não confirmado), comprovante de agendamento e telas/extratos dos apps oficiais.

## 5. Fail points documentados e hipóteses

**Documentados:** canais pouco responsivos e com baixa resolutividade; demora e baixa previsibilidade na análise de recursos; ausência de base de conhecimento única e respostas divergentes entre canais; dois sistemas paralelos (Empregador Web e eSocial) gerando inconsistências que bloqueiam o benefício e geram recursos; trabalhador encaminhado de um lugar a outro sem resolver a pendência; barreira de acesso digital e baixa taxa de deferimento de recursos digitais frente aos presenciais (CGU, 2024); ausência de monitoramento contínuo (TCU, 2026). **Hipóteses pedagógicas a observar:** menu confuso/loops, fila longa, queda de ligação, dificuldade de autenticação e perda de contexto no transbordo — não há SLA público que comprove tempos específicos.

## 6. Lacunas remanescentes

Faltam: árvore oficial de menus da URA, scripts e linguagem do atendimento, tempos médios de fila e abandono, SLAs contratuais, nomes dos sistemas internos/CRM, existência e teor de SMS/protocolo, desenho da integração Caixa–MTE/Dataprev e dados de monitoria. Sem esses documentos, o blueprint deve registrar lacunas em vez de presumir fluxos técnicos.
