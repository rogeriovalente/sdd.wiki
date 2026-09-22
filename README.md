# Pacote da Wiki — SDD e OpenSpec

Este diretório contém uma Wiki em Markdown pronta para revisão e publicação no GitHub Wiki.

## Conteúdo

- `Home.md`: página inicial;
- `_Sidebar.md`: navegação global;
- `_Footer.md`: rodapé global;
- `Tutorial-*.md`: aprendizagem guiada;
- `Guia-*.md`: execução de tarefas específicas;
- `Referencia-*.md`: consulta técnica e glossário;
- `Explicacao-*.md`: fundamentos e relações conceituais;
- `Checklist-Adocao.md`: checklist operacional.
- `exemplos/*.vl.json`: fontes Vega-Lite para gráficos quantitativos.

## Publicação por Git

Uma GitHub Wiki possui um repositório Git próprio, normalmente:

```text
https://github.com/<organizacao>/<repositorio>.wiki.git
```

Procedimento sugerido:

1. habilite a Wiki no repositório;
2. crie ao menos a página inicial pela interface, se necessário;
3. clone o repositório `.wiki.git`;
4. copie os arquivos Markdown deste pacote para a raiz;
5. revise links, terminologia e políticas da organização;
6. faça commit e push.

Exemplo genérico:

```bash
git clone https://github.com/<organizacao>/<repositorio>.wiki.git
cp wiki-sdd-openspec/*.md <repositorio>.wiki/
cd <repositorio>.wiki
git add .
git commit -m "docs: publica wiki de SDD e OpenSpec"
git push
```

## Pontos para revisão local

- substituir políticas genéricas pelas regras corporativas;
- confirmar comandos na versão do OpenSpec adotada;
- decidir se termos normativos serão mantidos em português ou inglês;
- revisar classificação de risco e aprovações;
- adaptar o template de PR;
- verificar links renderizados e diagramas Mermaid no ambiente GitHub utilizado.
- converter gráficos Vega-Lite para SVG/PNG, pois o GitHub Wiki não os renderiza diretamente.

## Referências editoriais

- [Diátaxis](https://diataxis.fr/)
- [OpenSpec](https://github.com/Fission-AI/OpenSpec)
- [GitHub Docs — Wikis](https://docs.github.com/communities/documenting-your-project-with-wikis)
