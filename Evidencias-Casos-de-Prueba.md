## HU1 - Vista General de Ambas Fachadas

**Criterios de Aceptación**  
* Dada la existencia de dos fachadas solares (con y sin refrigeración activa),  
* Cuando accedo al dashboard,  
* Entonces debo poder ver la vista general de ambas fachadas con sus respectivos datos clave (temperatura, potencia generada, irradiancia) para compararlas visualmente.  

**Casos de prueba**  
- **CP1**: Verificar que al acceder al dashboard se visualicen correctamente los datos de ambas fachadas.

- **CP2**: Validar que las tres variables clave (temperatura promedio, potencia, irradiancia) se muestran por cada fachada.  

- **CP3**: Comprobar que la información se actualiza en tiempo real sin necesidad de recargar la página.

<img width="1366" height="368" alt="Main Page" src="https://github.com/user-attachments/assets/29071c5b-c449-4bd5-aa78-4fcebe0631c4" />
---

## HU2 - Datos Específicos de Cada Fachada

**Criterios de Aceptación**  
* Dada la visualización de ambas fachadas en el dashboard,  
* Cuando selecciono una fachada en el selector de la interfaz,  
* Entonces debo ver los datos específicos de esa fachada seleccionada, tales como temperatura de los paneles, potencia generada y demás variables relevantes.  

**Casos de prueba**  
- **CP1**: Verificar que el selector de fachada funcione correctamente al permitir cambiar entre fachada con y sin refrigeración.  
- **CP2**: Validar que los datos se actualicen correctamente cuando se cambie la selección de la fachada.
<img width="1366" height="368" alt="Fachada Selected Loading" src="https://github.com/user-attachments/assets/2ed6c94c-459b-4f59-b348-f82efe384bff" />

---

## HU3 - Temperatura de los 15 Sensores en la Fachada Sin Refrigeración

**Criterios de Aceptación**  
* Dada la fachada sin refrigeración activa,  
* Cuando accedo a la visualización de esa fachada,  
* Entonces debo poder ver la temperatura de cada uno de los 15 sensores distribuidos en la fachada, en tiempo real y sin necesidad de recargar la página.  

**Casos de prueba**  
- **CP1**: Verificar que se visualicen las 15 temperaturas individuales de los sensores en la fachada sin refrigeración.  
- **CP2**: Validar que el promedio de temperatura por panel se muestre correctamente.  
- **CP3**: Comprobar que los datos se actualicen en tiempo real.

<img width="1365" height="368" alt="Fachada Selected" src="https://github.com/user-attachments/assets/026068d4-f9ac-486c-b65b-7c2a15e718ca" />

---

## HU4 - Promedio de Temperatura por Panel en la Fachada Sin Refrigeración

**Criterios de Aceptación**  
* Dada la fachada sin refrigeración activa,  
* Cuando visualizo los datos de la fachada,  
* Entonces debo ver el promedio de temperatura de cada panel de la fachada, calculado en base a los datos de los sensores correspondientes.  

**Casos de prueba**  
- **CP1**: Verificar que el promedio de temperatura se muestra correctamente por cada panel de la fachada sin refrigeración.
  
- **CP2**: Validar que solo se muestren los paneles de la fachada sin refrigeración. 
 
- **CP3**: Comprobar que los datos se actualicen con la frecuencia establecida (por ejemplo, cada 5 minutos).  
- **CP4**: Asegurar que el promedio esté expresado en grados Celsius con dos decimales.

<img width="1366" height="368" alt="Fachada Selected 2" src="https://github.com/user-attachments/assets/b84aa97f-e3f8-498c-b9c9-f383625ec351" />

<img width="1366" height="368" alt="Selected Sensor" src="https://github.com/user-attachments/assets/fb5d87da-2c85-48a0-b6f7-d17bcb1befb8" />


---

## HU5 - Visualización de Variables Ambientales

**Criterios de Aceptación**  
* Dada la configuración de la fachada solar con sensores ambientales instalados,  
* Cuando accedo a la interfaz de visualización de la fachada,  
* Entonces debo poder ver las variables ambientales clave, como irradiancia, velocidad del viento, temperatura y humedad ambiente, en tiempo real y con actualización automática.  

**Casos de prueba**  
- **CP1**: Verificar que se muestren las 4 variables ambientales (irradiancia, velocidad del viento, temperatura y humedad) en tiempo real.  
- **CP2**: Validar que los datos se actualicen correctamente sin retrasos.

![Fachada Selected](https://github.com/user-attachments/assets/d29e8e35-f5bd-401b-a4d9-fdf58b8b194e)


---

## HU8 - Gráfica de Promedios de Temperaturas

**Criterios de Aceptación**  
* Dada la visualización de las dos fachadas (con y sin refrigeración activa),  
* Cuando accedo a la sección de análisis comparativo,  
* Entonces debo poder ver una gráfica en la que se comparen los promedios de temperatura de ambas fachadas, con actualización en tiempo real.  

**Casos de prueba**  
- **CP1**: Verificar que el gráfico muestre los promedios de ambas fachadas correctamente en el mismo eje temporal.  
- **CP2**: Validar que el gráfico se actualice.

<img width="1366" height="368" alt="Graphics 5" src="https://github.com/user-attachments/assets/5b98545d-ec2b-4f65-baa5-17c1a47dae79" />
<img width="1366" height="368" alt="Graphics 6" src="https://github.com/user-attachments/assets/1ff8857a-da83-495c-95d4-d28a76e4da48" />
<img width="1366" height="368" alt="Graphics" src="https://github.com/user-attachments/assets/7d8e12a1-de33-4bd0-ae40-6a6922e24a1d" />
<img width="1366" height="368" alt="Graphics 2" src="https://github.com/user-attachments/assets/56d93bb9-db38-4653-9014-0113f8c53857" />

<img width="1366" height="368" alt="Graphics 3" src="https://github.com/user-attachments/assets/2c98e2d1-0726-4f30-b437-80f996ae4fe0" />
<img width="1366" height="368" alt="Graphics 4" src="https://github.com/user-attachments/assets/d988eeb8-85cb-4b82-824b-b01285ac988b" />
