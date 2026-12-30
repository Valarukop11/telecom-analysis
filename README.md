# 📊 Análisis del comportamiento de usuarios de ConnectaTel

## 1. Descripción del proyecto

Este proyecto tiene como objetivo analizar el comportamiento de los usuarios de ConnectaTel, una empresa de telecomunicaciones, mediante la exploración de datos demográficos y patrones de consumo de servicios móviles.

A través del análisis de llamadas y mensajes, se busca identificar segmentos de clientes según su edad y nivel de uso, reconocer patrones de consumo y detectar oportunidades que permitan mejorar la oferta comercial de la empresa.

El proyecto forma parte de un ejercicio de análisis de datos y aplica técnicas de exploración, limpieza, transformación y visualización de información utilizando Python.

## 2. Objetivos

- Explorar y comprender la estructura y calidad de los datos.
- Identificar y tratar valores faltantes, inconsistencias y datos inválidos.
- Analizar las características demográficas de los usuarios.
- Examinar los patrones de consumo de llamadas y mensajes.
- Identificar posibles valores atípicos (outliers).
- Segmentar a los usuarios según su nivel de uso.
- Proponer recomendaciones comerciales basadas en los resultados obtenidos.

## 3. Datos utilizados

El análisis utiliza tres conjuntos de datos en formato CSV:

| Archivo | Descripción |
|---|---|
| `users_latam.csv` | Información de los usuarios, incluyendo edad, ciudad y plan contratado. |
| `plans.csv` | Características y condiciones de los planes disponibles. |
| `usage.csv` | Registros de actividad de los usuarios, incluyendo llamadas y mensajes. |

La variable `user_id` permite relacionar la información de los usuarios con sus registros de actividad.

**Nota:** Los archivos originales de datos deben colocarse en la carpeta `datasets/` para reproducir el análisis. Si los datos tienen restricciones de distribución, no deben publicarse directamente en el repositorio.

## 4. Herramientas y tecnologías

El proyecto fue desarrollado utilizando:

- **Python:** lenguaje de programación para el análisis de datos.
- **Pandas:** limpieza, manipulación y transformación de datos.
- **NumPy:** operaciones numéricas.
- **Matplotlib:** visualización de datos.
- **Seaborn:** elaboración de gráficos estadísticos.
- **Jupyter Notebook:** entorno interactivo para desarrollar y documentar el análisis.
- **Git y GitHub:** control de versiones y publicación del proyecto.

## 5. Desarrollo del análisis

El proyecto se desarrolló mediante las siguientes etapas:

### 5.1 Exploración de datos
- Carga de los archivos CSV.
- Revisión de dimensiones, columnas y tipos de datos.
- Análisis de estadísticas descriptivas.
- Identificación de valores faltantes e inconsistencias.

### 5.2 Limpieza y preparación
- Tratamiento de edades inválidas.
- Identificación de ciudades desconocidas.
- Conversión de variables de fecha.
- Revisión de valores faltantes según el tipo de actividad.
- Preparación de las tablas para su posterior integración.

### 5.3 Integración de información
- Agrupación de registros de actividad por usuario.
- Cálculo de la cantidad de llamadas y mensajes.
- Suma de los minutos de llamada.
- Integración de la información demográfica y de consumo en una tabla de usuarios.

### 5.4 Análisis exploratorio y visualización
- Distribución de edades según el plan contratado.
- Análisis de la cantidad de llamadas y mensajes.
- Elaboración de histogramas y diagramas de caja (boxplots).
- Comparación de patrones de consumo entre usuarios.

### 5.5 Identificación de valores atípicos
Se utilizó el método del rango intercuartílico (IQR) para identificar posibles valores extremos en las variables de consumo.

Los valores identificados se analizaron considerando su posible relevancia para el negocio, evitando eliminarlos automáticamente cuando podían representar comportamientos reales de los usuarios.

### 5.6 Segmentación de usuarios
Se establecieron tres categorías de usuarios según la cantidad de llamadas y mensajes:

- **Bajo uso:** menos de 5 llamadas y menos de 5 mensajes.
- **Uso medio:** usuarios que no pertenecen al grupo de bajo uso y realizan menos de 10 llamadas y menos de 10 mensajes.
- **Alto uso:** usuarios que no cumplen las condiciones de los segmentos anteriores.

## 6. Principales hallazgos

Entre los resultados obtenidos durante el análisis destacan:

- Se identificaron 55 registros con edades inválidas (`-999`), equivalentes al 1.38% de los usuarios.
- Se encontraron 469 registros sin información de ciudad, correspondientes al 11.73% de los usuarios.
- Las edades de los usuarios se encuentran entre 18 y 79 años, con un promedio de 48.12 años.
- Se identificaron posibles valores atípicos en la cantidad de mensajes, llamadas y minutos de conversación.
- Se construyó una clasificación de usuarios en tres segmentos de consumo: bajo, medio y alto.

Estos resultados permiten comprender mejor la composición de la base de clientes y reconocer diferencias en sus patrones de utilización de los servicios.

## 7. Recomendaciones de negocio

A partir de los resultados del análisis, se plantean las siguientes recomendaciones:

- Diseñar planes económicos para usuarios de bajo consumo.
- Ofrecer alternativas equilibradas para usuarios de consumo medio.
- Evaluar paquetes con mayores beneficios para usuarios de alto consumo.
- Implementar estrategias de fidelización para clientes con mayores necesidades de comunicación.
- Analizar los ingresos y costos por segmento para identificar cuáles generan mayor rentabilidad.
- Utilizar la información demográfica y de consumo para orientar campañas comerciales.

## 8. Estructura del repositorio

La organización propuesta para el repositorio es:

```text
connectatel-analisis-usuarios/
│
├── datasets/
│   ├── users_latam.csv
│   ├── plans.csv
│   └── usage.csv
│
├── notebooks/
│   └── analisis_connectatel.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

*La estructura puede ajustarse a los nombres y carpetas definitivos de tu proyecto.*

## 9. Instalación y reproducción del análisis

### Requisitos previos

- Python 3.10 o superior.
- Jupyter Notebook o JupyterLab.
- Git.

### Instalar las dependencias

Clonar el repositorio:

```bash
git clone https://github.com/TU-USUARIO/connectatel-analisis-usuarios.git
```

Ingresar a la carpeta:

```bash
cd connectatel-analisis-usuarios
```

Instalar las bibliotecas:

```bash
pip install -r requirements.txt
```

Iniciar Jupyter Notebook:

```bash
jupyter notebook
```

Abrir el notebook ubicado en la carpeta `notebooks/` y ejecutar las celdas en orden.

**Importante:** los archivos CSV deben estar disponibles en la ruta esperada por el notebook para que el análisis pueda ejecutarse correctamente.

## 10. Autor

**[Abraham Palacios Romero]**

Proyecto de análisis de datos desarrollado con Python.

- GitHub: [https://github.com/Valarukop11]
- Proyecto: Análisis del comportamiento de usuarios de ConnectaTel

---

*Este proyecto tiene fines académicos y de aprendizaje, y demuestra la aplicación de herramientas de análisis de datos para transformar información en hallazgos útiles para la toma de decisiones.*
