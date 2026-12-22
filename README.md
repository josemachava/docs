# Wolke Docs

Documentação do Wolke, feita com [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

```bash
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Antes de fazer push, confirma que não há links partidos:

```bash
mkdocs build --strict
```

As páginas estão em `docs/`, a navegação em `mkdocs.yml` e o estilo em `docs/stylesheets/extra.css`.
