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

## 2. Organização

```
Empresa → Entradas → Projetos
```

O menu mostra, abaixo, só o caminho do projeto aberto: levantamento, processo ou adoção. Metodologia, Objetivos e Status report ficam no fim.

Um projeto nasce de uma entrada, de uma dor do levantamento ou do botão **Novo projeto**. Urgente é apenas uma marcação.

| Tipo de projeto | Mapeamento | Etapas |
|---|---|---|
| Processo | Um | Ativar → Diagnóstico → Mapeamento → Redesenho → Implementação → Monitoramento |
| Adoção | Nenhum | Termo → Levantamento → Treinamento → Uso |
| Levantamento de área | Nenhum, fica para cada projeto | Pessoas → Processos → Dores → Prioridade |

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

## 4. Fluxo de cada solicitação

Todas começam igual: **anotar → classificar → priorizar**. Depois, cada uma segue o seu caminho.

```
PROCESSO       Ativar → Diagnóstico → Mapeamento → Redesenho → Implementação → Monitoramento
ADOÇÃO         Termo → Levantamento → Treinamento → Uso
LEVANTAMENTO   Pessoas → Processos → Dores → Prioridade → novos projetos
DOR            Espera na fila → quando escolhida, vira PROCESSO
JÁ EM PROJETO  Entra no projeto que existe, na etapa em que ele está
```

Cada tipo abre no seu lugar: o levantamento no Discovery, o processo na etapa em que está e a adoção na página própria. No topo, uma linha diz o próximo passo.

**Processo**

| Etapa | O que se faz |
|---|---|
| Ativar | Termo: meta, prazo, quem aprova |
| Diagnóstico | Só confirmar a dor e os números de hoje |
| Mapeamento | Como é feito hoje |
| Redesenho | O que a IA faz e o que a pessoa faz |
| Implementação | Montar, testar em paralelo, treinar |
| Monitoramento | Horas, erros e dias. Termina quando a meta é atingida |

**Adoção**

| Etapa | O que se faz |
|---|---|
| Termo | Quem recebe, meta de uso, responsável e prazo |
| Levantamento | Roteiro do formulário, ferramentas (Google ou Microsoft) e tarefas gerais |
| Treinamento | Assistente escolhido, regras de uso, três a cinco usos comuns e a situação de cada colaborador |
| Uso | Quantos usam e para quê, mês a mês. Termina quando as pessoas usam na rotina |

**Levantamento de área**

| Etapa | O que se faz | Pronta quando |
|---|---|---|
| Pessoas | Responsável, prazo, pessoas da área e roteiro do formulário | há responsável, prazo e pessoas |
| Processos | Macroprocessos, processos e o Canvas de cada pessoa | há processos e quem responde pela área confirmou |
| Dores | Cada dor dentro do seu processo | cada dor tem processo, impacto, esforço e risco |
| Prioridade | Matriz e criação dos projetos | alguma dor tem impacto e esforço e existe um projeto na área |

### Levantamento da adoção

Não é um mapeamento de processo. Serve para escolher o assistente e o que ensinar primeiro.

| O que levantar | Perguntas | Onde obter |
|---|---|---|
| Ferramentas principais | E-mail, documentos, planilhas, agenda e reuniões: Google ou Microsoft? Quais outros sistemas? | Página Empresa (sistemas e tecnologias) e TI |
| Tarefas gerais | O que você faz toda semana? O que mais toma tempo? | Formulário curto para cada colaborador |
| Uso atual de IA | Já usa alguma? Qual, para quê, com conta pessoal ou da empresa? | Mesmo formulário |
| Cuidados | Com quais dados sensíveis você trabalha? | Mesmo formulário e direção |

O formulário está no app: no projeto de adoção, etapa **2. Levantamento**, botão **Roteiro do formulário**. Ele gera o script do Google Forms ou o texto para montar em outra ferramenta.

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
- [x] Levantamento em 4 etapas, com próximo passo e contadores no menu.
- [x] Cada projeto abre no lugar do seu tipo.
- [x] Classificação **Não vira projeto**, com motivo.
- [x] Indicadores calculados na página Projetos. Áreas mapeadas: as que têm processo desenhado. Automatizados: projetos de processo no Monitoramento. Oportunidades: dores anotadas e pedidos de processo.
- [ ] Refazer o exemplo, corrigindo Impacto e Esforço.
- [ ] Sugerir no novo projeto as áreas do organograma.
- [ ] Criar projeto a partir de um Objetivo.

Falta conferir tudo no uso, no navegador e com a pasta real.

## 7. Em aberto

- Como começar o assistente pessoal: com todos ou com um grupo piloto?
