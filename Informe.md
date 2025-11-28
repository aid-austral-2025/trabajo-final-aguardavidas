# Análisis de Consumos Eléctricos — App Shiny
Andrés Guiu, Mag. Marcos Prunello — Mag. Diego Marfetán
Molina, Universidad Austral

## 1. Introducción y Selección de Datos

El objetivo de este proyecto es desarrollar una herramienta interactiva
que permita analizar el comportamiento del consumo eléctrico de los
clientes de la Empresa Provincial de la Energía (EPE) de Santa Fe. La
problemática abordada se centra en la necesidad de visualizar patrones
de consumo no solo de manera tabular, sino también espacial, permitiendo
identificar zonas de alta demanda y clientes críticos.

### Fuente de Datos

Para este análisis se ha seleccionado un conjunto de datos denominado
`consuEpeAnonGeo.csv`.Estos datos provienen de registros administrativos
de la EPE y han sido sometidos a un proceso previo de anonimización para
proteger la identidad real de los usuarios, cumpliendo con las pautas de
privacidad sugeridas en la consigna.

### Variables Disponibles

El dataset cuenta con información estructurada que incluye: \*
**Variables Temporales:** Año de registro (`Anio`). \* **Variables
Categóricas:** Agencia comercial (`Agencia`) y Bimestre (`Btre`). \*
**Variables Numéricas:** Consumo promedio (`ConProm`) y último consumo
registrado (`UltCons`). \* **Georreferencia:** Latitud y Longitud
(`lat_sf`, `lon_sf`) para la ubicación espacial de los suministros.

------------------------------------------------------------------------

## 2. Limpieza y Preprocesamiento

El proceso de limpieza se ha automatizado mediante un script en R,
integrado directamente en la lógica del servidor de la aplicación Shiny.
Se han realizado las siguientes tareas para asegurar la calidad de la
información:

1.  **Lectura y Codificación:** Se detectó que el archivo origen utiliza
    codificación `ISO-8859-1`, lo cual fue tratado explícitamente
    durante la importación para evitar errores en caracteres especiales
    (tildes y ñ) en los nombres de clientes y calles.
2.  **Tratamiento de Valores Nulos en Métricas:** Para el cálculo de los
    KPIs (como el Consumo Total), se implementó la función
    `sum(..., na.rm = TRUE)` para evitar que valores faltantes en la
    columna `UltCons` propaguen errores en los indicadores agregados.
3.  **Limpieza para Georreferenciación:** Específicamente para la
    visualización en el mapa, se aplicó un filtro estricto para
    descartar registros que carecen de coordenadas válidas.
    -   *Acción:* Se eliminan filas donde `lat_sf` o `lon_sf` son `NA`.
    -   *Código:* `filter(!is.na(lat_sf), !is.na(lon_sf))`.
    -   *Justificación:* Esto evita fallos en el renderizado de la
        librería Leaflet y asegura que solo se muestren puntos con
        ubicación confirmada.

------------------------------------------------------------------------

## 3. Exploración y Análisis Visual

Dado que la exploración estática puede resultar insuficiente para
grandes volúmenes de datos geográficos, se optó por desarrollar una
**ShinyApp** que permite al usuario interactuar dinámicamente con la
información ( Usé como plantilla y referencia la app de IMDb del apunte
2 - 4.5 que me gustó el diseño)

### Interfaz y Dinamismo

La aplicación utiliza el framework `bslib` con el tema “flatly” para
ofrecer una experiencia de usuario moderna y responsiva. El usuario
“participa” de la exploración mediante un panel de control lateral que
permite filtrar toda la información por: **Año:** Selección numérica del
período fiscal. **Agencia:** Menú de opciones (Radio Buttons) generado
dinámicamente a partir de los datos únicos disponibles en el dataset.

### Visualizaciones Implementadas

#### A. Tablero de Control (Dashboard)

Al seleccionar una Agencia y un Año, el usuario visualiza
inmediatamente: **Indicadores Clave (KPIs):** Dos tarjetas (`value_box`)
que resumen la “Cantidad de Usuarios” y el “Consumo Total (kWh)” del
segmento seleccionado, formateados con separadores de miles para
facilitar la lectura. **Ranking de Consumo:** Un gráfico de barras
(`ggplot2`) que identifica el **Top 5 de Consumidores**. *Valor
analítico:* Permite detectar rápidamente anomalías o grandes clientes
(potenciales industrias o grandes superficies) dentro de una agencia
residencial. \* *Estética:* Se utiliza un gradiente de color (de
amarillo `#f7fcba` a rojo `#cd2710`) para enfatizar visualmente la
intensidad del consumo.

#### B. Análisis Geoespacial (Mapa)

Se implementó un mapa interactivo con `leaflet` que ofrece dos capas de
información simultáneas: 1. **Marcadores Individuales:** Al hacer clic
en un cliente, un *popup* despliega su nombre, agencia y último consumo
registrado.

#### C. Datos Tabulares

Para un análisis granular, se incluyó una pestaña con una tabla
interactiva (`reactable`) que permite ordenar y revisar los datos crudos
filtrados (`Nro. Cliente`, `Nombre`, `BT/RE`, `Consumo`).

------------------------------------------------------------------------

## 4. Comunicación y Producto Final

El producto final consolida el flujo de trabajo reproducible solicitado
en la consigna. La comunicación de los resultados se logra a través de
la interactividad, permitiendo que diferentes perfiles de usuario
(técnicos o gerenciales) obtengan respuestas a sus preguntas específicas
sin necesidad de manipular el código.

### Despliegue y Acceso

La aplicación se encuentra desplegada y accesible públicamente,
cumpliendo con el requisito de comunicación efectiva:

-   **URL de la Aplicación:** <https://mcdaustral.shinyapps.io/epesf>
-   **Repositorio de Código:** Disponible en GitHub, traté de seguir las
    buenas prácticas de organización, que aprendimos en la primera clase
    y se detallan los apuntes de la materia (Orgnaización del Trabajo y
    Control de Versiones).
-   **Documentación:** El código incluye comentarios explicativos sobre
    las transformaciones realizadas y los paquetes utilizados
    (`tidyverse`, `shiny`, `leaflet`, etc.), tal como se exige en las
    reglas de estilo.

### Conclusión

Este trabajo demuestra la capacidad de transformar datos brutos
administrativos en *insights* accionables mediante el uso de R y Shiny,
cubriendo satisfactoriamente las etapas de selección, limpieza,
exploración y comunicación.
