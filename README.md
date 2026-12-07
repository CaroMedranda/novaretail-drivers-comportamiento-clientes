# Explorando drivers de comportamiento en NovaRetail+

## 📌 Descripción del proyecto

Este proyecto desarrolla un análisis correlacional del comportamiento de 15.000 clientes de NovaRetail+, una plataforma de comercio electrónico en Latinoamérica, con el propósito de identificar qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado durante 2024.

A través de técnicas estadísticas y visualizaciones, se examinan las relaciones entre variables de comportamiento, características de los clientes y resultados económicos, con el fin de generar hallazgos que puedan apoyar las estrategias de crecimiento y retención.

**Objetivo de negocio:** Identificar patrones de comportamiento asociados con la generación de ingresos y proporcionar recomendaciones basadas en datos para la toma de decisiones.

## 🎯 Objetivos del análisis

- Explorar y preparar el conjunto de datos.
- Identificar relaciones entre variables numéricas, binarias y categóricas.
- Aplicar diferentes coeficientes de correlación según el tipo de variable.
- Analizar patrones mediante matrices de correlación y gráficos de dispersión.
- Interpretar los resultados desde una perspectiva de negocio.
- Documentar limitaciones y proponer próximos pasos.

## 🛠️ Herramientas y tecnologías

- Python
- Pandas y NumPy
- Matplotlib y Seaborn
- SciPy
- Jupyter Notebook / Google Colab
- Estadística descriptiva y análisis correlacional

## 📂 Estructura del repositorio

```text
novaretail-drivers-comportamiento-clientes/
│
├── datos/
│   └── novaretail_comportamiento_clientes_2024.csv
│
├── imagenes/
│   ├── Heatmap_variables_numericas.png
│   ├── compras_mes_vs_ingreso_anual.png
│   └── visitas_mes_vs_gasto_publicidad_dirigida.png
│
├── notebooks/
│   └── S8 Student Version-Project-NovaRetail.ipynb
│
└── README.md
```

## 📊 Dataset

El conjunto de datos contiene 15.000 registros y 12 variables relacionadas con el comportamiento y las características de los clientes.

Entre las variables analizadas se encuentran:

| Variable | Descripción |
|---|---|
| edad | Edad del cliente |
| nivel_ingreso | Ingreso anual estimado |
| visitas_mes | Visitas mensuales a la plataforma |
| compras_mes | Compras realizadas mensualmente |
| gasto_publicidad_dirigida | Gasto asignado en publicidad dirigida |
| satisfaccion | Nivel de satisfacción del cliente (1 a 5) |
| miembro_premium | Pertenencia al programa premium (0/1) |
| abandono | Indicador de abandono (0/1) |
| tipo_dispositivo | Dispositivo utilizado |
| region | Región geográfica |
| ingreso_anual | Ingreso anual generado por el cliente |

La variable principal del análisis es `ingreso_anual`.

## 🔎 Etapas del análisis

**1. Exploración y preparación de datos**
- Revisión de dimensiones, estructura y tipos de datos.
- Identificación de valores faltantes y revisión de rangos.
- Análisis de variables numéricas, binarias y categóricas.
- Ajuste del tipo de dato de la variable `edad`.

**2. Análisis exploratorio y visualización**
- Construcción de una matriz de correlación (Heatmap).
- Identificación de relaciones relevantes entre variables.
- Elaboración de gráficos de dispersión (Scatterplots).
- Evaluación de dirección, magnitud, dispersión y posibles valores atípicos.

**3. Análisis de correlación**
Se aplicaron diferentes técnicas según la naturaleza de las variables:

- **Pearson:** para evaluar relaciones lineales entre variables numéricas.
- **Spearman:** para analizar relaciones monotónicas.
- **Punto-biserial:** para evaluar asociaciones entre variables binarias y numéricas.
- **V de Cramér:** para medir asociaciones entre variables categóricas.

**4. Interpretación de resultados**
- Evaluación de la magnitud y dirección de las asociaciones.
- Identificación de posibles relaciones entre comportamiento e ingresos.
- Interpretación de los resultados desde la perspectiva del negocio.
- Formulación de recomendaciones para crecimiento y retención.

**5. Limitaciones y próximos pasos**
- Identificación de posibles dependencias entre variables.
- Reconocimiento de información no disponible.
- Propuesta de análisis adicionales y validaciones.

## 📈 Principales hallazgos

### 1. Frecuencia de compra e ingreso anual

Se identificó una asociación positiva muy fuerte entre las compras mensuales y el ingreso anual.

- Pearson: **0.9671**
- Spearman: **0.9674**

Los clientes que realizan más compras mensuales tienden a generar mayores ingresos anuales.

**Implicación de negocio:** Analizar los hábitos de compra y los segmentos de clientes con mayor frecuencia de transacciones para identificar oportunidades de fidelización y crecimiento.

### 2. Visitas mensuales y gasto en publicidad dirigida

Se encontró una asociación positiva moderada entre las visitas mensuales y el gasto en publicidad dirigida.

- Pearson: **0.5789**
- Spearman: **0.5592**

Los clientes con mayor frecuencia de visitas tienden a presentar mayores valores de gasto en publicidad dirigida.

**Implicación de negocio:** Analizar los segmentos con mayor frecuencia de visitas y evaluar el comportamiento de las campañas para identificar oportunidades de optimización de la inversión publicitaria.

### 3. Preferencia de dispositivos y región

El análisis mostró una asociación prácticamente nula entre el tipo de dispositivo utilizado y la región geográfica.

- V de Cramér: **0.0123**
- Valor p: **0.5964**

No se encontró evidencia estadística suficiente para afirmar que las preferencias de dispositivos varíen según la región.

**Implicación de negocio:** Mantener una experiencia digital optimizada para dispositivos móviles, escritorio y tablet en todas las regiones.

## 📉 Visualizaciones

### Matriz de correlación (Heatmap)

![Heatmap de variables numéricas](imagenes/Heatmap_variables_numericas.png)

### Compras mensuales vs. ingreso anual

![Compras mensuales e ingreso anual](imagenes/compras_mes_vs_ingreso_anual.png)

### Visitas mensuales vs. gasto en publicidad dirigida

![Visitas mensuales y gasto en publicidad dirigida](imagenes/visitas_mes_vs_gasto_publicidad_dirigida.png)

## 💡 Conclusiones

El análisis permitió identificar que la frecuencia de compra presenta la asociación más fuerte con el ingreso anual generado por los clientes, mientras que las visitas mensuales muestran una asociación moderada con el gasto en publicidad dirigida.

Por otra parte, no se encontró evidencia estadística suficiente de una asociación entre la región geográfica y el tipo de dispositivo utilizado.

Estos resultados permiten identificar patrones relevantes para orientar futuras estrategias de crecimiento, fidelización y optimización de campañas.

**Consideración importante:** La correlación no implica causalidad. Además, es necesario validar cómo se construyó la variable `ingreso_anual`, debido a su elevada correlación con `compras_mes`, antes de utilizar ambas variables en modelos predictivos.

## ⚠️ Limitaciones del análisis

- No se verificó la metodología de cálculo de la variable `ingreso_anual`.
- El conjunto de datos corresponde al año 2024 y no incluye información histórica del comportamiento de los clientes.
- No se dispone de variables adicionales como antigüedad del cliente, productos comprados o resultados detallados de campañas publicitarias.
- Las asociaciones identificadas no permiten establecer relaciones causales.

## 🚀 Próximos pasos

- Profundizar en la segmentación de clientes por región y pertenencia al programa premium.
- Evaluar los factores asociados al abandono de clientes.
- Incorporar información histórica y resultados de campañas publicitarias.
- Validar la construcción de las variables relacionadas con los ingresos.
- Explorar modelos predictivos una vez verificadas las relaciones entre variables.

## ▶️ Cómo reproducir el proyecto

1. Clonar o descargar este repositorio.
2. Abrir el notebook ubicado en la carpeta `notebooks/`.
3. Ejecutarlo utilizando Jupyter Notebook o Google Colab.
4. Asegurarse de cargar el archivo CSV ubicado en la carpeta `datos/`.
5. Ejecutar las celdas en orden para reproducir la exploración, visualizaciones y análisis estadístico.

Si se utiliza Google Colab, se debe cargar el dataset y verificar la ruta indicada en la instrucción `pd.read_csv()` antes de ejecutar el notebook.

---

**Proyecto desarrollado como parte de mi formación en Data Analytics en TripleTen.**


