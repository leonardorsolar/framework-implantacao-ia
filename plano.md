# Plano: implantação de IA

## 1. Como o trabalho começa

1. **Empresa:** anotar as informações da empresa na página **Empresa**, incluindo áreas e departamentos.
2. **Reunião com o diretor:** ele define qual área será trabalhada primeiro e quais projetos deseja iniciar. Pode haver mais de um ao mesmo tempo.

### Início

| Item | O que é | Onde fica |
|---|---|---|
| 1. Assistente pessoal para cada colaborador | Projeto de adoção, empresa toda | Projetos |
| 2A. Conciliação bancária com IA | Projeto de processo, urgente, pedido pelo Financeiro | Projetos |
| 2B. Financeiro | Levantamento da área, para descobrir novos projetos | Discovery |

## 2. Organização proposta

```
Empresa → Objetivos → Discovery → Projetos → Status report
```

- **Discovery** (um por área): pessoas e entrevistas, arquitetura de processos, dores e matriz de prioridade.
- **Projetos:** só projetos específicos.

Um projeto nasce de um pedido do diretor ou da área, de uma dor do Discovery ou de um item da página Objetivos. Urgente é apenas uma marcação.

| Tipo de projeto | Mapeamento | Etapas |
|---|---|---|
| Processo | Um | Termo → Mapeamento → Redesenho → Implementação → Monitoramento |
| Adoção | Nenhum | Termo → Levantamento curto → Implementação → Monitoramento |

## 3. Entradas: a porta de entrada

Todo pedido ou observação é anotado na página **Entradas** antes de virar projeto ou dor. Cada entrada guarda o texto, a área, quem trouxe, se é urgente e o destino.

| Pergunta, nesta ordem | Se sim |
|---|---|
| Já está em um projeto? | Entra nesse projeto |
| Pede para olhar uma área toda? | Levantamento de área (Discovery) |
| É dar uma ferramenta às pessoas, sem mudar um processo? | Projeto de adoção |
| Alguém pediu para resolver já? | Projeto de processo; se não, é uma dor |

O pedido que **não vira projeto** (resolver direto, fora do escopo ou adiado) fica guardado com o motivo e a resposta a quem pediu, fora da prioridade.

| Entrada | Quem trouxe | Destino |
|---|---|---|
| Assistente pessoal para cada colaborador | Diretor | Adoção |
| Conciliação bancária com IA (urgente) | Financeiro | Projeto de processo |
| Analisar a conciliação da planilha com o ERP | A definir | Entra no projeto de conciliação |
| Trabalhar a área do Financeiro | Diretor ou consultor | Discovery |
| Extrato digitado à mão; tarifas lançadas uma a uma | Mapeamento | Entra no projeto de conciliação |
| Comprovantes do Comercial atrasados | Mapeamento | Dor |
| Cobrança de atrasados; relatório para a direção | Entrevista | Dor |

No menu: `Empresa → Objetivos → Entradas → Discovery → Projetos → Status report`.

## 4. Fluxo de cada solicitação

Todas começam igual: **anotar → classificar → priorizar**. Depois, cada uma segue o seu caminho. Este é o fluxo proposto.

```
PROCESSO       Termo → Mapeamento → Redesenho → Implementação → Monitoramento
ADOÇÃO         Termo → Levantamento curto → Implementação → Monitoramento
LEVANTAMENTO   Pessoas → Arquitetura → Dores → Matriz → novos projetos
DOR            Espera na fila → quando escolhida, vira PROCESSO
JÁ EM PROJETO  Entra no projeto que existe, na etapa em que ele está
```

| Etapa | Processo (conciliação) | Adoção (assistente) | Levantamento (Financeiro) |
|---|---|---|---|
| Ativar | Termo: meta, prazo, quem aprova | Termo: quem recebe, meta de uso | Entrevistados e responsável pela área |
| Diagnóstico | Só confirmar a dor e os números de hoje | Ferramentas de trabalho e tarefas gerais | Arquitetura, dores e matriz |
| Mapeamento | Como é feito hoje | Não tem | Não tem, fica para cada projeto |
| Redesenho | O que a IA faz e o que a pessoa faz | Não tem | Não tem |
| Implementação | Montar, testar em paralelo, treinar | Acessos, regras de uso, treinamento | Não tem |
| Monitoramento | Horas, erros e dias | Quantos usam e para quê | Não tem |
| Termina quando | A meta é atingida | As pessoas usam na rotina | As dores viram projetos ou entram na fila |

**Como está no app hoje:** o levantamento abre no Discovery, o processo abre na etapa em que está (as 6 continuam disponíveis) e a adoção tem uma página própria com Termo, Levantamento, Treinamento e Uso.

### Levantamento da adoção

Não é um mapeamento de processo. Serve para escolher o assistente e o que ensinar primeiro.

| O que levantar | Perguntas | Onde obter |
|---|---|---|
| Ferramentas principais | E-mail, documentos, planilhas, agenda e reuniões: Google ou Microsoft? Quais outros sistemas? | Página Empresa (sistemas e tecnologias) e TI |
| Tarefas gerais | O que você faz toda semana? O que mais toma tempo? | Formulário curto para cada colaborador |
| Uso atual de IA | Já usa alguma? Qual, para quê, com conta pessoal ou da empresa? | Mesmo formulário |
| Cuidados | Com quais dados sensíveis você trabalha? | Mesmo formulário e direção |

O formulário está no app: na página **Entradas**, botão **Roteiro** da entrada de adoção. Ele gera o script do Google Forms ou o texto para montar em outra ferramenta.

**Resultado:** o assistente escolhido, três a cinco usos comuns para o treinamento, as regras de uso e quem começa.

## 5. Exemplo: Conciliação bancária com IA (dados fictícios)

| Etapa | O que se faz | Resultado |
|---|---|---|
| Termo | Objetivo, patrocinador, dona do processo, prazo e números de hoje | 16 h por mês, 7 erros após o fechamento, 6 dias para fechar |
| Mapeamento | Desenhar como é feito hoje, acompanhando um fechamento real | Extrato baixado em PDF, digitado à mão e casado linha por linha |
| Redesenho | Decidir o que sai, o que a IA faz e o que continua com pessoas | Metas: 4 h, 0 erros, 2 dias |
| Implementação | Montar a skill, testar em paralelo e treinar | 1º ciclo: 88% casadas sem ajuste; 2º: 93% |
| Monitoramento | Acompanhar os números todo mês | Três meses dentro da meta; próximo: cobrança |

### Como fica o processo depois

| Passo | Quem faz |
|---|---|
| 1. Baixar o extrato e os lançamentos do ERP em CSV | Pessoa |
| 2. Casar valor, data e nome | IA; João confere |
| 3. Separar tarifas e juros | Regra fixa |
| 4. Investigar o que não casou | Pessoa |
| 5. Aprovar e lançar no ERP | Pessoa (Marina aprova) |

O app registra e acompanha o projeto. A automação em si (a skill de conciliação) é montada fora dele, no assistente de IA.

## 6. Mudanças no software

- [x] Criar a página Entradas (dados em `.aes/entradas.json`).
- [x] Priorizar, pela matriz Impacto × Esforço, as entradas marcadas na Triagem (urgente vem primeiro).
- [x] Criar a página Discovery: uma visão por área, com pessoas, arquitetura, dores e matriz. Pessoas, processos e dores são editados na própria página, com cada dor dentro do seu processo.
- [x] Dores novas ficam ligadas à área (registradas como entradas). As dores dos projetos de ciclo continuam neles e o Discovery apenas as lê: não houve conversão, porque as etapas seguintes dependem delas.
- [ ] Simplificar Projetos (o botão "Criar projeto" a partir da dor já está no Discovery).
- [x] Acrescentar o tipo Adoção, com página própria de 4 etapas.
- [ ] Calcular os indicadores e refazer o exemplo, corrigindo Impacto e Esforço.

Também: sugerir no novo projeto as áreas do organograma e permitir, na reunião com o diretor, mais de um tipo de início.

## Próximo passo: cada projeto leva ao lugar certo

**Situação: construído e testado numa cópia dos dados. Falta conferir no uso.**

### O problema

Hoje todo projeto é tratado igual: **Abrir projeto** leva sempre à etapa 1 (Ativar), com as 6 etapas, seja qual for o tipo.

### O que vai mudar

| Ordem | Tipo | Botão | Leva para | Tamanho |
|---|---|---|---|---|
| 1 | Levantamento (Financeiro) | Abrir Discovery | Discovery da área | Pequeno |
| 2 | Processo (conciliação) | Continuar | A etapa em que o projeto está | Pequeno |
| 3 | Adoção (assistente) | Continuar | Uma página própria, com 4 etapas | Maior |

**1. Levantamento**
- Em Entradas e em Projetos, o botão abre o Discovery já na área do projeto.
- O menu de etapas deixa de ser o caminho desse projeto.

**2. Processo**
- **Continuar** abre a etapa atual, e não sempre o Ativar. Um projeto novo começa no termo.
- No topo da etapa, um aviso de uma linha diz o próximo passo. Ex.: "Preencha objetivo, justificativa e responsável no termo".
- As 6 etapas continuam disponíveis. O que o Discovery já respondeu (área, processos, dores) não precisa ser refeito.

**3. Adoção**

| Etapa | O que a página mostra |
|---|---|
| Termo | Quem recebe, meta de uso, responsável e prazo |
| Levantamento | Roteiro do formulário, ferramentas (Google ou Microsoft) e tarefas gerais |
| Treinamento | Assistente escolhido, regras de uso, três a cinco usos comuns e lista de colaboradores com a situação de cada um |
| Uso | Quantos usam e para quê, mês a mês |

O projeto do assistente que já existe passa a usar essa página. O que foi preenchido nele é mantido.

### Como saber que ficou pronto

- Cada um dos três projetos abre em um lugar diferente e correto.
- Nenhum dado salvo é apagado.

## Levantamento de área em 4 etapas

**Situação: construído e testado numa cópia dos dados. Falta conferir no uso.**

| Etapa | O que se faz | Pronta quando |
|---|---|---|
| 1. Pessoas | Responsável, prazo, pessoas da área e roteiro do formulário | há responsável, prazo e pessoas |
| 2. Processos | Macroprocessos, processos e o Canvas de cada pessoa | há processos e quem responde pela área confirmou |
| 3. Dores | Cada dor dentro do seu processo | cada dor tem processo, impacto, esforço e risco |
| 4. Prioridade | Matriz e criação dos projetos | alguma dor tem impacto e esforço e existe um projeto na área |

## 7. Em aberto

- Como começar o assistente pessoal: com todos ou com um grupo piloto?
