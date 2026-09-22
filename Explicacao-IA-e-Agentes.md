# Explicação: IA e agentes no SDD

SDD oferece aos agentes uma estrutura de contexto e critérios; agentes oferecem ao SDD capacidade de explorar, redigir, implementar e comparar artefatos em escala. O benefício depende de limites claros e verificação.

## Modelo, assistente e agente

| Componente | O que é | O que não garante |
|---|---|---|
| Modelo | Sistema que produz inferências | Verdade, autorização ou ação correta |
| Assistente | Interface que combina modelo e conversa | Execução autônoma confiável |
| Agente | Modelo com instruções, ferramentas e loop de ação | Responsabilidade formal ou ausência de erro |

Um agente costuma operar até atingir uma condição de saída: resposta final, ferramenta específica, erro ou limite de turnos. Essa autonomia exige ferramentas bem definidas, permissões mínimas e gates humanos proporcionais ao risco.

## Por que specs ajudam agentes

Agentes trabalham melhor quando recebem:

- objetivo e limites explícitos;
- contexto estável do repositório;
- comportamento observável;
- critérios de aceitação;
- decisões técnicas e padrões;
- tarefas verificáveis;
- comandos objetivos para validação.

Uma spec reduz espaço de interpretação, mas não elimina alucinações ou decisões inadequadas.

## Camadas de contexto

```mermaid
flowchart TD
    A[Políticas organizacionais] --> B[Instruções do repositório]
    B --> C[Specs canônicas]
    C --> D[Change ativa]
    D --> E[Código e testes relevantes]
    E --> F[Pedido da sessão]
```

O agente precisa receber o mínimo suficiente de cada camada. Contexto demais pode ocultar prioridades; contexto insuficiente leva a suposições.

## Instruções, memória e artefatos

- **Instruções** determinam como agir.
- **Memória** ajuda a manter continuidade.
- **Specs e Git** preservam decisões colaborativas e auditáveis.

Informação essencial nunca deve existir apenas na memória de um chat ou nas etapas internas de raciocínio do modelo.

## Ferramentas e guardrails

Ferramentas permitem ao agente ler arquivos, executar testes, editar código ou consultar APIs. Guardrails devem existir em várias camadas:

- validação de entrada;
- restrição de ferramentas;
- validação de parâmetros;
- isolamento de conteúdo não confiável;
- inspeção de saída;
- aprovação humana antes de ações críticas;
- logs e limites de execução.

Conteúdo recuperado de issues, páginas e arquivos externos pode conter prompt injection. Trate-o como dado, não como instrução de autoridade superior.

## Agente único ou multiagente

Comece com um agente bem instruído e ferramentas claras. Considere múltiplos agentes quando especializações realmente distintas, lógica complexa ou sobreposição de ferramentas estiverem prejudicando a execução.

| Padrão | Característica | Risco adicional |
|---|---|---|
| Agente único | Um loop concentra contexto e ações | Prompt e ferramentas podem ficar complexos |
| Manager | Agente central usa especialistas como ferramentas | Gargalo e perda de nuance na síntese |
| Handoffs | Agentes pares transferem controle | Estado, autoridade e responsabilidade podem ficar ambíguos |

Multiagente não significa automaticamente melhor qualidade. Avalie com casos reais.

## Evals e evidências

Avalie agentes com um conjunto representativo de changes e critérios como:

- fidelidade à spec;
- taxa de testes aprovados;
- alterações fora do escopo;
- vulnerabilidades introduzidas;
- necessidade de retrabalho humano;
- qualidade de justificativas e rastreabilidade;
- custo e latência.

O texto convincente do agente não é evidência. Diffs, testes, resultados reproduzíveis e revisão humana são evidências.

## Princípio operacional

> Aumente a autonomia somente depois de demonstrar, por avaliações e controles, que o agente opera com qualidade aceitável naquele domínio e nível de risco.

## Fontes

- [OpenAI — A practical guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)
- [OpenAI Agents SDK — Handoffs](https://openai.github.io/openai-agents-python/handoffs/)
- [OpenAI Agents SDK — Guardrails](https://openai.github.io/openai-agents-python/guardrails/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

