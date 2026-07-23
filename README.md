# Laboratorio 1 - Series de tiempo

Base de migración de Guatemala (2009 - junio 2026). Avance: análisis exploratorio
general y análisis preliminar de 2 series.

## Correr

```bash
python -m venv venv
./venv/bin/pip install -r requirements.txt
./venv/bin/jupyter notebook notebooks/laboratorio1.ipynb
```

## Estructura

- `notebooks/laboratorio1.ipynb` - análisis exploratorio y de las series
- `src/preparar_datos.py` - limpieza y armado de las series (genera lo de `data/processed/`)
- `data/raw/` - Excel original, no se modifica
- `data/processed/` - series y split train/test (no se versiona)
