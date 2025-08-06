## 1. Alcance del MVP 
Desarrollar una plataforma de monitoreo en tiempo real que permita evaluar y comparar el rendimiento de dos configuraciones de fachadas solares fotovoltaicas: una equipada con sistema de refrigeración activa y otra sin él. Esta herramienta está orientada a facilitar la recolección, almacenamiento estructurado, visualización y análisis de variables clave —como temperatura superficial, presión, irradiancia solar, velocidad del viento, humedad relativa, caudal del refrigerante y potencia generada—, con el fin de estudiar su comportamiento energético, térmico y ambiental en condiciones controladas de laboratorio.

El MVP incluye:
- Registro continuo de variables relevantes mediante sensores distribuidos en ambas fachadas.
- Visualización básica de datos a través de dashboards accesibles desde la red local, permitiendo una interpretación rápida y clara.
- Comparación simultánea entre ambas configuraciones mediante gráficos conjuntos que faciliten el análisis comparativo.
- Almacenamiento estructurado de los datos recolectados en una base de datos relacional, optimizada para consultas históricas y análisis posteriores.
- Módulo de gestión de usuarios, con al menos dos perfiles definidos: administrador (con acceso completo) y consulta (con acceso limitado a visualización).
- Integración con sensores organizados por fachada y tipo de variable medida, asegurando una arquitectura modular y escalable.


***

## 2. Requisitos no funcionales
Rendimiento: El sistema debe almacenar y mostrar datos en tiempo real con un retardo máximo de 3 segundos.

Disponibilidad: Debe estar operativo al menos el 95% del tiempo en horarios de laboratorio.

Seguridad: Acceso autenticado mediante usuario y contraseña, con roles diferenciados.

Usabilidad: Interfaz intuitiva y accesible para investigadores y académicos, sin necesidad de conocimientos técnicos avanzados.

Mantenibilidad: Código modular y documentado, que facilite el mantenimiento y futuras extensiones del sistema.

Compatibilidad: Compatible con hardware y sensores existentes (según lo confirme el cliente).

Escalabilidad: Si se quieren añadir nuevas variables y/o sensores se debe tener la facilidad para añadirlos sin necesidad de rediseñar la arquitectura existente.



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
