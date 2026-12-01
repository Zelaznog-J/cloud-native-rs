# Cloud-Native-RS

Este repositorio contiene una implementación paso a paso de **Regularización de Cubos de Datos de Observación de la Tierra** (Sentinel-2 L2A) orientada al análisis agrícola y posterior uso en Aprendizaje Automático (ML). El área de estudio se localiza en el Valle Central de la Región del Maule, Chile.

El flujo de trabajo se divide en:

### 1. Configuración de Entorno y Clúster de Cómputo
* **Propósito:** Automatizar la detección del entorno (Google Colab vs. Local) e instalar dependencias geoespaciales avanzadas (`odc-stac`, `pystac-client`, `rioxarray`, entre otras).
* **Clúster Paralelo:** Inicialización de un cliente local de **Dask** configurado para optimizar el uso de memoria RAM y acelerar los cómputos masivos mediante evaluación diferida (*lazy evaluation*).

### 2. Consulta Espacio-Temporal en Catálogos STAC
* **Propósito:** Búsqueda y filtrado de metadatos de la colección `sentinel-2-c1-l2a` (Element84 Earth Search en AWS S3) bajo el estándar abierto **STAC**.
* **Parámetros:** Delimitación de un área de interés (BBox agrícola en el Maule) y un período temporal completo (`2023-03-01` a `2024-03-31`) con un filtro de nubosidad menor al 45%.
* **Diagnóstico:** Evaluación de la irregularidad temporal nativa de la adquisición de las imágenes (intervalo promedio de ~8.2 días con brechas de hasta 45 días).

### 3. Armonización Espacial mediante odc-stac
* **Propósito:** Integrar múltiples bandas espectrales que nativamente tienen resoluciones espaciales heterogéneas (10 m y 20 m) en una grilla única.
* **Procesamiento:** Reproyección al sistema métrico `EPSG:32719` (UTM 19S) a una resolución unificada de **10 metros**.
* **Remuestreo:** Aplicación de interpolación bilineal para reflectancias continuas y vecino más cercano (*nearest*) para la máscara de clasificación de escena (`SCL`).
* **Consolidación:** Fusión de escenas solapadas adquiridas el mismo día solar (`groupby="solar_day"`).

### 4. Calibración Radiométrica y Enmascaramiento Atmosférico
* **Propósito:** Garantizar que cada píxel represente valores físicos reales y válidos de reflectancia en superficie (BOA).
* **Procesamiento:** Aplicación del factor de escala y el *offset* radiométrico de Sentinel-2. Enmascaramiento estricto de nubes, sombras de nubes, cirros y nieve mediante la capa categórica `SCL`.
* **Índices Agronómicos:** Cálculo vectorizado de los índices de vigor vegetal (**NDVI**) y contenido hídrico (**NDMI**).

### 5. Armonización y Suavizado Temporal
* **Propósito:** Convertir la serie irregular en una serie temporal continua, equidistante y libre de vacíos (*gap-free*).
* **Discretización:** Agregación temporal en ventanas constantes de **16 días** mediante la mediana por píxel.
* **Imputación (*Gap-Filling*):** Interpolación lineal para rellenar vacíos causados por nubes persistentes y propagación de valores en los bordes temporales (`bfill`/`ffill`).
* **Suavizado Fenológico:** Aplicación del filtro polinómico de **Savitzky-Golay** en el eje temporal para eliminar ruidos de alta frecuencia sin perder la magnitud ni la fecha del pico máximo de desarrollo del cultivo.

### 6. Validación de Integridad y Estructuración Tensorial para ML/DL
* **Propósito:** Validar formalmente el cubo regular generado y reestructurarlo para alimentar modelos predictivos.
* **Validaciones:** Comprobación estricta de ausencia total de nulos (`NaN`) e infinitos, y verificación de la equidistancia exacta de 16 días.
* **Estructuras Generadas:**
  * **Formato Tabular 2D `(N_píxeles, Bandas × Tiempo)`:** Estructura óptima para algoritmos clásicos de machine learning (Random Forest, XGBoost, K-Means).
  * **Formato Secuencial 3D `(N_píxeles, Tiempo, Bandas)`:** Formato tensorial requerido por redes neuronales secuenciales (LSTM, 1D-CNN, Transformers).
* **Aplicación:** Demostración práctica mediante la segmentación y zonificación agro-fenológica no supervisada del territorio utilizando **K-Means**.

## Notebook principal

- [`regularizacion_cubos_datos.ipynb`](./regularizacion_cubos_datos.ipynb): procesamiento, análisis y regularización de cubos de datos.

## Tecnologías utilizadas

- Python
- Jupyter Notebook
- Google Colaboratory
- Bibliotecas de análisis y visualización de datos

## Uso

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Zelaznog-J/cloud-native-rs.git
   cd cloud-native-rs
   ```

2. Instala Jupyter o abre el repositorio en Google Colab.

3. Ejecuta las celdas de `regularizacion_cubos_datos.ipynb` en orden.

## Contribuciones

Las contribuciones son bienvenidas. Abre un issue o envía un pull request con tus sugerencias.

## Autor

[Javiera González](https://github.com/Zelaznog-J)
