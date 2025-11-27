# EA3 - Clustering no supervisado (DBSCAN / Jerarquico)

## 1. Tecnica seleccionada y motivacion
- El flujo prioriza **clustering jerarquico (Ward + dendrograma)** cuando el numero de filas es manejable, porque entrega una lectura clara de fusiones y permite cortar el arbol de forma visual.
- Si el dataset es muy grande o ruidoso, el notebook cambia automaticamente a **DBSCAN** para detectar densidades y descartar ruido sin fijar k.
- En ambos casos solo se usa `data/train.csv`, sin tocar datos de validacion ni variables de salida durante el entrenamiento (se evita data leakage explicitamente).

## 2. Datos utilizados
- Ruta esperada: `data/train.csv`.
- Se trabaja unicamente con el set de entrenamiento. Si existe una columna objetivo (p. ej. `target`, `label`, `clase`), se guarda aparte y no participa en el ajuste del cluster.
- Se filtran columnas numericas, se imputan faltantes con mediana y se escalan (StandardScaler por defecto; MinMax opcional).

## 3. Proceso general del notebook
1. Exploracion inicial del `train.csv`: forma, tipos, muestra aleatoria y top de columnas con faltantes.
2. Preparacion de variables: deteccion opcional de objetivo, seleccion de numericas, imputacion y escalado.
3. Eleccion de tecnica: jerarquico por defecto (muestra dendrograma), DBSCAN si hay demasiadas filas o se fuerza con `manual_method`.
4. Ajuste y analisis: columna `cluster`, conteos, perfiles por media/rangos y visualizacion 2D via PCA.
5. Analisis opcional de la variable objetivo solo a nivel descriptivo para chequear separabilidad sin entrenar con ella.

## 4. Resultados clave
- El notebook deja calculadas las cuentas por cluster, perfiles numericos y graficos (dendrograma o k-distancia + scatter PCA). Los valores concretos dependen de tu `train.csv`.
- Para DBSCAN se muestra el impacto de `eps` y `min_samples`; para jerarquico se grafica el dendrograma y se selecciona el corte con silhouette.

## 5. Conclusion breve
- El agrupamiento entrega segmentos que pueden enriquecer el modelo supervisado (feature de cluster, deteccion de outliers) sin usar la etiqueta en el entrenamiento.
- Se debe recalibrar el escalado y los hiperparametros si cambia la distribucion del set de entrenamiento o si se agregan nuevas variables.

## 6. Instrucciones de ejecucion
1. Clonar el repo (ajusta la ruta segun tu entorno):
   ```bash
   git clone <URL-del-repo> machinelearning
   cd machinelearning
   ```
2. Colocar el archivo de entrenamiento en `data/train.csv` (crear la carpeta `data` si no existe).
3. Crear entorno e instalar dependencias basicas:
   ```bash
   python -m venv .venv
   .\\.venv\\Scripts\\activate  # Windows
   pip install pandas numpy scikit-learn matplotlib seaborn scipy
   ```
4. Ejecutar el notebook:
   - Con Jupyter: `jupyter notebook EA3_unsupervised_analysis.ipynb`
   - O en VS Code: abrir el archivo y correr las celdas en orden.

El flujo no requiere ningun archivo de prueba y evita mezclar datos fuera de `data/train.csv` para prevenir leakage.
