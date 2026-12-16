# Video Aulas Automator — Documentação

Documentação das telas, fluxos, permissões e regras de negócio do Video Aulas Automator — sistema que transfere as videoaulas dos professores da Pós-Graduação e do Técnico do Google Drive para o Vimeo.

**Site publicado:** https://escoladigitalrs.github.io/video-aulas-automator/docs/

## O que contém

- **00 · Visão geral** — objetivo do sistema, fluxo principal, estados da fila e mapa de telas
- **01 · Autenticação** — login e controle de acesso
- **02 · Fila de processamento** — fila, status, detalhes e reprocessamento de vídeos
- **03 · Configuração** — configurações globais e edição de parâmetros
- **04 · Administração** — usuários, cadastro e configurações individuais (multiconta)
- **05 · RBAC e Papéis** — papéis, permissões e criação de novos perfis

Cada tela inclui print anotado com pontos importantes numerados, fluxo em linguagem simples, rotas/API e regras de negócio.

## Estrutura do repositório

```text
docs-src/     # fontes da documentação (.md, imagens e CSS)
docs/         # site HTML gerado pelo MkDocs (não editar manualmente)
mkdocs.yml    # configuração do MkDocs (menu, tema e padrão das páginas)
index.html    # redireciona a raiz do GitHub Pages para /docs/
```

## Atualizar e publicar

Pré-visualizar localmente:

```bash
mkdocs serve -f mkdocs.yml
```

Gerar o site:

```bash
mkdocs build -f mkdocs.yml
```

Depois envie as alterações:

```bash
git add docs-src docs mkdocs.yml
git commit -m "docs: atualiza documentação"
git push origin main
```

O GitHub Pages reconstrói o site automaticamente a cada push em `main`.
