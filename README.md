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
