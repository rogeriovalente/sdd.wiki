# Referência: padrões para fluxos e gráficos

Esta Wiki adota formatos declarativos e versionáveis para elementos visuais.

## Fluxos, estados e relações: Mermaid

Use Mermaid quando a informação principal for:

- sequência de ações;
- decisão e ramificação;
- estado e transição;
- dependência entre artefatos;
- topologia ou interação entre componentes.

Exemplo:

```mermaid
flowchart TD
    A[Proposta] --> B[Revisão]
    B -->|Ajustar| C[Update]
    C --> B
    B -->|Aprovar| D[Apply]
    D --> E[Verify]
    E --> F[Archive]
```

Boas práticas:

- mantenha poucos nós por diagrama;
- use rótulos curtos;
- explique detalhes no texto próximo;
- prefira direção vertical para fluxos extensos;
- não reproduza em diagrama o que uma tabela curta mostra melhor;
- valide a renderização no GitHub antes de publicar.

## Dados quantitativos: Vega-Lite

Use Vega-Lite quando a informação principal for uma relação numérica, como tendência, comparação, distribuição ou composição.

Exemplo de especificação para acompanhar o lead time mensal das changes:

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "description": "Lead time mediano das changes por mês",
  "data": {
    "values": [
      {"mes": "2026-07", "dias": 8.2},
      {"mes": "2026-08", "dias": 6.4},
      {"mes": "2026-09", "dias": 5.7}
    ]
  },
  "mark": {"type": "line", "point": true},
  "encoding": {
    "x": {"field": "mes", "type": "ordinal", "title": "Mês"},
    "y": {"field": "dias", "type": "quantitative", "title": "Dias"},
    "tooltip": [
      {"field": "mes", "type": "ordinal", "title": "Mês"},
      {"field": "dias", "type": "quantitative", "title": "Mediana (dias)"}
    ]
  }
}
```

Os valores acima são apenas ilustrativos e não representam métricas reais.

O pacote também contém a fonte reutilizável em `exemplos/lead-time-changes.vl.json`.

## Compatibilidade com GitHub Wiki

O GitHub renderiza diagramas Mermaid em Markdown compatível. Ele não renderiza diretamente um bloco Vega-Lite como gráfico interativo. Para publicar um gráfico Vega-Lite na Wiki:

1. mantenha a especificação `.vl.json` versionada na fonte documental ou no repositório principal;
2. gere uma saída SVG ou PNG durante o pipeline de documentação;
3. publique a imagem gerada junto à Wiki;
4. insira a imagem no Markdown e ofereça link para a especificação fonte;
5. adicione texto alternativo e, quando necessário, uma tabela com os valores.

Não converta um gráfico quantitativo em diagrama Mermaid. Mermaid representa estrutura e fluxo; Vega-Lite representa dados.

## Critério de escolha

| Necessidade | Formato |
|---|---|
| Fluxo de trabalho ou decisão | Mermaid `flowchart` |
| Estados de uma entidade | Mermaid `stateDiagram` |
| Interação temporal | Mermaid `sequenceDiagram` |
| Arquitetura e dependências | Mermaid ou modelo arquitetural apropriado |
| Tendência temporal | Vega-Lite `line` |
| Comparação de categorias | Vega-Lite `bar` |
| Distribuição | Vega-Lite `boxplot`, `histogram` ou `density` |
| Valores exatos com poucas linhas | Tabela Markdown |
