## 1. Descripción del problema y solución software
El Grupo GRID de la Universidad EAFIT, dedicado a la investigación en eficiencia energética y tecnologías solares, está desarrollando un sistema de fachadas solares fotovoltaicas con concentración integrada (BICPV). Como parte de este proyecto, se busca comparar el desempeño de dos fachadas con diferentes configuraciones: una equipada con sistema de refrigeración activa y otra sin él. Para lograrlo, se requiere monitorear variables térmicas, ambientales y eléctricas en tiempo real. 

Actualmente, el grupo no cuenta con una herramienta digital que permita visualizar, analizar y comparar de forma simultánea los datos recolectados por los sensores instalados en ambas fachadas. Esta carencia limita la validación experimental, el análisis de eficiencia energética y la toma de decisiones para optimizar el diseño de las fachadas solares en entornos urbanos. 

Para resolver esta necesidad, se propone el desarrollo de un sistema de monitoreo en tiempo real que integre adquisición de datos, almacenamiento estructurado, visualización interactiva y análisis comparativo. Este software, concebido como un producto mínimo viable (MVP), incluye: 

- Adquisición de datos desde sensores instalados en ambas fachadas, incluyendo temperatura superficial, presión, irradiancia solar, velocidad del viento, humedad relativa, caudal del refrigerante y potencia generada. 

- Almacenamiento estructurado en una base de datos PostgreSQL, con capacidad de escalabilidad para nuevos sensores. 

- La applicación web va a estar desplegadas en la nube, lo que permite visualizar y comparar simultáneamente el desempeño de ambas fachadas accediendo desde cualquier dispositivo o ubiación grafica. 

- Exportación de datos en formatos como CSV o Excel para facilitar el análisis externo. 

- Interfaz amigable diseñada para investigadores y académicos, con visualización clara de variables clave. 

- Compatibilidad con hardware existente, incluyendo sensores validados por el equipo de investigación. 

- Integración con Raspberry Pi 4, que actúa como unidad central de procesamiento y comunicación con los sensores. 

Este sistema permitirá al Grupo GRID realizar un seguimiento detallado del comportamiento energético y térmico de las fachadas solares, validar sus diseños mediante simulaciones y pruebas experimentales, y avanzar hacia la implementación de soluciones urbanas más sostenibles. 

***

## 2. Personas y roles del equipo

| Nombre                  | Correo institucional        | Rol en el proyecto         |
|------------------------|------------------------------|----------------------------|
| Sofia Zapata           | szapataz1@eafit.edu.co       | Scrum Master               |
| Samuel Ariza           | saarizag@eafit.edu.co        | Arquitecto                 |
| Daniela Alvarez        | dalvareza1@eafit.edu.co      | Desarrollador              |
| Santiago Cardenas      | sacardenal@eafit.edu.co      | Tester                     |
| Manuela Caro           | mcarov@eafit.edu.co          | UX/UI Designer             |

***

## 3. Público objetivo y contexto

### 3.1 Público objetivo: 

#### 3.1.1 Usuarios del sistema (Grupo GRID - Universidad EAFIT): 

* Investigadores y estudiantes que participan en proyectos de investigación sobre eficiencia energética y sistemas solares. 

* Todos los usuarios tienen acceso a las mismas funcionalidades del sistema. 

* Actividades comunes: 
  * Visualizar datos en tiempo real.
  * Analizar configuraciones de fachadas solares. 
  * Validar hipótesis y generar reportes.
  * Exportar información y generar gráficos personalizados. 

### 3.2 Contexto de interacción tecnológica: 

  #### 3.2.1 Hardware involucrado: 

   * Sensores de temperatura, presión, irradiancia solar, velocidad del viento, humedad relativa, caudal del refrigerante y potencia generada. 
   * Raspberry Pi 4 como unidad de adquisición y procesamiento local. 
   * Electroválvulas y actuadores para control de flujo en sistemas de refrigeración. 
   * Desplegado en nube. 

  #### 3.2.2 Software involucrado: 

   * Sistema de monitoreo desarrollado como MVP. 
   * Base de datos PostgreSQL para almacenamiento estructurado. 
   * Dashboard web para visualización y análisis. 
   * Scripts de control y procesamiento de datos en Python.

***

## 4. Proceso de interacción

### URL del Diagrama: https://drive.google.com/drive/folders/1L-ZqytmytTeM7FmujYWXjoPy2iBXmh_2?usp=sharing%0A

### 4.1 Uso del Sistema para investigadores del grupo GRID

#### 4.1.1 Acceso al Sistema
  * El usuario accede la aplicación web desde un navegador conectado a la red. 
  
  * *No se requiere autenticación.**

#### 4.1.2 Vista General de las Fachadas

- El sistema muestra un dashboard con todas las variables relevantes:
    * Temperatura  
    * Irradiancia  
    * Potencia  
    * Entre otras...
- Esta vista permite una comparación rápida y general del estado actual de cada fachada.

#### 4.1.3 Selección de Fachada o Módulo Específico

- El usuario puede seleccionar una fachada o un módulo individual.  
- Al hacerlo, se accede a datos más detallados.

#### 4.1.4 Filtrado y Análisis

- El usuario puede aplicar filtros:
    - Fecha  
    - Variable  
    - Condición climática
- Se pueden identificar:
    - Puntos críticos  
    - Anomalías  
    - Zonas con bajo rendimiento

#### 4.1.5 Visualización Personalizada

- El usuario puede generar gráficos personalizados:
  - Líneas  
  - Barras  
 
- Se pueden comparar variables:
  - Entre fachadas  
  - Entre módulos de una misma fachada

#### 4.1.6 Exportación de Datos

- El usuario puede descargar los datos en formatos como:
  - CSV  
  - Excel

#### 4.1.5 Consulta de Historial

- El sistema muestra registros de:
  - Alertas  
  - Exportaciones  
  - Eventos relevantes

***

## 5. Glosario de términos

| Término              | Definición                                                                 |
|----------------------|----------------------------------------------------------------------------|
| BICPV                | Building-Integrated Concentrated Photovoltaics.                            |
| Irradiancia          | Potencia solar recibida por unidad de área.                                |
| Panel fotovoltaico   | Dispositivo que convierte energía solar en energía eléctrica.              |
| Compresor            | Componente del sistema de refrigeración que aumenta presión y temperatura. |
| Evaporador           | Parte que enfría el refrigerante al absorber calor.                        |
| Condensador          | Dispositivo que disipa el calor del refrigerante al ambiente.              |
| DS18B20              | Sensor digital de temperatura.                                             |
| Irradiancia          | Cantidad de radiación solar por unidad de área (W/m²).                      |
| Caudal               | Volumen de agua circulante por minuto (L/min).                              |
| PCB                  | Placa de circuito impreso personalizada.                                   |
| R134a                | Refrigerante utilizado en sistemas de compresión de vapor.                 |
| Electro-válvula      | Dispositivo de control de flujo electrónico del refrigerante.              |
| Módulo               | Unidad individual de un sistema fotovoltaico, compuesta por celdas solares encapsuladas. |