# Guia: alterar uma spec após o `apply`

Use este guia quando a implementação já começou ou terminou, mas um artefato da change precisa ser alterado.

## Resposta curta

**Não é automaticamente necessário criar outra change depois do `apply`.** No workflow atual do OpenSpec, os artefatos podem ser refinados enquanto a change permanece ativa. Use `/opsx:update` para manter os artefatos coerentes e depois `/opsx:apply` para alinhar o código.

Crie outra change quando a revisão representar **outro intento**, **outro resultado de negócio** ou um **escopo independente** que mereça aprovação e rastreabilidade próprias.

## Árvore de decisão

```mermaid
flowchart TD
    A[Alteração descoberta] --> B{Change já foi arquivada?}
    B -->|Não| C{Mesmo problema e resultado?}
    C -->|Sim| D{É refinamento coerente do escopo?}
    D -->|Sim| E[update e depois apply]
    D -->|Não| F[Nova change]
    C -->|Não| F
    B -->|Sim| G{Só correção editorial?}
    G -->|Sim| H[Corrigir via PR documental]
    G -->|Não| F
```

## Atualize a change existente quando

- o intento permanece o mesmo;
- a implementação revelou um caso de borda;
- a abordagem técnica precisa de ajuste, mas o resultado não mudou;
- o escopo foi reduzido para entregar um MVP coerente;
- requisitos, design e tarefas precisam ser reconciliados;
- a change ainda está ativa, mesmo que parte ou todo o código já tenha sido implementado.

Exemplo:

```text
Objetivo original: persistir a preferência de tema.
Descoberta: localStorage não atende à política; será usado cookie seguro.
Decisão: atualizar design e tarefas da mesma change, pois o intento permanece.
```

Procedimento:

```text
/opsx:update <change> - descreva o aprendizado e o ajuste
/opsx:apply <change>
/opsx:verify <change>  # quando habilitado
```

## Abra uma nova change quando

- o problema a resolver mudou;
- o resultado de negócio é novo;
- surgiu uma capability independente;
- a mudança exige aprovação, rollout ou rollback próprios;
- o novo escopo pode ser entregue ou revertido separadamente;
- a change original já foi arquivada e a alteração muda comportamento;
- reescrever a change apagaria uma decisão histórica relevante.

Exemplo:

```text
Change original: autenticação com usuário e senha.
Nova necessidade: autenticação corporativa OIDC e federação de identidade.
Decisão: nova change, pois há novo contrato, riscos e estratégia de migração.
```

## Situações limítrofes

| Situação | Tratamento recomendado |
|---|---|
| Typo sem efeito semântico | Correção editorial na mesma change ou PR documental |
| Exemplo adicional que apenas esclarece regra existente | Atualizar a mesma spec |
| Novo cenário necessário para completar requisito original | Atualizar change ativa; reexecutar `apply` e testes |
| Alteração de contrato público | Nova change, salvo se ainda fizer parte explícita da change ativa e não aprovada |
| Nova regra de negócio | Geralmente nova change |
| Troca interna de biblioteca sem mudança de comportamento | Mesma change se descoberta durante a execução; change técnica própria se posterior |
| Change arquivada com erro factual | Corrigir a fonte de verdade; preservar histórico e explicar no PR |
| Change arquivada e novo comportamento | Nova change |

## Cuidado com specs já sincronizadas

`/opsx:sync` atualiza as specs canônicas, mas mantém a change ativa. Se o delta mudar depois da sincronização:

1. atualize os artefatos;
2. verifique o impacto sobre a spec canônica;
3. execute novamente a sincronização de forma consciente;
4. revise o diff para impedir duplicações ou perda de requisitos;
5. só então arquive.

## Evidência no PR

Registre:

- o aprendizado que causou a revisão;
- quais artefatos mudaram;
- por que a change continuou a mesma ou por que outra foi criada;
- como o código foi realinhado;
- quais testes ou verificações foram repetidos.

## Regra de bolso

> Mesmo intento, execução refinada: atualize. Intento ou valor novo: nova change.

