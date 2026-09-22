# Referência: glossário de SDD, OpenSpec, Git e IA

## Como ler

- **Expansão:** forma por extenso da sigla, quando houver.
- **Significado:** definição operacional nesta Wiki.
- **Atribuição/origem:** área, padrão, ferramenta ou tradição que popularizou o termo. Não representa necessariamente autoria exclusiva.
- **Uso em SDD:** aplicação prática no fluxo orientado por especificações.

## SDD, requisitos, arquitetura e qualidade

| Termo | Expansão | Significado | Atribuição/origem | Uso em SDD |
|---|---|---|---|---|
| Acceptance Criteria | Critérios de aceitação | Condições verificáveis para aceitar uma entrega | Gestão ágil/engenharia de requisitos | Alimentam requisitos, cenários e revisão |
| ADR | Architecture Decision Record | Registro curto de uma decisão arquitetural, contexto e consequências | Prática de arquitetura; formato popularizado por Michael Nygard | Preserva decisões duradouras que ultrapassam uma change |
| BDD | Behavior-Driven Development | Desenvolvimento orientado por exemplos de comportamento compartilhados | Dan North e comunidade BDD | Cenários ajudam a tornar requisitos observáveis |
| Capability | Capacidade | Unidade coesa de comportamento ou valor oferecido pelo sistema | Arquitetura de negócio/software; OpenSpec | Organiza specs canônicas por domínio comportamental |
| Change | Mudança | Unidade versionada de intenção, delta, design, tarefas e histórico | OpenSpec | Delimita trabalho e rastreabilidade |
| Contract Test | Teste de contrato | Verifica compatibilidade entre produtor e consumidor | Práticas de integração e microserviços | Evidencia contratos definidos pela spec |
| Delta Spec | Especificação de delta | Documento que descreve somente o que uma change acrescenta, modifica, remove ou renomeia | OpenSpec | É incorporado à spec canônica no sync/archive |
| DoD | Definition of Done | Condições para considerar o trabalho concluído | Scrum/práticas ágeis | Define o gate antes de merge e archive |
| DoR | Definition of Ready | Condições mínimas para iniciar uma atividade | Práticas ágeis | Define prontidão para `apply` |
| Drift | Divergência | Desalinhamento entre intenção, specs, design, tarefas, testes e código | Gestão de configuração/ML e engenharia de software | Deve ser detectado por revisão e verificação |
| E2E | End-to-End | Teste que percorre um fluxo real entre seus limites relevantes | Engenharia de testes | Evidencia jornadas e integrações críticas |
| Gherkin | — | Linguagem estruturada com Feature, Scenario, Given, When e Then | Cucumber | Pode expressar cenários BDD; OpenSpec usa estrutura semelhante em Markdown |
| NFR | Non-Functional Requirement | Requisito não funcional, como desempenho, segurança ou disponibilidade | Engenharia de requisitos | Deve ser mensurável e incluído quando afetado |
| RFC | Request for Comments | Proposta submetida à discussão antes da decisão | Tradição IETF e processos de engenharia | Útil para mudanças amplas; uma change pode materializar sua execução |
| Scenario | Cenário | Exemplo de comportamento sob condições específicas | BDD/OpenSpec | Torna requisitos verificáveis |
| SDD | Spec-Driven Development | Desenvolvimento em que uma especificação revisável orienta implementação e validação | Movimento contemporâneo de engenharia assistida por IA; não há uma única autoridade | É o modelo central desta Wiki |
| SoT | Source of Truth | Fonte de verdade escolhida para um tipo de informação | Gestão de dados/configuração | `openspec/specs/` representa o comportamento canônico declarado |
| Spec | Specification | Descrição precisa de comportamento, restrições e critérios | Engenharia de software e requisitos | Contrato que orienta código e validação |
| TDD | Test-Driven Development | Ciclo de teste antes do código: red, green, refactor | Kent Beck e comunidade XP | Complementa SDD no nível de implementação |
| Traceability | Rastreabilidade | Capacidade de navegar entre origem, requisito, decisão, código, teste e entrega | Engenharia de requisitos e compliance | Permite auditoria e análise de impacto |
| UAT | User Acceptance Testing | Validação da solução por usuários ou representantes de negócio | Engenharia de software/QA | Confirma valor e adequação do comportamento |

## OpenSpec e workflow

| Termo | Expansão | Significado | Atribuição/origem | Uso em SDD |
|---|---|---|---|---|
| `apply` | — | Ação que implementa tarefas da change | OpenSpec/OPSX | Transforma plano em código e testes |
| `archive` | — | Ação que finaliza e preserva uma change | OpenSpec/OPSX | Fecha o ciclo e mantém trilha histórica |
| `bulk-archive` | — | Arquivamento de múltiplas changes com tratamento de conflitos | OpenSpec/OPSX expandido | Útil em trabalho paralelo |
| `continue` | — | Criação do próximo artefato permitido | OpenSpec/OPSX expandido | Planejamento incremental |
| `core` | Perfil principal | Perfil padrão com ações essenciais | OpenSpec | Define comandos disponíveis por padrão |
| `explore` | — | Investigação sem compromisso imediato com implementação | OpenSpec/OPSX | Reduz incerteza antes ou durante a change |
| `ff` | Fast Forward | Geração dos artefatos de planejamento pendentes | OpenSpec/OPSX expandido | Acelera uma change já compreendida |
| Main Spec | Especificação canônica | Estado vigente do comportamento em `openspec/specs/` | OpenSpec | Referência do que o sistema deve fazer agora |
| OpenSpec | — | Framework leve e aberto para desenvolvimento orientado por specs com agentes | Projeto Fission-AI/OpenSpec | Implementação de referência desta Wiki |
| OPSX | OpenSpec Experience/commands | Namespace e experiência de ações do workflow, como `/opsx:propose` | OpenSpec | Interface usada pelo agente de código |
| `propose` | — | Criação da change e dos artefatos para implementação | OpenSpec/OPSX | Formaliza intenção, comportamento, design e tarefas |
| Schema | Esquema | Define tipos, dependências e templates de artefatos | OpenSpec | Permite customizar o workflow |
| `sync` | — | Incorporação do delta na spec canônica sem arquivar | OpenSpec/OPSX | Atualiza a baseline para trabalho paralelo ou revisão |
| `update` | — | Revisão coerente dos artefatos existentes | OpenSpec/OPSX | Ajusta o plano após aprendizado |
| `verify` | — | Comparação entre implementação e artefatos | OpenSpec/OPSX expandido | Detecta falta, incorreção e incoerência |

## Git, GitHub e colaboração

| Termo | Expansão | Significado | Atribuição/origem | Uso em SDD |
|---|---|---|---|---|
| Branch | Ramificação | Linha de desenvolvimento isolada no Git | Git | Isola código e artefatos de uma change |
| CI | Continuous Integration | Integração frequente com validações automatizadas | Práticas de engenharia; termo popularizado na comunidade XP | Executa gates objetivos do PR |
| CD | Continuous Delivery/Deployment | Entrega ou implantação contínua | DevOps/engenharia de entrega | Leva mudanças verificadas aos ambientes |
| Commit | — | Snapshot versionado com autoria e mensagem | Git | Registra evolução atômica de artefatos e código |
| Diff | Difference | Comparação entre versões | Sistemas de controle de versão | Base da revisão de spec e implementação |
| Fork | — | Cópia independente de um repositório | Git hosting | Permite contribuição sem acesso direto ao original |
| Git | — | Sistema distribuído de controle de versão | Criado por Linus Torvalds e comunidade | Preserva histórico e rastreabilidade |
| GitHub Wiki | — | Wiki versionada associada a um repositório GitHub | GitHub | Canal de publicação deste material |
| Issue | Questão/item de trabalho | Registro de problema, necessidade ou tarefa | Sistemas de issue tracking; GitHub/GitLab | Pode ser a origem rastreável de uma change |
| Merge | Mesclagem | Integração de históricos ou alterações | Git | Incorpora uma entrega revisada |
| MR | Merge Request | Solicitação de integração de uma branch | GitLab e outras plataformas | Equivalente funcional comum ao PR |
| PR | Pull Request | Solicitação para revisar e integrar mudanças de uma branch | GitHub; conceito derivado de workflows Git | Reúne diff, discussão, checks e aprovação da change |
| Rebase | — | Reaplicação de commits sobre outra base | Git | Atualiza a base; exige cuidado com histórico compartilhado |
| Repository | Repositório | Conjunto versionado de arquivos e histórico | Git/SCM | Hospeda specs, changes, código e evidências |
| Review | Revisão | Avaliação técnica e colaborativa de uma mudança | Práticas de engenharia/Git hosting | Gate humano de coerência e qualidade |
| SHA | Secure Hash Algorithm | Identificador derivado do conteúdo de objetos Git | NIST; usado pelo Git | Identifica versões e evidências com precisão |
| Tag | Etiqueta | Referência nomeada, normalmente para uma versão | Git | Marca releases relacionadas às specs vigentes |
| Trunk-based Development | Desenvolvimento baseado em tronco | Integração frequente em branch principal com branches curtas | Prática moderna de entrega | Favorece changes pequenas e sincronização frequente |

## IA generativa e agentes

| Termo | Expansão | Significado | Atribuição/origem | Uso em SDD |
|---|---|---|---|---|
| Agent | Agente | Sistema que combina modelo, instruções e ferramentas para executar um workflow em loop | Campo de IA; uso moderno por plataformas de agentes | Explora, redige, implementa e verifica sob supervisão |
| Agentic Workflow | Workflow agêntico | Processo em que um agente planeja e executa múltiplas ações | Engenharia de agentes | Automatiza partes controladas do ciclo SDD |
| Alignment | Alinhamento | Adequação do comportamento do sistema de IA a objetivos e restrições | Segurança e pesquisa em IA | Reduz ações incompatíveis com intenção e política |
| AI | Artificial Intelligence | Sistemas capazes de executar tarefas associadas à inteligência | Ciência da computação | Categoria ampla que inclui modelos e agentes |
| AI-assisted Development | Desenvolvimento assistido por IA | Uso de IA como apoio, mantendo decisão e responsabilidade humanas | Prática contemporânea | Modelo recomendado para SDD corporativo |
| Autonomous Agent | Agente autônomo | Agente com maior liberdade para decidir e agir sem confirmação a cada passo | Engenharia de agentes | Exige limites, auditoria e permissões proporcionais ao risco |
| Chain of Thought | Cadeia de pensamento | Raciocínio interno ou explícito em etapas; não deve ser tratado como evidência confiável por si só | Pesquisa em LLMs | Prefira decisões, diffs, testes e justificativas verificáveis |
| Context | Contexto | Informações disponíveis ao modelo numa execução | LLMs e sistemas conversacionais | Inclui specs, código, instruções e histórico relevante |
| Context Engineering | Engenharia de contexto | Seleção, estruturação e entrega de contexto útil a modelos | Prática emergente em sistemas com LLM | Mantém o agente focado e reduz suposições |
| Context Window | Janela de contexto | Limite de conteúdo que o modelo considera numa execução | Arquitetura de LLMs | Motiva changes coesas e contexto progressivo |
| Evals | Evaluations | Avaliações sistemáticas de qualidade e comportamento de IA | Pesquisa e engenharia de IA | Medem se agente e prompts atendem critérios |
| Foundation Model | Modelo fundacional | Modelo amplo treinado em grande escala e adaptável a tarefas | Termo acadêmico/indústria de IA | Base para assistentes e agentes |
| GenAI | Generative AI | IA que produz conteúdo, código, imagens ou outros dados | Campo de IA generativa | Gera rascunhos e implementações que exigem validação |
| Grounding | Fundamentação | Vinculação da resposta a fontes, dados ou ferramentas verificáveis | Sistemas de IA/RAG | Reduz afirmações inventadas sobre código e requisitos |
| Guardrail | Barreira de proteção | Controle que valida, limita ou bloqueia entrada, ferramenta ou saída | Segurança/engenharia de agentes | Impõe políticas durante o workflow |
| Hallucination | Alucinação | Conteúdo plausível, mas não sustentado por evidência | Pesquisa e uso de IA generativa | Deve virar pergunta ou ser verificado, nunca requisito implícito |
| Handoff | Transferência | Delegação do controle a outro agente especializado | Padrões multiagente | Divide trabalho mantendo contexto e responsabilidade explícitos |
| HITL | Human in the Loop | Participação humana em decisão, supervisão ou aprovação | Sistemas sociotécnicos/ML | Mantém gates humanos em ações de risco |
| Instruction | Instrução | Regra que orienta o comportamento do modelo ou agente | Sistemas de LLM | Define limites, padrões e validações do repositório |
| LLM | Large Language Model | Modelo de linguagem de grande escala | Pesquisa em NLP/IA | Motor de muitos assistentes e agentes de código |
| MCP | Model Context Protocol | Protocolo aberto para conectar aplicações de IA a ferramentas e fontes de contexto | Introduzido pela Anthropic; ecossistema aberto | Integra agentes a sistemas sob controles explícitos |
| Memory | Memória | Mecanismo que preserva informação entre interações | Sistemas de agentes | Ajuda continuidade, mas não substitui artefatos versionados |
| Model | Modelo | Componente treinado que produz inferências a partir de entradas | Machine Learning | Deve ser selecionado por qualidade, custo, latência e risco |
| Multi-agent System | Sistema multiagente | Vários agentes coordenados por gerente ou handoffs | IA distribuída/engenharia de agentes | Útil quando especialização compensa complexidade adicional |
| Orchestration | Orquestração | Coordenação de modelos, ferramentas, estados e agentes | Sistemas distribuídos/engenharia de agentes | Controla sequência, condições de saída e tratamento de falhas |
| Prompt | — | Entrada textual ou multimodal que orienta o modelo | IA generativa | Expressa uma solicitação; não substitui uma spec governada |
| Prompt Injection | Injeção de prompt | Instrução maliciosa ou não confiável que tenta alterar o comportamento do agente | Segurança de LLMs | Exige isolamento de fontes, permissões e validação |
| RAG | Retrieval-Augmented Generation | Geração apoiada por recuperação de fontes externas | Pesquisa em NLP/IA | Fornece documentação e código relevantes ao contexto |
| Reasoning Model | Modelo de raciocínio | Modelo otimizado para problemas de múltiplas etapas | Indústria/pesquisa em IA | Útil para análise e planejamento; saída ainda requer evidência |
| Session | Sessão | Unidade de interação e estado entre usuário, agente e ferramentas | Sistemas conversacionais/agentes | Não é trilha permanente; decisões devem ir ao repositório |
| Skill | Habilidade | Pacote reutilizável de instruções, recursos ou procedimentos para um agente | Ecossistemas de agentes | Padroniza tarefas especializadas |
| Tool | Ferramenta | Função, API ou aplicação que o agente pode invocar | Engenharia de agentes | Permite ler, testar, editar e consultar sistemas |
| Tool Call | Chamada de ferramenta | Solicitação estruturada do modelo a uma ferramenta | Function calling/agentes | Deve respeitar permissões, validação e auditoria |
| Token | — | Unidade de texto processada por um modelo | NLP/LLMs | Afeta contexto, custo e latência; não mede valor entregue |

## Segurança, operação e governança

| Termo | Expansão | Significado | Atribuição/origem | Uso em SDD |
|---|---|---|---|---|
| Audit Trail | Trilha de auditoria | Registro ordenado de ações, decisões e alterações | Governança e compliance | Git, PRs e archive preservam evidências |
| Least Privilege | Menor privilégio | Conceder somente o acesso necessário pelo tempo necessário | Segurança da informação | Limita ferramentas e credenciais do agente |
| PII | Personally Identifiable Information | Informação que identifica ou pode identificar pessoa | Privacidade e proteção de dados | Não deve ser enviada a modelos sem base e controles adequados |
| RBAC | Role-Based Access Control | Controle de acesso baseado em papéis | Segurança da informação | Restringe repositórios, ferramentas e ações |
| Rollback | Reversão | Retorno seguro a uma versão anterior | Operação e entrega | Deve ser planejado em changes de risco |
| SBOM | Software Bill of Materials | Inventário de componentes e dependências de software | Segurança da cadeia de suprimentos | Evidencia dependências introduzidas pela change |
| SAST | Static Application Security Testing | Análise de segurança sem executar a aplicação | AppSec | Gate automatizado no CI |
| SCA | Software Composition Analysis | Análise de componentes, licenças e vulnerabilidades | AppSec/supply chain | Avalia dependências novas ou atualizadas |
| Threat Modeling | Modelagem de ameaças | Identificação estruturada de ativos, ameaças e controles | Segurança de software | Obrigatório conforme criticidade da change |

## Termos frequentemente confundidos

| Não confunda | Distinção |
|---|---|
| Spec e prompt | Spec é um artefato versionado e revisável; prompt é uma entrada de execução |
| Change e PR | Change descreve intenção e comportamento; PR é o mecanismo de revisão e integração do diff |
| Scenario e test case | Cenário descreve comportamento; caso de teste adiciona dados, preparação e mecanismo de execução |
| Design e ADR | Design pertence à solução daquela change; ADR preserva decisão arquitetural duradoura |
| `sync` e `archive` | `sync` atualiza specs e mantém a change ativa; `archive` finaliza e preserva a change |
| Agente e modelo | Modelo gera inferências; agente combina modelo, instruções, ferramentas e loop de execução |
| Memória e fonte de verdade | Memória ajuda continuidade; Git/spec canônica sustenta auditoria e colaboração |

