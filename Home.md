# Capa de aplicación: Interfaz

## Equipo 9 - Pareja 1

### Integrantes
* Diego Fernando Eslava Lozano
* Luis Miguel Guzman Perez

#### Enlace al repositorio
[GitHub Fork Equipo 9 - Pareja 1](https://github.com/lmaero/IOTMonitoringServer)

#### Evidencia del cambio de las IPs
[Commit que incluye el cambio](https://github.com/lmaero/IOTMonitoringServer/commit/eccb67b7c249d492facebe9b42051b897aa282e9)
<img width="1840" alt="image" src="https://github.com/lmaero/IOTMonitoringServer/assets/60992168/96890a5f-db84-4d97-8318-03cba1355542">

#### Evidencia del cambio de IP MQTT NodeMCU
<img width="1840" alt="image" src="https://github.com/lmaero/IOTMonitoringServer/assets/60992168/a8ad7326-f956-4bb5-94d6-a24704a45bf5">

1. ¿Qué buenas prácticas de diseño de interfaz observa en el tablero REMA?
> Tal como se evidencia en la imagen a continuación, el tablero REMA presentado en Grafana permite la visualización en una sola pantalla, permitiendo un fácil monitoreo de la temperatura y humedad haciendo uso de distintas gráficas, lo que facilita la lectura, visualización y análisis de la información.

> La distribución de información está claramente relacionada, haciendo que cada variable medida se encuentre en una columna, evidenciando una organización que facilita la lectura de la información.

> La estandarización de estilo de los gráficos de Grafana facilita la uniformidad al tablero y da claridad a la información presentada.
<img width="1840" alt="Screenshot 2023-09-24 at 6 11 58 PM" src="https://github.com/lmaero/IOTMonitoringServer/assets/60992168/882aca53-4984-4bbb-8920-4e1eec06b411">

2. ¿Hay alguna mala práctica en el diseño de interfaz? ¿Cuál? ¿Cómo la corregiría?
> De acuerdo a nuestro análisis, dado que como buena práctica debería tenerse en orden de **arriba a abajo la información más crítica**, debió organizarse en la primera fila la temperatura y humedad actuales, no los valores históricos; porque si bien estos últimos son importantes, no son la prioridad ante la toma de decisiones respecto de los valores actuales. A continuación nuestra propuesta visual.
<img width="1840" alt="image" src="https://github.com/lmaero/IOTMonitoringServer/assets/60992168/cc0e59ca-0125-477e-9960-e588147bf2c1">

> El gráfico tipo gauge de la humedad no muestra las unidades de medición, a diferencia del de temperatura, que muestra claramente que la unidad es grados centígrados. A continuación el tablero actualizado con la unidad de medida correspondiente para humedad, la cual fue fácilmente seleccionable en las opciones de configuración del gráfico.
<img width="1840" alt="image" src="https://github.com/lmaero/IOTMonitoringServer/assets/60992168/a7d1e325-464e-4c3a-be3e-da5ff3216d50">

> Los colores aplicados principalmente a los gráficos de tipo time series no permite analizar fácilmente cuales valores están fuera del rango normal, por lo tanto, se propone la división por zonas que indique que valores han estado dentro del rango normal, y cuales fuera del mismo. Así mismo se correlacionan los gráficos gauge y time series con la misma gama de colores como se muestra a continuación:
<img width="1840" alt="image" src="https://github.com/lmaero/IOTMonitoringServer/assets/60992168/cb76b540-9059-4451-973f-73a3f2029707">

> Se actualizaron las unidades de medida de los gráficos tipo time series, como se evidencia en la imagen anterior.

3. ¿Qué ventajas/desventajas sobre las consultas trae consigo el uso del patrón Blob en el almacenamiento?

**Ventajas:**

> Escalabilidad: suelen ser sistemas altamente escalables puesto que pueden manejar grandes cantidades de datos sin problemas, lo que es esencial para aplicaciones que requieren almacenamiento de grandes volúmenes de datos.

> Eficiencia de almacenamiento: normalmente están optimizados para el almacenamiento eficiente, lo que puede resultar en un menor costo de almacenamiento en comparación con otros tipos de almacenamiento.

> Eficiencia en las consultas: las consultas a los datos almacenados con este patrón son altamente eficientes en comparación con esquemas o estructuras tradicionales.

**Desventajas:**

> Estructura: la estructura de este patrón agrega complejidad a la estructura de los datos y las respectivas relaciones entre estos, dificultando en ocasiones la búsqueda y análisis de datos, requiriendo consultas de mayor complejidad

> Dificultad para realizar consultas avanzadas: Si se necesita realizar consultas complejas sobre los datos almacenados, puede ser necesario recuperar los datos y procesarlos externamente, lo que puede ser ineficiente en términos de rendimiento.

4. ¿Qué ventajas/desventajas tiene el uso de un patrón de actualización tipo "pull" como Grafana?

**Ventajas:**

> Control del intervalo de actualización de la información, es decir, se puede elegir si se quiere refrescar las gráficas cada 5 segundos o cada 2 horas.

> Se delega la carga de la operación de consulta al cliente en este caso Grafana, en contraste un patrón push, delega la operación al servidor, que probablemente ya tiene una alta carga debido a las operaciones de procesamiento.

**Desventajas:**

> Se puede presentar una latencia debido al round-trip de la solicitud, a diferencia del patrón push.

> La carga se delega al cliente, lo cual puede ser contraproducente en dispositivos de recursos limitados.

> Si bien Grafana facilita la configuración de los intervalos y la tasa de refresco de la información, el patrón pull podría ser difícil de implementar desde ceros.

5. ¿Qué impacto tiene la frecuencia de muestreo de los dispositivos loT sobre la interfaz gráfica?

> Dependiendo de la frecuencia de actualización, la experiencia de usuario podría verse afectada si no se indica claramente, por ejemplo, si la frecuencia es muy baja (1h) y el usuario espera datos en tiempo real, pero no se le indica que los datos son tomados cada hora, podría fácilmente llevarlo a pensar que la aplicación no funciona, lo que lo llevaría a buscar alternativas.

> La frecuencia de muestreo también influye en la precisión de los datos mostrados en la interfaz gráfica. Con una frecuencia de muestreo alta, es más probable que se capturen eventos y cambios pequeños. Con una frecuencia de muestreo baja, es posible que se pasen por alto detalles importantes en el análisis de los datos o toma de decisiones críticas.

6. En el tutorial; cómo se integra Grafana con el resto de las capas del sistema loT? ;A través de APIs o fuentes de datos?

> En este caso se integra a través de fuentes de datos, dado que se conecta la instancia de Timescale (PostgreSQL) como fuente de datos, y se delega la consulta a una query de SQL.
