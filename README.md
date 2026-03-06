# 1-Proyecto-DataProject-Dashboard-An-lisis-de-Datos
ENERGY CONSUMPTION PATTERNS
DESCRIPCIÓN DEL PROYECTO
Este proyecto analiza diferentes patrones del consumo energético utilizando datos obtenidos de Kaggle, concretamente “Smart Energy Consumption and Peak Load Analysis”.
El dataset contiene datos sintéticos sobre el consumo energético de distintos tipos de edificios (residenciales, comerciales e industriales) ubicados en diferentes zonas de una ciudad. Se incluyen diversas variables, como la temperatura exterior, el nivel de ocupación de los edificios, el uso de energías renovables y el riesgo de sobrecarga energética.
El objetivo es explorar y visualizar los patrones de consumo energético mediante la creación de un dashboard en Excel que permita analizar cómo varía el consumo energético frente a diferentes variables. 
Se destaca que se trata de un dataset sintético, por lo que algunas relaciones esperadas no reflejan comportamientos reales que se observarían en la vida real.

ESTRUCTURA DEL PROYECTO
	DATA__smart_energy_consumption_peak_load_analysis.csv : los datos originales. Datos obtenidos de: https://www.kaggle.com/datasets/jayjoshi37/smart-energy-consumption-and-peak-load-analysis?resource=download 
	PROJECT_ENERGY CONSUMPTION_SoniaElia.xlsx : Excel con los datos transformados y limpios (datos / tablas dinámicas / dashboard)
	README-ENERGY CONSUMPTION.docx: Descripción del proyecto

INSTALACIÓN Y REQUISITOS
El proyecto ha necesitado de una base de datos obtenida a través de Kaggle y el uso de Excel.

RESULTADOS Y CONCLUSIONES
Al explorar inicialmente el dataset, se observó que incluía mediciones horarias. Sin embargo, cada registro correspondía a un edificio diferente. Por este motivo, no resultaba coherente analizar el consumo energético a lo largo del tiempo, ya que las observaciones no representaban la evolución de un mismo edificio, sino mediciones independientes de distintos edificios en distintos momentos. Para realizar un análisis temporal significativo sería necesario disponer de datos del mismo edificio a lo largo de diferentes horas o días, lo que permitiría estudiar la evolución real del consumo energético en el tiempo. Por esta razón, el análisis se centró en comparar variables estructurales del dataset, como el tipo de edificio, la localización, el nivel de ocupación, la temperatura o el uso de energía renovable.
Comenzando el análisis de las diferentes variables.
Primero, no se observan diferencias significativas en el consumo energético medio entre los distintos tipos de edificios (residencial, comercial e industrial). Siendo la hipótesis inicial diferente a esta, ya que se esperaría que edificios industriales consumieran más energía que comerciales, y esto más que residenciales; debido a la mayor presencia de maquinaria y actividad en este tipo de edificios.
También se analizó la relación entre el consumo energético y variables como la temperatura o el nivel de ocupación. Sin embargo, al tratarse de un dataset sintético, las relaciones observadas no siempre siguen patrones lógicos o realistas. Por ejemplo, en un contexto real se esperaría que temperaturas más extremas o mayores niveles de ocupación generasen un aumento en el consumo energético debido al uso de sistemas de climatización. En este caso, estas relaciones no siempre se reflejan de forma clara en los datos. Además de que los valores de la Temperatura (grados Celsius) van desde valores de 50 a 450, por lo que no son valores reales.
Por otra parte, en algunos casos el consumo total de energía es superior al uso de energía renovable. Sin embargo, la relación entre ambas variables no permite extraer conclusiones claras dentro de este dataset.
Por último, se visualizan los niveles de riesgo de sobrecarga energética, lo cual puede resultar útil para identificar situaciones en las que la demanda energética podría acercarse a niveles críticos. Pero los datos obtenidos en los casos con riesgo de sobrecarga y lo que no tienen riesgo son muy similares. Cuando en la hipótesis inicial pensaríamos que contra mayor consumo energético, mayor ocupación, temperaturas más extremas, se obtendrían mayores riesgos de sobrecarga.

PRÓXIMOS PASOS
Aunque el proyecto permite analizar y visualizar patrones de consumo energético, existen varias posibles mejoras. En primer lugar, se podría utilizar un conjunto de datos real de consumo energético para analizar relaciones más representativas.
Por último, se podría ampliar el análisis incluyendo otras variables relevantes como el análisis temporal (por horas del día, días de la semana o estaciones del año), lo que permitiría identificar patrones más detallados en el consumo energético.


