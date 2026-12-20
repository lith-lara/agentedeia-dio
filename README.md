# agentedeia-dio


##  Apresentação do Projeto

é um projeto que apresenta a proposta conceitual e a implementação funcional de um agente inteligente especializado em cibersegurança, desenvolvido para atuar como um Analista Virtual de Centro de Operações de Segurança (SOC — *Security Operations Center*).

O agente é capaz de receber registros de segurança (*logs*) de servidores, alertas de firewalls e sistemas de detecção de intrusão (IDS), além de relatórios de vulnerabilidades. A partir dessas informações, realiza análises voltadas à identificação e à mitigação de incidentes, relacionando possíveis ameaças às técnicas documentadas na matriz MITRE ATT&CK e apresentando recomendações de resposta para administradores de infraestrutura.


##  Definição do Problema Real

O cenário contemporâneo de ameaças digitais apresenta desafios crescentes para organizações de diferentes portes. Somente em 2024, o Brasil registrou mais de 100 bilhões de experimentos de ataques cibernéticos. Paralelamente, estima-se um déficit global de aproximadamente 3,5 milhões de profissionais especializados em cibersegurança.

O foi desenvolvido como uma proposta de solução para esse cenário. Sua função é atuar como um sistema de triagem de incidentes de primeiro nível, traduzindo registros técnicos em relatórios estruturados, com classificação de ameaças e recomendações de ações de resposta.

##  Como o Agente Funciona
 É fundamentado no conceito de agente inteligente baseado em objetivos e regras de decisão. Seu funcionamento ocorre por meio de um ciclo de percepção do ambiente, processamento das informações e geração de respostas.

###. Percepção (Sensores)

O agente recebe os dados fornecidos pelo usuário, incluindo registros brutos de eventos de segurança e informações sobre o contexto operacional, como a criticidade do ativo e o setor da rede afetado.

###  Deliberação e processamento

Ao receber uma entrada, o backend organiza as informações e prepara o contexto para o modelo de linguagem, utilizando uma estrutura de mensagens compatível com o formato ChatML.

O modelo processa os dados com base nas instruções sistêmicas e na configuração da persona SOC, buscando identificar padrões relacionados a possíveis incidentes de segurança.

### Ação (Atuadores)

Após o processamento, o agente gera um relatório estruturado em Markdown, contendo a classificação da ameaça, o mapeamento MITRE ATT&CK, a análise de impacto e as recomendações de mitigação.

A resposta é transmitida ao frontend por meio de *streaming*, permitindo que as informações sejam apresentadas progressivamente no dashboard.

###Resiliência e concorrência

Para evitar problemas de consumo excessivo de memória e conflitos decorrentes de execuções simultâneas, o backend utiliza um mecanismo de bloqueio denominado `llm_lock`.

Essa estratégia é necessária porque a biblioteca `llama.cpp` não permite, na configuração utilizada pelo projeto, a execução concorrente de inferências sobre a mesma instância do modelo. Assim, as requisições são organizadas em uma fila, garantindo que o processamento ocorra de maneira controlada.


###  Saídas (Atuadores)

As respostas geradas pelo modelo seguem uma estrutura padronizada, organizada em quatro componentes principais:

** Classificação da ameaça**

Identificação do possível tipo de incidente, como *Brute Force*, *SQL Injection* ou *Privilege Escalation*, acompanhada de uma classificação de severidade: Crítica, Alta, Média, Baixa ou Informativa.

*. Mapeamento MITRE ATT&CK**

Relacionamento do evento analisado com uma tática e uma técnica documentadas na matriz MITRE ATT&CK. Como exemplo:

- Tática: Credential Access (TA0006).
- Técnica: Brute Force (T1110).

** Análise de impacto (Tríade CIA)**

Avaliação dos possíveis efeitos do incidente sobre:

- Confidencialidade: exposição ou acesso não autorizado a informações.
- Integridade: alteração ou comprometimento da confiabilidade dos dados.
- Disponibilidade: comprometimento do acesso aos sistemas e serviços.
 **

** Backend e gerenciamento da fila:** as requisições são recebidas pelo backend FastAPI, que direciona cada solicitação para a rota correspondente.

** Controle de concorrência:** como a biblioteca `llama-cpp-python` não permite inferências simultâneas na mesma instância do modelo, o mecanismo global `llm_lock` controla o acesso ao processamento. A primeira requisição obtém o bloqueio e executa a inferência, enquanto a segunda aguarda sua liberação.

** Inferência local:** o modelo carregado na memória RAM processa as informações e gera a resposta progressivamente, token por token.

** Streaming e organização da resposta:** o frontend recebe o fluxo de texto e realiza a separação das informações destinadas às diferentes áreas da interface, organizando o conteúdo para apresentação no dashboard.

##  Engenharia de Prompt e Estruturação da Persona SOC

Em vez de depender exclusivamente de um processo de ajuste fino (*fine-tuning*), que pode exigir recursos computacionais adicionais, o  utiliza uma abordagem baseada em Engenharia de Prompt (*Prompt Engineering*).

Essa estratégia permite orientar o comportamento do modelo de linguagem por meio de instruções sistêmicas, sem a necessidade de modificar diretamente seus parâmetros.

###  Filosofia de design do prompt

O `SYSTEM_PROMPT`, definido no arquivo `app.py` e disponibilizado para visualização por meio do arquivo `prompt_sistemico.cfg`, estabelece as diretrizes de comportamento do agente.

Entre suas principais funções estão:

**Orientação da análise:** direcionar o modelo para examinar os registros de segurança de maneira organizada, considerando os elementos relevantes para a triagem do incidente.

**Padronização das respostas:** estabelecer uma estrutura fixa para a apresentação dos resultados em Markdown, contemplando classificação da ameaça, mapeamento MITRE ATT&CK, análise de impacto pela Tríade CIA e plano de mitigação.

### . Justificativa para a comparação entre abordagens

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

O também permite experimentar outros modelos de linguagem e arquiteturas quantizadas no formato GGUF.

Para utilizar um modelo personalizado:

1. Interrompa a execução do backend, pressionando `Ctrl + C` no terminal em que o servidor Uvicorn está em funcionamento.
2. Coloque o arquivo GGUF desejado na pasta `backend/models/`.
3. Renomeie o arquivo para `qwen_nativo.gguf` ou ajuste os caminhos correspondentes no arquivo `app.py`, conforme a configuração utilizada.
4. Reinicie o servidor.
