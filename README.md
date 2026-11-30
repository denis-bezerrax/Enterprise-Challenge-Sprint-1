<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Enterprise Challenge 2026 — Motiva | Sprint 1</title>
</head>
<body>
<h1>Enterprise Challenge 2026 — Motiva | Sprint 1</h1>
<h2>Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)</h2>
<blockquote>
<p><strong>Proposta:</strong> transformar dados de operação, alarmes e histórico de manutenção em indicadores de condição e recomendações de atendimento orientadas por risco.</p>
</blockquote>
<h2>Equipe</h2>
<table>
  <tr>
    <td align="center">
      <a href="https://github.com/anapaula363">
        <img src="https://avatars.githubusercontent.com/u/265589133?v=4" width="115"><br>
        <sub>Ana Silva</sub>
      </a>
      <br>RM574458
    </td>
    <td align="center">
      <a href="https://github.com/denis-bezerrax">
        <img src="https://avatars.githubusercontent.com/u/314802520?s=400&u=6073ed5be1b524436244bea5f53a388d07afee94&v=4" width="115"><br>
        <sub>Denis Bezerra</sub>
      </a>
      <br>RM575175
    </td>
  </tr>
</table>
<h2>1. Contexto e problema</h2>
<p>Rodovias dependem de equipamentos tecnológicos para monitoramento, coleta de dados, comunicação com usuários e apoio à operação. Câmeras (CFTV), sistemas analisadores de tráfego (SAT) e radares fixos (“pardais”) precisam permanecer operacionais e fornecer informações confiáveis.</p>
<p>Dados de ativos podem estar dispersos em sistemas, planilhas, alarmes e registros de manutenção. Essa dispersão dificulta perceber degradação, comparar equipamentos e decidir qual atendimento deve ocorrer primeiro. Um volume elevado de alarmes, isoladamente, não significa necessariamente o maior risco; também é importante considerar a condição do equipamento, a consequência de sua indisponibilidade e a localização/ função operacional.</p>
<p>O CMA é proposto como uma camada central de consolidação e análise. Na Sprint 1, a solução é conceitual: os dados e exemplos são simulados, as métricas são propostas pela equipe e não representam telemetria real da Motiva.</p>
<h3>Objetivo</h3>
<p>Propor um centro de monitoramento que:</p>
<ul>
<li>consolide cadastro, condição, alarmes e histórico dos ativos;</li>
<li>identifique sinais de degradação e inconsistências;</li>
<li>calcule um Índice de Saúde do Ativo (ISA) de 0 a 100;</li>
<li>classifique a condição e combine-a com criticidade operacional;</li>
<li>gere recomendações rastreáveis para monitorar, inspecionar ou priorizar manutenção;</li>
<li>apresente informações em um painel para apoiar a tomada de decisão.</li>
</ul>
<h2>2. Frente 1 — Contexto e problema (Opção A: análise de equipamentos)</h2>
<p>A equipe selecionou <strong>SAT, CFTV e Pardais (radar fixo)</strong>. Os dados abaixo são exemplos de variáveis que poderiam ser coletadas; a disponibilidade depende do fabricante, da integração e da infraestrutura instalada.</p>
<h3>2.1 Sistema Analisador de Tráfego (SAT)</h3>
<p><strong>Função:</strong> coletar e/ou consolidar dados de tráfego, como volume, velocidade, ocupação e, conforme os sensores e configuração, classificação de veículos. Esses dados ajudam a entender as condições de circulação e apoiar decisões operacionais.</p>
<p><strong>Falhas ou degradações possíveis:</strong> sensor sem comunicação; perda de dados; leituras inconsistentes; sensor descalibrado; falha de energia ou comunicação; danos físicos ou ambientais.</p>
<p><strong>Dados para monitoramento:</strong></p>
<ul>
<li>disponibilidade e última comunicação;</li>
<li>percentual de amostras ausentes;</li>
<li>volume e velocidade medidos por intervalo;</li>
<li>consistência dos dados e divergência em relação a histórico/valores esperados;</li>
<li>alarmes, falhas e intervenções;</li>
<li>energia, comunicação e, quando aplicável, estado do sensor.</li>
</ul>
<p><strong>Impacto de indisponibilidade:</strong> lacunas ou dados incorretos podem prejudicar a avaliação do tráfego, a identificação de padrões e decisões operacionais baseadas em dados.</p>
<h3>2.2 CFTV (Circuito Fechado de Televisão)</h3>
<p><strong>Função:</strong> permitir observação visual de trechos rodoviários, verificação de incidentes, congestionamentos e condições da via, além de apoiar operadores na avaliação de ocorrências.</p>
<p><strong>Falhas ou degradações possíveis:</strong> perda de vídeo; imagem escura, borrada ou obstruída; falha de conexão; perda de controle de pan/tilt/zoom (quando disponível); falha de alimentação; lente suja ou equipamento danificado.</p>
<p><strong>Dados para monitoramento:</strong></p>
<ul>
<li>disponibilidade do fluxo de vídeo e última comunicação;</li>
<li>qualidade de imagem (métrica automatizada ou inspeção registrada);</li>
<li>falhas de conexão e duração das interrupções;</li>
<li>estado dos comandos de movimentação (quando PTZ);</li>
<li>alarmes, inspeções, limpeza e manutenção;</li>
<li>tempo acumulado indisponível.</li>
</ul>
<p><strong>Impacto de indisponibilidade:</strong> reduz a capacidade de confirmar visualmente incidentes e acompanhar condições da rodovia, podendo atrasar a avaliação e resposta operacional.</p>
<h3>2.3 Pardais (radar fixo)</h3>
<p><strong>Função:</strong> equipamento de fiscalização/medição de velocidade. Dependendo do sistema instalado, pode registrar velocidade, data/hora, faixa e dados associados à medição, sujeitos à configuração e às regras aplicáveis.</p>
<p><strong>Falhas ou degradações possíveis:</strong> perda de comunicação ou alimentação; falha do sensor; desalinhamento; degradação de precisão; falha de processamento ou armazenamento; necessidade de verificação/calibração.</p>
<p><strong>Dados para monitoramento:</strong></p>
<ul>
<li>disponibilidade e última comunicação;</li>
<li>estado de alimentação e comunicação;</li>
<li>quantidade de registros por período (com análise de contexto, sem usar volume isoladamente como prova de falha);</li>
<li>eventos de erro, autodiagnóstico e alertas;</li>
<li>datas e resultados de verificações/calibrações;</li>
<li>histórico de manutenção e tempo de indisponibilidade.</li>
</ul>
<p><strong>Impacto de indisponibilidade:</strong> pode comprometer a continuidade da fiscalização e a disponibilidade de dados de velocidade, além de exigir verificação técnica para assegurar a confiabilidade das medições.</p>
<h3>2.4 Comparação dos ativos</h3>
<table>
<thead>
<tr>
  <th>Ativo</th>
  <th>Principal informação/serviço</th>
  <th>Indicadores úteis</th>
  <th>Consequência de falha</th>
</tr>
</thead>
<tbody>
<tr>
  <td>SAT</td>
  <td>Dados agregados/medidos de tráfego</td>
  <td>disponibilidade, amostras ausentes, consistência, comunicação</td>
  <td>perda ou baixa confiabilidade de dados de tráfego</td>
</tr>
<tr>
  <td>CFTV</td>
  <td>Imagens para observação e verificação</td>
  <td>vídeo disponível, qualidade, interrupções, conectividade</td>
  <td>menor capacidade de verificação visual e acompanhamento</td>
</tr>
<tr>
  <td>Radar fixo</td>
  <td>Medição de velocidade</td>
  <td>disponibilidade, erros, comunicação, verificações/calibrações em dia</td>
  <td>interrupção ou possível comprometimento da confiabilidade da medição</td>
</tr>
</tbody>
</table>
<h3>2.5 Manutenção corretiva, preventiva e preditiva</h3>
<ul>
<li><strong>Corretiva:</strong> realizada após a identificação de falha, para restaurar o funcionamento. Pode resultar em maior indisponibilidade quando o problema só é percebido após a interrupção.</li>
<li><strong>Preventiva:</strong> realizada em intervalos definidos, por calendário, horas de uso ou orientação técnica, para reduzir a probabilidade de falha.</li>
<li><strong>Preditiva:</strong> usa dados de condição, histórico e tendências para estimar degradação e apoiar a intervenção antes da falha, quando há evidência suficiente.</li>
</ul>
<p>O acompanhamento contínuo pode ajudar a detectar interrupções, acompanhar deterioração, reduzir surpresas e direcionar inspeções. Não elimina a necessidade de inspeção presencial, calibração, procedimentos de segurança ou orientação do fabricante.</p>
<h2>3. Frente 2 — Base técnica e organização dos dados (Opção C: modelagem de indicadores)</h2>
<h3>3.1 Cadastro e histórico propostos</h3>
<p>Cada ativo deverá possuir um identificador único e atributos que permitam localizá-lo, entender sua função e avaliar seu histórico.</p>
<table>
<thead>
<tr>
  <th>Campo</th>
  <th>Descrição / exemplo</th>
</tr>
</thead>
<tbody>
<tr>
  <td><code>asset_id</code></td>
  <td>Identificador único, ex.: <code>CFTV-001</code></td>
</tr>
<tr>
  <td><code>tipo</code></td>
  <td>SAT, CFTV ou RADAR</td>
</tr>
<tr>
  <td><code>rodovia</code> / <code>km</code> / <code>sentido</code></td>
  <td>localização operacional</td>
</tr>
<tr>
  <td><code>latitude</code> / <code>longitude</code></td>
  <td>coordenadas, quando disponíveis</td>
</tr>
<tr>
  <td><code>fabricante</code> / <code>modelo</code></td>
  <td>dados técnicos de inventário, se conhecidos</td>
</tr>
<tr>
  <td><code>data_instalacao</code></td>
  <td>data de instalação, se disponível</td>
</tr>
<tr>
  <td><code>status_operacional</code></td>
  <td>Normal, Atenção, Crítico ou Indisponível</td>
</tr>
<tr>
  <td><code>criticidade</code></td>
  <td>escala de 1 a 5 definida com critérios operacionais</td>
</tr>
<tr>
  <td><code>ultima_comunicacao</code></td>
  <td>timestamp da última comunicação</td>
</tr>
<tr>
  <td><code>horas_operacao</code></td>
  <td>tempo de funcionamento acumulado, se disponível</td>
</tr>
<tr>
  <td><code>alarmes</code></td>
  <td>eventos, códigos, datas, severidade e duração</td>
</tr>
<tr>
  <td><code>inspecoes</code></td>
  <td>resultados e datas de inspeções</td>
</tr>
<tr>
  <td><code>manutencoes</code></td>
  <td>serviço, data, responsável/equipe e resultado</td>
</tr>
<tr>
  <td><code>isa</code></td>
  <td>índice de saúde calculado (0–100)</td>
</tr>
</tbody>
</table>
<h3>3.2 Índice de Saúde do Ativo (ISA)</h3>
<p>Propomos um índice de 0 a 100, em que <strong>100 representa condição estimada ótima</strong> e 0 representa condição muito degradada. É um indicador de apoio, não uma certificação de segurança nem uma probabilidade de falha.</p>
<p>Cada componente é convertido para uma nota de 0 a 100, sendo 100 a condição melhor. Os componentes propostos:</p>
<ul>
<li><strong>Disponibilidade (D):</strong> percentual de tempo em que o equipamento esteve disponível no período.</li>
<li><strong>Confiabilidade dos dados (Q):</strong> completude e consistência dos dados recebidos.</li>
<li><strong>Alarmes (A):</strong> penalização normalizada para alarmes relevantes, considerando severidade, repetição e duração.</li>
<li><strong>Manutenção/inspeção (M):</strong> nota baseada em inspeções, pendências e vencimento de verificações aplicáveis.</li>
</ul>
<p><strong>Fórmula inicial proposta:</strong></p>
<p><code>ISA = 0,35 × D + 0,25 × Q + 0,20 × A + 0,20 × M</code></p>
<p>Os pesos são uma proposta inicial de projeto, não pesos oficiais da Motiva. Devem ser calibrados com especialistas, dados históricos e validação em campo. O componente A é uma nota de saúde (100 = sem penalização relevante; 0 = penalização máxima), e não a contagem bruta de alarmes.</p>
<h3>3.3 Faixas do índice</h3>
<table>
<thead>
<tr>
  <th>ISA</th>
  <th>Condição</th>
  <th>Interpretação inicial</th>
</tr>
</thead>
<tbody>
<tr>
  <td>80–100</td>
  <td>Normal</td>
  <td>funcionamento e dados sem sinais relevantes de degradação</td>
</tr>
<tr>
  <td>50–79</td>
  <td>Atenção</td>
  <td>sinais de degradação ou pendências; avaliar/acompanhar</td>
</tr>
<tr>
  <td>0–49</td>
  <td>Crítico</td>
  <td>degradação relevante; inspeção e avaliação prioritária</td>
</tr>
</tbody>
</table>
<p><strong>Indisponível:</strong> estado operacional separado, aplicado quando o ativo não responde ou não fornece a função essencial. Não deve ser escondido por um índice médio.</p>
<h3>3.4 Exemplos simulados de cálculo</h3>
<p>Valores ilustrativos. Para cada ativo, as notas D, Q, A e M já estão normalizadas entre 0 e 100.</p>
<table>
<thead>
<tr>
  <th>Equipamento</th>
  <th>D</th>
  <th>Q</th>
  <th>A</th>
  <th>M</th>
  <th>Cálculo</th>
  <th>ISA</th>
</tr>
</thead>
<tbody>
<tr>
  <td>CFTV-001</td>
  <td>95</td>
  <td>90</td>
  <td>95</td>
  <td>85</td>
  <td>0,35×95 + 0,25×90 + 0,20×95 + 0,20×85</td>
  <td><strong>91,25</strong></td>
</tr>
<tr>
  <td>SAT-001</td>
  <td>80</td>
  <td>70</td>
  <td>65</td>
  <td>75</td>
  <td>0,35×80 + 0,25×70 + 0,20×65 + 0,20×75</td>
  <td><strong>73,00</strong></td>
</tr>
<tr>
  <td>RADAR-001</td>
  <td>60</td>
  <td>55</td>
  <td>40</td>
  <td>50</td>
  <td>0,35×60 + 0,25×55 + 0,20×40 + 0,20×50</td>
  <td><strong>52,25</strong></td>
</tr>
</tbody>
</table>
<p>Interpretação: CFTV-001 fica Normal; SAT-001 fica em Atenção; RADAR-001 também fica em Atenção, próximo da faixa Crítica. A criticidade operacional e eventos específicos ainda podem elevar a prioridade, mesmo quando o ISA não é o menor.</p>
<h3>3.5 Estruturas de dados, consulta e processamento</h3>
<p>Na implementação inicial, os registros podem ser armazenados em listas de dicionários Python ou em tabelas SQLite. A lista facilita prototipação; SQLite oferece persistência e consultas estruturadas. Um identificador (<code>asset_id</code>) permite localizar e atualizar ativos.</p>
<ul>
<li><strong>Busca:</strong> filtrar por tipo, localização, status, faixa de ISA ou criticidade.</li>
<li><strong>Ordenação:</strong> ordenar ativos pelo ISA crescente, criticidade decrescente ou tempo indisponível.</li>
<li><strong>Condicionais:</strong> aplicar limites para Normal, Atenção e Crítico.</li>
<li><strong>Repetição:</strong> percorrer ativos e calcular indicadores para todos os registros.</li>
<li><strong>Funções:</strong> separar cálculo de ISA, classificação, priorização e geração de recomendação para facilitar testes e manutenção.</li>
</ul>
<h2>4. Frente 3 — Arquitetura e inteligência de decisão (Opção A: regras de diagnóstico e priorização)</h2>
<h3>4.1 Critérios de diagnóstico</h3>
<p>A classificação inicial combina índice de saúde e condição operacional. Limites são provisórios e deverão ser validados.</p>
<table>
<thead>
<tr>
  <th>Regra</th>
  <th>Condição</th>
  <th>Classificação / ação inicial</th>
</tr>
</thead>
<tbody>
<tr>
  <td>1</td>
  <td>Sem comunicação ou função essencial indisponível</td>
  <td>Indisponível; abrir/confirmar ocorrência e avaliar atendimento</td>
</tr>
<tr>
  <td>2</td>
  <td>ISA ≤ 49</td>
  <td>Crítico; inspeção prioritária</td>
</tr>
<tr>
  <td>3</td>
  <td>ISA entre 50 e 79</td>
  <td>Atenção; analisar alarmes/tendência e programar inspeção</td>
</tr>
<tr>
  <td>4</td>
  <td>ISA ≥ 80</td>
  <td>Normal; continuar monitoramento</td>
</tr>
<tr>
  <td>5</td>
  <td>Alarme de severidade alta, risco operacional relevante ou verificação vencida</td>
  <td>elevar prioridade e exigir avaliação, mesmo que ISA esteja alto</td>
</tr>
</tbody>
</table>
<h3>4.2 Criticidade operacional</h3>
<p>A criticidade (1–5) representa o impacto potencial da indisponibilidade, definida pela equipe operacional. Proposta de interpretação:</p>
<table>
<thead>
<tr>
  <th>Nível</th>
  <th>Significado</th>
</tr>
</thead>
<tbody>
<tr>
  <td>1</td>
  <td>baixo impacto; redundância ou alternativa facilmente disponível</td>
</tr>
<tr>
  <td>2</td>
  <td>impacto limitado e localizado</td>
</tr>
<tr>
  <td>3</td>
  <td>impacto moderado para a operação</td>
</tr>
<tr>
  <td>4</td>
  <td>impacto alto; função importante para o trecho</td>
</tr>
<tr>
  <td>5</td>
  <td>impacto muito alto; função essencial ou ausência de alternativa adequada</td>
</tr>
</tbody>
</table>
<p>Criticidade deve ser definida considerando função do ativo, trecho, redundância, riscos e consequências — não apenas o tipo de equipamento.</p>
<h3>4.3 Priorização de atendimento</h3>
<p>Propõe-se calcular um <strong>Score de Prioridade (SP)</strong> para ordenar a fila de inspeção. Primeiro, tratar indisponibilidade e alarmes de alto risco como regras de exceção. Para os demais, utilizar:</p>
<p><code>SP = (100 − ISA) × 0,60 + (Criticidade / 5 × 100) × 0,40</code></p>
<p>O SP varia aproximadamente de 0 a 100; quanto maior, mais urgente a avaliação. É uma regra de triagem proposta, não substitui análise de risco nem protocolos de segurança.</p>
<table>
<thead>
<tr>
  <th>SP</th>
  <th>Prioridade sugerida</th>
  <th>Ação</th>
</tr>
</thead>
<tbody>
<tr>
  <td>80–100</td>
  <td>P1 — Urgente</td>
  <td>encaminhar para avaliação imediata do operador/ manutenção conforme protocolo</td>
</tr>
<tr>
  <td>60–79</td>
  <td>P2 — Alta</td>
  <td>programar atendimento prioritário</td>
</tr>
<tr>
  <td>40–59</td>
  <td>P3 — Média</td>
  <td>programar inspeção e acompanhar evolução</td>
</tr>
<tr>
  <td>0–39</td>
  <td>P4 — Rotina</td>
  <td>monitoramento e manutenção programada</td>
</tr>
</tbody>
</table>
<h3>4.4 Exemplos de regras aplicadas</h3>
<p>| Ativo | ISA | Criticidade | SP | Condição | Recomendação simulada |
|---|---:|---:|---:|---|---|
| CFTV-001 | 91,25 | 3 | 25,25 | Normal | monitorar; manter plano preventivo |
| SAT-001 | 73,00 | 4 | 43,20 | analisar perda de dados; programar inspeção |
| RADAR-001 | 52,25 | 5 | 59,85 | atenção elevada; verificar desempenho e condição de calibração |</p>
<p>Os exemplos demonstram como a fila pode ser ordenada. Alarmes de alto risco e indisponibilidade podem sobrepor-se ao SP e exigir escalonamento.</p>
<h2>5. Arquitetura proposta do CMA</h2>
<p>A arquitetura separa aquisição, armazenamento, análise, decisão e visualização. A Sprint 1 define a proposta; integração com equipamentos reais não está implementada.</p>
<p><img src="docs/arquitetura_cma.png" alt="Arquitetura CMA" /></p>
<p><strong>Fluxo:</strong> equipamentos e fontes → ingestão/validação → cadastro e histórico → cálculo dos indicadores → regras de diagnóstico e prioridade → dashboard e registro de recomendações. Eventos de manutenção retornam ao histórico para rastreabilidade.</p>
<h2>6. Painel operacional — funcionalidades e visualizações</h2>
<p>Proposta de dashboard:</p>
<ul>
<li><strong>Resumo:</strong> quantidade total de ativos, ativos normais, em atenção, críticos e indisponíveis.</li>
<li><strong>Ranking de prioridade:</strong> lista ordenada por SP, com ISA, criticidade, tipo, localização, alarmes e recomendação.</li>
<li><strong>Mapa:</strong> localização dos equipamentos com símbolos/cores por condição, se coordenadas estiverem disponíveis.</li>
<li><strong>Tendência do ISA:</strong> linha temporal por ativo para identificar degradação.</li>
<li><strong>Comparação:</strong> gráfico de barras com ISA por equipamento ou categoria.</li>
<li><strong>Histórico:</strong> timeline de alarmes, inspeções e manutenções.</li>
<li><strong>Filtros:</strong> rodovia, trecho, tipo de equipamento, status, criticidade e período.</li>
<li><strong>Detalhe do ativo:</strong> cadastro, indicadores, evidências, histórico e recomendação explicável.</li>
</ul>
<h2>7. Papel da análise computacional e da Inteligência Artificial</h2>
<p>Na primeira versão, algoritmos determinísticos e regras explicáveis são suficientes para calcular o ISA, classificar ativos, ordenar prioridades e detectar condições básicas (ex.: ausência de comunicação, dados faltantes ou aumento de alarmes). Isso facilita auditoria e entendimento pelos operadores.</p>
<p>Em etapas futuras, métodos estatísticos e IA podem ser explorados para:</p>
<ul>
<li>detectar padrões anormais em séries temporais;</li>
<li>identificar tendência de degradação;</li>
<li>estimar tempo até uma condição limite, se houver dados históricos adequados;</li>
<li>agrupar padrões de falha por tipo, local ou fabricante;</li>
<li>apoiar previsões e recomendações.</li>
</ul>
<p><strong>Limitação:</strong> não é correto afirmar que o sistema prevê falhas com precisão sem dados históricos de qualidade, treinamento, validação e avaliação de desempenho. A recomendação deve apresentar os sinais que a motivaram e manter o operador como responsável pela decisão.</p>
<h2>8. Plano para a Sprint 2</h2>
<h3>Objetivo</h3>
<p>Construir um protótipo demonstrável do CMA com dados simulados, cadastro de ativos, cálculo de ISA, classificação, priorização e dashboard.</p>
<h3>Sequência proposta</h3>
<ol>
<li>Definir esquema de dados e conjunto de ativos simulados para SAT, CFTV e RADAR.</li>
<li>Criar camada de persistência local (SQLite) e carga inicial de dados.</li>
<li>Implementar funções de normalização e cálculo do ISA.</li>
<li>Implementar classificação e Score de Prioridade com testes unitários.</li>
<li>Criar consultas e filtros por tipo, condição, localização e criticidade.</li>
<li>Construir dashboard com indicadores, ranking, gráficos e detalhes do ativo.</li>
<li>Testar cenários Normal, Atenção, Crítico e Indisponível.</li>
<li>Revisar documentação, limitações e demonstração.</li>
</ol>
<h3>Tecnologias candidatas</h3>
<table>
<thead>
<tr>
  <th>Tecnologia</th>
  <th>Uso proposto</th>
</tr>
</thead>
<tbody>
<tr>
  <td>Python</td>
  <td>lógica de processamento, indicadores e regras</td>
</tr>
<tr>
  <td>SQLite</td>
  <td>persistência local do protótipo</td>
</tr>
<tr>
  <td>Pandas</td>
  <td>análise e tratamento de dados (opcional)</td>
</tr>
<tr>
  <td>Streamlit</td>
  <td>dashboard web rápido para protótipo (alternativa: interface desktop)</td>
</tr>
<tr>
  <td>Plotly</td>
  <td>gráficos interativos (opcional)</td>
</tr>
<tr>
  <td>Git/GitHub</td>
  <td>versionamento e colaboração</td>
</tr>
<tr>
  <td>pytest</td>
  <td>testes das funções e regras (recomendado)</td>
</tr>
</tbody>
</table>
<p>As tecnologias são propostas para a Sprint 2 e ainda podem ser ajustadas conforme os requisitos e divisão de tarefas.</p>
<h2>9. Limitações e próximos passos</h2>
<ul>
<li>Os valores e exemplos desta Sprint são simulados.</li>
<li>Os pesos e faixas do ISA e Score de Prioridade são hipóteses iniciais e precisam de validação por especialistas e dados reais.</li>
<li>Sensores, telemetria e interfaces variam entre fornecedores; os campos propostos podem exigir adaptações.</li>
<li>O CMA deve apoiar, e não substituir, operadores e técnicos responsáveis.</li>
<li>Próxima evolução: obter dados de teste, revisar critérios com a equipe, prototipar e validar cenários.</li>
</ul>
<h2>10. Referências</h2>
<ol>
<li><strong>Federal Highway Administration (FHWA).</strong> <em>Traffic Monitoring Guide (2022) — Traffic Data Collection.</em> Disponível em: https://www.fhwa.dot.gov/policyinformation/tmguide/tmg_2022/traffic-data-collection.cfm. Acesso em: 26 nov. 2026. — Tecnologias, requisitos ambientais, qualidade, validação e calibração de equipamentos de monitoramento de tráfego.</li>
<li><strong>FHWA.</strong> <em>Traffic Detector Handbook — Chapter 6: Sensor Maintenance.</em> https://www.fhwa.dot.gov/publications/research/operations/its/06139/chapt6.cfm. Acesso em: 26 nov. 2026. — Importância da manutenção e fatores de degradação de sensores.</li>
<li><strong>FHWA.</strong> <em>Traffic Detector Handbook — Video Surveillance on Freeways and Arterials.</em> https://www.fhwa.dot.gov/publications/research/operations/ITS/06108/02a.cfm. Acesso em: 26 nov. 2026. — Aplicações de CFTV na gestão e verificação de incidentes.</li>
<li><strong>PIARC — World Road Association.</strong> <em>Vehicle Detection.</em> https://rno-its.piarc.org/en/network-monitoring-its-network-monitoring-vehicles-roadways/vehicle-detection. Acesso em: 26 nov. 2026. — Tecnologias de detecção e usos de câmeras e sensores.</li>
<li><strong>Institute of Highway Engineers (IHE).</strong> <em>Guidance Note: Traffic Control and Information Systems.</em> https://www.theihe.org/wp-content/uploads/2020/03/5-IHE-Traffic-Control-Info-Systems.pdf. Acesso em: 26 nov. 2026. — Gestão de falhas, registros, inspeções e monitoramento remoto.</li>
<li><strong>ARC-IT.</strong> <em>TMC Roadway Equipment Monitoring.</em> https://arc-it.org/html/functionalobjects/funobj389.html. Acesso em: 26 nov. 2026. — Monitoramento de condição, detecção de falhas e integração com centro de manutenção.</li>
</ol>
</body>
</html>
