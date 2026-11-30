# Enterprise Challenge 2026 — Motiva | Sprint 1

## Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

> **Proposta:** transformar dados de operação, alarmes e histórico de manutenção em indicadores de condição e recomendações de atendimento orientadas por risco.

## Equipe

| Integrante | RM |
|---|---:|
| Ana Silva | RM574458 |
| Denis Bezerra | RM575175 |

## 1. Contexto e problema

Rodovias dependem de equipamentos tecnológicos para monitoramento, coleta de dados, comunicação com usuários e apoio à operação. Câmeras (CFTV), sistemas analisadores de tráfego (SAT) e radares fixos (“pardais”) precisam permanecer operacionais e fornecer informações confiáveis.

Dados de ativos podem estar dispersos em sistemas, planilhas, alarmes e registros de manutenção. Essa dispersão dificulta perceber degradação, comparar equipamentos e decidir qual atendimento deve ocorrer primeiro. Um volume elevado de alarmes, isoladamente, não significa necessariamente o maior risco; também é importante considerar a condição do equipamento, a consequência de sua indisponibilidade e a localização/ função operacional.

O CMA é proposto como uma camada central de consolidação e análise. Na Sprint 1, a solução é conceitual: os dados e exemplos são simulados, as métricas são propostas pela equipe e não representam telemetria real da Motiva.

### Objetivo

Propor um centro de monitoramento que:
- consolide cadastro, condição, alarmes e histórico dos ativos;
- identifique sinais de degradação e inconsistências;
- calcule um Índice de Saúde do Ativo (ISA) de 0 a 100;
- classifique a condição e combine-a com criticidade operacional;
- gere recomendações rastreáveis para monitorar, inspecionar ou priorizar manutenção;
- apresente informações em um painel para apoiar a tomada de decisão.

## 2. Frente 1 — Contexto e problema (Opção A: análise de equipamentos)

A equipe selecionou **SAT, CFTV e Pardais (radar fixo)**. Os dados abaixo são exemplos de variáveis que poderiam ser coletadas; a disponibilidade depende do fabricante, da integração e da infraestrutura instalada.

### 2.1 Sistema Analisador de Tráfego (SAT)

**Função:** coletar e/ou consolidar dados de tráfego, como volume, velocidade, ocupação e, conforme os sensores e configuração, classificação de veículos. Esses dados ajudam a entender as condições de circulação e apoiar decisões operacionais.

**Falhas ou degradações possíveis:** sensor sem comunicação; perda de dados; leituras inconsistentes; sensor descalibrado; falha de energia ou comunicação; danos físicos ou ambientais.

**Dados para monitoramento:**
- disponibilidade e última comunicação;
- percentual de amostras ausentes;
- volume e velocidade medidos por intervalo;
- consistência dos dados e divergência em relação a histórico/valores esperados;
- alarmes, falhas e intervenções;
- energia, comunicação e, quando aplicável, estado do sensor.

**Impacto de indisponibilidade:** lacunas ou dados incorretos podem prejudicar a avaliação do tráfego, a identificação de padrões e decisões operacionais baseadas em dados.

### 2.2 CFTV (Circuito Fechado de Televisão)

**Função:** permitir observação visual de trechos rodoviários, verificação de incidentes, congestionamentos e condições da via, além de apoiar operadores na avaliação de ocorrências.

**Falhas ou degradações possíveis:** perda de vídeo; imagem escura, borrada ou obstruída; falha de conexão; perda de controle de pan/tilt/zoom (quando disponível); falha de alimentação; lente suja ou equipamento danificado.

**Dados para monitoramento:**
- disponibilidade do fluxo de vídeo e última comunicação;
- qualidade de imagem (métrica automatizada ou inspeção registrada);
- falhas de conexão e duração das interrupções;
- estado dos comandos de movimentação (quando PTZ);
- alarmes, inspeções, limpeza e manutenção;
- tempo acumulado indisponível.

**Impacto de indisponibilidade:** reduz a capacidade de confirmar visualmente incidentes e acompanhar condições da rodovia, podendo atrasar a avaliação e resposta operacional.

### 2.3 Pardais (radar fixo)

**Função:** equipamento de fiscalização/medição de velocidade. Dependendo do sistema instalado, pode registrar velocidade, data/hora, faixa e dados associados à medição, sujeitos à configuração e às regras aplicáveis.

**Falhas ou degradações possíveis:** perda de comunicação ou alimentação; falha do sensor; desalinhamento; degradação de precisão; falha de processamento ou armazenamento; necessidade de verificação/calibração.

**Dados para monitoramento:**
- disponibilidade e última comunicação;
- estado de alimentação e comunicação;
- quantidade de registros por período (com análise de contexto, sem usar volume isoladamente como prova de falha);
- eventos de erro, autodiagnóstico e alertas;
- datas e resultados de verificações/calibrações;
- histórico de manutenção e tempo de indisponibilidade.

**Impacto de indisponibilidade:** pode comprometer a continuidade da fiscalização e a disponibilidade de dados de velocidade, além de exigir verificação técnica para assegurar a confiabilidade das medições.

### 2.4 Comparação dos ativos

| Ativo | Principal informação/serviço | Indicadores úteis | Consequência de falha |
|---|---|---|---|
| SAT | Dados agregados/medidos de tráfego | disponibilidade, amostras ausentes, consistência, comunicação | perda ou baixa confiabilidade de dados de tráfego |
| CFTV | Imagens para observação e verificação | vídeo disponível, qualidade, interrupções, conectividade | menor capacidade de verificação visual e acompanhamento |
| Radar fixo | Medição de velocidade | disponibilidade, erros, comunicação, verificações/calibrações em dia | interrupção ou possível comprometimento da confiabilidade da medição |

### 2.5 Manutenção corretiva, preventiva e preditiva

- **Corretiva:** realizada após a identificação de falha, para restaurar o funcionamento. Pode resultar em maior indisponibilidade quando o problema só é percebido após a interrupção.
- **Preventiva:** realizada em intervalos definidos, por calendário, horas de uso ou orientação técnica, para reduzir a probabilidade de falha.
- **Preditiva:** usa dados de condição, histórico e tendências para estimar degradação e apoiar a intervenção antes da falha, quando há evidência suficiente.

O acompanhamento contínuo pode ajudar a detectar interrupções, acompanhar deterioração, reduzir surpresas e direcionar inspeções. Não elimina a necessidade de inspeção presencial, calibração, procedimentos de segurança ou orientação do fabricante.

## 3. Frente 2 — Base técnica e organização dos dados (Opção C: modelagem de indicadores)

### 3.1 Cadastro e histórico propostos

Cada ativo deverá possuir um identificador único e atributos que permitam localizá-lo, entender sua função e avaliar seu histórico.


| Campo | Descrição / exemplo |
|---|---|
| `asset_id` | Identificador único, ex.: `CFTV-001` |
| `tipo` | SAT, CFTV ou RADAR |
| `rodovia` / `km` / `sentido` | localização operacional |
| `latitude` / `longitude` | coordenadas, quando disponíveis |
| `fabricante` / `modelo` | dados técnicos de inventário, se conhecidos |
| `data_instalacao` | data de instalação, se disponível |
| `status_operacional` | Normal, Atenção, Crítico ou Indisponível |
| `criticidade` | escala de 1 a 5 definida com critérios operacionais |
| `ultima_comunicacao` | timestamp da última comunicação |
| `horas_operacao` | tempo de funcionamento acumulado, se disponível |
| `alarmes` | eventos, códigos, datas, severidade e duração |
| `inspecoes` | resultados e datas de inspeções |
| `manutencoes` | serviço, data, responsável/equipe e resultado |
| `isa` | índice de saúde calculado (0–100) |


### 3.2 Índice de Saúde do Ativo (ISA)

Propomos um índice de 0 a 100, em que **100 representa condição estimada ótima** e 0 representa condição muito degradada. É um indicador de apoio, não uma certificação de segurança nem uma probabilidade de falha.


Cada componente é convertido para uma nota de 0 a 100, sendo 100 a condição melhor. Os componentes propostos:

- **Disponibilidade (D):** percentual de tempo em que o equipamento esteve disponível no período.
- **Confiabilidade dos dados (Q):** completude e consistência dos dados recebidos.
- **Alarmes (A):** penalização normalizada para alarmes relevantes, considerando severidade, repetição e duração.
- **Manutenção/inspeção (M):** nota baseada em inspeções, pendências e vencimento de verificações aplicáveis.

**Fórmula inicial proposta:**

`ISA = 0,35 × D + 0,25 × Q + 0,20 × A + 0,20 × M`

Os pesos são uma proposta inicial de projeto, não pesos oficiais da Motiva. Devem ser calibrados com especialistas, dados históricos e validação em campo. O componente A é uma nota de saúde (100 = sem penalização relevante; 0 = penalização máxima), e não a contagem bruta de alarmes.


### 3.3 Faixas do índice

| ISA | Condição | Interpretação inicial |
|---:|---|---|
| 80–100 | Normal | funcionamento e dados sem sinais relevantes de degradação |
| 50–79 | Atenção | sinais de degradação ou pendências; avaliar/acompanhar |
| 0–49 | Crítico | degradação relevante; inspeção e avaliação prioritária |

**Indisponível:** estado operacional separado, aplicado quando o ativo não responde ou não fornece a função essencial. Não deve ser escondido por um índice médio.

### 3.4 Exemplos simulados de cálculo

Valores ilustrativos. Para cada ativo, as notas D, Q, A e M já estão normalizadas entre 0 e 100.

| Equipamento | D | Q | A | M | Cálculo | ISA |
|---|---:|---:|---:|---:|---|---:|
| CFTV-001 | 95 | 90 | 95 | 85 | 0,35×95 + 0,25×90 + 0,20×95 + 0,20×85 | **91,25** |
| SAT-001 | 80 | 70 | 65 | 75 | 0,35×80 + 0,25×70 + 0,20×65 + 0,20×75 | **73,00** |
| RADAR-001 | 60 | 55 | 40 | 50 | 0,35×60 + 0,25×55 + 0,20×40 + 0,20×50 | **52,25** |

Interpretação: CFTV-001 fica Normal; SAT-001 fica em Atenção; RADAR-001 também fica em Atenção, próximo da faixa Crítica. A criticidade operacional e eventos específicos ainda podem elevar a prioridade, mesmo quando o ISA não é o menor.

### 3.5 Estruturas de dados, consulta e processamento

Na implementação inicial, os registros podem ser armazenados em listas de dicionários Python ou em tabelas SQLite. A lista facilita prototipação; SQLite oferece persistência e consultas estruturadas. Um identificador (`asset_id`) permite localizar e atualizar ativos.

- **Busca:** filtrar por tipo, localização, status, faixa de ISA ou criticidade.
- **Ordenação:** ordenar ativos pelo ISA crescente, criticidade decrescente ou tempo indisponível.
- **Condicionais:** aplicar limites para Normal, Atenção e Crítico.
- **Repetição:** percorrer ativos e calcular indicadores para todos os registros.
- **Funções:** separar cálculo de ISA, classificação, priorização e geração de recomendação para facilitar testes e manutenção.

## 4. Frente 3 — Arquitetura e inteligência de decisão (Opção A: regras de diagnóstico e priorização)

### 4.1 Critérios de diagnóstico

A classificação inicial combina índice de saúde e condição operacional. Limites são provisórios e deverão ser validados.

| Regra | Condição | Classificação / ação inicial |
|---|---|---|
| 1 | Sem comunicação ou função essencial indisponível | Indisponível; abrir/confirmar ocorrência e avaliar atendimento |
| 2 | ISA ≤ 49 | Crítico; inspeção prioritária |
| 3 | ISA entre 50 e 79 | Atenção; analisar alarmes/tendência e programar inspeção |
| 4 | ISA ≥ 80 | Normal; continuar monitoramento |
| 5 | Alarme de severidade alta, risco operacional relevante ou verificação vencida | elevar prioridade e exigir avaliação, mesmo que ISA esteja alto |

### 4.2 Criticidade operacional

A criticidade (1–5) representa o impacto potencial da indisponibilidade, definida pela equipe operacional. Proposta de interpretação:

| Nível | Significado |
|---:|---|
| 1 | baixo impacto; redundância ou alternativa facilmente disponível |
| 2 | impacto limitado e localizado |
| 3 | impacto moderado para a operação |
| 4 | impacto alto; função importante para o trecho |
| 5 | impacto muito alto; função essencial ou ausência de alternativa adequada |

Criticidade deve ser definida considerando função do ativo, trecho, redundância, riscos e consequências — não apenas o tipo de equipamento.

### 4.3 Priorização de atendimento

Propõe-se calcular um **Score de Prioridade (SP)** para ordenar a fila de inspeção. Primeiro, tratar indisponibilidade e alarmes de alto risco como regras de exceção. Para os demais, utilizar:

`SP = (100 − ISA) × 0,60 + (Criticidade / 5 × 100) × 0,40`

O SP varia aproximadamente de 0 a 100; quanto maior, mais urgente a avaliação. É uma regra de triagem proposta, não substitui análise de risco nem protocolos de segurança.

| SP | Prioridade sugerida | Ação |
|---:|---|---|
| 80–100 | P1 — Urgente | encaminhar para avaliação imediata do operador/ manutenção conforme protocolo |
| 60–79 | P2 — Alta | programar atendimento prioritário |
| 40–59 | P3 — Média | programar inspeção e acompanhar evolução |
| 0–39 | P4 — Rotina | monitoramento e manutenção programada |

### 4.4 Exemplos de regras aplicadas

| Ativo | ISA | Criticidade | SP | Condição | Recomendação simulada |
|---|---:|---:|---:|---|---|
| CFTV-001 | 91,25 | 3 | 25,25 | Normal | monitorar; manter plano preventivo |
| SAT-001 | 73,00 | 4 | 43,20 | analisar perda de dados; programar inspeção |
| RADAR-001 | 52,25 | 5 | 59,85 | atenção elevada; verificar desempenho e condição de calibração |

Os exemplos demonstram como a fila pode ser ordenada. Alarmes de alto risco e indisponibilidade podem sobrepor-se ao SP e exigir escalonamento.

## 5. Arquitetura proposta do CMA

A arquitetura separa aquisição, armazenamento, análise, decisão e visualização. A Sprint 1 define a proposta; integração com equipamentos reais não está implementada.

![Arquitetura CMA](docs/arquitetura_cma.png)

**Fluxo:** equipamentos e fontes → ingestão/validação → cadastro e histórico → cálculo dos indicadores → regras de diagnóstico e prioridade → dashboard e registro de recomendações. Eventos de manutenção retornam ao histórico para rastreabilidade.

## 6. Painel operacional — funcionalidades e visualizações

Proposta de dashboard:

- **Resumo:** quantidade total de ativos, ativos normais, em atenção, críticos e indisponíveis.
- **Ranking de prioridade:** lista ordenada por SP, com ISA, criticidade, tipo, localização, alarmes e recomendação.
- **Mapa:** localização dos equipamentos com símbolos/cores por condição, se coordenadas estiverem disponíveis.
- **Tendência do ISA:** linha temporal por ativo para identificar degradação.
- **Comparação:** gráfico de barras com ISA por equipamento ou categoria.
- **Histórico:** timeline de alarmes, inspeções e manutenções.
- **Filtros:** rodovia, trecho, tipo de equipamento, status, criticidade e período.
- **Detalhe do ativo:** cadastro, indicadores, evidências, histórico e recomendação explicável.


## 7. Papel da análise computacional e da Inteligência Artificial

Na primeira versão, algoritmos determinísticos e regras explicáveis são suficientes para calcular o ISA, classificar ativos, ordenar prioridades e detectar condições básicas (ex.: ausência de comunicação, dados faltantes ou aumento de alarmes). Isso facilita auditoria e entendimento pelos operadores.

Em etapas futuras, métodos estatísticos e IA podem ser explorados para:
- detectar padrões anormais em séries temporais;
- identificar tendência de degradação;
- estimar tempo até uma condição limite, se houver dados históricos adequados;
- agrupar padrões de falha por tipo, local ou fabricante;
- apoiar previsões e recomendações.

**Limitação:** não é correto afirmar que o sistema prevê falhas com precisão sem dados históricos de qualidade, treinamento, validação e avaliação de desempenho. A recomendação deve apresentar os sinais que a motivaram e manter o operador como responsável pela decisão.

## 8. Plano para a Sprint 2

### Objetivo

Construir um protótipo demonstrável do CMA com dados simulados, cadastro de ativos, cálculo de ISA, classificação, priorização e dashboard.

### Sequência proposta

1. Definir esquema de dados e conjunto de ativos simulados para SAT, CFTV e RADAR.
2. Criar camada de persistência local (SQLite) e carga inicial de dados.
3. Implementar funções de normalização e cálculo do ISA.
4. Implementar classificação e Score de Prioridade com testes unitários.
5. Criar consultas e filtros por tipo, condição, localização e criticidade.
6. Construir dashboard com indicadores, ranking, gráficos e detalhes do ativo.
7. Testar cenários Normal, Atenção, Crítico e Indisponível.
8. Revisar documentação, limitações e demonstração.

### Tecnologias candidatas

| Tecnologia | Uso proposto |
|---|---|
| Python | lógica de processamento, indicadores e regras |
| SQLite | persistência local do protótipo |
| Pandas | análise e tratamento de dados (opcional) |
| Streamlit | dashboard web rápido para protótipo (alternativa: interface desktop) |
| Plotly | gráficos interativos (opcional) |
| Git/GitHub | versionamento e colaboração |
| pytest | testes das funções e regras (recomendado) |

As tecnologias são propostas para a Sprint 2 e ainda podem ser ajustadas conforme os requisitos e divisão de tarefas.

## 9. Limitações e próximos passos

- Os valores e exemplos desta Sprint são simulados.
- Os pesos e faixas do ISA e Score de Prioridade são hipóteses iniciais e precisam de validação por especialistas e dados reais.
- Sensores, telemetria e interfaces variam entre fornecedores; os campos propostos podem exigir adaptações.
- O CMA deve apoiar, e não substituir, operadores e técnicos responsáveis.
- Próxima evolução: obter dados de teste, revisar critérios com a equipe, prototipar e validar cenários.

## 10. Referências

1. **Federal Highway Administration (FHWA).** *Traffic Monitoring Guide (2022) — Traffic Data Collection.* Disponível em: https://www.fhwa.dot.gov/policyinformation/tmguide/tmg_2022/traffic-data-collection.cfm. Acesso em: 26 nov. 2026. — Tecnologias, requisitos ambientais, qualidade, validação e calibração de equipamentos de monitoramento de tráfego.
2. **FHWA.** *Traffic Detector Handbook — Chapter 6: Sensor Maintenance.* https://www.fhwa.dot.gov/publications/research/operations/its/06139/chapt6.cfm. Acesso em: 26 nov. 2026. — Importância da manutenção e fatores de degradação de sensores.
3. **FHWA.** *Traffic Detector Handbook — Video Surveillance on Freeways and Arterials.* https://www.fhwa.dot.gov/publications/research/operations/ITS/06108/02a.cfm. Acesso em: 26 nov. 2026. — Aplicações de CFTV na gestão e verificação de incidentes.
4. **PIARC — World Road Association.** *Vehicle Detection.* https://rno-its.piarc.org/en/network-monitoring-its-network-monitoring-vehicles-roadways/vehicle-detection. Acesso em: 26 nov. 2026. — Tecnologias de detecção e usos de câmeras e sensores.
5. **Institute of Highway Engineers (IHE).** *Guidance Note: Traffic Control and Information Systems.* https://www.theihe.org/wp-content/uploads/2020/03/5-IHE-Traffic-Control-Info-Systems.pdf. Acesso em: 26 nov. 2026. — Gestão de falhas, registros, inspeções e monitoramento remoto.
6. **ARC-IT.** *TMC Roadway Equipment Monitoring.* https://arc-it.org/html/functionalobjects/funobj389.html. Acesso em: 26 nov. 2026. — Monitoramento de condição, detecção de falhas e integração com centro de manutenção.

---

*Documento elaborado como pesquisa e proposta conceitual da Sprint 1. A equipe deve revisar, verificar as referências, validar as decisões e garantir que todos os integrantes compreendam os indicadores e regras apresentados.*
