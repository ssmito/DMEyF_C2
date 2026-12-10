# DMEyF_C2

## Estructura de carpetas

- **Carpeta padre/**
  - **DMEyF_C2/**
    - `README.md`
    - `.gitignore`
    - `1_ensemble.ipynb`
    - `2_metodo_ensamble.ipynb`
    - `2_metodo_ensamble.yaml`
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

## Pasos para reproducir la entrega

1. **Epic:** ejecutar completas las corridas de **todos** los YAML de `epic-prod/`, desde `config-epic-frac_1.yaml` hasta `config-epic-frac_6.yaml`, tal como están configurados. Cada corrida generó 256 predicciones.

2. **BF-prod:** ejecutar las corridas de sus respectivos YAML. Las cantidades de predicciones individuales generadas y utilizadas en la entrega fueron:

   | YAML | Experimento | Predicciones |
   |---|---|---:|
   | `bf-prod/config_bf_prod_1.yaml` | `BF_prod_230047_frac` | 26 |
   | `bf-prod/config_bf_prod_2.yaml` | `BF_prod_230047_no_frac` | 33 |

3. **Ensamble:** con las predicciones en `exp/`, ejecutar completa `1_ensemble.ipynb` con `FUTURO = 202108`, `ENSAMBLE = "MODELO"` y `CORTE = 10500`. Genera `entrega_202108_10500.csv`.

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

### 1_ensemble.ipynb · Producción

Lee las predicciones de Epic y BF-prod para `FUTURO`, las alinea por `numero_de_cliente` y prepara cuatro grupos: Epic con y sin fraccionarios, y BF con y sin fraccionarios.

- **`ENSAMBLE = "GRUPO"`:** promedio simple dentro de cada grupo y luego de los cuatro resultados; cada grupo pesa 25%.
- **`ENSAMBLE = "BOLSA"`:** promedio simple de todas las predicciones individuales disponibles; cada predicción pesa lo mismo.
- **`ENSAMBLE = "MODELO"`:** promedio simple dentro de cada primigenia/workflow por separado y luego de sus resultados, todos con el mismo peso. Con las corridas actuales son seis modelos de Epic y dos de BF: ocho modelos, cada uno con 12,5% de peso. Los resultados intermedios se mantienen en memoria.

Verifica el cálculo y genera el CSV de entrega con los primeros `CORTE` clientes, ordenados por probabilidad descendente, sin encabezado ni índice.

### 2_metodo_ensamble.ipynb · Comparación de métodos

Evalúa en 202106 la ganancia máxima suavizada de cada grupo y compara **Gran bolsa**, **Por grupos**, **Ponderado** y **Por modelo**. Usa Epic, Rare como análogo de BF con fraccionarios y Baseline como análogo de BF sin fraccionarios. Presenta tablas de ganancias, envíos en el máximo y curvas comparativas, con la cantidad de predicciones en las leyendas; la configuración se lee de `2_metodo_ensamble.yaml`.

**Por modelo** promedia primero las semillas de cada corrida y después sus resultados con igual peso, como `MODELO` en producción. Con la configuración actual son cuatro corridas de Epic, Rare y Baseline: seis modelos. Su resultado también se incluye en el gráfico final.

**Ponderado** asigna pesos proporcionales a la ganancia máxima suavizada de cada grupo. Como los pesos se calculan sobre el mismo mes evaluado, su resultado es exploratorio.
