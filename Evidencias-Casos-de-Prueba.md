## 1. HU1 - Vista General de Ambas Fachadas

### **1.1 Criterios de Aceptación**  
* Dada la existencia de dos fachadas solares (con y sin refrigeración activa),  
* Cuando accedo al dashboard,  
* Entonces debo poder ver la vista general de ambas fachadas con sus respectivos datos clave (temperatura, potencia generada, irradiancia) para compararlas visualmente.  

### **1.2 Casos de prueba**  

- **CP1**: Verificar que al acceder al dashboard se visualicen correctamente los datos de ambas fachadas.

- **CP2**: Validar que las tres variables clave (temperatura promedio, potencia, irradiancia) se muestran por cada fachada.  

- **CP3**: Comprobar que la información se actualiza en tiempo real sin necesidad de recargar la página.

### **1.3 Evidencia**  

![H1](https://github.com/user-attachments/assets/3cb9ab0a-6b10-4e50-bc1b-b85af4305d35)


***


## 2. HU2 - Datos Específicos de Cada Fachada

### **2.1 Criterios de Aceptación**  
* Dada la visualización de ambas fachadas en el dashboard,  
* Cuando selecciono una fachada en el selector de la interfaz,  
* Entonces debo ver los datos específicos de esa fachada seleccionada, tales como temperatura de los paneles, potencia generada y demás variables relevantes.  

### **2.2 Casos de prueba**  
- **CP1**: Verificar que el selector de fachada funcione correctamente al permitir cambiar entre fachada con y sin refrigeración.  
- **CP2**: Validar que los datos se actualicen correctamente cuando se cambie la selección de la fachada.

### **2.3 Evidencia**
![H2](https://github.com/user-attachments/assets/da450c2f-d652-479c-b88b-73178f371222)


***


## 3. HU3 - Temperatura de los 15 Sensores en la Fachada Sin Refrigeración

### **3.1 Criterios de Aceptación**  
* Dada la fachada sin refrigeración activa,  
* Cuando accedo a la visualización de esa fachada,  
* Entonces debo poder ver la temperatura de cada uno de los 15 sensores distribuidos en la fachada, en tiempo real y sin necesidad de recargar la página.  

### **3.2 Casos de prueba**  
- **CP1**: Verificar que se visualicen las 15 temperaturas individuales de los sensores en la fachada sin refrigeración.  
- **CP2**: Validar que el promedio de temperatura por panel se muestre correctamente.  
- **CP3**: Comprobar que los datos se actualicen en tiempo real.

### **3.3 Evidencia**
![H3](https://github.com/user-attachments/assets/b3a187ef-18b6-43c6-b4ac-21185be8d9bd)


***


## 4. HU4 - Promedio de Temperatura por Panel en la Fachada Sin Refrigeración

### **4.1 Criterios de Aceptación**  
* Dada la fachada sin refrigeración activa,  
* Cuando visualizo los datos de la fachada,  
* Entonces debo ver el promedio de temperatura de cada panel de la fachada, calculado en base a los datos de los sensores correspondientes.  

### **4.2 Casos de prueba**  
- **CP1**: Verificar que el promedio de temperatura se muestra correctamente por cada panel de la fachada sin refrigeración.
  
- **CP2**: Validar que solo se muestren los paneles de la fachada sin refrigeración. 
 
- **CP3**: Comprobar que los datos se actualicen con la frecuencia establecida (por ejemplo, cada 5 minutos).  
- **CP4**: Asegurar que el promedio esté expresado en grados Celsius con dos decimales.

### **4.3 Evidencia**
![H4](https://github.com/user-attachments/assets/cf9f7342-8be7-4853-bd11-61f03c06f83d)

***


## 5. HU5 - Visualización de Variables Ambientales

### **5.1 Criterios de Aceptación**  
* Dada la configuración de la fachada solar con sensores ambientales instalados,  
* Cuando accedo a la interfaz de visualización de la fachada,  
* Entonces debo poder ver las variables ambientales clave, como irradiancia, velocidad del viento, temperatura y humedad ambiente, en tiempo real y con actualización automática.  

### **5.2 Casos de prueba**  
- **CP1**: Verificar que se muestren las 4 variables ambientales (irradiancia, velocidad del viento, temperatura y humedad) en tiempo real.  
- **CP2**: Validar que los datos se actualicen correctamente sin retrasos.

### **Evidencia**
![Fachada Selected 2](https://github.com/user-attachments/assets/3f5d5069-6d04-46c2-83bd-cc23134f3361)


***


## 6. HU8 - Gráfica de Promedios de Temperaturas

### **6.1 Criterios de Aceptación**  
* Dada la visualización de las dos fachadas (con y sin refrigeración activa),  
* Cuando accedo a la sección de análisis comparativo,  
* Entonces debo poder ver una gráfica en la que se comparen los promedios de temperatura de ambas fachadas, con actualización en tiempo real.  

### **6.2 Casos de prueba**  
- **CP1**: Verificar que el gráfico muestre los promedios de ambas fachadas correctamente en el mismo eje temporal.  
- **CP2**: Validar que el gráfico se actualice.

### **6.3 Evidencia**
![H6](https://github.com/user-attachments/assets/98b55e4d-10e1-4560-b200-baf8aa0835ca)

## 7. HU20 - Consultar el estado de los sensores.

### **7.1 Criterios de Aceptación**  
* Dada la existencia de múltiples sensores instalados en las fachadas solares,
* Cuando accedo al dashboard de sensores,
* Entonces debo ver el estado de cada sensor (activo/inactivo), y en caso de fallos o desconexiones, recibir una alerta indicándolo claramente.

### **7.2 Casos de prueba**
- **CP1**: Verificar que el estado de los sensores (activo/inactivo) se muestre correctamente en el dashboard. 
- **CP2**: Validar que se muestren alertas en caso de fallos o desconexiones de los sensores. 

### **7.3 Evidencia**
![H20](https://github.com/user-attachments/assets/eec62b36-e812-448c-ba75-42589bc6cdd0)
