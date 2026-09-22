# Guia: governança corporativa de SDD e agentes

Este guia propõe controles mínimos para uso de OpenSpec e agentes de IA em ambientes com múltiplos times, auditoria e sistemas críticos.

## Modelo de responsabilidade

| Papel | Responsabilidade principal |
|---|---|
| Solicitante/Product Owner | Validar problema, valor, regras e prioridade |
| Analista/Especialista de domínio | Validar requisitos e cenários |
| Arquiteto | Validar impactos, decisões e aderência a padrões |
| Pessoa desenvolvedora | Implementar, testar e responder pelo código |
| QA | Avaliar estratégia, cobertura e evidências |
| Segurança | Avaliar riscos e controles quando aplicável |
| Revisor do PR | Verificar coerência ponta a ponta e qualidade do diff |
| Agente de IA | Apoiar análise e execução dentro das instruções e permissões concedidas |

O agente nunca é o responsável final nem o aprovador formal.

## Classifique as changes pelo risco

| Classe | Exemplos | Controles mínimos |
|---|---|---|
| Baixa | Correção interna, documentação, refatoração sem contrato | Change enxuta, testes e revisão por par |
| Média | Novo endpoint, regra de negócio, dependência | Spec e design revisados, testes de integração, análise de impacto |
| Alta | Autenticação, autorização, dados sensíveis, migração, integração crítica | Aprovação especializada, threat modeling, rollback, evidências ampliadas |
| Crítica | Processamento financeiro crítico, obrigação legal, indisponibilidade sistêmica | Gate formal, segregação de funções, ensaio operacional e auditoria |

## Gates recomendados

```mermaid
flowchart TD
    A[Proposta] --> B[Revisão de requisitos]
    B --> C[Revisão técnica e de risco]
    C --> D[Implementação assistida]
    D --> E[Verificação automatizada]
    E --> F[Revisão humana do PR]
    F --> G[Merge e archive]
```

Não transforme todo gate em reunião. Aprovações assíncronas e automações são preferíveis quando proporcionais ao risco.

## Política para uso de IA

Defina e versione:

- provedores e modelos autorizados;
- classificação dos dados que podem entrar em prompts;
- regras para segredos, dados pessoais e código restrito;
- permissões de ferramentas e princípio do menor privilégio;
- comandos que exigem confirmação humana;
- retenção de logs e artefatos;
- revisão obrigatória de código gerado;
- critérios de avaliação dos agentes;
- processo de resposta a incidentes de IA.

## Instruções persistentes

Centralize regras estáveis no mecanismo suportado por cada agente, como `AGENTS.md` ou arquivo equivalente. Evite copiar regras manualmente para muitos arquivos divergentes. Quando ferramentas exigirem formatos próprios, gere-os de uma fonte governada ou mantenha uma matriz explícita de equivalência.

Boas instruções são:

- específicas e verificáveis;
- hierarquizadas;
- curtas o suficiente para serem aplicadas;
- ligadas a comandos de validação reais;
- livres de credenciais;
- revisadas como código.

## Definition of Ready para `apply`

- intenção e escopo revisados;
- perguntas críticas resolvidas;
- requisitos e cenários testáveis;
- design proporcional ao risco;
- dependências e consumidores identificados;
- tarefas executáveis;
- critérios de aceitação explícitos.

## Definition of Done para `archive`

- implementação e testes concluídos;
- divergências reconciliadas;
- verificação executada;
- riscos e achados tratados;
- documentação operacional atualizada;
- specs canônicas sincronizadas;
- PR aprovado e rastreável;
- plano de implantação e rollback pronto, quando aplicável.

## Métricas úteis

Prefira indicadores de resultado:

- defeitos encontrados antes da implementação;
- retrabalho causado por requisito ambíguo;
- drift detectado antes do merge;
- lead time da change;
- tempo de revisão;
- taxa de changes reabertas;
- incidentes atribuídos a divergência entre especificação e código;
- cobertura de rastreabilidade entre requisito, teste e entrega.

Evite usar volume de prompts, tokens ou documentos como métrica de produtividade isolada.

## Auditoria mínima

Preserve no Git:

- autorias e revisões;
- change completa e data de arquivamento;
- PR, aprovações e checks;
- ADRs relacionados;
- resultado das validações relevantes;
- versão da ferramenta ou schema quando necessária para reprodução.
