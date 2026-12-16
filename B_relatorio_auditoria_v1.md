# Auditoria da v1 — Operação AS-IS do Atendimento ao Seguro-Desemprego pela URA da Caixa

**Assistente 2:** Claude · **Objeto auditado:** `B_relatorio_assistente_v1.md` · **Critério:** rigor factual, completude de bastidor, evidências físicas, normativos, fail points e rastreabilidade das fontes.

A v1 é legível e organizada, mas ainda não sustenta um Service Blueprint AS-IS: ela transforma pressupostos em fatos, confunde competências da Caixa com as do Ministério do Trabalho e Emprego (MTE), omite boa parte dos bastidores e dos fail points documentados publicamente. As falhas substantivas estão numeradas abaixo e serão referenciadas como F1 a F8.

## F1. Conflito de competências: a v1 atribui à URA da Caixa o processo inteiro do Seguro-Desemprego

A v1 afirma que “A URA concentra todo o processo do Seguro-Desemprego: abertura do requerimento, consulta de parcelas, agendamento e encaminhamento presencial” e que o cidadão “resolve o status, o agendamento ou o encaminhamento por telefone”. Isso confunde o papel da Caixa com o do MTE. A página oficial do serviço no GOV.BR informa que a solicitação do Seguro-Desemprego é feita pelo Portal Emprega Brasil/Portal de Serviços, pelo aplicativo Carteira de Trabalho Digital, pelo SINE-Fácil, pela central 158 ou presencialmente nas unidades do SINE/Superintendências Regionais do Trabalho. A Caixa aparece no pagamento: depósito em conta, conta poupança, conta poupança social digital, terminais/lotéricas com Cartão Cidadão e agências. O canal 0800 726 0207 é o “Atendimento CAIXA Cidadão”, que cobre PIS, Benefícios Sociais, FGTS e Cartão Social — não é uma URA exclusiva do Seguro-Desemprego. A v1 precisa separar claramente o que é habilitação/gestão do benefício (MTE/Dataprev/SINE) do que é informação de pagamento e Cartão Cidadão (Caixa).

## F2. Erro factual sobre o horário do atendimento humano

A v1 diz: “O atendimento ao Seguro-Desemprego pela Caixa Econômica Federal funciona 24 horas por dia, todos os dias da semana, por meio da URA”. As páginas oficiais da Caixa indicam que o **atendimento eletrônico** está disponível 24 horas por dia, 7 dias por semana, mas o **atendimento humano** ocorre de segunda a sexta-feira, das 8h às 21h, e aos sábados, das 10h às 16h (uma reportagem antiga de 2012 mencionava 8h às 22h, mas a própria Caixa publica hoje 8h às 21h). A v1 também não afirma se o atendente humano do 0800 726 0207 trata diretamente de Seguro-Desemprego ou se faz triagem/encaminhamento. É necessário corrigir o horário e declarar a fonte e a data de consulta.

## F3. Bastidor gravemente incompleto

A v1 resume o backstage em uma frase (“sistema único informatizado que integra o CNIS e a base de pagamentos”) e não identifica os processos de suporte. Ficam de fora: (i) a separação entre bases do pagamento (Caixa) e bases de habilitação/controle do benefício (MTE/Dataprev e sistemas do SINE); (ii) o Empregador Web e o eSocial, que segundo a auditoria do TCU (Acórdão 1621/2026, noticiada em 02/07/2026) são dois sistemas paralelos que exigem duplicidade de dados e geram divergências que podem bloquear o benefício; (iii) o papel da Dataprev e do Portal Emprega Brasil/Carteira de Trabalho Digital/SINE-Fácil; (iv) a gestão de força de trabalho, escalas, roteamento automático de chamadas (ACD/roteador), gravação e monitoria de qualidade; (v) o SAC (0800 726 0101) e a Ouvidoria CAIXA (0800 725 7474); (vi) a ausência de base de conhecimento única e atualizada para atendentes, apontada pelo TCU. Sem isso, não é possível desenhar a Linha de Visibilidade e a Linha de Interação Interna.

## F4. Evidências físicas ausentes e uma evidência inventada

A v1 lista tom de chamada, menu, música, voz e “SMS com o protocolo”. O SMS obrigatório ao final de toda ligação não tem fonte na v1 — foi apresentado como fato sem comprovação. Além disso, a v1 omite evidências concretas do início e do fim da jornada: documentos que o cidadão já tem em mãos (CPF, requerimento do Seguro-Desemprego entregue pelo empregador, TRCT/Carteira de Trabalho, Cartão Cidadão), telas/comprovantes do app Benefícios Sociais CAIXA, do Portal Emprega Brasil ou da Carteira de Trabalho Digital,aviso de gravação, protocolo numérico (quando existir) e comprovante de agendamento. O protocolo por SMS deve ser reclassificado como lacuna ou hipótese enquanto não houver evidência pública.

## F5. Normativos incompletos e sem vigência

A v1 cita apenas a Lei nº 7.998/1990 e “normas do CODEFAT”, de forma genérica, sem links, números ou datas. Faltam, no mínimo: Resolução CODEFAT nº 957/2022 (citada na própria página do serviço no GOV.BR), Lei nº 13.460/2017 (direitos do usuário e Carta de Serviços), Lei nº 10.048/2000 (atendimento prioritário), LGPD (Lei nº 13.709/2018) para tratamento de CPF/dados de benefício e a própria lógica de pagamento descrita pelo MTE (Lei nº 7.998/1990, art. 19, prazo de primeira parcela). A v1 precisa datar as consultas e distinguir norma vigente de informação jornalística antiga.

## F6. Fail points genéricos e desconectados da evidência pública

A v1 elenca “menu confuso”, “fila de espera”, “queda de ligação” e “encaminhamento presencial” sem fonte ou mecanismo. Faltam fail points documentados: (i) canais de atendimento com dificuldade de responder rapidamente e baixa resolutividade, recursos demorados/imprevisíveis e ausência de monitoramento contínuo (TCU, Acórdão 1621/2026); (ii) divergências de dados entre Empregador Web e eSocial que causam bloqueios, indeferimentos e recursos; (iii) falta de integração entre pontos de contato e ausência de base de conhecimento única, levando casos semelhantes a respostas diferentes e o trabalhador a ser “encaminhado de um lugar para outro sem conseguir resolver suas pendências” (TCU); (iv) disparidade de deferimento de recursos digitais (18,6%) versus presenciais (67,4%) em 2022, segundo relatório da CGU de 2024 noticiado pela imprensa; (v) barreiras de acesso digital e falta de orientação para quem não tem internet ou conta gov.br. Os fail points precisam ser posicionados por etapa e separados entre documentados e hipóteses do exercício.

## F7. Fontes fracas, sem rastreabilidade e com afirmações não sustentadas

A seção “Fontes consultadas” da v1 não traz URLs, títulos, órgãos, datas de publicação nem data de acesso; mistura “fóruns de consumidores” com páginas oficiais e não indica qual afirmação vem de onde. A frase “Não foram identificadas lacunas relevantes: o serviço é razoavelmente transparente” contradiz a própria existência de lacunas internas (árvore da URA, scripts, SLAs, nomes de sistemas) e os achados do TCU. A v1 afirma “sistema único informatizado” e “integra o CNIS” sem evidência; pelo contrário, o TCU aponta sistemas paralelos e falta de integração. Toda afirmação factual precisa de fonte verificável ou marcação explícita de lacuna.

## F8. Método e estrutura não orientados ao blueprint

O relato começa pelo resumo institucional e não pela ótica de quem consome; não há uma linha do tempo do cidadão desde o gatilho pré-ligação (o “sofá de casa”) até o pós-atendimento, nem separação explícita entre Frontstage, Backstage, Processos de Suporte, Linha de Interação, Linha de Visibilidade e Linha de Interação Interna. Também não há proposta de camadas de evidência ou de handoffs entre atores. Sem essa estrutura, o documento serve como texto jornalístico, não como matéria-prima de um Service Blueprint AS-IS.

## Encaminhamento

A v1 deve ser revista para (1) corrigir competências e horário; (2) explicitar e nomear os bastidores e processos de suporte; (3) ancorar evidências físicas e normativos em fontes oficiais datadas; (4) mapear fail points documentados por etapa; e (5) remover ou marcar como lacuna toda inferência sem respaldo. A próxima versão deve declarar, item a item, como tratou F1–F8.
