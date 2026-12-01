# Enterprise Challenge 2026 — Motiva | Sprint 1

## Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

> **Proposta:** reunir dados dos equipamentos rodoviários para acompanhar seu funcionamento e ajudar a definir a ordem dos atendimentos de manutenção.

## Equipe

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/anapaula363">
        <img src="https://avatars.githubusercontent.com/u/265589133?v=4" width="115"><br>
        Ana Silva
      </a>
      <br>RM574458
    </td>
    <td align="center">
      <a href="https://github.com/denis-bezerrax">
        <img src="https://avatars.githubusercontent.com/u/314802520?s=400&u=6073ed5be1b524436244bea5f53a388d07afee94&v=4" width="115"><br>
        Denis Bezerra
      </a>
      <br>RM575175
    </td>
  </tr>
</table>

## 1. Contexto e problema

As rodovias utilizam equipamentos como câmeras (CFTV), sistemas analisadores de tráfego (SAT) e radares fixos (pardais). Esses equipamentos ajudam a acompanhar o trânsito e precisam funcionar corretamente.

Quando as informações ficam espalhadas em planilhas, sistemas e registros de manutenção, fica mais difícil identificar problemas e decidir qual equipamento precisa de atendimento primeiro. A quantidade de alarmes não é o único fator importante: também precisamos considerar a condição do equipamento e o impacto de uma possível falha.

A proposta do CMA é reunir essas informações em um único sistema. Nesta primeira Sprint, apresentamos uma proposta conceitual com dados simulados, sem utilizar dados reais da Motiva.

### Objetivo

- Organizar o cadastro, os alarmes e o histórico de manutenção dos equipamentos.
- Identificar sinais de problemas no funcionamento.
- Calcular o Índice de Saúde do Ativo (ISA), de 0 a 100.
- Classificar a condição dos equipamentos e considerar sua importância para a operação.
- Indicar quais equipamentos precisam de inspeção ou manutenção primeiro.
- Apresentar os resultados em um painel de acompanhamento.

## 2. Frente 1 — Contexto e problema (Opção A: análise de equipamentos)

Além desses ativos, as rodovias podem utilizar painéis de mensagens variáveis (PMV), estações meteorológicas (SCA) e dispositivos de comunicação de emergência (Callbox), conforme o enunciado do desafio. O PMV informa os motoristas, a SCA acompanha as condições meteorológicas e o Callbox permite solicitar ajuda.

Os três equipamentos escolhidos para o projeto são **SAT, CFTV e pardais (radares fixos)**. A seguir, apresentamos suas funções, possíveis falhas e exemplos de dados que podem ser coletados. Esses dados dependem do equipamento instalado.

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

A escolha dos três ativos permite comparar serviços diferentes: coleta de dados de tráfego, observação visual e medição de velocidade. Isso ajuda a perceber que uma mesma falha de comunicação pode ter consequências diferentes dependendo da função do equipamento.

### 2.5 Manutenção corretiva, preventiva e preditiva

- **Corretiva:** realizada após a identificação de falha, para restaurar o funcionamento. Pode resultar em maior indisponibilidade quando o problema só é percebido após a interrupção.
- **Preventiva:** realizada em intervalos definidos, por calendário, horas de uso ou orientação técnica, para reduzir a probabilidade de falha.
- **Preditiva:** usa dados de condição, histórico e tendências para estimar degradação e apoiar a intervenção antes da falha, quando há evidência suficiente.

O acompanhamento contínuo pode ajudar a detectar interrupções, acompanhar deterioração, reduzir surpresas e direcionar inspeções. Não elimina a necessidade de inspeção presencial, calibração, procedimentos de segurança ou orientação do fabricante.

## 3. Frente 2 — Base técnica e organização dos dados (Opção C: modelagem de indicadores)

### 3.1 Cadastro e histórico propostos

Cada equipamento terá um código único e informações sobre sua localização, função e histórico.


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


A disponibilidade recebeu o maior peso porque a continuidade do serviço é central para o desafio. A qualidade dos dados vem em seguida, pois um equipamento ligado pode fornecer informações incorretas. Alarmes e manutenção completam a avaliação. Os pesos somam 1 e são hipóteses a validar, não resultados de pesquisa empírica.

Para o protótipo, D pode ser calculada como 100 × horas disponíveis / horas previstas; Q como 100 × registros válidos / registros esperados. A e M são notas simuladas nesta etapa; suas regras de conversão deverão ser definidas e testadas na Sprint 2. Se faltarem dados ou o denominador for zero, o sistema deverá sinalizar informação insuficiente, sem inventar uma nota.

### 3.3 Faixas do índice

| ISA | Condição | Interpretação inicial |
|---:|---|---|
| 80–100 | Normal | funcionamento e dados sem sinais relevantes de degradação |
| 50 a menos de 80 | Atenção | sinais de degradação ou pendências; avaliar/acompanhar |
| 0 a menos de 50 | Crítico | degradação relevante; inspeção e avaliação prioritária |

**Indisponível:** estado operacional separado, aplicado quando o ativo não responde ou não fornece a função essencial. Não deve ser escondido por um índice médio.

### 3.4 Exemplos simulados de cálculo

Valores ilustrativos. Para cada ativo, as notas D, Q, A e M já estão normalizadas entre 0 e 100.

| Equipamento | D | Q | A | M | Cálculo | ISA |
|---|---:|---:|---:|---:|---|---:|
| CFTV-001 | 95 | 90 | 95 | 85 | 0,35×95 + 0,25×90 + 0,20×95 + 0,20×85 | **91,75** |
| SAT-001 | 80 | 70 | 65 | 75 | 0,35×80 + 0,25×70 + 0,20×65 + 0,20×75 | **73,50** |
| RADAR-001 | 60 | 55 | 40 | 50 | 0,35×60 + 0,25×55 + 0,20×40 + 0,20×50 | **52,75** |

Interpretação: CFTV-001 fica Normal; SAT-001 fica em Atenção; RADAR-001 também fica em Atenção, próximo da faixa Crítica. A criticidade operacional e eventos específicos ainda podem elevar a prioridade, mesmo quando o ISA não é o menor.

Exemplo de registro simulado: CFTV-001, rodovia fictícia A, km 12, sentido norte, status Normal, criticidade 3, ISA 91,75. Um registro de inspeção pode conter o código do ativo, data, descrição, responsável e resultado. O cadastro atual é atualizado sem apagar o histórico anterior.

### 3.5 Estruturas de dados, consulta e processamento

Na primeira versão, podemos guardar os registros em listas de dicionários Python ou em tabelas SQLite. As listas facilitam os primeiros testes, enquanto o SQLite permite salvar os dados e consultá-los posteriormente. Um identificador (`asset_id`) permite localizar e atualizar ativos.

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
| 2 | ISA menor que 50 | Crítico; inspeção prioritária |
| 3 | ISA maior ou igual a 50 e menor que 80 | Atenção; analisar alarmes/tendência e programar inspeção |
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

Para organizar a fila de inspeção, propomos calcular o **Score de Prioridade (SP)**. Equipamentos indisponíveis ou com alarmes de alto risco precisam de avaliação especial. Para os demais casos, utilizamos a fórmula:

`SP = (100 − ISA) × 0,60 + (Criticidade / 5 × 100) × 0,40`

Com criticidade de 1 a 5, o SP varia de 8 a 100. Quanto maior o resultado, maior a prioridade de avaliação. É uma regra de triagem proposta, não substitui análise de risco nem protocolos de segurança.

| SP | Prioridade sugerida | Ação |
|---:|---|---|
| 80–100 | P1 — Urgente | encaminhar para avaliação imediata do operador/ manutenção conforme protocolo |
| 60 a menos de 80 | P2 — Alta | programar atendimento prioritário |
| 40 a menos de 60 | P3 — Média | programar inspeção e acompanhar evolução |
| 0 a menos de 40 | P4 — Rotina | monitoramento e manutenção programada |

A degradação recebeu peso de 60% para dar maior importância à condição observada; a criticidade recebeu 40% para considerar o impacto operacional. O termo 100 − ISA representa degradação estimada, não uma probabilidade estatística de falha. Como regra proposta para revisão da equipe, indisponibilidade ou risco imediato exige avaliação humana imediata; verificação vencida ou alarme relevante exige revisão da prioridade antes de liberar o atendimento de rotina.

### 4.4 Exemplos de regras aplicadas

| Ativo | ISA | Criticidade | SP | Condição | Recomendação simulada |
|---|---:|---:|---:|---|---|
| CFTV-001 | 91,75 | 3 | 28,95 | Normal | monitorar; manter plano preventivo |
| SAT-001 | 73,50 | 4 | 47,90 | Atenção | analisar perda de dados; programar inspeção |
| RADAR-001 | 52,75 | 5 | 68,35 | Atenção | atenção elevada; verificar desempenho e condição de calibração |

Nesse exemplo, o radar tem prioridade P2 (alta), o SAT tem P3 (média) e o CFTV tem P4 (rotina). Assim, o radar deve ser avaliado primeiro. Alarmes de alto risco e indisponibilidade podem sobrepor-se ao SP e exigir escalonamento.

### 4.5 Fluxograma de decisão

![Fluxograma de decisão CMA](fluxo_decisao_cma.png)

## 5. Arquitetura proposta do CMA

A arquitetura mostra como os dados passam da coleta até a apresentação dos resultados no painel. Nesta Sprint, apresentamos apenas a proposta de funcionamento, sem integração com equipamentos reais.

![Arquitetura CMA](arquitetura_cma.jpeg)

**Fluxo:** equipamentos e fontes → ingestão/validação → cadastro e histórico → cálculo dos indicadores → regras de diagnóstico e prioridade → dashboard e registro de recomendações. Eventos de manutenção retornam ao histórico para rastreabilidade.

Para tornar a decisão rastreável, cada recomendação deverá registrar o código do ativo, data e hora, valores usados no cálculo, regra aplicada, prioridade e ação sugerida. A decisão do operador e o resultado da manutenção serão registrados no histórico.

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

Na primeira versão, podemos utilizar lógica de programação, funções, cálculos e estruturas condicionais para calcular o ISA, classificar os equipamentos e organizar a ordem de atendimento. Dessa forma, o operador consegue entender por que um equipamento recebeu determinada prioridade.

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
| Streamlit | dashboard web rápido para protótipo |
| Plotly | gráficos interativos |
| Git/GitHub | versionamento e colaboração |
| pytest | testes das funções e regras|

Python permite aproveitar os conteúdos de lógica e funções; SQLite foi escolhido como proposta por permitir armazenamento local sem servidor separado; Streamlit facilita a criação de um painel inicial.

As tecnologias são propostas para a Sprint 2 e ainda podem ser ajustadas conforme os requisitos e o que acharmos melhor.

## 9. Limitações e próximos passos

- Os valores e exemplos desta Sprint são simulados.
- Os pesos e faixas do ISA e Score de Prioridade são hipóteses iniciais e precisam de validação por especialistas e dados reais.
- Sensores, telemetria e interfaces variam entre fornecedores; os campos propostos podem exigir adaptações.
- O CMA deve apoiar, e não substituir, operadores e técnicos responsáveis.
- Próxima evolução: obter dados de teste, revisar critérios, criar um protótipo e validar cenários.

## 10. Conclusão

Nesta primeira Sprint, apresentamos uma proposta para acompanhar a condição dos equipamentos rodoviários e ajudar na organização das atividades de manutenção. O ISA permite comparar a condição dos ativos, enquanto o Score de Prioridade também considera sua importância para a operação.

O projeto relaciona conteúdos de lógica de programação, estruturas de dados e matemática com um problema real. Na próxima Sprint, a proposta é desenvolver um protótipo em Python com dados simulados para testar os cálculos, as classificações e a apresentação dos resultados no painel.

## 11. Uso de Inteligência Artificial na elaboração

A elaboração inicial e a revisão da documentação tiveram apoio de ferramentas de IA. As escolhas técnicas, interpretações e referências foram selecionadas pelos integrantes antes da entrega desta primeira sprint.

## 12. Referências

- FIAP. *Enterprise Challenge — Sprint 1 — Motiva, Fase 4: Energia para sobreviver.* Enunciado disponibilizado na FIAP ON.

As referências externas abaixo foram preservadas do documento original; os links e as datas de acesso precisam ser confirmados pela equipe.

1. **Federal Highway Administration (FHWA).** *Traffic Monitoring Guide (2022) — Traffic Data Collection.* Disponível em: https://www.fhwa.dot.gov/policyinformation/tmguide/tmg_2022/traffic-data-collection.cfm. Acesso em: 26 nov. 2026. — Tecnologias, requisitos ambientais, qualidade, validação e calibração de equipamentos de monitoramento de tráfego.
2. **FHWA.** *Traffic Detector Handbook — Chapter 6: Sensor Maintenance.* https://www.fhwa.dot.gov/publications/research/operations/its/06139/chapt6.cfm. Acesso em: 26 nov. 2026. — Importância da manutenção e fatores de degradação de sensores.
3. **FHWA.** *Traffic Detector Handbook — Video Surveillance on Freeways and Arterials.* https://www.fhwa.dot.gov/publications/research/operations/ITS/06108/02a.cfm. Acesso em: 26 nov. 2026. — Aplicações de CFTV na gestão e verificação de incidentes.
4. **PIARC — World Road Association.** *Vehicle Detection.* https://rno-its.piarc.org/en/network-monitoring-its-network-monitoring-vehicles-roadways/vehicle-detection. Acesso em: 26 nov. 2026. — Tecnologias de detecção e usos de câmeras e sensores.
5. **Institute of Highway Engineers (IHE).** *Guidance Note: Traffic Control and Information Systems.* https://www.theihe.org/wp-content/uploads/2020/03/5-IHE-Traffic-Control-Info-Systems.pdf. Acesso em: 26 nov. 2026. — Gestão de falhas, registros, inspeções e monitoramento remoto.
6. **ARC-IT.** *TMC Roadway Equipment Monitoring.* https://arc-it.org/html/functionalobjects/funobj389.html. Acesso em: 26 nov. 2026. — Monitoramento de condição, detecção de falhas e integração com centro de manutenção.