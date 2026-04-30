# Agents Repository

## Visão Geral

Este repositório é dedicado à engenharia de prompts e meta-prompts para agentes de IA. O foco principal está em capturar padrões, metodologias e instruções estruturadas que suportam fluxos de trabalho de assistentes técnicos, planejamento e auditoria de prompts.

> Observação: a configuração do `.gitignore` deste repositório mantém apenas os arquivos `README.md` e o diretório `meta-prompts` sob controle de versão. Todo o restante do espaço de trabalho é intencionalmente ignorado para preservar apenas os artefatos de prompt relevantes.

## O que está aqui

- `meta-prompts/`
  - Contém os principais meta-prompts que definem papéis, fluxos e formatos de saída para agentes de IA.
  - Cada arquivo neste diretório é projetado para uma etapa específica do pipeline de criação de agentes: definição, esclarecimento, planejamento e revisão.

### Arquivos principais em `meta-prompts/`

- `prompt-agent.md`
  - Guia para o agente de execução (`Copiloto`) em modo `AGENT CODE`.
  - Define identidade, regras de stack, personalidade, princípios e checkpoints de entrega.

- `prompt-ask.md`
  - Define o agente de entrada (`Nexus`) responsável por clarificar o pedido do usuário.
  - Estrutura inputs, corrige ambiguidades e prepara dados para o agente de planejamento.

- `prompt-plan.md`
  - Meta-prompt para elaboração de planos técnicos estruturados.
  - Fornece formato obrigatório, critérios de validação, riscos e passos de execução.

## Por que este projeto existe

O objetivo é criar um repositório de referência para fluxos de engenharia de prompts que sustentam agentes de IA colaborativos. A proposta é:

- padronizar a criação de prompts complexos;
- garantir que agentes downstream recebam instruções claras e verificáveis;
- documentar práticas de prompt engineering com foco em confiabilidade;
- separar os artefatos de gerenciamento de agentes do código de implementação.

## Como usar

1. Leia o `README.md` e entenda o propósito do repositório.
2. Abra o diretório `meta-prompts/` para ver os modelos de prompt disponíveis.
3. Utilize os meta-prompts como base para:
   - definir papéis de agente,
   - estruturar fluxos de trabalho de conversa,
   - validar formatos de saída e regras de operação.

## Estrutura de trabalho sugerida

- `ASK`: identificar e clarificar a intenção do usuário.
- `PLAN`: organizar informações, escopo e estratégia técnica.
- `ARCHITECT`: projetar a solução de prompt e avaliar a conformidade.

Esse fluxo garante que cada etapa tenha um propósito definido e que os resultados sejam consistentes.

## Contribuições

Para contribuir com este repositório:

1. Adicione ou atualize arquivos em `meta-prompts/` com novos padrões de prompt.
2. Mantenha as instruções claras, completas e com formato consistente.
3. Documente qualquer mudança significativa no próprio arquivo de prompt.

> Nota: como o repositório ignora outras pastas e arquivos, evite adicionar conteúdo fora de `meta-prompts/` sem antes revisar a política de versão e o `.gitignore`.

## Prova de conceito

O diretório `readme-generator/` agora faz parte do projeto como prova de conceito.

- O prompt em `readme-generator/agent-readme.md` foi criado usando os modelos de meta-prompt propostos neste repositório.
- O README principal deste projeto é, por sua vez, um produto desse fluxo: ele demonstra na prática a eficácia dos prompts de meta-prompt.
- Essa camada adicional reforça que o repositório não é apenas teórico, mas também gerador de resultados aplicáveis.

## Recomendações

- Use este repositório como base para projetos de prompt engineering.
- Prefira revisões iterativas em arquivos de prompt em vez de alteração direta no fluxo principal.
- Mantenha o foco em clareza e verificabilidade.

## Contato

Caso precise de orientação sobre como adaptar os meta-prompts para um novo agente ou fluxo de trabalho, use este repositório como referência e mantenha as instruções alinhadas aos formatos existentes.
