Equipos de respuesta rápida
Sitio publicado en https://isis-4426.github.io/Caracterización del Problema
NEWS se basa en un sistema de puntuación agregado simple en el que se asigna un puntaje a las mediciones fisiológicas, ya registradas en la práctica habitual, cuando los pacientes se presentan o están siendo monitoreados en el hospital. Seis parámetros fisiológicos simples forman la base del sistema de puntuación:
Frecuencia respiratoria
Saturación de oxígeno
Presión arterial sistólica
Frecuencia Cardíaca
Nivel de conciencia o nueva confusión *
Temperatura.

La clínica Shaio Bogotá Colombia desea entender el comportamiento de estas 6 variables con respecto a las mediciones news que ha llevado a cabo, esto con el objetivo de identificar qué variables son las que más aumentan el puntaje news, con esta información adaptar las mediciones news con un perfil epidemiológico más preciso.
El proceso seguido
Teniendo en cuenta el framework propuesto por tamara Muzner se establecen una serie de tareas que le permitan al cliente de la clínica Shaio cumplir los objetivos y necesidades identificadas. Las tareas son las siguientes:
ID
Tipo Tarea
Abstracción Tamara
Tareas
Action (Verbo)
Target (Sustantivo)
Términos de Tamara
TP-1
Principal
Resumir (Summarize => Query)
Tendenias (Trends => Attributes)
Resumir las tendencias de Tensión arterial sistolica,Temperatura,Frecuencia respiratoria, Frecuencia cardiaca, Saturacion de oxigeno con respecto a la medicion NEWS2
TS-1.1
Secundaria
Identificar (Identify => Query)
Valores fuera de rango (Attributes=> Outliers)
Identificar valores fuera de rango entre Tensión arterial sistolica,Temperatura,Frecuencia respiratoria, Frecuencia cardiaca, Saturacion de oxigeno con respecto y la medicion NEWS2
TS-1.2
Secundaria
Comparar (Compare => Query)
Tendenias(Trends => Attributes)
Comparar las tendencias de Tensión arterial sistolica,Temperatura,Frecuencia respiratoria, Frecuencia cardiaca, Saturacion de oxigeno con respecto a la medicion NEWS2 por mes en cada una de las variables.
TP-2
Principal
Resumir (Summarize => Query)
Características (Features => All Data)
Resumir la característica de diagnóstico y alertas por ala de la clínica
TP-2.1
Secundaria
Presentar (Present => Consume)
Distribución (Distribution => Attributes)
Presentar la distribución de pacientes por ala de la clínica
TP-3.1
Principal
Comparar (Compare => Query)
Similaridad (Similarity => Attributes)
Comparar similaridad en la generación de alertas para los pacientes con los mismos diagnósticos
TS-3.1
Secundaria
Identificar (Identify => Query)
Correlación (Correlation => Attributes)
Identificar la correlación entre eventos para pacientes con los mismos diagnósticos
TS-3.2
Secundaria
Explorar(Explore => Search)
Similitud(Similarity => Attributes)
Explorar las opciones para visualizar las similitudes que se encuentran en los pacientes.
TS-3.3
Secundaria
Presentar (Present => Consume
Valores fuera de rango (All Data => Outliers)
Presentar los valores NEWS2 de los pacientes que contengan outliers para que puedan activar los equipos de respuesta rápida.
TP-3.2
Principal
Identificar (Identify => Query)
Características (Features => All Data)
Identificar la característica de alerta en el score NEWS2 por cada paciente individual.
TS-3.4
Secundaria
Presentar (Present => Consume => Analyze)
Valores fuera de rango (All Data => Outliers)
Presentar valores fuera de rango para el puntaje NEWS2 por cada paciente individual.
Como podemos observar, el framework propuesto tiene un ciclo iterativo para refinar y mejorar las visualizaciones en términos del what-> que información se muestra; why -> para que se muestra esa información qué tarea cumple, y como se muestra esta información.
En el caso de la tarea principal 1 bajo la primera iteración del why el cual definió una tarea de resumir tendencias en concordancia con el cliente y en el estudio de las variables a mostrar la tarea fue modificada a resumir la correlación que tenían las variables a medir en news con respecto a el resultado total de la medición news por lo tanto en la segunda versión del why tenemos
ID
Tipo Tarea
Abstracción Tamara
Tareas
Action (Verbo)
Target (Sustantivo)
Términos de Tamara
TP-1
Principal
Resumir (Summarize => Query)
Correlation (Trends => Attributes)
Resumir la correlacion de Tensión arterial sistolica,Temperatura,Frecuencia respiratoria, Frecuencia cardiaca, Saturacion de oxigeno con respecto a la medicion NEWS2
TS-1.1
Secundaria
Identificar (Identify => Query)
Valores fuera de rango (Attributes=> Outliers)
Identificar valores fuera de rango entre Tensión arterial sistolica,Temperatura,Frecuencia respiratoria, Frecuencia cardiaca, Saturacion de oxigeno con respecto y la medicion NEWS2
TS-1.2
Secundaria
Comparar (Compare => Query)
Tendenias(Trends => Attributes)
Comparar las tendencias de Tensión arterial sistolica,Temperatura,Frecuencia respiratoria, Frecuencia cardiaca, Saturacion de oxigeno con respecto a la medicion NEWS2 por mes en cada una de las variables.
Teniendo en cuenta que la tarea principal recae en la tarea abstracta de juzgar la correlación entre dos atributos en este caso: cada variable de medición NEWS (Tensión arterial sistólica,Temperatura,Frecuencia respiratoria, Frecuencia cardíaca, Saturación de oxígeno) con respecto a la medición NEWS2 se decide utilizar el idioma Scatterplot el cual permite codificar dos variables cuantitativas usando los canales de posición vertical y horizontal con la marca siendo un punto.
Los scatterplots también son efectivos para tareas abstractas como lo son proveer vistas generales, mostrar las características especiales de las distribuciones y encontrar valores atípicos, lo cual nos permite dar solución a las tareas secundarias de igual manera con el mismo modismo.
La Figura TP-1.1 muestra una técnica avanzada de visualización de las 6 características la cual consiste en utilizar el mismo modismo para todas las características pero haciendo la partición por variable lo cual permite ver el comportamiento de cada variable con respecto a la medición total de news2.
Al tener el comportamiento establecido de cada variable es necesario observar en qué frecuencia se repiten las mediciones médicas de estas 6 variables que incrementan la medición total de news 2. Por este motivo se escoge el idioma bar chart representado en la figura(Figura: TP-1.2)
Para terminar de comprender el comportamiento y tener más claro la identificación de valores atípicos se presentan las 6 variables por separado, la primera aproximación se ve en la figura (Figura: TS-1.1)
Se itera adicionando 2 histogramas marginales que permiten ver la distribución de los valores para mostrar la frecuencia de los valores que se muestran en el scatterplot en el eje X en la parte superior se muestra la distribución de las mediciones de la variable médica (Frecuencia respiratoria, Saturación de oxígeno, Presión arterial sistólica, Frecuencia Cardíaca, Temperatura) y en el eje Y la distribución de las mediciones news, como se muestra en la figura (Figura: TS-1.1.2).
Utilizando el principio de expresividad de tamara muzner que especifica que los atributos del dataset deben ser representados por canales de su mismo tipo, en este caso el atributo tiempo corresponde a un atributo de tipo magnitud y se escoge la saturación para representar la fecha de acuerdo a esto se modifica el colormap que permite la filtración de los datos por fecha y el hue de los datos mostrados. De esta manera obtenemos el resultado final de la figura(Figura: TS-1.1.3).
Abstracciones
(Figura: TP-1.1)
(Figura: TP-1.2)
(Figura: TS-1.1)
(Figura: TS-1.1.2)
(Figura: TS-1.1.3)
Insights descubiertos
Para la tarea TP1 se encuentra que las variables más correlacionadas con las mediciones resultantes son Saturación de oxígeno, Tensión arterial sistólica y Frecuencia cardíaca, en ese orden para la elevación de las mediciones resultantes News.
Para la tarea TS-1.1 El viernes 2 de agosto de 2019 se registró un paciente con la medición más elevada de news(18) con el número de ingreso 144514
Para la tarea TS-1.1 En el mes de agosto se registran los valores más altos de la medición resultante news en la clínica Shaio.