# DMEyF_C2

## Estructura de carpetas

- **Carpeta padre/**
  - **DMEyF_C2/**
    - `README.md`
    - `.gitignore`
    - `1_ensemble.ipynb`
    - **epic-prod/**
      - `wf-epic-prod.ipynb`
      - `config-epic-frac_1.yaml`
      - `config-epic-frac_2.yaml`
      - `config-epic-frac_3.yaml`
      - `config-epic-frac_4.yaml`
      - `config-epic-frac_5.yaml`
      - `config-epic-frac_6.yaml`
    - **bf-prod/**
      - `BF_prod.ipynb`
      - `config_bf_prod_1.yaml`
      - `config_bf_prod_2.yaml`
  - **exp/**
    - **nombre_del_experimento/**
      - Archivos de predicciones y logs
      - **modelitos/**
  - **datasets/**
    - `competencia_02.csv`
    - `competencia_02_crudo.csv`

## Archivos YAML

Los YAML se conservan en la carpeta correspondiente con el sufijo `_n`, donde `n` identifica la corrida realizada. El código los lee sin ese sufijo:

| Notebook | Nombre del YAML que lee |
|---|---|
| `epic-prod/wf-epic-prod.ipynb` | `config-epic-frac.yaml` |
| `bf-prod/BF_prod.ipynb` | `config_bf_prod.yaml` |

Para ejecutar una corrida, copiar su YAML con el nombre que espera el notebook, en la misma carpeta.

## Ruta de datasets en Epic

Epic reemplaza la ruta de datasets del YAML por `~/buckets/b1/datasets` dentro del notebook. Si ambas rutas apuntan a la misma carpeta, el resultado es el mismo. Para ejecutarlo localmente o en otro entorno, hay que revisar esa asignación.

## Ensamble

`1_ensemble.ipynb` está destinado a combinar las predicciones de producción y generar el archivo de entrega. Todavía está en desarrollo.
