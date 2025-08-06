## 1. Descripción del problema y solución software
El Grupo GRID de la Universidad EAFIT, dedicado a la investigación en eficiencia energética y tecnologías solares, está desarrollando un sistema de fachadas solares fotovoltaicas con concentración integrada (BICPV). Como parte de este proyecto, se busca comparar el desempeño de dos fachadas con diferentes configuraciones: una equipada con sistema de refrigeración activa y otra sin él. Para lograrlo, se requiere monitorear variables térmicas, ambientales y eléctricas en tiempo real. 

Actualmente, el grupo no cuenta con una herramienta digital que permita visualizar, analizar y comparar de forma simultánea los datos recolectados por los sensores instalados en ambas fachadas. Esta carencia limita la validación experimental, el análisis de eficiencia energética y la toma de decisiones para optimizar el diseño de las fachadas solares en entornos urbanos. 

Para resolver esta necesidad, se propone el desarrollo de un sistema de monitoreo en tiempo real que integre adquisición de datos, almacenamiento estructurado, visualización interactiva y análisis comparativo. Este software, concebido como un producto mínimo viable (MVP), incluye: 

- Adquisición de datos desde sensores instalados en ambas fachadas, incluyendo temperatura superficial, presión, irradiancia solar, velocidad del viento, humedad relativa, caudal del refrigerante y potencia generada. 

- Almacenamiento estructurado en una base de datos PostgreSQL, con capacidad de escalabilidad para nuevos sensores. 

- Dashboards interactivos accesibles desde red local, que permiten visualizar y comparar simultáneamente el desempeño de ambas fachadas. 

- Exportación de datos en formatos como CSV o Excel para facilitar el análisis externo. 

- Interfaz amigable diseñada para investigadores y académicos, con visualización clara de variables clave. 

- Compatibilidad con hardware existente, incluyendo sensores validados por el equipo de investigación. 

- Integración con Raspberry Pi 4, que actúa como unidad central de procesamiento y comunicación con los sensores. 

Este sistema permitirá al Grupo GRID realizar un seguimiento detallado del comportamiento energético y térmico de las fachadas solares, validar sus * * diseños mediante simulaciones y pruebas experimentales, y avanzar hacia la implementación de soluciones urbanas más sostenibles. 

## 2. Personas y roles del equipo

| Nombre                  | Correo institucional        | Rol en el proyecto         |
|------------------------|------------------------------|----------------------------|
| Sofia Zapata           | szapataz1@eafit.edu.co       | Scrum Master               |
| Samuel Ariza           | saarizag@eafit.edu.co        | Arquitecto                 |
| Daniela Alvarez        | dalvareza1@eafit.edu.co      | Desarrollador              |
| Santiago Cardenas      | sacardenal@eafit.edu.co      | Tester                     |
| Manuela Caro           | mcarov@eafit.edu.co          | UX/UI Designer             |

## 3. Público objetivo y contexto

### Público objetivo: 
#### Usuarios del sistema (Grupo GRID - Universidad EAFIT) 

* Investigadores y estudiantes que participan en proyectos de investigación sobre eficiencia energética y sistemas solares. 
* Todos los usuarios tienen acceso a las mismas funcionalidades del sistema. 
* Actividades comunes: 
  * Visualizar datos en tiempo real.
  * Analizar configuraciones de fachadas solares. 
  * Validar hipótesis y generar reportes.
  * Exportar información y generar gráficos personalizados. 

### Contexto de interacción tecnológica: 
#### Hardware involucrado: 

* Sensores de temperatura, presión, irradiancia solar, velocidad del viento, humedad relativa, caudal del refrigerante y potencia generada. 
* Raspberry Pi 4 como unidad de adquisición y procesamiento local. 
* Electroválvulas y actuadores para control de flujo en sistemas de refrigeración. 
* Red local del laboratorio para comunicación interna. 

#### Software involucrado: 

* Sistema de monitoreo desarrollado como MVP. 
* Base de datos PostgreSQL para almacenamiento estructurado. 
* Dashboard web para visualización y análisis. 
* Scripts de control y procesamiento de datos en Python. 

### Diagrama de contexto:

## URL: https://miro.com/app/board/uXjVJXObyi0=/

<img src="https://github.com/user-attachments/assets/9daf70e3-505d-430e-928e-c400ee90cb91" />

## 4. Proceso de interacción

# Descripción del Proceso de Interacción

## Usuario del sistema
Investigador o estudiante.

## Acceso al sistema
- El usuario abre la aplicación web desde un navegador conectado a la red local del laboratorio.
- No se requiere autenticación.

## Vista general de las fachadas
- El sistema muestra un dashboard con todas las variables relevantes (temperatura, irradiancia, potencia, etc.) para ambas fachadas solares.
- Esta vista permite una comparación rápida y general del estado actual de cada fachada.

## Selección de fachada o módulo específico
- El usuario puede seleccionar una fachada o módulo para ver datos más detallados.

## Filtrado y análisis
- El usuario puede aplicar filtros por fecha, variable o condición climática.
- Se pueden identificar puntos críticos, anomalías o zonas con bajo rendimiento.

## Visualización personalizada
- El usuario puede generar gráficos personalizados (líneas, barras, mapas térmicos).
- Puede comparar variables entre fachadas o entre módulos de una misma fachada.

## Exportación de datos
- El usuario puede descargar los datos en formatos como CSV o Excel.
- También puede guardar visualizaciones para futuras consultas.

## Consulta de historial
- El sistema muestra registros de alertas, exportaciones y eventos relevantes.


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