# Referência: workflow e comandos do OpenSpec

Esta página descreve o modelo disponível na documentação oficial consultada em 22 de setembro de 2026. Confirme a versão instalada antes de automatizar comandos.

## Perfis de workflow

### Perfil `core` — padrão

| Comando | Finalidade | Altera código? |
|---|---|---|
| `/opsx:explore` | Investigar ideias, requisitos e código antes de se comprometer com uma change | Não deveria implementar |
| `/opsx:propose` | Criar a change e gerar os artefatos de planejamento necessários | Não |
| `/opsx:apply` | Implementar as tarefas da change | Sim |
| `/opsx:update` | Revisar artefatos existentes e reconciliá-los | Não |
| `/opsx:sync` | Incorporar delta specs às specs canônicas sem arquivar | Specs apenas |
| `/opsx:archive` | Finalizar e mover a change ao arquivo, oferecendo sync quando necessário | Specs e estrutura da change |

Fluxo típico:

```text
explore (opcional) → propose → apply → sync (opcional) → archive
```

`update` pode ser usado quando o aprendizado exigir revisão do plano.

### Workflow expandido — seleção personalizada

| Comando | Finalidade |
|---|---|
| `/opsx:new` | Criar o esqueleto de uma change |
| `/opsx:continue` | Criar o próximo artefato permitido pelas dependências |
| `/opsx:ff` | Criar de uma vez os artefatos de planejamento pendentes |
| `/opsx:verify` | Comparar implementação e artefatos quanto a completude, correção e coerência |
| `/opsx:bulk-archive` | Arquivar várias changes e tratar conflitos entre specs |
| `/opsx:onboard` | Executar uma experiência guiada do workflow |

O perfil expandido é habilitado pela configuração de perfil seguida da atualização da integração do projeto, conforme a documentação da versão instalada.

## Semântica das ações principais

### `propose`

Cria `openspec/changes/<nome>/` e, no schema `spec-driven`, gera proposta, delta specs, design e tarefas até a change ficar pronta para `apply`.

### `apply`

Lê as tarefas, implementa progressivamente e atualiza seus checkboxes. Pode retomar trabalho interrompido. Para mudanças paralelas, informe explicitamente o nome da change.

### `update`

Edita apenas artefatos de planejamento existentes, confirma alterações e busca coerência em ambas as direções. Não cria artefatos ausentes nem modifica código. Após atualizar uma change já implementada, execute `apply` novamente.

### `verify`

Quando habilitado, busca evidências no código e avalia:

| Dimensão | Pergunta |
|---|---|
| Completude | Tudo que foi planejado está implementado e coberto? |
| Correção | A implementação satisfaz intenção e casos de borda? |
| Coerência | Decisões e padrões do design aparecem no código? |

O resultado do agente complementa; não substitui build, testes e controles determinísticos.

### `sync`

Aplica `ADDED`, `MODIFIED`, `REMOVED` e `RENAMED` às specs canônicas, preservando conteúdo não mencionado. A change continua ativa. Use quando outras changes dependem da nova baseline ou quando quiser revisar o merge antes do archive.

### `archive`

Verifica artefatos e tarefas, oferece sincronização e move a change para:

```text
openspec/changes/archive/YYYY-MM-DD-<nome>/
```

O archive pode advertir sobre tarefas incompletas sem necessariamente bloquear. A governança do time deve definir gates adicionais.

## Estrutura padrão

```text
openspec/
├── config.yaml
├── specs/
│   └── <capability>/
│       └── spec.md
└── changes/
    ├── <change-name>/
    │   ├── proposal.md
    │   ├── design.md
    │   ├── tasks.md
    │   └── specs/
    │       └── <capability>/
    │           └── spec.md
    └── archive/
        └── YYYY-MM-DD-<change-name>/
```

## Artefatos

| Artefato | Pergunta principal | Conteúdo esperado |
|---|---|---|
| `proposal.md` | Por que e o quê? | intenção, problema, escopo, impacto e abordagem em alto nível |
| delta `spec.md` | Qual comportamento muda? | requisitos e cenários classificados por tipo de delta |
| `design.md` | Como e por que desta forma? | decisões técnicas, alternativas, riscos e migração |
| `tasks.md` | Qual trabalho será executado? | unidades verificáveis de implementação, teste e documentação |
| spec canônica | Como o sistema deve se comportar agora? | requisitos vigentes, sem narrativa temporal desnecessária |

## Operadores de delta

| Seção | Efeito no `sync`/`archive` |
|---|---|
| `## ADDED Requirements` | Acrescenta requisitos novos |
| `## MODIFIED Requirements` | Substitui a versão correspondente; inclua o conteúdo completo que deve permanecer |
| `## REMOVED Requirements` | Remove requisitos existentes |
| `## RENAMED Requirements` | Renomeia requisito conforme a sintaxe suportada |

## Linguagem normativa

Use termos normativos com consistência:

| Termo | Interpretação recomendada |
|---|---|
| DEVE / MUST / SHALL | Obrigatório para conformidade |
| NÃO DEVE / MUST NOT / SHALL NOT | Proibido |
| DEVERIA / SHOULD | Recomendado; exceção precisa de justificativa |
| PODE / MAY | Permitido ou opcional |

Não use maiúsculas normativas apenas para dar ênfase editorial.

## Fontes oficiais

- [Getting Started](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md)
- [OPSX Workflow](https://github.com/Fission-AI/OpenSpec/blob/main/docs/opsx.md)
- [Workflows](https://github.com/Fission-AI/OpenSpec/blob/main/docs/workflows.md)
- [Commands](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md)

