# Plantilla CI DevSecOps

Plantilla mínima con **build + tests + SAST + SCA + secret scanning** en GitHub Actions.

**Badges** (ajusta `owner/repo` tras crear el repositorio):

![CI](https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg)

## Contenido
- `src/app.py`: app de ejemplo (Python)
- `tests/test_sample.py`: pruebas con pytest
- `.github/workflows/ci.yml`: pipeline completo

## Uso rápido
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

## Seguridad en CI
- **Semgrep** (SAST)
- **Trivy** (SCA/FS)
- **GitLeaks** (secrets)
- Publicación de resultados en **SARIF** (*Code Scanning*)
