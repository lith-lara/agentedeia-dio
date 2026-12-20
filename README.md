# agentedeia-dio
# CyberSentinel — Analista SOC Virtual Especializado em Cibersegurança

## 1. Apresentação do Projeto

O CyberSentinel é um projeto que apresenta a proposta conceitual e a implementação funcional de um agente inteligente especializado em cibersegurança, desenvolvido para atuar como um Analista Virtual de Centro de Operações de Segurança (SOC — *Security Operations Center*).

O agente é capaz de receber registros de segurança (*logs*) de servidores, alertas de firewalls e sistemas de detecção de intrusão (IDS), além de relatórios de vulnerabilidades. A partir dessas informações, realiza análises voltadas à identificação e à mitigação de incidentes, relacionando possíveis ameaças às técnicas documentadas na matriz MITRE ATT&CK e apresentando recomendações de resposta para administradores de infraestrutura.

## 2. Sumário

1. Definição do problema real
2. Funcionamento do agente
3. Arquitetura PEAS do agente inteligente
4. Entradas, processamento e saídas
5. Fluxograma de funcionamento
6. Engenharia de prompt e estruturação da persona SOC
7. Interface personalizada (Dashboard SOC)
8. Instruções para execução local

## 3. Definição do Problema Real

O cenário contemporâneo de ameaças digitais apresenta desafios crescentes para organizações de diferentes portes. Somente em 2024, o Brasil registrou mais de 100 bilhões de experimentos de ataques cibernéticos. Paralelamente, estima-se um déficit global de aproximadamente 3,5 milhões de profissionais especializados em cibersegurança.

Nesse contexto, pequenas e médias empresas (PMEs) enfrentam um desafio importante:

- **Limitação de recursos financeiros:** muitas organizações não possuem orçamento suficiente para contratar profissionais especializados ou manter uma equipe própria de segurança da informação.
- **Complexidade das ferramentas de segurança:** soluções tradicionais geram alertas e registros técnicos que podem ser difíceis de interpretar por profissionais de TI sem especialização em cibersegurança.
- **Dificuldade de resposta:** a ausência de conhecimento técnico específico pode atrasar a identificação, a avaliação e a mitigação de incidentes.

O CyberSentinel foi desenvolvido como uma proposta de solução para esse cenário. Sua função é atuar como um sistema de triagem de incidentes de primeiro nível, traduzindo registros técnicos em relatórios estruturados, com classificação de ameaças e recomendações de ações de resposta.

## 4. Como o Agente Funciona

O CyberSentinel é fundamentado no conceito de agente inteligente baseado em objetivos e regras de decisão. Seu funcionamento ocorre por meio de um ciclo de percepção do ambiente, processamento das informações e geração de respostas.

### 4.1. Percepção (Sensores)

O agente recebe os dados fornecidos pelo usuário, incluindo registros brutos de eventos de segurança e informações sobre o contexto operacional, como a criticidade do ativo e o setor da rede afetado.

### 4.2. Deliberação e processamento

Ao receber uma entrada, o backend organiza as informações e prepara o contexto para o modelo de linguagem, utilizando uma estrutura de mensagens compatível com o formato ChatML.

O modelo processa os dados com base nas instruções sistêmicas e na configuração da persona SOC, buscando identificar padrões relacionados a possíveis incidentes de segurança.

### 4.3. Ação (Atuadores)

Após o processamento, o agente gera um relatório estruturado em Markdown, contendo a classificação da ameaça, o mapeamento MITRE ATT&CK, a análise de impacto e as recomendações de mitigação.

A resposta é transmitida ao frontend por meio de *streaming*, permitindo que as informações sejam apresentadas progressivamente no dashboard.

### 4.4. Resiliência e concorrência

Para evitar problemas de consumo excessivo de memória e conflitos decorrentes de execuções simultâneas, o backend utiliza um mecanismo de bloqueio denominado `llm_lock`.

Essa estratégia é necessária porque a biblioteca `llama.cpp` não permite, na configuração utilizada pelo projeto, a execução concorrente de inferências sobre a mesma instância do modelo. Assim, as requisições são organizadas em uma fila, garantindo que o processamento ocorra de maneira controlada.


### 6.3. Saídas (Atuadores)

As respostas geradas pelo modelo seguem uma estrutura padronizada, organizada em quatro componentes principais:

**1. Classificação da ameaça**

Identificação do possível tipo de incidente, como *Brute Force*, *SQL Injection* ou *Privilege Escalation*, acompanhada de uma classificação de severidade: Crítica, Alta, Média, Baixa ou Informativa.

**2. Mapeamento MITRE ATT&CK**

Relacionamento do evento analisado com uma tática e uma técnica documentadas na matriz MITRE ATT&CK. Como exemplo:

- Tática: Credential Access (TA0006).
- Técnica: Brute Force (T1110).

**3. Análise de impacto (Tríade CIA)**

Avaliação dos possíveis efeitos do incidente sobre:

- Confidencialidade: exposição ou acesso não autorizado a informações.
- Integridade: alteração ou comprometimento da confiabilidade dos dados.
- Disponibilidade: comprometimento do acesso aos sistemas e serviços.

**4. Plano de resposta a incidentes**

Apresentação de recomendações organizadas em três etapas:

- **Contenção:** medidas para limitar a propagação ou os efeitos do incidente.
- **Erradicação:** ações destinadas à remoção da causa ou dos elementos comprometidos.
- **Recuperação:** procedimentos para restabelecer os sistemas e serviços afetados.

As recomendações devem ser avaliadas pelo responsável técnico antes de sua execução.

## 7. Fluxograma de Funcionamento

O fluxo de funcionamento apresenta a arquitetura geral do sistema, desde o envio dos registros pelo usuário até a apresentação da análise no dashboard. Também contempla o mecanismo de sincronização de requisições implementado no servidor FastAPI.

### 7.1. Detalhamento do fluxo

**1. Entrada:** o usuário envia o registro de segurança e as informações de contexto operacional pela interface frontend.

**2. Seleção do modo de análise:** quando o modo comparativo está ativado, o frontend envia duas requisições HTTP utilizando `Promise.all`:

- `/analyze?model=sem_prompt`
- `/analyze?model=com_prompt`

**3. Backend e gerenciamento da fila:** as requisições são recebidas pelo backend FastAPI, que direciona cada solicitação para a rota correspondente.

**4. Controle de concorrência:** como a biblioteca `llama-cpp-python` não permite inferências simultâneas na mesma instância do modelo, o mecanismo global `llm_lock` controla o acesso ao processamento. A primeira requisição obtém o bloqueio e executa a inferência, enquanto a segunda aguarda sua liberação.

**5. Inferência local:** o modelo carregado na memória RAM processa as informações e gera a resposta progressivamente, token por token.

**6. Streaming e organização da resposta:** o frontend recebe o fluxo de texto e realiza a separação das informações destinadas às diferentes áreas da interface, organizando o conteúdo para apresentação no dashboard.

## 8. Engenharia de Prompt e Estruturação da Persona SOC

Em vez de depender exclusivamente de um processo de ajuste fino (*fine-tuning*), que pode exigir recursos computacionais adicionais, o CyberSentinel utiliza uma abordagem baseada em Engenharia de Prompt (*Prompt Engineering*).

Essa estratégia permite orientar o comportamento do modelo de linguagem por meio de instruções sistêmicas, sem a necessidade de modificar diretamente seus parâmetros.

### 8.1. Filosofia de design do prompt

O `SYSTEM_PROMPT`, definido no arquivo `app.py` e disponibilizado para visualização por meio do arquivo `prompt_sistemico.cfg`, estabelece as diretrizes de comportamento do agente.

Entre suas principais funções estão:

**Orientação da análise:** direcionar o modelo para examinar os registros de segurança de maneira organizada, considerando os elementos relevantes para a triagem do incidente.

**Padronização das respostas:** estabelecer uma estrutura fixa para a apresentação dos resultados em Markdown, contemplando classificação da ameaça, mapeamento MITRE ATT&CK, análise de impacto pela Tríade CIA e plano de mitigação.

### 8.2. Justificativa para a comparação entre abordagens

O projeto permite comparar duas configurações de execução:

- **Sem Prompt:** o modelo-base recebe os registros de segurança sem as instruções específicas de comportamento do CyberSentinel.
- **Com Prompt:** o mesmo modelo recebe as instruções sistêmicas que definem sua atuação como analista SOC virtual.

Essa comparação permite observar a influência da Engenharia de Prompt na organização, na consistência e na adequação técnica das respostas produzidas pelo modelo.

Entre os benefícios esperados dessa abordagem estão:

- Maior padronização das respostas geradas.
- Melhor adequação do modelo às tarefas de triagem de incidentes.
- Redução da necessidade de manter múltiplas cópias de modelos em disco e na memória RAM.
- Menor consumo de recursos computacionais em comparação com determinadas arquiteturas que utilizam modelos duplicados.

## utilização de Modelos GGUF Personalizados

O CyberSentinel também permite experimentar outros modelos de linguagem e arquiteturas quantizadas no formato GGUF.

Para utilizar um modelo personalizado:

1. Interrompa a execução do backend, pressionando `Ctrl + C` no terminal em que o servidor Uvicorn está em funcionamento.
2. Coloque o arquivo GGUF desejado na pasta `backend/models/`.
3. Renomeie o arquivo para `qwen_nativo.gguf` ou ajuste os caminhos correspondentes no arquivo `app.py`, conforme a configuração utilizada.
4. Reinicie o servidor.
