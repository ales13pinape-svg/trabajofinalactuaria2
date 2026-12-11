# trabajofinalactuaria2
segundo trabajo
Pronóstico de casos nuevos de VIH en México
Proyecto de análisis de series de tiempo que compara modelos ARIMA y ARIMAX para analizar y pronosticar el número anual de casos nuevos de VIH diagnosticados en México.

El análisis utiliza datos anuales de 2000 a 2023 y evalúa dos pronósticos para 2024 y 2025. El modelo ARIMAX incorpora una variable exógena indicadora para el año 2020, con el propósito de controlar ese año asociado a la pandemia de COVID-19.
Objetivo
Explorar el comportamiento histórico de los casos nuevos de VIH diagnosticados en México y comparar el desempeño de:
- ARIMA: modelo autorregresivo integrado de media móvil.
- ARIMAX: modelo ARIMA que incluye una variable exógena (covid2020).
La comparación se realiza mediante el criterio AIC durante la selección del orden y las métricas MAE y MAPE en un conjunto de prueba.
Contenido del proyecto
- VIH.ipynb: notebook de Jupyter con la carga de datos, análisis exploratorio, selección de modelos, evaluación y pronósticos.
- README.md: documentación del proyecto.
Datos utilizados
El notebook contiene una serie anual con el número de casos nuevos de VIH diagnosticados en México para cada año de 2000 a 2023.

Los valores están definidos directamente dentro del notebook mediante un diccionario de Python y se convierten en una serie temporal de pandas.
Nota sobre la fuente: el notebook no especifica la fuente bibliográfica o institucional de los datos. Se recomienda agregar aquí el nombre de la institución, el enlace y la fecha de consulta antes de publicar el repositorio.

Metodología
1. Preparación y exploración
- Se construye una serie temporal anual llamada casos.
- Se grafica la evolución de los casos entre 2000 y 2023.
- Se aplica la prueba de Dickey-Fuller aumentada (ADF) para evaluar la estacionariedad. El notebook imprime su valor p; utiliza 0.05 como referencia.
2. Variable exógena
Se crea la variable covid2020:
- Toma el valor 1 para el año 2020.
- Toma el valor 0 para los demás años.
Esta variable se incorpora únicamente al modelo ARIMAX.
3. Selección del orden ARIMA y ARIMAX
Se prueban combinaciones de parámetros:
- p: de 0 a 3.
- d: de 0 a 2.
- q: de 0 a 3.
Para cada combinación se ajusta un modelo y se conserva el que obtiene el menor AIC (Akaike Information Criterion). La búsqueda se realiza por separado para ARIMA y ARIMAX.
4. Evaluación
Se reservan los últimos 3 años (2021–2023) como conjunto de prueba y se ajustan los modelos con los años anteriores.

El desempeño se mide con:
- MAE (Mean Absolute Error): promedio del error absoluto entre los valores reales y los pronosticados.
- MAPE (Mean Absolute Percentage Error): promedio del error porcentual absoluto.
5. Pronóstico
Después de la evaluación, los modelos se ajustan con toda la serie histórica (2000–2023) para generar pronósticos de 2024 y 2025.

El notebook presenta:
- Pronóstico puntual.
- Límite inferior del intervalo de confianza al 95%.
- Límite superior del intervalo de confianza al 95%.
- Gráfica comparativa del histórico y los pronósticos ARIMA y ARIMAX.
Para el pronóstico futuro, covid2020 se establece en 0 tanto para 2024 como para 2025.
Tecnologías y librerías
- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- statsmodels
Instalación
Se recomienda utilizar Python 3. Para instalar las dependencias, ejecuta:
pip install pandas numpy matplotlib statsmodels notebook
Cómo ejecutar el proyecto
1. Clona este repositorio:
   git clone https://github.com/USUARIO/NOMBRE-DEL-REPOSITORIO.git
2. Entra a la carpeta:
   cd NOMBRE-DEL-REPOSITORIO
3. Inicia Jupyter Notebook:
   jupyter notebook
4. Abre VIH.ipynb y ejecuta las celdas en orden.
El notebook también contiene una instrucción para instalar statsmodels desde el propio entorno de Jupyter.

Resultados que genera
Al ejecutar el notebook se obtienen:
- Gráfica de la serie histórica.
- Valor p de la prueba ADF.
- Orden y AIC seleccionados para ARIMA y ARIMAX.
- MAE y MAPE de ambos modelos sobre el periodo de prueba.
- Tabla de pronósticos para 2024 y 2025 con intervalos de confianza al 95%.
- Gráfica comparativa de los pronósticos.
Los resultados numéricos concretos se calculan al ejecutar el notebook; por ello no se incluyen valores predeterminados en este README.
Consideraciones y limitaciones
- La serie contiene observaciones anuales de 2000 a 2023; el tamaño de muestra es limitado.
- La variable covid2020 es una variable indicadora del año 2020. Su inclusión no demuestra por sí sola una relación causal entre COVID-19 y los cambios en los diagnósticos.
- Los pronósticos para 2024 y 2025 son estimaciones del modelo, no cifras observadas ni datos oficiales.
- La evaluación utiliza los últimos tres años disponibles en la serie como prueba.
- Antes de interpretar o difundir los resultados, es importante documentar la fuente original de los datos y validar las cifras.
Autoría
Agrega aquí tu nombre o el equipo responsable del proyecto.
Licencia
Este repositorio no especifica actualmente una licencia. Si deseas permitir que otras personas reutilicen el código, agrega un archivo LICENSE con la licencia que elijas.
