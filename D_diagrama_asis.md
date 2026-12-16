# Diagrama AS-IS — Atendimento ao Seguro-Desemprego pela URA da Caixa

Diagrama de relações entre as etapas, atores, camadas e fail points consolidados em `C_blueprint_asis.md` e `C_grill_transcript.md`. As setas contínuas indicam o fluxo principal; as setas pontilhadas indicam relações de apoio, consulta ou falha.

```mermaid
flowchart LR
  Cidadao["Cidadão"]
  Docs["Documentos: CPF, requerimento, TRCT, Cartão Cidadão"]
  App["Apps e sites oficiais<br/>Benefícios Sociais CAIXA · Portal Emprega Brasil · CTPS Digital"]
  URA["URA (Unidade de Resposta Audível) / IVR<br/>0800 726 0207"]
  Router{"Roteador / ACD"}
  Auto["Autoatendimento URA"]
  N1["Atendente humano N1<br/>Atendimento CAIXA Cidadão"]
  Sup["Supervisor / gestão operacional"]
  Posto["Posto físico de atendimento<br/>agência Caixa / SINE / Superintendência Regional do Trabalho"]
  BaseCaixa[("Bases de dados de retaguarda<br/>Caixa")]
  BaseMTE[("Bases de dados de retaguarda<br/>MTE / Dataprev")]
  MTE["Ministério do Trabalho e Emprego (MTE) / CODEFAT<br/>central 158 · SINE"]
  SAC["SAC / Ouvidoria CAIXA"]
  Monitor["Equipe de monitoramento e auditoria interna"]
  Controle["Órgãos de controle (TCU / CGU)"]
  Fornecedor["Fornecedor de tecnologia / telefonia"]

  FP1["⚠ Informação fragmentada entre Caixa e MTE / barreira digital"]
  FP2["⚠ Queda de ligação / timeout"]
  FP3["⚠ Menu confuso / loop na URA"]
  FP4["⚠ Dados divergentes / dificuldade de autenticação"]
  FP5["⚠ Critério de transbordo opaco"]
  FP6["⚠ Fila > 20 min"]
  FP7["⚠ Transbordo manual / perda de contexto"]
  FP8["⚠ Encaminhamento em loop / informação divergente"]
  FP9["⚠ Base de dados indisponível ou inconsistente (Empregador Web × eSocial)"]
  FP10["⚠ Monitoramento contínuo inexistente"]
  FP11["⚠ Ausência de protocolo/SMS confiável"]
  FP12["⚠ Barreira de acesso e atendimento prioritário"]

  Cidadao -->|1. Gatilho e pré-ligação| Docs
  Docs -->|apoiam a decisão| Cidadao
  Cidadao -.->|pode consultar antes| App
  App -.->|orientação| Cidadao
  Cidadao -->|2. Discagem e conexão| URA
  Fornecedor -->|telefonia 0800| URA
  Fornecedor -->|roteamento| Router
  URA -->|3. Navegação nos menus de voz| Router
  URA -.->|consulta de cadastro| BaseCaixa
  URA -.->|consulta de cadastro| BaseMTE
  Router -->|4. Identificação e autenticação| URA
  Router -->|5. Triagem e roteamento: autoatendimento| Auto
  Router -->|5. Triagem e roteamento: transbordo| N1
  Auto -->|consulta de status e orientação| Cidadao
  Router -->|6. Espera em fila e atendimento humano| N1
  N1 -->|atendimento| Cidadao
  N1 -->|escalonamento| Sup
  Sup -.->|apoio| N1
  N1 -.->|consulta| BaseCaixa
  N1 -.->|consulta| BaseMTE
  N1 -->|7. Resolução e desfecho: orienta canais do MTE| MTE
  MTE -->|agendamento formal pela central 158 ou SINE| Posto
  N1 -->|7. Resolução e desfecho: encaminhamento| Posto
  Posto -->|atendimento presencial| Cidadao
  N1 -.->|registro| Monitor
  Auto -.->|logs| Monitor
  Cidadao -->|8. Pós-atendimento e monitoramento/auditoria| SAC
  SAC -->|manifestações| Monitor
  Monitor -->|relatórios| Controle
  Monitor -.->|8. Pós-atendimento: acompanhamento| Cidadao
  App -->|consulta de parcelas e requerimento| Cidadao

  Cidadao -.->|falha| FP1
  URA -.->|falha| FP2
  Router -.->|falha| FP3
  URA -.->|falha| FP4
  Router -.->|falha| FP5
  N1 -.->|falha| FP6
  N1 -.->|falha| FP7
  N1 -.->|falha| FP8
  BaseCaixa -.->|falha| FP9
  BaseMTE -.->|falha| FP9
  Monitor -.->|falha| FP10
  SAC -.->|falha| FP11
  Posto -.->|falha| FP12

  classDef fail fill:#fde2e1,stroke:#b42318,color:#7a271a;
  classDef actor fill:#ecfdf3,stroke:#067647,color:#085d3a;
  class FP1,FP2,FP3,FP4,FP5,FP6,FP7,FP8,FP9,FP10,FP11,FP12 fail;
  class Cidadao,URA,Router,Auto,N1,Sup,Posto,BaseCaixa,BaseMTE,App,MTE,SAC,Monitor,Controle,Fornecedor actor;
```

## Correspondência com o blueprint

- **Etapas 1–8:** Gatilho e pré-ligação; Discagem e conexão; Navegação nos menus de voz; Identificação e autenticação; Triagem e roteamento; Espera em fila e atendimento humano; Resolução e desfecho; Pós-atendimento e monitoramento/auditoria.
- **Atores e sistemas:** Cidadão; Caixa Econômica Federal (Caixa); URA (Unidade de Resposta Audível) / IVR; Atendente humano N1; Supervisor / gestão operacional; Posto físico de atendimento (agência Caixa / SINE / Superintendência Regional do Trabalho); Bases de dados de retaguarda (Caixa e MTE/Dataprev); Fornecedor de tecnologia/telefonia; Equipe de monitoramento e auditoria interna; SAC / Ouvidoria CAIXA; Ministério do Trabalho e Emprego (MTE) / CODEFAT; Órgãos de controle (TCU / CGU).
- **Fail points:** os doze nós em vermelho correspondem aos rótulos da linha `⚠ Fail points` de `C_blueprint_asis.md`; “Fila > 20 min” é hipótese ilustrativa, sem SLA público, e os demais seguem a legenda de evidência do blueprint.
