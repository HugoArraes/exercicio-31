# Pesquisa de Deep Research — Operação AS-IS do Atendimento ao Seguro-Desemprego pela URA da Caixa (v3 — final)

**Assistente 1:** Gemini (Deep Research) · **Versão:** v3 · **Gatilho:** `B_relatorio_auditoria_v2.md` (B1–B5 e pontos abertos).

## 1. Registro de evolução em relação à v2 (cada delta com gatilho na auditoria_v2)

- **Δ1 — gatilho B1 (auditoria_v2):** retiro a afirmação de que “a Caixa registra a chamada e faz monitoria/auditoria interna” como fato comprovado e substituo por `[Papel Genérico de Camada]` para a função de monitoria/registro e `[Lacuna Documental]` para a existência, o nome e o desenho do sistema de atendimento/CRM da Caixa.
- **Δ2 — gatilho B2 (auditoria_v2):** substituo “a Caixa não realiza agendamento do benefício” por uma distinção precisa: o agendamento formal do atendimento presencial no SINE/SRT é feito pela central 158 e pelos canais do MTE (Portal Emprega Brasil, Carteira de Trabalho Digital, SINE-Fácil); eventual orientação ou encaminhamento prestado pela Caixa para posto físico permanece `[Lacuna Documental]`; o desfecho “agendamento” do exercício 2.1 é tratado como `[Premissa do Caso]`.
- **Δ3 — gatilho B3 (auditoria_v2):** reclassifico o dado da CGU (18,6% de deferimento digital contra 67,4% presencial em 2022) como evidência histórica de fonte secundária jornalística (FEEB-PR/Folha de S.Paulo, 31/05/2024), pendente de confronto com o relatório primário da CGU.
- **Δ4 — gatilho B4 (auditoria_v2):** retiro a afirmação de que “a URA valida os dados” na autenticação; descrevo apenas o que é público (solicitação de CPF/identificação pelo canal telefônico e existência de senha do Cartão Cidadão em canais Caixa) e marco o mecanismo interno de validação como `[Lacuna Documental]`.
- **Δ5 — gatilho B5 (auditoria_v2):** conecto as normas à operação: Lei nº 13.460/2017 e Lei nº 10.048/2000 fundamentam direitos de atendimento, acessibilidade e prioridade, que entram como possíveis fail points na jornada; a LGPD (Lei nº 13.709/2018) fundamenta o cuidado com CPF e dados de benefício na autenticação e no registro.
- **Δ6 — gatilho pontos abertos (c) da auditoria_v2:** separo explicitamente o que é documento público, o que é premissa ilustrativa do caso e o que é lacuna interna; incluo a matriz etapa × camada pronta para o Service Blueprint e declaro ausência de verificação empírica.

## 2. Base documental e limites

**Fontes públicas consultadas em 16/12/2026:** página “Atendimento | CAIXA” (`caixa.gov.br/atendimento/Paginas/default.aspx`); “Telefones App” (`caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx`); “Seguro-Desemprego — Benefícios Trabalhador” (`caixa.gov.br/beneficios-trabalhador/seguro-desemprego/Paginas/default.aspx`); serviço “Solicitar o Seguro-Desemprego” no GOV.BR (`gov.br/pt-br/servicos/solicitar-o-seguro-desemprego`); “Perguntas Frequentes — Seguro-Desemprego” (`gov.br/pt-br/temas/perguntas-frequentes-seguro-desemprego`); notícia do TCU “Tribunal avalia serviço digital de seguro-desemprego para trabalhadores formais” (02/07/2026), referente ao Acórdão 1621/2026-Plenário (sessão de 24/06/2026); reportagem da FEEB-PR/Folha de S.Paulo sobre relatório da CGU (31/05/2024).

**Lacunas estruturais:** não há acesso a documentos internos da Caixa ou do MTE (árvore oficial da URA, scripts, gravações, SLAs, tempos de fila, contratos de telefonia, nomes de sistemas internos/CRM, desenho da integração Caixa–MTE/Dataprev). Também não houve escuta empírica da URA nem observação de atendimento. Tudo que depende disso fica registrado como `[Lacuna Documental]` e não como fato.

## 3. Jornada do cidadão em oito etapas (ótica de quem consome)

1. **Gatilho e pré-ligação.** Após a demissão, o cidadão reúne CPF, requerimento do Seguro-Desemprego (entregue pelo empregador), TRCT/Carteira de Trabalho e Cartão Cidadão; pode buscar antes os apps/sites oficiais (Benefícios Sociais CAIXA, Portal Emprega Brasil, Carteira de Trabalho Digital).
2. **Discagem e conexão.** Liga para o 0800 726 0207 (Atendimento CAIXA Cidadão, que cobre PIS, Benefícios Sociais, FGTS e Cartão Social); ouve gravação de abertura. O atendimento eletrônico funciona 24h, 7 dias por semana; o humano, seg–sex 8h–21h e sáb 10h–16h.
3. **Navegação nos menus de voz.** Percorre o menu de voz da URA (Unidade de Resposta Audível/IVR) em busca de Seguro-Desemprego/Benefícios Sociais; pode repetir opções ou tentar falar com atendente. A árvore exata de menus é `[Lacuna Documental]`.
4. **Identificação e autenticação.** O canal telefônico solicita CPF e dados de identificação; nos canais Caixa, pode ser exigida senha do Cartão Cidadão. O mecanismo interno de validação é `[Lacuna Documental]` (Δ4).
5. **Triagem e roteamento.** A URA encaminha para autoatendimento (informações) ou para a fila de atendimento humano; o roteador/ACD distribui a chamada. Os critérios de transbordo são `[Lacuna Documental]`.
6. **Espera em fila e atendimento humano.** Música de espera; atendimento por operador N1 do Atendimento CAIXA Cidadão; eventual escalonamento a supervisor; registro da chamada em sistema cujo nome e desenho são `[Lacuna Documental]`.
7. **Resolução e desfecho.** O cidadão pode obter informação sobre pagamento/parcelas, ser orientado a buscar os canais do MTE (Portal Emprega Brasil, Carteira de Trabalho Digital, SINE-Fácil, central 158) ou ser encaminhado a um posto físico (agência CAIXA, SINE ou Superintendência Regional do Trabalho). O agendamento formal do atendimento presencial no SINE/SRT é feito pela central 158/canais do MTE; eventual agendamento/orientação via Caixa é `[Lacuna Documental]`; o desfecho “agendamento” do exercício 2.1 é `[Premissa do Caso]` (Δ2).
8. **Pós-atendimento e monitoramento/auditoria.** O cidadão acompanha pagamento e requerimento nos apps/sites oficiais, pode acionar SAC (0800 726 0101) e Ouvidoria CAIXA (0800 725 7474); a função de monitoramento/auditoria interna é `[Papel Genérico de Camada]` e sua operação concreta é `[Lacuna Documental]`; o TCU registra ausência de monitoramento contínuo dos problemas. Ações de controle externo cabem ao TCU e à CGU.

## 4. Camadas e atores para o Blueprint AS-IS

- **Frontstage (visível ao cidadão):** gravação de abertura, menu de voz da URA/IVR, autoatendimento, atendente humano N1, eventual supervisor em chamada, telas dos apps/sites oficiais (Benefícios Sociais CAIXA, Portal Emprega Brasil, Carteira de Trabalho Digital, SINE-Fácil), atendimento presencial no posto físico, SAC e Ouvidoria.
- **Linha de Visibilidade:** separa o que o cidadão ouve/vê do que ocorre em retaguarda. A URA/IVR e o atendente N1 estão acima; roteamento, consultas a bases, supervisão, registro e monitoria ficam abaixo.
- **Backstage (invisível):** roteador/ACD, árvore de menus e scripts da URA, operador consultando bases, supervisor/gestão operacional, registro em sistema de atendimento (nome `[Lacuna Documental]`), tratamento de manifestações e monitoria.
- **Linha de Interação Interna:** separa o backstage operacional dos processos de suporte.
- **Processos de Suporte:** telefonia/0800 e fornecedor de tecnologia/telefonia (não identificado publicamente), gravação de chamadas, bases de pagamento da Caixa, bases de habilitação/controle do MTE/Dataprev, Portal Emprega Brasil/Carteira de Trabalho Digital/SINE-Fácil, Empregador Web e eSocial, SINE/SRT, central 158, SAC/Ouvidoria, auditoria interna e órgãos de controle (TCU/CGU); normatização pelo MTE/CODEFAT.
- **Atores:** Cidadão; Caixa Econômica Federal (Caixa); URA (Unidade de Resposta Audível)/IVR; Atendente humano N1; Supervisor/gestão operacional; Posto físico de atendimento (agência Caixa/SINE/Superintendência Regional do Trabalho); Bases de dados de retaguarda (Caixa e MTE/Dataprev); Fornecedor de tecnologia/telefonia; Equipe de monitoramento e auditoria interna; SAC/Ouvidoria CAIXA; Ministério do Trabalho e Emprego (MTE)/CODEFAT; Órgãos de controle (TCU/CGU).

## 5. Evidências físicas por etapa

1. Documentos em mãos: CPF, requerimento do Seguro-Desemprego, TRCT/Carteira de Trabalho, Cartão Cidadão; celular.
2. Tom de chamada, gravação de abertura, número 0800 726 0207.
3. Menu de voz, teclado numérico, mensagens gravadas.
4. Avisos de solicitação de CPF/dados, mensagens de erro, teclado.
5. Mensagem de transferência/opções de autoatendimento ou de atendente.
6. Música de espera, voz do atendente, ruído de fundo/gravação, eventual protocolo (não confirmado publicamente).
7. Voz do atendente, protocolo numérico (se existir), comprovante de agendamento (quando aplicável ao fluxo MTE/SINE), telas/extratos dos apps oficiais, orientação por escrito ou SMS (não confirmado).
8. Comprovantes/consultas nos apps, extrato de pagamento, protocolo de manifestação no SAC/Ouvidoria, pesquisa de satisfação (não confirmada).

## 6. Normativos e governança

- **Lei nº 7.998/1990** — institui o Programa do Seguro-Desemprego e o CODEFAT; regras do benefício e prazo de pagamento.
- **Resolução CODEFAT nº 957/2022** — citada pelo GOV.BR como normativo do serviço.
- **Lei nº 13.460/2017** — direitos do usuário de serviços públicos, incluindo acessibilidade, urbanidade e eficiência.
- **Lei nº 10.048/2000** — atendimento prioritário a pessoas com deficiência, idosos, gestantes, lactantes, pessoas com crianças de colo e obesos (Δ5).
- **Lei nº 13.709/2018 (LGPD)** — tratamento de CPF e dados de benefício na autenticação, registro e compartilhamento entre Caixa e MTE/Dataprev (Δ5).
- **Competências:** MTE e CODEFAT normatizam e gerenciam o benefício; Caixa paga e mantém o Atendimento CAIXA Cidadão; Dataprev aparece como apoiadora dos sistemas do MTE (citada em reportagem sobre recursos); TCU e CGU exercem controle externo.

## 7. Fail points AS-IS

**Documentados:** canais de atendimento com dificuldade de responder rapidamente e baixa resolutividade; análise de recursos demorada e imprevisível; ausência de base de conhecimento única e atualizada, gerando respostas divergentes e encaminhamentos em loop; dois sistemas paralelos (Empregador Web e eSocial) com duplicidade de dados, inconsistentes e bloqueios; ausência de monitoramento contínuo dos problemas (TCU, Acórdão 1621/2026); barreira de acesso digital e disparidade histórica de deferimento de recursos digitais (18,6%) versus presenciais (67,4%) em 2022 (CGU, fonte secundária, Δ3). **Hipóteses pedagógicas a validar:** menu confuso/loop na URA, fila > 20 min (sem SLA público), queda de ligação, dificuldade de autenticação/dados divergentes, perda de contexto no transbordo, informação divergente/encaminhamento em loop entre Caixa e MTE, ausência de protocolo/SMS confiável.

## 8. Lacunas e agenda de verificação

Verificar in loco/por documentos internos: árvore oficial de menus da URA, scripts, tempos de fila e abandono, SLAs, contratos de telefonia, sistema de CRM/registro, existência e teor de SMS/protocolo, critérios de transbordo, desenho da integração Caixa–MTE/Dataprev e rotinas de monitoramento/auditoria interna. Obter o relatório primário da CGU e o inteiro teor do Acórdão 1621/2026. Confirmar por escuta ativa qual o escopo exato do 0800 726 0207 para Seguro-Desemprego e como se dá o encaminhamento ao posto físico. Sem essas evidências, o blueprint deve manter a marcação de lacuna.
