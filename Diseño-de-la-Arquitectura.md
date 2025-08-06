## 1. Alcance del MVP 
Desarrollar una plataforma de monitoreo en tiempo real que permita evaluar y comparar el rendimiento de dos configuraciones de fachadas solares fotovoltaicas: una equipada con sistema de refrigeración activa y otra sin él. Esta herramienta está orientada a facilitar la recolección, almacenamiento estructurado, visualización y análisis de variables clave —como temperatura superficial, presión, irradiancia solar, velocidad del viento, humedad relativa, caudal del refrigerante y potencia generada con el fin de estudiar su comportamiento energético, térmico y ambiental en condiciones controladas de laboratorio.

El MVP incluye:
* Pantalla principal sin login, con visualización inmediata del estado actual de ambas fachadas.
* Visualización general comparativa de ambas fachadas, mostrando variables clave como temperatura superficial, irradiancia solar, velocidad del viento, humedad relativa y potencia generada.
* Navegación por filtros, que permite seleccionar una fachada específica para explorar sus datos individuales.
* Visualización de sensores térmicos, incluyendo temperaturas individuales de los sensores en la fachada sin refrigeración y promedios por panel.
* Gráficos básicos (líneas y barras) para facilitar la interpretación de datos en tiempo real.
* Comparación gráfica entre ambas fachadas, incluyendo potencia vs irradiancia y temperaturas promedio.
* Monitoreo del sistema de refrigeración, con visualización de temperatura del refrigerante, presión, caudal y temperatura del agua en el intercambiador.
* Alertas automáticas por fallos en sensores o comportamiento anómalo del sistema de refrigeración.
* Exportación de datos en formato CSV para análisis externo.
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
* **Escenarios de uso:** Visualización en tiempo real, análisis comparativo, exportación de datos y generación de reportes, sin necesidad de conexión a internet ni autenticación de usuarios.

### 2.2 Requisitos no funcionales

| Categoría       | Requisito                                                                 |
|-----------------|---------------------------------------------------------------------------|
| Rendimiento     | El sistema debe mostrar y actualizar los datos en tiempo real con un retardo máximo de 3 segundos. |
| Disponibilidad  | Debe estar operativo al menos el 95% del tiempo durante los horarios de laboratorio. |
| Seguridad       | No se requiere autenticación. El acceso está restringido físicamente mediante red local. Se recomienda proteger el backend y la base de datos con reglas de red. |
| Usabilidad      | La interfaz debe ser intuitiva y clara, accesible para usuarios no técnicos. |
| Accesibilidad   | Debe garantizar contraste adecuado, uso de colores diferenciables y etiquetas claras en gráficos. |
| Mantenibilidad  | El código debe ser modular y documentado para facilitar mantenimiento y futuras extensiones. |
| Compatibilidad  | Debe ser compatible con el hardware y sensores existentes, según especificaciones del cliente. |
| Escalabilidad   | La arquitectura debe permitir añadir nuevos sensores y variables sin rediseñar el sistema. |

***

## 3. Modelado del dominio

[Insertar diagrama de entidades.]

***

## 4. Componentes y tecnologías

Módulo de adquisición de datos: Recoge en tiempo real los datos enviados por sensores ubicados en ambas fachadas (con y sin refrigeración). Este módulo está implementado mediante microcontroladores que envían la información a través de MQTT a un Data Ingestor Service.
Tecnologías sugeridas: Microcontrolador (e.g., ESP32), protocolo MQTT, Node-RED o servicio personalizado en Python.

Servicio de ingestión de datos (Data Ingestor): Actúa como receptor central de los datos enviados por los sensores. Se encarga de validar, formatear y enviar los datos a la base de datos y al backend para visualización.
Tecnologías sugeridas: Python (FastAPI), MQTT Broker (e.g., Mosquitto), WebSocket.

Base de datos: Almacena de forma estructurada las lecturas sensoriales. Se optimiza para consultas históricas y visualización en tiempo real. Se compone de dos partes: una base de datos temporal para series de tiempo y una caché para respuestas rápidas.
Tecnologías sugeridas: PostgreSQL + TimescaleDB, Redis.

Backend del sistema: Orquesta la lógica de negocio. Recibe las peticiones del frontend, consulta la base de datos, aplica reglas y devuelve los resultados. Además, gestiona la autenticación y autorización.
Tecnologías sugeridas: FastAPI (Python), WebSocket, OAuth 2.0 (Auth0 o Keycloak).

Frontend (interfaz de usuario): Dashboards interactivos y responsivos que permiten la visualización comparativa de variables de ambas fachadas. Soporta filtros, descarga de datos y actualizaciones en tiempo real.
Tecnologías sugeridas: React.js con TypeScript, D3.js o Chart.js, Material-UI.

Módulo de exportación de datos: Permite al usuario descargar las series de datos (según su rol de acceso) en formatos como CSV o Excel. Puede ser invocado desde la interfaz o por API.
Tecnologías sugeridas: Pandas (Python), o bibliotecas de frontend.

Sistema de autenticación y gestión de usuarios: Controla los accesos al sistema mediante autenticación segura y roles diferenciados. Se define al menos dos perfiles: Administrador (gestión total) y Consulta (solo lectura).
Tecnologías sugeridas: OAuth 2.0, Auth0 / Keycloak, cifrado TLS.

Infraestructura y despliegue: El sistema está contenedorizado con Docker para facilitar el desarrollo y despliegue. Kubernetes gestiona la orquestación y escalabilidad. Puede ser hospedado en AWS o GCP. Se contempla CI/CD.
Tecnologías sugeridas: Docker, Kubernetes, AWS/GCP, GitHub Actions (para CI/CD), tests automatizados.

***

## 5. Diagrama de componentes

[Insertar imagen del diagrama.]
