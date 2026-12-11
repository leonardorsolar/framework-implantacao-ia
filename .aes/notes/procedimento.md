## O fluxo organizado

Regra de ouro: **um encontro por pessoa**. Cada conversa tem um objetivo e alimenta uma tela do app; nada é perguntado duas vezes.

### 1. Ativar (enquadrar a área)

| # | Passo | Com quem | Onde fica no app |
|---|---|---|---|
| 1 | **Reunião com a direção:** em que área atuar, quem é o patrocinador e qual resultado se espera (ex.: "fechar o mês em 2 dias"). | Direção | Informações (área), Metas do setor, Termo de abertura |
| 2 | **RH:** organograma da área e lista de pessoas e funções. | RH | Organograma, Pessoas do setor (só nome e função) |
| 3 | **Reunião com a responsável da área + formulário de atividades:** o que o setor faz, com que frequência, quem faz, o que recebe e o que entrega. Pedir **atividades**, não processos. | Responsável da área | Roteiro do formulário de atividades |
| 4 | **Arquitetura de processos:** agrupar as atividades em processos (verbo + objeto) e os processos em macroprocessos. | Você | Arquitetura de processos |
| 5 | **Validar com a dona do setor.** | Dona do setor | Botão "Dona validou" |
| 6 | **Canvas de cada pessoa (30 a 40 min, com a arquitetura na mão):** papel, atividades (cada uma **ligada a um processo**), KPIs, OKRs e o que quer automatizar. Atividade que não cabe em nenhum processo vira processo novo em "A classificar" e volta para a dona validar. | Cada pessoa do setor | Pessoas do setor › Canvas |

**Portão:** arquitetura de processos validada pela dona. O Canvas das pessoas pode continuar no começo do Diagnóstico.

**Resultado:** a arquitetura mostra, em cada processo, **quem faz** (ícone de pessoas) e, depois, **quantas dores** tem (número laranja). É o mapa de relacionamento pessoa × processo.

> **Por que a arquitetura vem antes das pessoas:** com os processos já validados, o Canvas de cada pessoa só **encaixa** as atividades dela em processos que já existem. Sem a arquitetura, cada pessoa descreve o trabalho com palavras diferentes e você gasta tempo juntando tudo depois.

### 2. Diagnóstico (achar onde dói)

| # | Passo | Onde fica no app |
|---|---|---|
| 1 | **Dores:** cadastre cada "o que quer automatizar" do Canvas como uma linha de dor e ligue-a ao processo da atividade. | Dores levantadas (coluna Processo) |
| 2 | **Formulário para os colaboradores** (opcional; útil com mais de 6 pessoas): horas por mês, erros, retrabalho e sistemas de cada processo. Os números são **estimativas**. | Roteiro do formulário dos colaboradores |
| 3 | **Entrevistar o dono:** o que ele quer ver resolvido e o que não pode dar errado (risco). | Pessoas entrevistadas |
| 4 | **Classificar** cada dor: horas por mês, regra clara, dado pronto, impacto, esforço e risco. | Dores levantadas, Matriz impacto × esforço |
| 5 | **Mapa de calor:** cada processo ganha a cor das suas dores (vermelho: mais de 10 h/mês ou risco alto; laranja: 4 a 10 h/mês; amarelo: menos de 4 h/mês). | Mapa de calor dos processos |
| 6 | **Escolher o processo** (não a dor). A oportunidade principal é opcional. | Decisão |
| 7 | **Inventário de dados** do processo escolhido: o dado, onde está e quem cuida. | Inventário de dados |

**Portão:** processo escolhido (com pelo menos uma dor ligada), resultado esperado e dona, aprovado pela dona ou pelo patrocinador.

> **Cuidado com "o que quer automatizar":** a pessoa costuma responder com uma **solução** ("quero um robô que baixe o extrato"). Trate como pista e pergunte "por quê?" até chegar à dor ("baixo extrato de 5 bancos, um por um, e levo 3 horas"). Depois anote em qual processo ela acontece.

### 3. Mapeamento AS-IS (aprofundar no processo escolhido)

1. **Diagrama de escopo** do processo (SIPOC / IGOE): objetivo, clientes, indicadores, início, resultado e etapas.
2. **Onde cada dor acontece:** marque a etapa do fluxo de cada dor. É ali que a IA ou a automação vai entrar.
3. **Jornada / fluxo BPMN** no Excalidraw, quando o processo pedir mais detalhe.
4. **Baseline medido** (5 a 10 casos ou os 3 últimos ciclos). Ele substitui as estimativas do Diagnóstico.
5. **Validar o mapa** com quem executa.

### 4. Redesenho TO-BE

1. **Destino de cada etapa do AS-IS:** manter, simplificar, automatizar ou remover.
2. **Fluxo TO-BE:** quem faz cada etapa (pessoa, IA ou regra) e onde a pessoa revisa.
3. **Oportunidades:** para cada dor, o tipo de solução (IA, automação/RPA, regra no sistema, eliminar a etapa ou deixar para depois) e a etapa do TO-BE que a resolve.
4. **KPIs com meta**, controles (quem pode pausar a IA, para onde vão as exceções) e **teste no papel** com 3 casos reais.

**Portão:** TO-BE aprovado pela dona.

### 5. Implementação

Uma **entrega** por oportunidade marcada como IA, automação ou regra. Cada entrega tem a ferramenta, os ciclos do piloto (em paralelo, com revisão humana), o log de correções, o treinamento e o resultado contra o baseline.

### 6. Monitoramento

Um por processo: os KPIs do TO-BE mês a mês, a rotina de revisão, as correções e a decisão (manter, ajustar ou parar). No fim, o **próximo processo** do mapa de calor.

## Modelo

- **Atividade** (o que a pessoa faz) → é agrupada num **processo** da arquitetura.
- **Processo** = a **iniciativa**: anda do Mapeamento ao Monitoramento.
- **Dor** = a **oportunidade** dentro do processo: tem etapa do fluxo e tipo de solução.
- **Entrega** = a automação que resolve uma oportunidade.
