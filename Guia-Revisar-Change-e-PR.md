# Guia: revisar uma change e seu Pull Request

Este checklist conecta revisão de especificação, código e evidências. Ele pode ser adaptado ao template de PR do repositório.

## 1. Intenção e escopo

- [ ] O problema está claro e é sustentado por uma necessidade real?
- [ ] O resultado esperado é verificável?
- [ ] Itens fora do escopo estão explícitos?
- [ ] Sistemas, equipes, dados e consumidores afetados foram identificados?
- [ ] A change não combina objetivos independentes?

## 2. Requisitos e cenários

- [ ] Cada requisito usa linguagem normativa de modo consistente?
- [ ] Cada cenário possui contexto, evento e resultado observável?
- [ ] Caminho feliz, falhas relevantes, limites e autorização foram considerados?
- [ ] A spec evita detalhes acidentais de implementação?
- [ ] O delta está corretamente classificado como `ADDED`, `MODIFIED`, `REMOVED` ou `RENAMED`?
- [ ] Requisitos modificados preservam o conteúdo completo que deve permanecer?

## 3. Design

- [ ] A solução segue padrões existentes ou justifica a divergência?
- [ ] Alternativas relevantes foram avaliadas?
- [ ] Contratos, compatibilidade e migração foram tratados?
- [ ] Segurança, privacidade e proteção de dados foram avaliadas?
- [ ] Observabilidade, desempenho, resiliência e capacidade foram avaliados na medida do risco?
- [ ] Rollout, feature flag e rollback estão definidos quando necessários?
- [ ] Decisões arquiteturais duradouras foram promovidas para ADR?

## 4. Tarefas e implementação

- [ ] Tarefas cobrem código, testes, documentação, migração e operação?
- [ ] Checkboxes correspondem a trabalho realmente concluído?
- [ ] O código implementa a spec sem introduzir comportamento não especificado?
- [ ] Mudanças geradas por IA foram compreendidas e revisadas por uma pessoa responsável?
- [ ] Não há segredos, dados pessoais ou conteúdo sensível em prompts e artefatos?
- [ ] Dependências novas têm justificativa, licença aceitável e verificação de segurança?

## 5. Verificação

- [ ] Todos os cenários têm evidência de teste ou justificativa explícita?
- [ ] Testes antigos e novos passam?
- [ ] Análise estática e verificações de segurança passam?
- [ ] Contratos foram comparados quando há API ou evento?
- [ ] Migrações e rollback foram exercitados quando o risco exigir?
- [ ] Foi verificado drift entre proposta, spec, design, tarefas e código?

## 6. Rastreabilidade

- [ ] PR referencia issue, change e ADRs aplicáveis?
- [ ] O nome da change aparece na descrição do PR?
- [ ] Evidências e resultados estão registrados sem depender apenas de logs efêmeros do agente?
- [ ] A spec canônica será atualizada por `sync` ou `archive`?
- [ ] O histórico arquivado continuará compreensível no futuro?

## 7. Critérios para aprovação

| Severidade | Exemplo | Ação |
|---|---|---|
| Bloqueante | Requisito contraditório, falha de segurança, teste crítico ausente | Corrigir antes do merge |
| Importante | Caso de borda relevante, design incoerente, evidência incompleta | Corrigir ou registrar decisão aceita |
| Sugestão | Clareza textual, simplificação sem impacto funcional | Pode seguir como melhoria |

## Modelo de resumo para o PR

```markdown
## Intenção
<!-- Problema e resultado esperado -->

## Change OpenSpec
- `openspec/changes/<nome-da-change>/`

## Comportamento alterado
<!-- Requisitos/cenários principais -->

## Decisões e riscos
<!-- Design, ADRs, segurança, compatibilidade, rollback -->

## Evidências
- [ ] Build
- [ ] Testes unitários
- [ ] Testes de integração/contrato/E2E aplicáveis
- [ ] Análise estática
- [ ] Verificação de segurança
- [ ] `/opsx:verify`, quando habilitado

## Rastreabilidade
- Issue:
- ADR:
- Documentação:
```

