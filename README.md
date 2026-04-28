# Análisis del Dataset IRIS con PySpark sobre Hadoop YARN

**Tarea 1.1** — Implementar un clúster con Spark y Hadoop  
**Materia:** Análisis Masivo de Datos

---

## 📋 Descripción del Proyecto

Este proyecto valida el funcionamiento de un entorno distribuido de análisis de datos con **Apache Spark** sobre **Hadoop YARN**. Se utiliza el dataset **IRIS** (clasificación de flores) para ejecutar operaciones de procesamiento distribuido como prueba funcional del clúster.

### Operaciones que realiza el notebook:

1. Configuración del entorno y sesión Spark
2. Carga del dataset IRIS desde CSV
3. Muestreo aleatorio del 30% del dataset
4. Conteo total de registros
5. Agrupación por especie de flor
6. Cálculo del promedio de cada característica por grupo
7. Visualización de resultados con Matplotlib y Seaborn

---

## 📁 Estructura del Repositorio

```
├── README.md                      # Este archivo
├── Analisis_IRIS_PySpark.ipynb    # Notebook principal de análisis
└── archive/
    └── IRIS.csv                   # Cargar el dataset
```

---

## ⚙️ Requisitos Previos

### Software necesario en la máquina **máster**

| Software | Versión | Verificar instalación |
|----------|---------|----------------------|
| **Python** | 3.11.x | `python3 --version` |
| **Java (JDK/JRE)** | 8 o 11 | `java -version` |
| **Apache Hadoop** | 3.x | `hadoop version` |
| **Apache Spark** | 3.4.x | `spark-submit --version` |

### Librerías de Python

| Librería | Propósito |
|----------|-----------|
| `pyspark` | Interfaz Python para Apache Spark |
| `matplotlib` | Visualización de gráficos |
| `seaborn` | Gráficos estadísticos |
| `pandas` | Manipulación de datos (usado internamente) |
| `numpy` | Operaciones numéricas |

---

## 🚀 Instalación y Configuración

### Paso 1: Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd "1.1 Tarea - Implementar un cluster con Spark y Hadoop"
```

### Paso 2: Instalar dependencias de Python

```bash
pip install pyspark==3.4.1 matplotlib seaborn pandas numpy
```

> **Nota:** Si usas un entorno virtual, actívalo antes de instalar.

### Paso 3: Configurar variables de entorno

Asegúrate de tener las siguientes variables de entorno configuradas en la máquina máster:

```bash
# En Linux/Mac — agregar al archivo ~/.bashrc o ~/.profile
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64    # Ajustar según tu instalación
export HADOOP_HOME=/opt/hadoop                          # Ajustar según tu instalación
export SPARK_HOME=/opt/spark                            # Ajustar según tu instalación
export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
export PATH=$PATH:$JAVA_HOME/bin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$SPARK_HOME/bin
```

```bash
# Aplicar los cambios
source ~/.bashrc
```

> **⚠️ Importante:** El notebook configura `JAVA_HOME` programáticamente en la primera celda de código. **Deben ajustar la ruta** según la instalación de Java en su máquina máster. Buscar la línea:
> ```python
> os.environ['JAVA_HOME'] = r'C:\Program Files\Java\jre1.8.0_333'
> ```
> Y cambiarla por la ruta correspondiente en Linux, por ejemplo:
> ```python
> os.environ['JAVA_HOME'] = '/usr/lib/jvm/java-8-openjdk-amd64'
> ```

### Paso 4: Verificar que Hadoop y YARN estén corriendo

```bash
# Verificar servicios de Hadoop
jps

# Deben aparecer al menos:
# - NameNode
# - DataNode
# - ResourceManager
# - NodeManager
# - SecondaryNameNode
```

```bash
# Verificar el estado de YARN
yarn node -list

# Debe mostrar los nodos workers conectados
```

### Paso 5: Instalar Jupyter (si no está instalado)

```bash
pip install jupyter
```

---

## ▶️ Ejecución del Notebook

### Opción 1: Ejecutar con Jupyter Notebook

```bash
jupyter notebook Analisis_IRIS_PySpark.ipynb
```

Se abrirá el navegador. Ejecuta todas las celdas en orden con **Cell → Run All** o `Ctrl + Shift + Enter` celda por celda.

### Opción 2: Ejecutar con JupyterLab

```bash
pip install jupyterlab
jupyter lab Analisis_IRIS_PySpark.ipynb
```

### Opción 3: Ejecutar desde VS Code

1. Abrir VS Code en el directorio del proyecto
2. Instalar la extensión **Jupyter** de Microsoft
3. Abrir `Analisis_IRIS_PySpark.ipynb`
4. Seleccionar el kernel de Python 3.11
5. Ejecutar todas las celdas

---

## 🔧 Configuración del Modo de Ejecución

El notebook viene configurado en **modo local** por defecto. Para ejecutarlo en el **clúster Hadoop YARN**, solo hay que cambiar **una línea** en la celda de creación de la sesión Spark:

### Modo Local (por defecto — para pruebas individuales)

```python
spark = SparkSession.builder \
    .appName('Prueba_Cluster_IRIS') \
    .master('local[*]') \          # ← Usa todos los cores locales
    .config('spark.driver.memory', '2g') \
    .config('spark.ui.showConsoleProgress', 'false') \
    .getOrCreate()
```

### Modo YARN (para el clúster distribuido)

```python
spark = SparkSession.builder \
    .appName('Prueba_Cluster_IRIS') \
    .master('yarn') \              # ← Ejecuta en el clúster YARN
    .config('spark.driver.memory', '2g') \
    .config('spark.ui.showConsoleProgress', 'false') \
    .getOrCreate()
```

> **📌 Nota:** Para modo YARN, la variable `HADOOP_CONF_DIR` debe apuntar al directorio con los archivos `core-site.xml`, `hdfs-site.xml` y `yarn-site.xml`.

---

## 🌐 Configuración de Red (VPN)

Para que los nodos workers se conecten al máster:

1. Todos los integrantes deben estar conectados a la misma VPN (Tailscale, Hamachi o WireGuard)
2. El máster debe tener los puertos necesarios abiertos:
   - `8088` — YARN ResourceManager Web UI
   - `9870` — HDFS NameNode Web UI
   - `4040` — Spark Application UI
   - `7077` — Spark Master (si se usa standalone)
3. Los workers deben poder hacer ping al máster por su IP/hostname VPN

---

## 📊 Resultados Esperados

Al ejecutar el notebook correctamente, obtendrás:

| Resultado | Descripción |
|-----------|-------------|
| **Esquema del DataFrame** | 4 columnas numéricas + 1 categórica |
| **Conteo total** | 150 registros originales, ~45 en la muestra |
| **Distribución por especie** | Gráfico de barras y pastel |
| **Promedios por especie** | Gráfico de barras agrupadas |
| **Mapa de calor** | Heatmap de promedios con Seaborn |
| **Boxplots** | Distribución de cada característica |
| **Info del clúster** | Versión Spark, Master URL, App ID |

---

## 🐛 Solución de Problemas Comunes

### Error: `JAVA_HOME is not set`

```bash
# Verificar dónde está Java
which java
readlink -f $(which java)

# Configurar JAVA_HOME con la ruta encontrada
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

### Error: `Could not find or load main class org.apache.spark.deploy.SparkSubmit`

```bash
# Verificar SPARK_HOME
echo $SPARK_HOME
# Si está vacío, configurarlo:
export SPARK_HOME=/opt/spark
```

### Error: `Connection refused` al conectar a YARN

```bash
# Verificar que YARN esté corriendo
yarn node -list

# Si no hay nodos, iniciar YARN:
$HADOOP_HOME/sbin/start-yarn.sh
```

### Error: `Py4JJavaError` o problemas de Java

```bash
# Verificar compatibilidad Java-Spark
java -version    # Debe ser Java 8 u 11
spark-submit --version    # Verificar versión de Spark
```

### Error: `File not found: IRIS.csv`

Asegúrate de ejecutar el notebook desde el directorio raíz del proyecto:

```bash
cd "1.1 Tarea - Implementar un cluster con Spark y Hadoop"
jupyter notebook Analisis_IRIS_PySpark.ipynb
```

---

## 👥 Equipo

| Rol | Responsabilidad |
|-----|-----------------|
| **Líder (Máster)** | Instalar y configurar Hadoop YARN, ejecutar el notebook |
| **Workers** | Configurar sus máquinas como nodos de trabajo via VPN |

---

## 📚 Referencias

- [Apache Spark - Documentación oficial](https://spark.apache.org/docs/3.4.1/)
- [PySpark API Reference](https://spark.apache.org/docs/3.4.1/api/python/)
- [Hadoop YARN - Guía de configuración](https://hadoop.apache.org/docs/stable/hadoop-yarn/hadoop-yarn-site/YARN.html)
- [Dataset IRIS - UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/iris)
