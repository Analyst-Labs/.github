# .github

Perfil y archivos de comunidad por defecto de la organización
[Analyst Lab](https://github.com/Analyst-Labs).

*Profile and default community files for the
[Analyst Lab](https://github.com/Analyst-Labs) organization.*

- `profile/README.md`: la página de la organización / the organization page.
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `RESPONSIBLE_AI.md`, plantillas de PR e issues: se
  aplican a todo repositorio de la organización que no tenga las suyas. / Apply to every repository
  in the organization that has none of its own.

## Regenerar la cinta / Regenerate the ticker

Solo cuando cambian las palabras (`scripts/generate_ticker.py`).
*Only when the words change (`scripts/generate_ticker.py`).*

```bash
pip install -r scripts/requirements.txt
python scripts/generate_ticker.py
python -m pytest -q
```
