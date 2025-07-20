# Impacto de variables sociodemográficas en cáncer usando técnicas de Ciencia de Datos

Proyecto realizado para obtener el título de Ingeniería en Telemática en UPIITA - IPN.

En este trabajo se desarrolló un sistema que asocia datos sobre la enfermedad del cáncer considerando variables
sociodemográficas, con el fin de determinar los grupos de entidades federativas que comparten tasas de personas con
cada tipo de cáncer, tasas de personas con algún tipo de cáncer por cada categoría de empleo, y tasas de
personas con algún tipo de cáncer por cada nivel académico similares en el país. Se aplicaron técnicas de Ciencia
de Datos, diseñando dashboards para visualizar la información de la enfermedad por cada estado del país.

Se usaron datasets abiertos de salud del país, disponibles en la plataforma del Instituto Nacional de Estadística
y Geografía (INEGI). Además, se incluyeron bases de datos para integrar los datos disponibles
con las categorías de empleo y niveles académicos del país.

Uno de los desafíos que se presentaron en la realización de este trabajo fue la limpieza de estas
fuentes de datos, la experimentación con técnicas de Ciencia de Datos, y el despliegue
de la asociación de los mismos en una aplicación web tipo tablero.

## Tecnologías utilizadas

- **Python**: Lenguaje de programación principal. Para este proyecto en específico se utilizó la versión `3.10.0`.  
  Librerías de Python utilizadas:
  - `pandas`: Para la manipulación de datos.
  - `numpy`: Para realizar cálculos numéricos.
  - `matplotlib`: Para crear gráficos estáticos (barras, líneas, pasteles, histogramas, etc.).
  - `pymysql`: Para la conexión de Python con MySQL.
  - `plotly`: Para crear gráficos interactivos con la posibilidad de mostrarlos en una página web.
  - `scikit-learn`: Usada para crear modelos de *Machine Learning*, técnicas de ciencia de datos y métricas de evaluación.
- **Dash**: Framework de Python utilizado para crear dashboards web interactivos. Permite crear interfaces *front-end* con Python y mostrar los gráficos creados con la librería `plotly`.
- **Flask**: Micro-framework para Python que permite crear aplicaciones web de forma rápida y sencilla. En este proyecto se utilizó la versión `2.3.2`.
- **MySQL**: Gestor de base de datos relacional para almacenar la información de las entidades federativas, niveles académicos y categorías de empleo.
- **HTML**: Lenguaje utilizado para crear elementos en una página web.
- **CSS**: Lenguaje usado para dar estilo y diseño a los elementos definidos con HTML.

## Características del proyecto

### Extracción, Transformación y Carga de datos (ETL)

Se recopilaron fuentes de datos abiertas relacionadas con la educación y el empleo en México. Además, se tomó una base de datos de personas con cáncer. Posteriormente, se realizó una exploración inicial utilizando la librería `pandas` para la manipulación de datos y `matplotlib` para la creación de gráficos.

Una vez analizados, los datos fueron integrados en un solo repositorio y se sometieron a una etapa de preprocesamiento para dejarlos listos para su análisis.

### Creación de Modelos de *Machine Learning*

Se evaluaron y seleccionaron diversos algoritmos de ciencia de datos que permitieron el agrupamiento y la asociación de variables educativas y laborales con la incidencia de cáncer.

Utilizando los datos unificados y la librería `scikit-learn`, se construyeron múltiples modelos de *Machine Learning*. Se aplicaron técnicas como `PCA` (Análisis de Componentes Principales) para la reducción de dimensionalidad y `Grid Search` para la optimización de hiperparámetros, así como diferentes métricas de evaluación.

Para el agrupamiento de datos se utilizaron los siguientes algoritmos:

- `K-means`
- `Agglomerative Clustering`
- `OPTICS`

Las métricas de evaluación empleadas fueron:

- `Silhouette Score`
- `Calinski-Harabasz Index`

### Aplicación Web

Se desarrolló una aplicación web usando HTML, CSS y el micro-framework de Python llamado `Flask`. Se usa la librería `Plotly` en conjunto con el framework `Dash` para crear gráficos interactivos y mostrarlos en la página web.

## Características de la aplicación web

### Base de datos

- Se creó una base de datos usando MySQL.
- Se diseñó una base de datos utilizando el modelo entidad-relación (MER).
- La base de datos cuenta con tablas que gestionan la información de los niveles académicos, categorías de empleo, entidades federativas y tipos de cáncer.

### Estructura de la aplicación web

- `models/`: Carpeta donde se almacenan las clases que representan a las tablas en la base de datos. Estas clases se usan específicamente para darle formato a los datos.
- `templates/`: Carpeta donde se almacenan las vistas que conforman la aplicación web.
- `flask_app.py`: Archivo que contiene la lógica de control de las rutas.
- `assets/`: Carpeta donde se almacenan los recursos estáticos de la aplicación web.
- `dash_app.py`: Archivo que contiene las funciones que se usan para generar los gráficos interactivos en la aplicación web.

### Páginas de la aplicación web

La aplicación web cuenta con las siguientes rutas:

- **Inicio**: Página donde se muestra información al usuario sobre qué verá y cómo deberá usar la aplicación web.
- **Correlación**: Página donde se muestra la correlación obtenida entre los niveles académicos con los tipos de cáncer y las categorías de empleo con los tipos de cáncer en México.
- **Características**: Página donde se muestra un mapa de México con división por estado. En esta página se presentan gráficos interactivos.

## Futuras mejoras

- Usar SQLAlchemy.
- Dockerizar.
- Despliegue en AWS.

---

# Impact of Sociodemographic Variables on Cancer Using Data Science Techniques

Project carried out to obtain the degree in Telematics Engineering at UPIITA - IPN.

This work developed a system that associates cancer disease data with sociodemographic variables, in order to identify groups of Mexican states that share similar rates of people with each type of cancer, employment categories, and educational levels. Data Science techniques were applied, including the design of dashboards to visualize the disease data per state.

Open health datasets from the country were used, obtained from the National Institute of Statistics and Geography (INEGI). Additionally, databases were included to integrate available information with the country's employment categories and academic levels.

One of the main challenges in this work was cleaning these data sources, experimenting with Data Science techniques using the available data, and deploying the associations through a web dashboard application.

## Technologies Used

- **Python**: Main programming language. Version `3.10.0` was used specifically for this project.  
  Python libraries used:
  - `pandas`: For data manipulation.
  - `numpy`: For numerical computations.
  - `matplotlib`: For creating static charts (bar, line, pie, histograms, etc.).
  - `pymysql`: For connecting Python with MySQL.
  - `plotly`: For creating interactive charts with the ability to display them on a web page.
  - `scikit-learn`: Used for building Machine Learning models, Data Science techniques, and evaluation metrics.
- **Dash**: Python framework used to create interactive web dashboards. It allows for front-end interface development in Python and displays charts created with the `plotly` library.
- **Flask**: Python micro-framework that enables rapid and easy web application development. Version `2.3.2` was used in this project.
- **MySQL**: Relational database management system used to store information about Mexican states, academic levels, and employment categories.
- **HTML**: Language used to create elements on a web page.
- **CSS**: Used to style and design the HTML-defined elements.

## Project Features

### Data Extraction, Transformation, and Loading (ETL)

Open data sources related to education and employment in Mexico were collected. A database of people with cancer was also used. Then, an initial exploration was carried out using the `pandas` library for data manipulation and `matplotlib` for chart creation.

After analysis, the data were integrated into a single repository and underwent preprocessing to prepare them for analysis.

### Machine Learning Model Creation

Several Data Science algorithms were evaluated and selected to cluster and associate educational and employment variables with cancer incidence.

Using the unified data and the `scikit-learn` library, multiple Machine Learning models were built. Techniques such as `PCA` (Principal Component Analysis) were used for dimensionality reduction and `Grid Search` for hyperparameter optimization, along with various evaluation metrics.

The clustering algorithms used were:

- `K-means`
- `Agglomerative Clustering`
- `OPTICS`

Evaluation metrics employed:

- `Silhouette Score`
- `Calinski-Harabasz Index`

### Web Application

A web application was developed using HTML, CSS, and the Python micro-framework `Flask`. The `Plotly` library was used together with the `Dash` framework to create interactive charts and display them on the web page.

## Web Application Features

### Database

- A database was created using MySQL.
- The database was designed using the Entity-Relationship Model (ERM).
- It includes tables that manage information related to academic levels, employment categories, Mexican states, and types of cancer.

### Web Application Structure

- `models/`: Folder containing classes representing database tables. These classes are specifically used for data formatting.
- `templates/`: Folder containing the views that make up the web application.
- `flask_app.py`: File containing the route controller logic.
- `assets/`: Folder containing the web application's static resources.
- `dash_app.py`: File containing the functions used to generate the interactive charts for the web application.

### Web Application Pages

The web application includes the following routes:

- Home: Page that provides the user with information on what the application does and how to use it.
- Correlation: Page that displays the correlation found between academic levels and cancer types, and between employment categories and cancer types in Mexico.
- Features: Page showing an interactive map of Mexico, with each state highlighted. Interactive charts are also displayed here.

## Future Improvements

- Use SQLAlchemy.
- Dockerize the application.
- Deploy on AWS.
