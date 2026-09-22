# Explicação: SDD e práticas relacionadas

SDD não substitui TDD, BDD, ADRs, gestão de produto ou revisão de código. Ele cria uma camada de alinhamento que conecta essas práticas.

## A ideia central

No desenvolvimento tradicional assistido por IA, um prompt pode gerar código antes que intenção, comportamento e critérios estejam estabilizados. SDD desloca o compromisso principal para um artefato revisável: primeiro se busca concordância sobre o que deve mudar; depois se implementa e verifica.

```mermaid
flowchart TD
    A[Necessidade] --> B[Spec e cenários]
    B --> C[Design e decisões]
    C --> D[Tarefas]
    D --> E[Código e testes]
    E --> F[Verificação]
    F --> G[Spec canônica]
```

## Relação entre práticas

| Prática | Foco | Unidade típica | Como complementa SDD |
|---|---|---|---|
| Gestão de produto | Valor e prioridade | problema, objetivo, backlog | Dá origem e prioridade à change |
| Engenharia de requisitos | Precisão e rastreabilidade | requisito | Fortalece specs e critérios |
| BDD | Entendimento compartilhado do comportamento | exemplo/cenário | Torna requisitos concretos e testáveis |
| TDD | Design incremental pelo teste | teste unitário e ciclo red-green-refactor | Guia implementação interna |
| ADR | Decisão arquitetural duradoura | decisão | Preserva contexto além da change |
| SDD | Alinhamento de intenção à implementação | spec/change | Integra comportamento, plano, execução e verificação |
| CI/CD | Validação e entrega automatizadas | pipeline | Produz evidência objetiva e promove versões |

## Spec não é documentação posterior

Uma spec SDD é usada para:

- negociar entendimento;
- limitar escopo;
- orientar desenho e tarefas;
- direcionar testes;
- revisar código;
- detectar drift;
- formar a descrição canônica do sistema.

Se for escrita apenas depois do código, perde boa parte do valor preventivo.

## SDD não é waterfall em miniatura

Uma interpretação rígida — “terminar toda documentação e nunca voltar” — contradiz o workflow fluido do OpenSpec. Artefatos constroem uns sobre os outros e podem ser revistos conforme surgem evidências. A diferença é que o aprendizado é incorporado deliberadamente, em vez de deixar código e intenção divergirem silenciosamente.

## O papel do comportamento observável

Specs são mais duráveis quando descrevem o que usuários, consumidores ou operadores conseguem observar. Detalhes internos pertencem ao design ou ao código.

Compare:

```text
Frágil: O UsuarioService deve chamar PreferenciaRepository.findById().
Durável: Ao consultar um usuário inexistente, a API deve responder HTTP 404 no contrato padronizado.
```

O primeiro texto quebra com refatorações internas; o segundo continua útil como contrato.

## Quando o SDD agrega mais valor

- requisitos ambíguos ou sujeitos a interpretação;
- mudanças com vários consumidores;
- equipes distribuídas;
- uso intensivo de agentes de código;
- sistemas regulados ou auditáveis;
- projetos brownfield com documentação fragmentada;
- mudanças arquiteturais e integrações.

Para alterações triviais, uma change proporcional e curta é preferível a uma cerimônia pesada.

