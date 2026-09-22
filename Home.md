# SDD e OpenSpec

> Guia corporativo para desenvolvimento orientado por especificações com apoio de IA e agentes.

Esta Wiki apresenta conceitos, práticas, referências e decisões de governança para adotar **Spec-Driven Development (SDD)** com **OpenSpec**. O conteúdo foi organizado pelo framework **Diátaxis**, separando aprendizagem, execução, consulta e compreensão.

**Público-alvo:** arquitetos, pessoas desenvolvedoras, analistas, QAs, líderes técnicos, revisores e responsáveis por governança.

**Revisão editorial:** 22 de setembro de 2026.

## Comece pelo que você precisa

<table>
<tr>
<th width="50%">Tutoriais</th>
<th width="50%">Guias práticos (How-to)</th>
</tr>
<tr>
<td>
<p><br/>Aprenda passo a passo:
<br/><br/><a href="Tutorial-Primeira-Change">Criar e executar a primeira change com OpenSpec</a>.
<br/><br/><a href="Tutorial-Brownfield">Introduzir OpenSpec em um sistema existente (brownfield)</a>.
</p>
</td>
<td>
<p><br/>Resolva tarefas específicas:
<br/><br/><a href="Guia-Alterar-Spec-Apos-Apply">Alterar uma spec depois do <code>apply</code></a>.
<br/><br/><a href="Guia-Revisar-Change-e-PR">Revisar uma change e seu Pull Request antes do merge</a>.
<br/><br/><a href="Guia-Governanca-Corporativa">Definir regras de governança corporativa</a>.
</p>
</td>
</tr>
<tr>
<th width="50%">Explicações e conceitos</th>
<th width="50%">Referências</th>
</tr>
<tr>
<td>
<p><br/>Entenda fundamentos e decisões:
<br/><br/><a href="Explicacao-SDD-e-Praticas-Relacionadas">Relação entre SDD, BDD, TDD e ADR</a>.
<br/><br/><a href="Explicacao-IA-e-Agentes">IA, agentes e engenharia de contexto no SDD</a>.
<br/><br/><a href="Explicacao-Rastreabilidade-e-Drift">Rastreabilidade e prevenção de drift</a>.
</p>
</td>
<td>
<p><br/>Consulte informações técnicas:
<br/><br/><a href="Referencia-Workflow-e-Comandos">Workflow, comandos e artefatos do OpenSpec</a>.
<br/><br/><a href="Referencia-Glossario">Glossário de SDD, Git, IA e agentes</a>.
<br/><br/><a href="Referencia-Padroes-Visuais">Padrões para fluxos Mermaid e gráficos Vega-Lite</a>.
</p>
</td>
</tr>
</table>

## O mapa Diátaxis desta Wiki

| Quadrante | Responde a | Natureza | Conteúdo desta Wiki |
|---|---|---|---|
| Tutorial | “Como aprendo?” | Aprendizagem orientada | Primeira change; adoção brownfield |
| Guia prático | “Como realizo esta tarefa?” | Ação orientada a objetivo | Atualizar specs; revisar PR; governança |
| Referência | “Qual é a informação exata?” | Consulta técnica | Workflow, comandos, estrutura e glossário |
| Explicação | “Por que funciona assim?” | Compreensão conceitual | Relação entre práticas; agentes; drift |

## Fluxo recomendado

```mermaid
flowchart TD
    A[Ideia ou problema] --> B{Está claro?}
    B -->|Não| C[explore]
    B -->|Sim| D[propose]
    C --> D
    D --> E[Revisão humana]
    E -->|Refinar| F[update]
    F --> E
    E -->|Aprovado| G[apply]
    G --> H{Plano mudou?}
    H -->|Sim| F
    H -->|Não| I[verify quando habilitado]
    I --> J[sync opcional]
    J --> K[archive]
```

O OpenSpec trata os comandos como ações, não como fases irreversíveis. Durante a implementação, aprendizados podem levar à atualização coerente dos artefatos. O limite de governança é o **intento**: se o problema e o resultado pretendido mudaram materialmente, abra outra change.

## Princípios adotados

1. A especificação descreve comportamento observável; não é apenas um prompt descartável.
2. A change é a unidade de intenção, revisão, implementação e auditoria.
3. Código, testes e documentação devem convergir para a mesma intenção.
4. IA acelera análise e execução, mas não substitui responsabilidade humana.
5. Mudanças relevantes passam por revisão e evidências verificáveis.
6. Specs canônicas descrevem o estado atual; changes arquivadas preservam a evolução.
7. Regras corporativas ficam versionadas no repositório e são aplicadas consistentemente.

## Escopo e limitações

Esta Wiki usa OpenSpec como implementação de referência de SDD, mas distingue os conceitos gerais das convenções específicas da ferramenta. Comandos e perfis podem mudar entre versões; confira a versão instalada e a [documentação oficial do OpenSpec](https://github.com/Fission-AI/OpenSpec/tree/main/docs).

## Fontes principais

- [OpenSpec — repositório oficial](https://github.com/Fission-AI/OpenSpec)
- [OpenSpec — Getting Started](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md)
- [OpenSpec — Workflows](https://github.com/Fission-AI/OpenSpec/blob/main/docs/workflows.md)
- [OpenSpec — Commands](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md)
- [Diátaxis](https://diataxis.fr/)
- [GitHub Docs — Wikis](https://docs.github.com/communities/documenting-your-project-with-wikis)
- [OpenAI — A practical guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)
