# Checklist de adoção

Use esta página para planejar a introdução de SDD e OpenSpec em um time.

## Preparação

- [ ] Definir problema que a adoção pretende resolver.
- [ ] Selecionar projeto e change-piloto.
- [ ] Confirmar versão e integração do OpenSpec.
- [ ] Definir dados permitidos para o agente.
- [ ] Configurar instruções persistentes do repositório.
- [ ] Registrar contexto e regras no `openspec/config.yaml`.
- [ ] Definir responsáveis por requisitos, arquitetura, QA e segurança.

## Padrões

- [ ] Convenção de nome de change.
- [ ] Taxonomia de capabilities.
- [ ] Template de proposta.
- [ ] Padrão de requisitos e cenários.
- [ ] Critério para criar ADR.
- [ ] Definition of Ready para `apply`.
- [ ] Definition of Done para `archive`.
- [ ] Template de PR com rastreabilidade.

## Pipeline

- [ ] Build reproduzível.
- [ ] Testes unitários e integração.
- [ ] Testes de contrato/E2E quando aplicáveis.
- [ ] Análise de qualidade.
- [ ] SAST e SCA conforme risco.
- [ ] Validação de formato ou estrutura dos artefatos.
- [ ] Proteção da branch e revisão obrigatória.

## Piloto

- [ ] Executar `explore` apenas se houver incerteza relevante.
- [ ] Criar e revisar a primeira change.
- [ ] Implementar em branch curta.
- [ ] Atualizar artefatos após aprendizados.
- [ ] Verificar e revisar evidências.
- [ ] Sincronizar specs e arquivar.
- [ ] Realizar retrospectiva.

## Escala

- [ ] Medir retrabalho, drift, defeitos e tempo de revisão.
- [ ] Ajustar regras com base no piloto.
- [ ] Documentar exceções e níveis de risco.
- [ ] Treinar pessoas revisoras, não apenas operadores do agente.
- [ ] Revisar periodicamente versões, comandos e templates.
- [ ] Auditar amostras de changes arquivadas.

