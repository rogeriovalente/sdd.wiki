# Explicação: rastreabilidade e drift

Rastreabilidade mostra de onde uma decisão veio e onde foi implementada. Drift é a divergência que surge quando os elementos dessa cadeia deixam de representar a mesma intenção.

## Cadeia mínima

```mermaid
flowchart TD
    A[Objetivo ou issue] --> B[Change]
    B --> C[Requisito e cenário]
    C --> D[Design ou ADR]
    D --> E[Tarefa]
    E --> F[Código]
    F --> G[Teste e evidência]
    G --> H[PR e release]
```

Rastreabilidade não exige necessariamente uma ferramenta complexa. Links, nomes estáveis, commits e convenções consistentes já permitem boa navegação.

## Tipos de drift

| Tipo | Exemplo | Risco |
|---|---|---|
| Spec–código | Spec exige `404`, código retorna `200` vazio | Contrato incorreto |
| Design–código | Design define cache local, implementação usa cache distribuído | Decisão não revisada |
| Tarefa–código | Checkbox concluído, funcionalidade ausente | Falsa sensação de progresso |
| Teste–spec | Teste valida comportamento antigo | Regressão mascarada |
| Spec canônica–produção | Archive descreve função ainda não implantada | Fonte de verdade enganosa |
| Prompt–política | Agente segue instrução externa conflitante | Ação não autorizada |

## Por que o drift ocorre

- requisitos mudam durante a implementação;
- decisões ficam apenas no chat;
- alguém corrige o código sem atualizar a spec;
- changes paralelas alteram a mesma capability;
- sincronização é feita sem revisar o diff;
- testes verificam implementação, não intenção;
- agentes recebem contexto desatualizado;
- o time trata archive como tarefa administrativa.

## Prevenção e detecção

### Antes do `apply`

- revise intenção, requisitos e cenários;
- resolva perguntas críticas;
- identifique dependências e mudanças paralelas.

### Durante o `apply`

- atualize artefatos quando aprender algo;
- não esconda mudança de decisão em commit de código;
- execute testes progressivamente.

### Antes do merge

- compare spec, design, tarefas, código e testes;
- use `/opsx:verify` quando disponível;
- revise o diff da spec canônica;
- rode validações determinísticas.

### Depois da implantação

- confirme rollout e comportamento operacional;
- registre exceções e rollback;
- abra nova change para evolução funcional posterior.

## Rastreabilidade suficiente

A cadeia é suficiente quando uma pessoa revisora consegue responder sem reconstruir conversas privadas:

- qual necessidade originou a mudança;
- qual comportamento foi aprovado;
- qual decisão foi tomada e por quê;
- onde está a implementação;
- qual evidência prova o resultado;
- em qual versão foi entregue.

O objetivo não é criar burocracia documental, mas reduzir a distância entre decisão e evidência.

