# Framework de implantação de IA

Uma ferramenta para conduzir a implantação de IA em um setor da empresa, do problema à solução. É uma página HTML única que roda direto no navegador, sem instalação nem servidor.

## Etapas

1. **Ativar**: define a dona do setor, o resultado esperado e as pessoas envolvidas.
2. **Diagnóstico**: levanta as dores, faz as entrevistas e prioriza numa matriz impacto × esforço.
3. **Mapeamento AS-IS**: mapeia o processo atual, com o diagrama de escopo e o fluxo BPMN de cada dor.
4. **Redesenho TO-BE**: desenha o processo novo, com a IA.
5. **Implementação**: coloca a solução em uso.
6. **Monitoramento**: acompanha os resultados.

## Como usar

1. Abra o arquivo `Framework de implantação de IA.html` no Chrome ou no Edge.
2. Em **Preferências › Arquivo do projeto**, escolha a pasta do projeto. O progresso é salvo em `dados.json` nessa pasta.
3. Siga as etapas na barra lateral.

Escolher a pasta usa a File System Access API, que só existe nos navegadores baseados em Chromium. Nos outros, os dados ficam só no armazenamento local do navegador.

## Estrutura

| Caminho | O que é |
|---|---|
| `Framework de implantação de IA.html` | A aplicação inteira |
| `dados.json` | Dados do projeto. O que vem no repositório é o exemplo fictício "Distribuidora Alfa" |
| `excalidraw/index.html` | Editor Excalidraw usado para o organograma e os fluxos BPMN |
| `.aes/diagrams/` | Diagramas salvos (`.excalidraw`), como `bpmn-<id>.excalidraw` |

O editor Excalidraw carrega a biblioteca do `esm.sh`, então os diagramas precisam de internet.
