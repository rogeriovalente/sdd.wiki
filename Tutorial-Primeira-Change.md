# Tutorial: primeira change com OpenSpec

Este tutorial conduz uma change pequena do entendimento inicial ao arquivamento. O objetivo é aprender o fluxo completo, não cobrir todas as opções.

## Resultado esperado

Ao final, o repositório terá:

- uma proposta com intenção e escopo;
- uma delta spec com requisito e cenários;
- um desenho técnico;
- tarefas implementadas;
- evidências de verificação;
- spec canônica atualizada;
- change preservada no arquivo histórico.

## Pré-requisitos

- repositório versionado com Git;
- OpenSpec instalado e inicializado;
- assistente de código compatível configurado;
- branch de trabalho criada;
- testes do projeto executando antes da mudança.

Confira a instalação na documentação oficial, pois o comando de instalação pode variar por versão e ambiente.

## Cenário didático

Adicionaremos um endpoint de leitura de preferências:

```text
GET /api/v1/usuarios/{id}/preferencias
```

O endpoint deverá responder `200` para usuário existente e `404` para usuário inexistente.

## 1. Inicialize e examine a estrutura

Depois de `openspec init`, confirme:

```text
openspec/
├── config.yaml
├── specs/
└── changes/
```

Antes de avançar, registre em `openspec/config.yaml` o contexto estável do projeto, como stack, convenções de API, estratégia de testes e regras obrigatórias. Não coloque segredos no arquivo.

## 2. Explore a mudança quando houver incerteza

Use a ação opcional:

```text
/opsx:explore
```

Peça ao agente para localizar o padrão de controllers, tratamento de `404`, DTOs e testes existentes. A exploração deve produzir entendimento; não deve implementar nem criar uma change sem sua decisão.

Perguntas úteis:

- Qual capability existente será alterada?
- Existe contrato semelhante?
- Quais componentes e consumidores serão afetados?
- Quais riscos e requisitos não funcionais importam?
- Como provar que a entrega está correta?

## 3. Proponha a change

```text
/opsx:propose consultar-preferencias-usuario
```

Forneça contexto suficiente:

```text
Criar consulta REST das preferências de um usuário.
Manter o padrão arquitetural existente.
Responder 200 com o DTO quando o usuário existir e 404 no padrão Problem Details quando não existir.
Adicionar testes de unidade e integração.
Não alterar autenticação nem persistência.
```

O fluxo `propose` do perfil `core` normalmente cria de uma vez os artefatos necessários para implementação.

## 4. Revise os artefatos antes do código

### `proposal.md`

Verifique se contém:

- problema e motivação;
- resultado esperado;
- escopo incluído e excluído;
- impacto conhecido;
- risco e estratégia de reversão, quando aplicável.

### Delta spec

Exemplo:

```markdown
## ADDED Requirements

### Requirement: Consultar preferências do usuário
O sistema DEVE permitir consultar as preferências de um usuário existente.

#### Scenario: Usuário existente
- GIVEN que existe um usuário com o identificador informado
- WHEN o cliente solicita suas preferências
- THEN o sistema responde HTTP 200
- AND retorna as preferências no contrato definido

#### Scenario: Usuário inexistente
- GIVEN que não existe usuário com o identificador informado
- WHEN o cliente solicita suas preferências
- THEN o sistema responde HTTP 404
- AND retorna o erro no padrão Problem Details adotado pela aplicação
```

Um cenário deve expressar comportamento observável, não detalhes internos como nome de método ou tabela.

### `design.md`

Confira decisões, alternativas, impactos em segurança, observabilidade, dados, desempenho e compatibilidade. Para uma mudança simples, o design pode ser curto, mas deve explicar decisões não óbvias.

### `tasks.md`

Cada tarefa precisa ser verificável e pequena o bastante para acompanhar o progresso. Inclua testes e documentação como trabalho, não como nota opcional.

## 5. Corrija inconsistências

Se intenção e escopo continuam os mesmos, refine a change:

```text
/opsx:update consultar-preferencias-usuario
```

Explique o ajuste desejado. Revise os diffs propostos antes de aceitar. Se a mudança passou a resolver outro problema ou ganhou escopo independente, encerre a revisão e abra outra change.

## 6. Implemente

```text
/opsx:apply consultar-preferencias-usuario
```

Durante o `apply`:

1. acompanhe a execução por tarefa;
2. revise alterações de código antes de aceitá-las;
3. execute testes incrementais;
4. registre decisões novas no artefato correto;
5. use novamente `update` e depois `apply` se o plano precisar mudar.

O checkbox concluído em `tasks.md` é evidência de progresso, não prova suficiente de conformidade.

## 7. Verifique

Se o workflow expandido estiver habilitado:

```text
/opsx:verify consultar-preferencias-usuario
```

Revise três dimensões:

- **completude:** tarefas, requisitos e cenários foram atendidos;
- **correção:** comportamento e casos de borda correspondem à spec;
- **coerência:** decisões do design aparecem no código.

Complete com verificações determinísticas do projeto:

```text
build + testes + análise estática + verificação de segurança + revisão humana
```

## 8. Sincronize e arquive

`sync` é opcional e atualiza as specs canônicas sem encerrar a change:

```text
/opsx:sync consultar-preferencias-usuario
```

Depois:

```text
/opsx:archive consultar-preferencias-usuario
```

O arquivamento deve preservar os artefatos e, se necessário, oferecer a sincronização das delta specs.

## 9. Abra o Pull Request

O PR deve ligar intenção a evidências:

- change OpenSpec;
- issue ou requisito de origem;
- resumo do comportamento alterado;
- riscos e impactos;
- testes executados e seus resultados;
- decisões arquiteturais relevantes;
- plano de rollback, quando necessário.

## Critério de conclusão

Você concluiu o tutorial quando outra pessoa consegue responder, usando apenas repositório e PR:

1. Por que a mudança existe?
2. O que deveria acontecer?
3. Como foi implementada?
4. Como foi verificada?
5. Qual é agora o comportamento canônico do sistema?

## Próximos passos

- [[Adoção em projeto brownfield|Tutorial-Brownfield]]
- [[Alterar uma spec após o apply|Guia-Alterar-Spec-Apos-Apply]]
- [[Revisar change e Pull Request|Guia-Revisar-Change-e-PR]]

