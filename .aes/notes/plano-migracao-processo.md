# Plano: o processo passa a ser a iniciativa

## O que muda, em uma frase

Hoje cada **dor** anda sozinha do Mapeamento ao Monitoramento. Depois da migração, quem anda é o **processo**: um mapa AS-IS, um TO-BE e um monitoramento por processo. As dores viram **oportunidades** dentro dele, e cada oportunidade resolvida vira uma **entrega** (uma automação) na Implementação.

## O modelo novo

| Nível | O que é | Onde vive |
|---|---|---|
| **Iniciativa = processo** | Diagrama de escopo, jornada (Excalidraw), baseline, TO-BE, KPIs, monitoramento | Mapeamento, Redesenho, Monitoramento, cronograma, status report |
| **Oportunidade = dor** | O problema, a etapa do fluxo onde acontece e o tipo de solução (IA, automação/RPA, regra no sistema, eliminar a etapa) | Diagnóstico e bloco "Oportunidades" no Redesenho |
| **Entrega = automação** | O piloto de uma solução: ferramenta, ciclos, treinamento, resultado | Implementação (várias por processo) |

**Por que a Implementação continua por dor:** cada automação tem a sua ferramenta, os seus ciclos de teste e o seu resultado. Num mesmo processo você pode entregar primeiro o robô que baixa os extratos e depois a IA que classifica as diferenças. O canvas de Implementação de hoje já descreve exatamente uma entrega, então ele só passa a aparecer agrupado pelo processo.

## O que muda em cada tela

### Diagnóstico
- A Decisão passa a ser **do processo**. A "dor escolhida" vira **oportunidade principal**, opcional.
- O portão continua igual: processo escolhido, com resultado, responsável e aprovação.

### Mapeamento AS-IS
- A tabela "Iniciativas" lista **processos**: macroprocesso, processo, número de dores, horas somadas, maior risco, etapas mapeadas, problemas críticos, observações, situação. Cada linha abre a lista das suas dores.
- **Um diagrama de escopo e uma jornada por processo.**
- Novo: em cada etapa do fluxo, dá para marcar **qual dor acontece ali**. É isso que mostra onde a IA entra.

### Redesenho TO-BE
- Um TO-BE por processo.
- Novo bloco **Oportunidades**: cada dor do processo com o tipo de solução e a etapa do TO-BE que a resolve. As dores marcadas com solução viram entregas na Implementação.

### Implementação
- Lista agrupada por processo: cada processo com as suas **entregas**, uma por oportunidade com solução.
- O canvas de cada entrega é o mesmo de hoje (ferramenta, ciclos, treinamento, resultado).

### Monitoramento
- **Um por processo**, com os KPIs do TO-BE do processo (ex.: "fechar o mês em 2 dias").

### Termo de abertura e status report
- O cronograma tem **uma linha por processo**.
- O status report conta **processos** por etapa (funil) e **entregas** na Implementação.

### Pausar e "Fora do escopo"
- "Pausada" passa a ser do processo no AS-IS, TO-BE e Monitoramento, e da entrega na Implementação.
- "Fora do escopo" continua por dor. Um processo sai da lista quando todas as dores dele estão fora.

## Como os dados antigos são convertidos

A conversão roda **uma vez**, ao abrir o projeto, e marca o projeto como convertido.

1. **Cópia de segurança antes de tudo:** grava `projetos/<projeto>/dados.antes-processo.json` com os dados como estão hoje.
2. **Dor sem processo:** ganha um processo com o mesmo nome, numa coluna "A classificar" da arquitetura. Nada fica órfão.
3. **Para cada processo**, escolhe a **dor principal**: a escolhida na Decisão, se for dele; senão, a de menor posição. O diagrama de escopo, o TO-BE, o Monitoramento, a pausa e a linha do cronograma dela **passam para o processo**.
4. **Se outras dores do mesmo processo também tinham diagrama ou TO-BE**, eles não se perdem: ficam guardados à parte, e a tela do processo mostra "Há um diagrama antigo da dor X: ver / recuperar".
5. **Implementação:** continua com a mesma chave (a dor), então nada muda nos dados.
6. **Jornada no Excalidraw:** o arquivo passa a ser `jornada-<processo>.excalidraw`. Se ele ainda não existir, abre o da dor principal (`jornada-<dor>.excalidraw`), sem apagar nem renomear nada.

**No seu projeto Financeiro hoje**, cada dor já aponta para um processo diferente (1 para 1). A conversão é direta e não gera nenhum diagrama "antigo".

## Ordem de execução

Cada etapa é testada e vira um commit separado.

1. **Modelo e conversão:** dados novos, cópia de segurança e conversão. A tela ainda não muda.
2. **Mapeamento por processo:** tabela de iniciativas e diagrama de escopo e jornada por processo.
3. **Redesenho por processo:** TO-BE e o bloco Oportunidades.
4. **Implementação:** entregas agrupadas por processo.
5. **Monitoramento por processo.**
6. **Cronograma e status report.**
7. **Diagnóstico e limpeza:** Decisão por processo e retirada do que ainda depende da "dor escolhida".
8. **Marcar a dor na etapa do fluxo** (Mapeamento) e ligar com as Oportunidades (Redesenho).

As etapas 1 a 7 fazem a troca. A 8 é o ganho novo para encaixar a IA.

## Riscos e cuidados

- **Projetos antigos:** a conversão é automática e tem cópia de segurança. Se algo sair errado, basta restaurar o arquivo de backup.
- **Textos salvos por posição:** nada do que muda aqui usa essa lista. Todas as telas afetadas já são geradas por código.
- **Tamanho:** é a maior mudança do app até agora. Por isso ela vai em etapas pequenas, cada uma testada no navegador antes do commit.

## Decisões para você aprovar

1. **Implementação por entrega (dor), agrupada por processo.** *Recomendado.* A alternativa é uma implementação só por processo, mas aí duas automações diferentes dividem o mesmo canvas.
2. **Dor sem processo ganha um processo em "A classificar".** *Recomendado.* A alternativa é bloquear até você ligar a dor a um processo.
3. **Diagramas de outras dores do mesmo processo ficam guardados à parte, com opção de recuperar.** *Recomendado.* A alternativa é juntá-los automaticamente, o que costuma dar um diagrama confuso.
