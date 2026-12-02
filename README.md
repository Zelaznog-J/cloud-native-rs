# Procesamiento de EO Datacubes

Este repositorio presenta un flujo de trabajo reproducible para la **regularización de datacubes de Observación de la Tierra**, utilizando imágenes **Sentinel-2 L2A** y preparándolas para aplicaciones de Aprendizaje Automático.

El área de estudio corresponde al Valle Central de la Región del Maule, Chile.

> **Nota:** El notebook está diseñado para ejecutarse en Google Colab o en un entorno local con dependencias geoespaciales configuradas.

## Contenido

- [Objetivo](#objetivo)
- [Flujo de trabajo](#flujo-de-trabajo)
- [Acceso rápido](#acceso-rápido)
- [Tecnologías](#tecnologías)
- [Requisitos](#requisitos)
- [Uso](#uso)
- [Estructura de datos](#estructura-de-datos)
- [Validaciones](#validaciones)
- [Limitaciones](#limitaciones)
- [Contribuciones](#contribuciones)
- [Autor](#autor)

## Objetivo

El notebook transforma adquisiciones Sentinel-2 adquiridas irregularmente en una serie temporal uniforme y libre de datos faltantes, armonizada espacialmente y estructurada para análisis clásicos o aprendizaje profundo.

Los procesos incluyen:

- Consulta de escenas Sentinel-2 mediante un catálogo STAC.
- Reproyección y resolución espacial uniforme.
- Corrección radiométrica y enmascaramiento atmosférico.
- Regularización temporal y interpolación de vacíos.
- Cálculo de índices espectrales.
- Validación espacial y temporal del datacube.
- Preparación de matrices para modelos ML/DL.

## Flujo de trabajo

### 1. Configuración del entorno

Detecta automáticamente si el notebook se ejecuta en Google Colab o localmente y configura las dependencias necesarias.

Se utilizan herramientas como:

- `odc-stac`
- `pystac-client`
- `rioxarray`
- `xarray`
- `Dask`
- `NumPy`
- `Scikit-learn`

Dask permite evaluar los datos de forma diferida y distribuir los cálculos en memoria mediante un cliente local.

### 2. Consulta espacio-temporal mediante STAC

Las imágenes se buscan en la colección `sentinel-2-c1-l2a` de Element84 Earth Search sobre AWS.

La consulta utiliza:

- Área de interés agrícola en el Valle Central del Maule.
- Período: `2023-03-01` a `2024-03-31`.
- Cobertura nubosa máxima: `45%`.
- Sistema métrico de salida: `EPSG:32719` (WGS 84 / UTM zona 19S).
- Resolución espacial: `10 metros`.

Las adquisiciones originales presentan intervalos irregulares, con un intervalo promedio aproximado de **8.2 días** y brechas de hasta **45 días**.

### 3. Armonización espacial con `odc-stac`

Las bandas Sentinel-2 poseen resoluciones espaciales distintas, principalmente 10 y 20 metros.

El cubo se armoniza mediante:

- Reproyección a `EPSG:32719`.
- Resolución uniforme de 10 metros.
- Interpolación bilineal para bandas espectrales continuas.
- Vecino más cercano (`nearest`) para la máscara categórica `SCL`.
- Fusión de escenas adquiridas el mismo día solar con `groupby="solar_day"`.

### 4. Calibración radiométrica y enmascaramiento

Se aplican el factor de escala y el offset radiométrico de Sentinel-2 para recuperar valores de reflectancia en superficie.

La máscara `SCL` excluye:

- Nubes.
- Sombras de nubes.
- Cirros.
- Nieve.
- Datos sin datos.

Posteriormente se calculan índices espectrales vectorizados:

- **NDVI:** vigor vegetal.
- **NDMI:** contenido hídrico.

$$
NDVI = \frac{NIR-Red}{NIR+Red}
$$

$$
NDMI = \frac{NIR-SWIR1}{NIR+SWIR1}
$$

### 5. Regularización temporal

La serie irregular se transforma en una serie equidistante de intervalos constantes.

- Ventanas temporales: **16 días**.
- Agregación: mediana por píxel.
- Interpolación lineal para rellenar vacíos.
- Propagación hacia adelante o atrás en los bordes temporales.
- Suavizado temporal con filtro `Savitzky-Golay`.

El suavizado reduce ruido de alta frecuencia sin eliminar completamente los máximos fenológicos ni desplazar significativamente su fecha.

### 6. Validación y preparación para ML/DL

El cubo regular se valida antes de su exportación:

- Ausencia de valores `NaN`.
- Ausencia de valores infinitos.
- Equidistancia temporal de exactamente 16 días.
- Consistencia de las dimensiones espaciales y temporales.
- Consistencia de las bandas disponibles.

Se generan las siguientes representaciones:

| Formato | Dimensiones | Uso principal |
|---|---:|---|
| Tabular | `(N_píxeles, Bandas × Tiempo)` | Random Forest, XGBoost, K-Means |
| Secuencial | `(N_píxeles, Tiempo, Bandas)` | LSTM, 1D-CNN, Transformers |
| Cubo xarray | `(Tiempo, Latitud, Longitud, Bandas)` | Visualización y análisis geoespacial |

Como demostración, el notebook aplica **K-Means** para generar una zonificación agro-fenológica no supervisada.

## Acceso rápido

- [`regularizacion_cubos_datos.ipynb`](./regularizacion_cubos_datos.ipynb) — notebook principal.

## Tecnologías

- Python
- Jupyter Notebook
- Google Colaboratory
- STAC
- `odc-stac`
- `pystac-client`
- `rioxarray`
- `xarray`
- Dask
- Scikit-learn
- Matplotlib

## Requisitos

Se recomienda utilizar Python 3.10 o posterior.

Para ejecutar el notebook localmente:

```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter odc-stac pystac-client rioxarray xarray dask distributed \
            numpy pandas matplotlib scikit-learn
jupyter notebook
```

En Windows, active el entorno virtual con:

```bash
.venv\Scripts\activate
```

Si el notebook ya incluye la instalación automática de dependencias para Colab, se puede ejecutar directamente desde Google Colaboratory sin crear un entorno local.

## Uso

### Google Colab

1. Abra el notebook `regularizacion_cubos_datos.ipynb`.
2. Cargue el notebook en Google Colaboratory.
3. Ejecuta las celdas en orden.
4. Autorice las consultas a servicios externos si se solicita.
5. Modifique el área de interés o las fechas según corresponda.

### Entorno local

```bash
git clone https://github.com/Zelaznog-J/regularization-EOdatacubes.git
cd regularization-EOdatacubes
python -m venv .venv
source .venv/bin/activate
pip install jupyter odc-stac pystac-client rioxarray xarray dask distributed \
            numpy pandas matplotlib scikit-learn
jupyter notebook
```

A continuación, abra `regularizacion_cubos_datos.ipynb` y ejecútelo secuencialmente.

## Estructura de datos

El proceso no modifica las adquisiciones originales: construye un cubo derivado con dimensiones armonizadas.

Ejemplo conceptual:

```text
Dimensiones:
- time: fechas regulares cada 16 días
- y: filas espaciales
- x: columnas espaciales
- band: bandas espectrales e índices

Tamaño aproximado:
- Resolución espacial: 10 m
- CRS: EPSG:32719
- Cobertura temporal: 2023-03-01 a 2024-03-31
- Intervalo temporal: 16 días
```

Los resultados finales pueden adaptarse a formatos tabulares, secuenciales o rásters, según el modelo o aplicación.

## Validaciones

Antes de exportar o utilizar los datos, se recomienda comprobar:

- Cobertura espacial del área de interés.
- Ausencia de `NaN` e infinitos.
- Dimensiones consistentes.
- Intervalos temporales constantes.
- Distribución de valores radiométricos.
- Cobertura nubosa efectiva después del enmascaramiento.
- Impacto del llenado temporal en regiones con brechas largas.

## Limitaciones

- El cubo depende de la disponibilidad y calidad de los catálogos STAC externos.
- Una nubosidad persistente puede requerir interpolación durante períodos prolongados.
- Las ventanas de 16 días pueden combinar condiciones fenológicas diferentes.
- Las máscaras `SCL` pueden contener errores de clasificación.
- El suavizado puede alterar valores extremos o generar señales artificiales.
- Los resultados son específicos de la zona y fechas seleccionadas.

## Contribuciones

Las contribuciones son bienvenidas.

1. Cree una rama para la modificación.
2. Realice cambios claros y documentados.
3. Ejecute el notebook o una prueba equivalente.
4. Abra un issue o envíe un pull request.

## Autor

[Javiera González](https://github.com/Zelaznog-J)
