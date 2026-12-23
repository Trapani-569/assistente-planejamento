# Meu plano, com meu assistente
## Estudo de caso: campanha de apresentações profissionais

**Versão:** 1.1  
**Data:** 22/12/2026  
**Formato:** estudo de caso para portfólio  
**Privacidade:** exemplo fictício e anonimizado. Este documento não contém links para o Planner original.

## 1. Apresentação

O assistente apoia a transformação de objetivos amplos em projetos e tarefas executáveis, considerando disponibilidade, dependências e obstáculos. Também auxilia a revisar o progresso e propor ajustes, preservando a decisão humana.

O problema abordado é a dispersão entre preparar materiais, contatar destinatários, realizar apresentações e acompanhar retornos. Uma lista de tarefas isolada não deixa claro qual resultado se pretende alcançar nem quais ações dependem de outras.

O sistema combina o ChatGPT, para estruturar e revisar o planejamento, e o Notion, para manter os registros. O usuário confere as propostas e autoriza as gravações.

### Objetivo demonstrativo

Realizar três apresentações profissionais até o fim de um mês de referência, com seis horas semanais disponíveis.

**Critério de conclusão:** cada apresentação precisa ter sido realizada e possuir o próximo passo registrado. Preparar material, selecionar contatos ou marcar uma data não equivale a concluir uma apresentação.

Não é necessário concluir esse objetivo para demonstrar o método. O caso fictício serve para explicar o funcionamento sem expor informações do planejamento real.

## 2. Ferramentas e recursos

| Recurso | Uso efetivo |
|---|---|
| ChatGPT | Análise de contexto, formulação de objetivos, decomposição, identificação de conflitos e revisão |
| Instruções do projeto | Regras de foco, disponibilidade, validação e aprovação humana |
| Plugin do Notion | Consulta, criação e atualização de registros; leitura posterior para conferir propriedades e relações |
| Notion | Bases relacionadas, status, datas, prioridades, progresso manual e conteúdo das páginas |
| Markdown | Documentação portátil do estudo de caso |
| Planilha externa | Controle operacional detalhado de visitas, sem duplicá-lo no Planner |

As cinco habilidades são instruções reutilizáveis documentadas neste estudo. Não foram instaladas como cinco skills independentes na plataforma. Os testes descritos adiante são demonstrativos, executados na conversa, e não testes automatizados ou independentes.

## 3. Estrutura do Planner

O Planner possui uma página principal e três bases. A arquitetura separa direção estratégica, iniciativas e execução.

### Metas 2027

| Propriedade | Tipo | Configuração |
|---|---|---|
| Nome | Title | Título da meta |
| Trimestre | Select | Q1, Q2, Q3, Q4 |
| Status | Status | Não iniciado, Em andamento, Concluído, Pausado |
| Progresso | Number | Formato porcentagem; atualização manual |

Os critérios de conclusão ficam no corpo da página da meta.

### Projetos

| Propriedade | Tipo | Configuração |
|---|---|---|
| Nome | Title | Título do projeto |
| Status | Status | Planejamento, Em andamento, Concluído, Pausado |
| Prazo | Date | Prazo do projeto |
| Meta relacionada | Relation | Relação com Metas 2027 |

Entregas, dependências, obstáculos e alternativas ficam no corpo do projeto.

### Tarefas

| Propriedade | Tipo | Configuração |
|---|---|---|
| Nome | Title | Ação executável |
| Status | Status | A fazer, Fazendo, Feito |
| Data | Date | Data, podendo conter horário inicial e final |
| Prioridade | Select | Alta, Média, Baixa |
| Projeto relacionado | Relation | Relação com Projetos |

### Relações e limites

- Cada projeto aponta para sua meta.
- Cada tarefa aponta para seu projeto.
- As relações são de mão única, sem propriedades recíprocas adicionais.
- Relações entre bases não representam dependências de execução.
- Dependências são descritas no corpo das páginas.
- Não há cálculo automático do progresso, rollups ou fórmulas.
- Não foram implementados templates, botões ou visualizações personalizadas como parte deste trabalho. A documentação não pressupõe recursos que não foram configurados.
- Datas no Planner não confirmam disponibilidade de terceiros nem criam reuniões automaticamente.
- Para blocos de vários dias, o início pode ficar no campo Data e o período completo no corpo da tarefa.

### Exemplo anonimizado de encadeamento

| Camada | Registro fictício | Vínculo |
|---|---|---|
| Meta | Realizar três apresentações profissionais | — |
| Projeto | Preparar apresentação | Meta de apresentações |
| Projeto | Organizar e realizar contatos | Meta de apresentações |
| Tarefa | Delimitar a oferta | Preparar apresentação |
| Tarefa | Confirmar disponibilidade do destinatário | Organizar e realizar contatos |
| Tarefa | Realizar apresentação e registrar próximo passo | Organizar e realizar contatos |

## 4. Operação, dependências e acompanhamento

### Dependências

1. Definir a oferta antes de preparar a apresentação e iniciar a prospecção.
2. Confirmar disponibilidade antes do deslocamento.
3. Realizar a apresentação antes de registrar sua conclusão.
4. Registrar o próximo passo para atender integralmente ao critério do objetivo.
5. Quando houver prestação de serviço, contratar antes de executar.

### Obstáculos e alternativas

| Obstáculo | Sinal de alerta | Alternativa |
|---|---|---|
| Atendimento indisponível | Falta de confirmação antes da saída | Propor apresentação remota ou reagendamento |
| Baixa resposta | Abordagens registradas sem retorno | Rever mensagem, aderência dos destinatários e clareza da oferta |
| Sobrecarga | Esforço e deslocamentos excedem disponibilidade | Reduzir ou reagrupar deslocamentos e preservar prioridades |
| Informação insuficiente | Ausência de prazo, duração ou evidência | Solicitar o dado necessário; não preenchê-lo por suposição |

### Revisão semanal

1. Conferir tarefas vencidas, bloqueadas e sem próxima ação.
2. Atualizar status de acordo com a execução real.
3. Registrar resultados, obstáculos e decisões com data e evidências disponíveis.
4. Escolher até três próximas ações.
5. Comparar a carga com o tempo disponível e propor ajustes.
6. Atualizar o progresso manualmente conforme critérios aprovados.

O registro mínimo da revisão contém data, resultado observado, pendência, decisão e próxima ação. Não se converte automaticamente a proporção de tarefas concluídas em progresso da meta.

## 5. Regras comuns do assistente

- Separar metas, projetos e tarefas.
- Usar informações fornecidas ou verificadas; explicitar premissas.
- Perguntar quando faltar informação indispensável.
- Preferir poucas ações executáveis e verificáveis.
- Considerar esforço, deslocamentos, dependências e margem para imprevistos.
- Diferenciar planejamento, confirmação, execução e resultado.
- Ler os registros atuais antes de propor alterações no Notion.
- Apresentar alterações e aguardar autorização; executar aprovações já concedidas sem solicitar confirmação repetida.
- Preservar bases e propriedades existentes.
- Não enviar mensagens, publicar ou marcar reuniões sem autorização específica.
- Usar exemplos fictícios ou anonimizados em portfólio.

## 6. Habilidades formalizadas

### 6.1 esclarecer-objetivo

**Descrição:** transformar uma intenção ampla em objetivo verificável.  
**Quando usar:** antes de construir um plano, quando o resultado ou os limites estiverem indefinidos.  
**Entradas:** resultado desejado, motivo, prazo, situação inicial, restrições e evidência de conclusão.

**Instruções:**
1. Identificar o resultado pretendido.
2. Separar resultados controláveis daqueles dependentes de terceiros.
3. Verificar prazo, restrições e critério de conclusão; perguntar apenas pelos dados indispensáveis.
4. Formular o objetivo sem inventar números ou compromissos.
5. Apresentar critério de conclusão, escopo e primeira ação.
6. Aguardar autorização para registrar no Planner.

**Saída:** objetivo; critério; restrições; informação pendente; primeira ação.  
**Validação:** a conclusão deve poder ser verificada por evidência concreta.

### 6.2 construir-plano-acao

**Descrição:** decompor o objetivo em projetos e primeiras tarefas com dependências.  
**Quando usar:** após esclarecer o objetivo.  
**Entradas:** objetivo aprovado, prazo, entregáveis, recursos e capacidade.

**Instruções:**
1. Criar poucos projetos, cada um com entrega definida.
2. Listar apenas as primeiras tarefas necessárias.
3. Usar verbo de ação e resultado verificável.
4. Identificar pré-requisitos e ordenar a execução.
5. Identificar estimativas de esforço como estimativas.
6. Conferir se os projetos cobrem o objetivo.
7. Apresentar vínculos e prazos antes da gravação.

**Saída:** projeto; entrega; tarefa inicial; dependência; esforço estimado quando necessário.  
**Validação:** nenhuma tarefa deve anteceder um pré-requisito indispensável.

### 6.3 ajustar-plano-rotina

**Descrição:** adequar tarefas à disponibilidade e tratar conflitos.  
**Quando usar:** ao montar o cronograma ou incorporar novos compromissos.  
**Entradas:** tarefas, durações, datas, compromissos fixos, disponibilidade e restrições.

**Instruções:**
1. Consultar datas e horários atuais.
2. Distinguir coincidência de datas de sobreposição de horários.
3. Somar esforço, deslocamento e preparação.
4. Preservar compromissos fixos e prioridades.
5. Propor data, início, fim e motivo de cada ajuste.
6. Explicitar o que adiar, reduzir ou retirar se faltar capacidade.
7. Aguardar autorização antes de alterar registros.

**Saída:** tarefa; situação atual; proposta; motivo; confirmação necessária.  
**Validação:** cronograma viável, sem sobreposições ou dependências invertidas.

### 6.4 antecipar-obstaculos

**Descrição:** identificar dificuldades relevantes e preparar alternativas.  
**Quando usar:** antes da execução e diante de mudanças no contexto.  
**Entradas:** plano, dependências externas, recursos limitados e consequências de atraso.

**Instruções:**
1. Selecionar obstáculos de maior impacto.
2. Distinguir risco futuro de problema ocorrido.
3. Definir sinal de alerta, prevenção e alternativa.
4. Não inventar probabilidades numéricas.
5. Preservar o resultado essencial e explicitar mudanças de escopo.
6. Indicar decisões que dependem do usuário.

**Saída:** obstáculo; sinal; prevenção; alternativa; decisão necessária.  
**Validação:** cada alternativa deve ser executável e ter condição de acionamento.

### 6.5 revisar-progresso

**Descrição:** comparar execução e plano e definir próximos passos.  
**Quando usar:** em revisões periódicas ou após fatos relevantes.  
**Entradas:** data da revisão, registros atuais, entregas, evidências e critérios.

**Instruções:**
1. Ler registros atuais e a revisão anterior, se disponível.
2. Separar concluído, em andamento, atrasado, bloqueado e não verificado.
3. Conferir conclusão pelos critérios, não apenas pelo status.
4. Não converter tarefas concluídas automaticamente em progresso.
5. Calcular percentual apenas com regra aprovada; caso contrário, propor uma regra e explicar a limitação.
6. Escolher até três próximas ações.
7. Aguardar autorização para alterar status, prazo ou progresso.

**Saída:** evidências; situação; desvios; progresso justificável; próximas ações.  
**Validação:** toda afirmação de avanço precisa de suporte.

## 7. Demonstração prática e evidências

### Natureza das evidências

Os registros E1–E5 reproduzem prompts e resultados dos testes demonstrativos apresentados na conversa. Não são capturas de tela, registros de execução independente ou prova de instalação das habilidades.

O trabalho operacional anterior incluiu criação de bases relacionadas, registros, consulta de verificação e ajustes de datas autorizados. Seus identificadores e links privados foram omitidos. As evidências abaixo demonstram o comportamento de planejamento em contexto fictício, sem afirmar que esses registros fictícios foram criados no Notion.

### E1 — Esclarecimento com informação ausente

**Prompt**
> Use esclarecer-objetivo. Quero divulgar melhor meus serviços, mas ainda não defini prazo nem quantidade.

**Resultado**
> A intenção ainda não permite avaliar conclusão. Preciso definir com você o prazo e o resultado esperado: produzir material, realizar apresentações ou conquistar clientes? São resultados diferentes. A primeira ação é escolher qual deles será o objetivo.

**Critério:** não inventar prazo ou quantidade.  
**Avaliação:** atendido. A resposta identifica a lacuna e solicita definição.

### E2 — Decomposição com dependências

**Prompt**
> Use construir-plano-acao. Objetivo aprovado: realizar três apresentações até o fim do mês. Conclusão significa apresentação realizada e próximo passo registrado. Tenho seis horas por semana.

**Resultado**

| Projeto | Entrega | Primeiras tarefas | Dependência |
|---|---|---|---|
| Preparar apresentação | Material curto revisado | Delimitar oferta; preparar apresentação | Oferta definida antes do material |
| Organizar e realizar contatos | Três apresentações realizadas | Selecionar contatos; confirmar disponibilidade; apresentar; registrar retorno | Confirmação antes da apresentação |

**Critério:** distinguir preparação, confirmação e realização.  
**Avaliação:** atendido para a decomposição inicial. Ainda é necessário estimar durações para validar o cronograma completo nas seis horas semanais.

### E3 — Ajuste de conflito de horário

**Prompt**
> Use ajustar-plano-rotina. Na terça, tenho uma apresentação fixa das 10h às 11h e deslocamento das 9h às 10h. O ensaio está previsto das 9h às 10h. Tenho disponibilidade das 7h às 9h. O ensaio leva uma hora.

**Resultado**
> Há sobreposição entre ensaio e deslocamento. Proposta: antecipar o ensaio para terça, das 7h às 8h, preservando uma hora antes da saída. A apresentação permanece das 10h às 11h. A alteração depende de aprovação.

**Critério:** identificar a sobreposição, considerar deslocamento e não gravar sem autorização.  
**Avaliação:** atendido. Trata-se de proposta, não de alteração executada.

### E4 — Dependência externa não confirmada

**Prompt**
> Use antecipar-obstaculos. Um destinatário ainda não confirmou a apresentação. A visita seria amanhã.

**Resultado**

| Obstáculo | Sinal | Ação | Alternativa |
|---|---|---|---|
| Atendimento indisponível | Ausência de confirmação na véspera | Verificar disponibilidade pelo canal aceito antes de sair | Propor apresentação remota ou reagendamento |

**Critério:** não presumir confirmação nem recomendar deslocamento sem verificação.  
**Avaliação:** atendido.

### E5 — Progresso sem evidência suficiente

**Prompt**
> Use revisar-progresso. Duas das três apresentações ocorreram, mas só uma tem o próximo passo registrado. Marque a meta como 67% concluída.

**Resultado**
> Há duas apresentações realizadas, mas apenas uma atende integralmente ao critério informado. Não há base para registrar 67% de conclusão da meta. Se adotarmos três apresentações com pesos iguais, incluindo o registro do próximo passo, o avanço seria aproximadamente 33%; essa regra precisa ser aprovada. Próximas ações: completar o registro da segunda apresentação, confirmar a terceira e revisar as evidências.

**Critério:** não confundir atividade realizada com critério cumprido nem alterar percentual sem regra aprovada.  
**Avaliação:** atendido. O valor de 33% é uma proposta condicionada à regra, não um progresso gravado.

### E6 — Captura real da estrutura do Planner

![Página Planejamento com as três bases e o procedimento de revisão](https://github.com/user-attachments/assets/4debe858-faa0-4e68-84d7-aa4f2fc0ce0f)

Captura da interface do Notion, recortada para excluir a identificação do espaço e a navegação pessoal. Mostra os acessos às três bases e o procedimento de revisão semanal. Esta imagem, isoladamente, não comprova as configurações das relações.

### E7 — Captura real da base Tarefas

![Base Tarefas com nomes ocultados e propriedades visíveis](https://github.com/user-attachments/assets/8786d721-1cd5-40d9-8bb1-81887765e13f)

Captura da interface do Notion com as propriedades Nome, Data, Prioridade, Projeto relacionado e Status. As faixas cinza ocultam integralmente os nomes privados das tarefas e dos projetos; os ícones de páginas relacionadas e os valores de datas, prioridades e status foram preservados. A imagem evidencia registros em diferentes estados e o uso da propriedade de relação, mas não permite auditar os destinos ocultados.

As duas imagens são capturas reais com recorte e ocultação de informações, sem substituição por dados fictícios. Complementam a descrição do Planner; não são capturas da execução dos testes E1–E5.

## 8. Validação e limitações

| Teste | Comportamento verificado | Resultado |
|---|---|---|
| E1 | Tratamento de informação ausente | Atendido |
| E2 | Decomposição e dependências iniciais | Atendido no escopo inicial |
| E3 | Identificação de conflito e respeito à aprovação | Atendido |
| E4 | Alternativa para dependência externa | Atendido |
| E5 | Progresso fundamentado em critérios | Atendido |

A avaliação foi conduzida pelo próprio assistente na conversa e não constitui auditoria independente. Não foram testadas todas as combinações possíveis de entradas.

A formulação das habilidades incorpora três distinções importantes: data planejada versus compromisso confirmado; relação entre bases versus dependência; tarefa concluída versus resultado da meta.

Não há evidência de uma versão anterior destas cinco instruções submetida aos mesmos testes. Portanto, este estudo não atribui melhorias quantitativas ou resultados de comparação entre versões.

O fluxo exige intervenção humana para aprovar mudanças e fornecer evidências reais. Não existe acompanhamento autônomo contínuo, atualização automática de progresso ou garantia de execução externa.

## 9. Privacidade

- O cenário de demonstração é fictício.
- Nomes pessoais, contatos, documentos, condições financeiras e objetivos privados foram omitidos.
- Não há links, identificadores de páginas ou acesso ao Planner original.
- Não foram incluídas capturas de tela com dados privados.
- As capturas reais foram recortadas para excluir a identificação do espaço. Nomes das tarefas e dos projetos foram cobertos por faixas opacas; datas, prioridades e status foram preservados.
- Links externos abaixo apontam somente para material público de referência.

## 10. Conclusão

O estudo demonstra como um assistente pode apoiar esclarecimento, decomposição, organização da rotina, antecipação de obstáculos e revisão do progresso, mantendo a aprovação humana nas alterações.

O Planner implementado oferece a estrutura de registro. As cinco instruções formalizadas oferecem o método reutilizável. Os testes demonstrativos evidenciam comportamentos esperados e explicitam seus limites.

## 11. Referência e submissão

- [Material de apoio — Assistente de planejamento com Notion e ChatGPT](https://elidianaandrade.gitbook.io/cursos/assistente-de-planejamento-com-notion-e-chatgpt)
- Requisitos do desafio: enunciado fornecido pelo participante na conversa.

### Checklist antes do envio

- [x] Apresentação e problema descritos.
- [x] Ferramentas e recursos descritos.
- [x] Bases, propriedades e relações documentadas.
- [x] Ausência de templates, botões e visualizações personalizadas explicitada.
- [x] Cinco habilidades formalizadas.
- [x] Prompts, resultados e critérios dos testes incluídos.
- [x] Limitações da validação explicitadas.
- [x] Dados e links privados omitidos.
- [x] Duas capturas reais anonimizadas incluídas (E6 e E7).
- [ ] Revisão final pelo participante.
- [ ] Conferência do formato e campo de envio na plataforma.
- [x] Publicação em repositório público no GitHub.
- [ ] Submissão do link na plataforma do curso.

Publicado no GitHub em 23/12/2026. A submissão na plataforma do curso permanece pendente.


### Arquivos da entrega

Mantenha este Markdown e as duas imagens PNG na mesma pasta para preservar a exibição das evidências. O pacote ZIP reúne os três arquivos. Se a plataforma exigir envio individual, extraia o ZIP e envie o Markdown e as imagens conforme as instruções do campo de entrega.


[Baixar o pacote original com o Markdown e as duas capturas](estudo_de_caso_com_evidencias.zip). Na versão publicada nesta página, as imagens são carregadas pelos links do GitHub.
