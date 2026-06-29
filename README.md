# space-discovery

Project to start to discovery the space, i will use sience to learn how to know more about our universe, to undertand the starts and the galaxies.

## Requisitos

- `uv` instalado.
  - Para verificar si ya lo tienes instalado y ver su versión:
    ```bash
    uv --version
    ```
  - Si no lo tienes instalado, puedes instalarlo con:
    - **Linux/macOS:**
      ```bash
      curl -LsSf https://astral.sh/uv/install.sh | sh
      ```
    - **Pip (alternativo):**
      ```bash
      pip install uv
      ```

- Python 3.12 disponible, o instalarlo con `uv python install 3.12`

## Inicializacion

Crear el entorno virtual y sincronizar dependencias del proyecto:

```bash
uv sync
```

Esto crea `.venv/` e instala las librerias del proyecto.

## Ejecutar Jupyter

Levantar Jupyter Lab dentro del entorno administrado por `uv`:

```bash
uv run jupyter lab
```

## Abrir notebooks

## Gestion de librerias

Agregar una dependencia de runtime:

```bash
uv add pandas
```

Agregar una dependencia solo de desarrollo:

```bash
uv add --dev matplotlib
```

Actualizar el lockfile tras editar dependencias manualmente:

```bash
uv lock
```
