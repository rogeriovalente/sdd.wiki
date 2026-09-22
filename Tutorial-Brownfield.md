# Tutorial: adoção em projeto brownfield

Este tutorial mostra como introduzir SDD em um sistema existente sem tentar especificar retroativamente toda a aplicação.

## Objetivo

Adotar OpenSpec de modo incremental, começando pela próxima mudança relevante e criando specs canônicas confiáveis ao redor das áreas tocadas.

## 1. Escolha uma mudança-piloto

Prefira uma mudança:

- pequena ou média;
- com comportamento observável;
- representativa da arquitetura real;
- com pessoas de negócio e técnicas disponíveis para revisão;
- sem prazo emergencial;
- com testes viáveis.

Evite como piloto uma migração transversal de grande escala ou um domínio sem responsável.

## 2. Registre o contexto estável

No `openspec/config.yaml`, descreva apenas fatos e regras duráveis:

```yaml
schema: spec-driven

context: |
  Stack: linguagem, framework e gerenciador de dependências adotados pelo projeto.
  APIs: REST/JSON, versionadas sob /api/v1.
  Erros: formato padronizado pelo projeto.
  Testes: unidade, integração e contratos quando aplicável.
  Implantação: plataforma definida pela organização.

rules:
  proposal:
    - Identificar sistemas e equipes impactados.
    - Declarar explicitamente o que fica fora do escopo.
  specs:
    - Escrever cenários em Given/When/Then.
    - Evitar detalhes internos de implementação.
  design:
    - Avaliar segurança, observabilidade e rollback.
```

Adapte nomes de seções e regras à versão instalada. Não duplique manuais inteiros: use links para padrões corporativos versionados.

## 3. Faça exploração orientada

Use `/opsx:explore` para mapear apenas o contexto necessário à change:

- fluxo de entrada a saída;
- contratos e dependências;
- regras de negócio presentes no código;
- testes existentes;
- decisões arquiteturais conhecidas;
- divergências entre documentação e implementação.

Classifique cada descoberta:

| Classe | Tratamento |
|---|---|
| Comportamento confirmado | Candidato à spec canônica |
| Comportamento desejado novo | Delta da change |
| Dívida ou anomalia fora do escopo | Issue separada |
| Decisão arquitetural relevante | ADR ou seção de design |
| Dúvida sem evidência | Pergunta ao responsável; não assumir |

## 4. Defina uma capability por comportamento

Capabilities devem refletir áreas de comportamento estáveis, como `autenticacao`, `catalogo-produtos` ou `gestao-preferencias`. Evite organizar specs segundo módulos técnicos, componentes internos ou nomes temporários de projeto.

Pergunta de teste: “Esta capability continuaria fazendo sentido se a implementação tecnológica fosse substituída?”

## 5. Crie a primeira change

Execute:

```text
/opsx:propose <nome-em-kebab-case>
```

Peça explicitamente ao agente para:

- distinguir comportamento atual de comportamento novo;
- não inventar requisitos ausentes;
- citar evidências no código quando fizer afirmações brownfield;
- listar lacunas como perguntas;
- limitar a change ao objetivo acordado.

## 6. Construa a baseline mínima

Não documente o sistema inteiro. Documente:

1. o comportamento existente necessário para entender a mudança;
2. os contratos afetados;
3. as regras que serão preservadas;
4. o delta introduzido pela change.

Se não houver specs canônicas, o primeiro archive poderá criá-las a partir do delta. Faça uma revisão humana especialmente cuidadosa, pois essa passa a ser a fonte de verdade declarada.

## 7. Implemente e meça o piloto

Colete métricas simples:

- tempo de elaboração e revisão dos artefatos;
- defeitos ou dúvidas encontrados antes do código;
- retrabalho após `apply`;
- divergências detectadas na verificação;
- tempo de revisão do PR;
- clareza percebida por quem não criou a change.

Não avalie SDD apenas pela quantidade de Markdown. O valor está na redução de ambiguidade e na rastreabilidade.

## 8. Retrospectiva e expansão

Ao fim do piloto:

- remova regras que geraram burocracia sem reduzir risco;
- transforme feedback recorrente em regra ou template;
- defina critérios para changes pequenas, médias e críticas;
- amplie para outra capability;
- mantenha um dono editorial para padrões transversais.

## Antipadrões a evitar

- gerar specs de todo o legado em uma única execução de IA;
- tratar código existente como automaticamente correto;
- arquivar sem revisar o merge nas specs canônicas;
- escrever specs como descrição de classes;
- aceitar cenários vagos, sem resultados observáveis;
- permitir que o agente resolva dúvidas de negócio por inferência;
- medir sucesso pelo número de artefatos criados.
