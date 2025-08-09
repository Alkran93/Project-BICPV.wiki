## 1. Alcance del MVP 
Desarrollar una plataforma de monitoreo en tiempo real que permita evaluar y comparar el rendimiento de dos configuraciones de fachadas solares fotovoltaicas: una equipada con sistema de refrigeración activa y otra sin él. Esta herramienta está orientada a facilitar la recolección, almacenamiento estructurado, visualización y análisis de variables clave —como temperatura superficial, presión, irradiancia solar, velocidad del viento, humedad relativa, caudal del refrigerante y potencia generada con el fin de estudiar su comportamiento energético, térmico y ambiental en condiciones controladas de laboratorio.

El **MVP** incluye:
* Pantalla principal sin login, con visualización inmediata del estado actual de ambas fachadas.
* Visualización general comparativa de ambas fachadas, mostrando variables clave como temperatura superficial, irradiancia solar, velocidad del viento, humedad relativa y potencia generada.
* Navegación por filtros, que permite seleccionar una fachada específica para explorar sus datos individuales.
* Visualización de sensores térmicos, incluyendo temperaturas individuales de los sensores en la fachada sin refrigeración y promedios por panel.
* Gráficos básicos (líneas y barras) para facilitar la interpretación de datos en tiempo real.
* Comparación gráfica entre ambas fachadas, incluyendo potencia vs irradiancia y temperaturas promedio.
* Monitoreo del sistema de refrigeración, con visualización de temperatura del refrigerante, presión, caudal y temperatura del agua en el intercambiador.
* Alertas automáticas por fallos en sensores o comportamiento anómalo del sistema de refrigeración.
* Exportación de datos en formato CSV o excel para análisis externo.
* Generación de reportes básicos en PDF con gráficos seleccionados.
* Almacenamiento estructurado en una base de datos relacional optimizada para consultas históricas.

***

## 2. Dimensiones del sistema y Requisitos no funcionales
### 2.1 Dimensiones del Sistema
* **Usuarios esperados:** Entre 5 y 10 personas, principalmente investigadores y estudiantes del Grupo GRID de la Universidad EAFIT.
* **Frecuencia de recolección de datos:** Cada 3 a 5 segundos por sensor, configurable según las necesidades del experimento.
* **Volumen estimado de datos:** Miles de registros diarios, dependiendo del número de sensores activos y la frecuencia de muestreo.
* **Entorno de uso:** Laboratorio controlado con acceso a red local, lo que garantiza condiciones estables de conectividad y operación.
* **Peticiones esperadas al sistema:** Entre 1 y 5 peticiones por segundo en condiciones normales, principalmente para visualización de datos y actualización de gráficos.

### 2.2 Requisitos No Funcionales

| Categoría       | Requisito                                                                 |
|-----------------|---------------------------------------------------------------------------|
| Rendimiento     | El sistema debe mostrar y actualizar los datos en tiempo real con un retardo máximo de 3 segundos. |
| Disponibilidad  | Debe estar operativo al menos el 95% del tiempo durante los horarios de laboratorio. |
| Seguridad       | No se requiere autenticación. El acceso está restringido físicamente mediante red local. 
| Usabilidad      | La interfaz debe ser intuitiva y clara, accesible para usuarios no técnicos. |
| Accesibilidad   | Debe garantizar contraste adecuado, uso de colores diferenciables y etiquetas claras en gráficos. |
| Mantenibilidad  | El código debe ser modular y documentado para facilitar mantenimiento y futuras extensiones. |
| Compatibilidad  | Debe ser compatible con el hardware y sensores existentes, según especificaciones del cliente. |
| Escalabilidad   | La arquitectura debe permitir añadir nuevos sensores y variables sin rediseñar el sistema. |

***

## 3. Modelado del dominio

Diagrama de Clases: https://app.diagrams.net/?splash=0#G1LbtpcK6JJb_3TQNdIqq4CxNk3T3bS6gH#%7B%22pageId%22%3A%22C5RBs43oDa-KdzZeNtuy%22%7D

***

## 4. Componentes y tecnologías
Cada componente cumple una función específica dentro del sistema y se comunica con otros a través de interfaces bien definidas. La arquitectura está diseñada para ser modular, escalable y operativa en un entorno de laboratorio con red local.

| Componente                  | Descripción                                                                 | Tecnologías Asociadas                          |
|----------------------------|-----------------------------------------------------------------------------|------------------------------------------------|
| Interfaz Web (Frontend)    | Muestra la vista principal con ambas fachadas, permite aplicar filtros para visualizar datos específicos y navegar entre gráficos. | React.js + TypeScript, Material-UI             |
| Módulo de Visualización    | Genera gráficos de líneas, barras y comparativos para interpretar variables térmicas, ambientales y energéticas. | D3.js o Chart.js                               |
| Backend API                | Expone servicios REST y WebSockets para enviar datos al frontend en tiempo real, manejar alertas y controlar el sistema de refrigeración. | FastAPI, WebSockets                            |
| Base de Datos              | Almacena los datos recolectados por los sensores, organizados por fachada, tipo de variable y timestamp. Optimizada para consultas históricas. | TimescaleDB                                    |
| Cache de Datos             | Mejora el rendimiento en la visualización en tiempo real, almacenando temporalmente los datos más recientes. | Redis                                          |
| Infraestructura            | Contenedores y orquestación para desplegar el sistema de forma modular y escalable dentro del laboratorio. | Docker, Kubernetes, red local (sin cloud)      |
| Sistema de Recolección     | Recibe datos desde sensores físicos instalados en ambas fachadas. Los sensores están organizados por tipo de variable (temperatura, presión, irradiancia, etc.). | Sensores físicos + protocolo MQTT/HTTP         |
| Módulo de Exportación      | Permite descargar datos en formato CSV y generar reportes en PDF con gráficos seleccionados. | Python (pandas, matplotlib, reportlab)         |
| Módulo de Alertas          | Detecta fallos en sensores o comportamiento anómalo del sistema de refrigeración y genera alertas automáticas en la interfaz. | FastAPI + lógica de negocio + WebSockets       |
| Control del Sistema        | Permite encender o apagar el sistema de refrigeración desde la interfaz web. | FastAPI + GPIO/relés (según hardware disponible) |



***

## 5. Diagrama de componentes del sistema

### 5.1 Diagrama de componentes

URL: https://app.diagrams.net/?splash=0#G1s-Mvva41kUtYDN6q2Ivv6LrFVGy6gV8a#%7B%22pageId%22%3A%22gCUBmw7At07wZ-hH-eyO%22%7D

### 5.2 Diagrama Funcional

URL: https://app.diagrams.net/?splash=0#G1YoAHiZj91-0m7ndCQvsP7XmwGrskO8NX#%7B%22pageId%22%3A%22e7e014a7-5840-1c2e-5031-d8a46d1fe8dd%22%7D
