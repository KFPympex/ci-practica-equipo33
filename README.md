# ci-practica-equipo33

![Pruebas y métricas CI](https://github.com/KFPympex/ci-practica-equipo33/actions/workflows/ci.yml/badge.svg)

Práctica de integración continua: una función en Python, su prueba y un flujo de GitHub Actions que la ejecuta.

| Archivo | Qué es |
| -- | -- |
| `calculadora.py` | Función `suma(a, b)` |
| `test_calculadora.py` | Prueba con pytest |
| `.github/workflows/ci.yml` | Ejecuta las pruebas y guarda los reportes de resultados y cobertura |

## Ejecutar las pruebas

```shell
pip install pytest pytest-cov
python -m pytest -v --cov=calculadora
```

El flujo se ejecuta con cada push a `main` o `master`, y también a mano desde la pestaña **Actions**.
