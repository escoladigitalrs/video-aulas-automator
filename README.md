# Documentação — Video Aulas Automator

Documentação pública de telas, fluxos, permissões e regras de negócio do Video Aulas Automator.

**Site publicado:** https://escoladigitalrs.github.io/video-aulas-automator/docs/

## Estrutura do repositório

```text
mkdocs.yml       # configuração do MkDocs (tema, menu, CSS e extensões)
docs-src/        # fontes da documentação (.md, imagens e CSS)
docs/            # site HTML gerado pelo MkDocs (não editar manualmente)
index.html       # redireciona a raiz do Pages para /docs/
```

O GitHub Pages publica a branch `main`, pasta raiz (`/`). A URL raiz redireciona para `/docs/`.

## Padrão de organização

O MkDocs gera o site a partir da estrutura de pastas e do `nav` do `mkdocs.yml`:

```text
docs-src/
├── index.md                    # página inicial (Início)
├── 00-visao-geral.md           # visão geral do sistema
├── 01-autenticacao/
│   └── login.md
├── 02-fila/
│   ├── fila-de-processamento.md
│   └── status-da-fila.md
├── assets/screens/              # prints anotados usados nas páginas
└── stylesheets/extra.css        # ajustes visuais do tema
```

Regras do padrão:

- **Numeração hierárquica**: domínio com `00`, `01`, `02`…; subitens com `X.1`, `X.2`… (mesmo número no arquivo, no título da página, no `nav` e na tabela de visão geral).
- **Arquivos em kebab-case** (`.md`, pastas e imagens).
- **Menu igual à numeração**: cada página registrada em `nav` com o enumerador no título.
- **Cada página de tela** segue as seções: título numerado, objetivo, fluxo, print anotado com pontos importantes numerados, rotas/API, regras de negócio e navegação anterior/próxima.
- **Nome do print** igual ao identificador da tela (`assets/screens/<id>.png`), referenciado com caminho relativo.
- **Navegação entre páginas**: gerada automaticamente pelos botões Previous/Next do tema a partir do `nav`; não duplicar links manuais no rodapé.

### Modelo de página

```markdown
# 02.1 — Título da Tela

## Objetivo

...

## Fluxo

1. ...

## Print anotado

![Tela ...](../assets/screens/<id>.png)

### Pontos importantes

1. **Elemento** — descrição.

## Rotas e API

| Método | Rota | Permissão |
| --- | --- | --- |
| GET | `/rota` | `permissao` |

## Regras de negócio

- ...

```

## Configuração do MkDocs

O `mkdocs.yml` define:

- `docs_dir: docs-src` — fontes `.md`, imagens e CSS
- `site_dir: docs` — saída HTML gerada (publicada pelo GitHub Pages em `/docs/`)
- `site_url` — URL pública usada nos links e busca
- `theme: readthedocs` — menu lateral e busca nativa
- `extra_css: stylesheets/extra.css` — largura total, tabelas responsivas e imagens
- `markdown_extensions: tables` e `toc.permalink` — tabelas e links de âncora
- `nav` — ordem e hierarquia exibidas no menu

## Pré-requisitos

Python 3 e MkDocs:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install mkdocs
```

## Atualizar a documentação

1. Edite os arquivos `.md` em `docs-src/`.
2. Imagens ficam em `docs-src/assets/screens/`.
3. Para criar uma página nova, adicione o `.md` em `docs-src/` e registre-o no menu em `mkdocs.yml` (`nav`).
4. Pré-visualize localmente:

```bash
mkdocs serve -f mkdocs.yml
```

5. Gere o site:

```bash
mkdocs build -f mkdocs.yml
```

O comando grava o HTML em `docs/`. **Não edite arquivos em `docs/` manualmente** — eles são sobrescritos pelo build.

6. Envie as fontes e o site gerado:

```bash
git add docs-src docs mkdocs.yml README.md index.html
git commit -m "docs: atualiza documentação"
git push origin main
```

7. O GitHub Pages reconstrói automaticamente a cada push em `main`. Acompanhe em **Settings → Pages** ou na aba **Actions → github-pages** e valide a URL publicada.

## Publicação inicial (referência)

- Repositório: `escoladigitalrs/video-aulas-automator` (público)
- GitHub Pages: branch `main`, pasta `/`
- `site_url` em `mkdocs.yml`: `https://escoladigitalrs.github.io/video-aulas-automator/docs/`
- `docs_dir: docs-src` e `site_dir: docs`
