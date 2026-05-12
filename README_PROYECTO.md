# Mini Proyecto — Aprendizaje No Supervisado con K-Means y DBSCAN

## Descubrimiento de Patrones de Movimiento a partir de Datos de Tracking

Este documento describe **qué hace el proyecto, cómo está organizado el notebook,
qué decisiones técnicas se tomaron y cómo reproducirlo**.

---

## 1. Archivos entregables

| Archivo                            | Descripción                                                           |
| ---------------------------------- | --------------------------------------------------------------------- |
| `clustering_motion_patterns.ipynb` | Notebook principal totalmente documentado y ejecutado.                |
| `clustering_motion_patterns.html`  | Versión HTML exportada del notebook (con todas las gráficas).         |
| `build_notebook.py`                | Script auxiliar usado para generar el notebook de forma reproducible. |
| `README_PROYECTO.md`               | Este documento.                                                       |

> Para la entrega final, renombrar los archivos del notebook usando las
> iniciales de los integrantes del grupo (ej. `MDLP.ipynb`, `MDLP.html`).

---

## 2. Dataset

- **Fuente:** `https://raw.githubusercontent.com/marsgr6/r-scripts/refs/heads/master/data/viz_data/data_carapungo.csv`
- **Forma:** 11.690 filas × 4 columnas.
- **Columnas crudas:** `id_persona` (renombrada a `id`), `frame`, `x`, `y`.
- Cada fila representa la posición de un objeto/persona en un instante de
  tiempo capturado por un sistema de tracking.

---

## 3. Pipeline implementado

El notebook sigue exactamente las **5 etapas** del enunciado:

### 3.1 Preparación + Ingeniería de características (20%)

A partir de `(id, frame, x, y)` se calculan, ordenando por `(id, frame)`:

- `dt`, `dx`, `dy` — diferencias entre frames consecutivos.
- `distance` = √(dx² + dy²) — desplazamiento euclidiano.
- `velocity` = `distance / dt`.
- `acceleration` = Δvelocity / dt.
- `direction` = `atan2(dy, dx)`.
- `velocity_rolling` — velocidad suavizada con media móvil de 5 frames.

Después se **agrega por objeto** (`groupby("id")`) para obtener un
dataset donde cada fila representa **un objeto** y describe su
comportamiento global de movimiento:

`n_obs, x_mean, y_mean, x_std, y_std, total_distance, mean_velocity,
max_velocity, std_velocity, mean_acceleration, std_acceleration,
mean_direction, std_direction, net_displacement, straightness`.

`straightness = net_displacement / total_distance` mide qué tan recta es
la trayectoria (1 = línea recta, ≈ 0 = errática/circular).

### 3.2 Visualización exploratoria

Se incluyen las visualizaciones mínimas exigidas:

- Trayectorias crudas `x` vs `y` (líneas conectadas por `id`).
- Velocidad vs frame para varios objetos.
- Histogramas/KDE de las variables de movimiento.
- Heatmap de correlaciones.
- Hexbin de densidad espacial.
- PCA exploratorio en 2D **antes** de clusterizar.

### 3.3 K-Means (30%)

- Barrido de `K ∈ {2,…,10}` calculando **inertia, silhouette,
  Davies-Bouldin y Calinski-Harabasz**.
- Gráficos del **método del codo** y de la **silueta**.
- Selección automática del K con mejor silueta.
- Visualización en espacio PCA (con centroides) y en el espacio
  espacial real (trayectorias coloreadas por cluster).

### 3.4 DBSCAN (30%)

- **Gráfico k-distancia** (k = 5) para guiar la elección de `eps`.
- **Búsqueda en rejilla** sobre `(eps, min_samples)` con
  `eps ∈ {0.3, 0.5, 0.7, 1.0, 1.3, 1.6, 2.0}` y
  `min_samples ∈ {3, 5, 8, 12}`.
- Selección automática de la mejor configuración por silueta.
- Visualización en PCA y en el espacio espacial; las trayectorias
  marcadas como **ruido (-1)** se dibujan en negro punteado.

### 3.5 PCA y comparación (10% + 10%)

- Comparación lado a lado K-Means vs DBSCAN en el plano PCA.
- Boxplots de `mean_velocity` por cluster en cada método.
- **Tabla comparativa** con varios K para K-Means y varias
  configuraciones de DBSCAN, mostrando _Silhouette_, _Davies-Bouldin_
  y _Noise points_.

### 3.6 Extra — Detección de anomalías

Se identifican como **trayectorias anómalas** los objetos etiquetados
como ruido (`-1`) por DBSCAN y se visualizan superpuestas en rojo sobre
el resto en gris claro.

---

## 4. Decisiones técnicas importantes

- **Estandarización (`StandardScaler`)** antes de K-Means y DBSCAN:
  imprescindible porque las features tienen escalas muy distintas y
  ambos algoritmos usan distancia euclidiana.
- **Aggregación por `id`** (no por fila): el objetivo es descubrir
  _tipos de objetos_, no clusterizar puntos individuales.
- **`np.errstate` / reemplazo de `inf`**: se evitan divisiones por
  cero al calcular velocidad y aceleración.
- **`random_state = 42`** en todos los componentes estocásticos para
  reproducibilidad.
- **Selección automática** del mejor K (K-Means) y del mejor par
  `(eps, min_samples)` (DBSCAN) por **silhouette score** sobre
  configuraciones que producen ≥ 2 clusters.

---

## 5. Cómo reproducir

```powershell
# 1. Activar el entorno virtual
.\.venv\Scripts\Activate.ps1

# 2. Instalar dependencias (si no están)
pip install pandas numpy scikit-learn matplotlib seaborn jupyter nbconvert ipykernel

# 3. (Opcional) Regenerar el notebook desde el script
python build_notebook.py

# 4. Ejecutar el notebook end-to-end
python -m jupyter nbconvert --to notebook --execute clustering_motion_patterns.ipynb --output clustering_motion_patterns.ipynb

# 5. Exportar a HTML
python -m jupyter nbconvert --to html clustering_motion_patterns.ipynb
```

---

## 6. Conclusiones (resumen)

- **Las features de movimiento más informativas** fueron `mean_velocity`,
  `max_velocity`, `total_distance`, `net_displacement` y `straightness`.
- **K-Means** entrega particiones rápidas y limpias, pero asume clusters
  esféricos; en datos de trayectorias esto fuerza una geometría artificial
  y los scores de silueta resultan moderados.
- **DBSCAN** captura mejor la geometría irregular de los grupos, **no
  requiere fijar K**, y entrega _gratis_ la detección de anomalías
  mediante la etiqueta de ruido `-1`.
- En la tabla comparativa final, la mejor configuración de DBSCAN
  alcanza una silueta superior a la de K-Means (cuando se ignora el
  ruido), y los clusters resultantes se alinean mejor con el
  comportamiento espacial visible en las trayectorias.
- Para datos de **trayectorias y motion data**, los métodos basados en
  densidad como DBSCAN (o HDBSCAN) son una elección más realista que
  K-Means.

---

## 7. Posibles extensiones

- Probar **HDBSCAN** para evitar tener que fijar `eps`.
- Añadir features como **curvatura media**, **entropía direccional** o
  **duración total** del tracking.
- Clustering de **series temporales completas** con DTW + KMeans
  (tslearn), trabajando sobre las trayectorias punto a punto.
- Validación cruzada de la estabilidad de los clusters (bootstrap +
  Adjusted Rand Index).
