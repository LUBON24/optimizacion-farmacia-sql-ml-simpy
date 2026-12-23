# Sistema Integrado de Optimización de Flujo en Farmacia (SQL + ML + SimPy)

Código en Google Colab para analizar tiempos de atención en farmacia ambulatoria (376 registros, 3 días) mediante:
- Cálculo de tamaño muestral piloto (primeros 50 registros)
- Procesamiento relacional SQLite con `LAG()` (inicio diario 07:00 AM)
- Modelos predictivos de duración del servicio (`OLS`, `CART`, `Random Forest Regressor`)
- Simulación de eventos discretos en SimPy (30 réplicas, escenarios E0–E3)
- Auditoría estadística (Kolmogorov-Smirnov, Shapiro-Wilk, Levene, ANOVA de Welch, Kruskal-Wallis, Games-Howell)
- Panel interactivo (`ipywidgets`) para agregar/eliminar registros y dashboard de 6 gráficos

## Abrir directamente en Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LUBON24/optimizacion-farmacia-sql-ml-simpy/blob/main/ml_des_farmacia_publica.ipynb)

- **Copia versionada en GitHub (recomendada para reproducir resultados):** [Abrir `ml_des_farmacia_publica.ipynb` en Colab](https://colab.research.google.com/github/LUBON24/optimizacion-farmacia-sql-ml-simpy/blob/main/ml_des_farmacia_publica.ipynb)
- **Cuaderno original en Colab (Google Drive):** https://colab.research.google.com/drive/1ESghYdYC0DyvMGkYndA5ZLP-koW3FL7j?usp=sharing

## Cómo ejecutarlo con los datos incluidos

1. **Descarga el archivo de datos:** haz clic en `tiempos.csv` en este repositorio y luego en el icono **Download raw file** (flecha hacia abajo) para guardarlo en tu computadora con ese mismo nombre (`tiempos.csv`).
2. **Abre el cuaderno:** pulsa el botón **Open In Colab** de arriba.
3. **Sube `tiempos.csv` a Colab:** en el panel izquierdo de Colab, haz clic en el icono de carpeta **📁 (Archivos)** → icono **Subir al almacenamiento de sesión** y selecciona `tiempos.csv`.
4. **Ejecuta todo:** ve a **Entorno de ejecución** → **Ejecutar todas** (o presiona `Ctrl + F9`).

El cuaderno generará automáticamente:
- Las tablas estadísticas y KPIs en pantalla
- El panel interactivo para agregar o eliminar filas
- `dashboard_kpis_6_graficos.png` (dashboard de 6 gráficos en 300 dpi)
- `tiempos_actualizado.xlsx` (copia sincronizada de la base de datos)
