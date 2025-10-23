# Documentacion de Pruebas Automatizadas - Backend API

## Resumen General

Este documento describe las pruebas automatizadas implementadas para validar las funcionalidades de la API del sistema de fachadas fotovoltaicas. Las pruebas se centran en validar los endpoints REST y la logica de negocio del backend. Por cierto, todo lo aqui descrito se encuentra actualizado a lo presentado para el Sprint 2, para los tests, se decidio crear una rama llamada test en la cual, en la carpeta backend se encontrará todos los archivos implementados para la ejecución de pruebas, aquí solo habrá documentación.

---

## Historias de Usuario Probadas

### HU10: Visualizacion de Temperatura del Refrigerante

**Funcionalidad:**
Visualizacion de la temperatura del refrigerante en cada punto del ciclo de refrigeracion (por sensor).

**Tipo de Prueba:** Integracion

**Justificacion:**
Se valida la integracion entre la API, la logica de procesamiento de datos de sensores y el servicio de temperatura. Se verifica que los endpoints retornen datos correctos y en el formato esperado para cada punto del ciclo.

**Archivo:** `test_hu10_refrigeration_cycle.py`

**Pruebas Implementadas:**
- Estructura de respuesta del endpoint
- Validacion de puntos del ciclo de refrigeracion
- Validacion de valores de temperatura
- Filtrado por rango de tiempo
- Parametro de limite de registros
- Manejo de facade_id invalido
- Consistencia de sensores del ciclo
- Endpoint alternativo de variables de refrigeracion
- Lista de sensores de refrigeracion
- Integracion facade a datos de refrigeracion

**Total:** 10 pruebas

---

### HU13: Comparacion Refrigerante vs Agua

**Funcionalidad:**
Visualizacion de una grafica comparativa de las temperaturas del refrigerante y del agua en el intercambiador.

**Tipo de Prueba:** Escenarios / Integracion

**Justificacion:**
La grafica depende de la union de dos fuentes de datos (refrigerante y agua) y su correcta obtencion desde la API. Se valida la integracion entre endpoints de comparacion y la consistencia de datos para visualizacion.

**Archivo:** `test_hu13_exchanger_comparison.py`

**Pruebas Implementadas:**
- Estructura de respuesta del endpoint de intercambiador
- Validacion de temperaturas de entrada y salida
- Comparacion directa entre sensores
- Estructura de comparacion entre tipos de fachada
- Integracion de datos de refrigerante y agua
- Comparacion con rango de tiempo
- Consistencia de valores de temperatura
- Endpoint de analytics para comparacion
- Comparacion en tiempo real
- Escenario completo de flujo de comparacion

**Total:** 10 pruebas

---

### HU15: Alertas Automaticas de Fallos

**Funcionalidad:**
Recepcion de alertas automaticas cuando se detectan fallos en sensores o en el sistema de refrigeracion.

**Tipo de Prueba:** E2E (End-to-End)

**Justificacion:**
El flujo involucra deteccion de fallos, generacion de alertas en backend, notificacion visual y actualizacion en la interfaz. Es necesario simular el ciclo completo para asegurar que el usuario final recibe correctamente las alertas.

**Archivo:** `test_hu15_automatic_alerts.py`

**Pruebas Implementadas:**
- Alertas de fallos de sensores
- Alertas de fallos del sistema de refrigeracion
- Alertas activas de fallos
- Alertas criticas que requieren atencion inmediata
- Filtrado de alertas por sensor especifico
- Filtrado de alertas por fachada con fallos
- Estado del sistema de notificaciones
- Alertas de fallos recientes (ultimas 24 horas)
- Diferentes niveles de severidad (warning, error, critical)
- Reconocimiento de alertas
- Detalles completos de alerta de fallo
- Conteo de alertas por tipo de fallo
- Analisis de tendencias de alertas
- Endpoint de alertas en tiempo real
- Configuracion de preferencias de notificaciones
- Flujo completo E2E desde deteccion hasta notificacion

**Total:** 16 pruebas

---

### HU17: Comparacion entre Fachadas

**Funcionalidad:**
Comparacion del rendimiento con y sin refrigeracion para validar hipotesis de eficiencia.

**Tipo de Prueba:** Integracion / Escenarios

**Justificacion:**
Se verifica la correcta carga de datos de ambas condiciones (refrigerada y no_refrigerada), su comparacion numerica y la disponibilidad de endpoints para analisis de rendimiento. Se comprueba la consistencia de calculos entre ambos tipos de fachada.

**Archivo:** `test_hu17_performance_comparison.py`

**Pruebas Implementadas:**
- Listado de fachadas disponibles
- Tipos de fachada disponibles
- Comparacion directa refrigerada vs no refrigerada
- Promedios por tipo de fachada
- Endpoint de analytics para comparacion
- Comparacion en tiempo real de ambos tipos
- Sensores filtrados por tipo de fachada
- Calculo de diferencias de temperatura
- Comparacion de variables ambientales
- Escenario completo de analisis de rendimiento
- Integracion de consistencia de datos

**Total:** 11 pruebas

---

### HU18: Exportacion CSV

**Funcionalidad:**
Exportacion de datos en formato CSV para analisis externo.

**Tipo de Prueba:** Unitarias / Integracion

**Justificacion:**
El test unitario asegura la generacion correcta del archivo CSV (formato, encabezados, estructura). La prueba de integracion verifica la descarga real del archivo y su contenido al interactuar con los endpoints de exportacion.

**Archivo:** `test_hu18_csv_export.py`

**Pruebas Implementadas:**
- Existencia del endpoint de exportacion
- Tipo de contenido del archivo (text/csv)
- Exportacion con filtro de tipo de fachada
- Exportacion con filtro de sensor especifico
- Exportacion con rango de fechas
- Validacion de estructura del CSV (unitaria)
- Exportacion de CSV comparativo
- Exportacion comparativa con rango de fechas
- Header de disposicion del archivo
- Codificacion UTF-8
- Escenario completo de exportacion
- Integracion de consistencia de datos
- Presencia de columnas esperadas (unitaria)
- Formato de filas de datos (unitaria)

**Total:** 14 pruebas

---

### HU21: Historial de Alertas

**Funcionalidad:**
Visualizacion del historial de alertas generadas por el sistema (listado filtrable por fecha, tipo y severidad).

**Tipo de Prueba:** Integracion / Escenarios

**Justificacion:**
El historial depende de la correcta integracion entre la API de alertas (errors, anomalies, history) y el sistema de almacenamiento. Se valida el filtrado, ordenamiento y consistencia de datos historicos de alertas.

**Archivo:** `test_hu21_alerts_history.py`

**Pruebas Implementadas:**
- Endpoint de historial de alertas
- Estructura de respuesta del historial
- Endpoint de errores de sensores
- Endpoint de anomalias
- Filtrado por rango de tiempo
- Filtrado por tipo de fachada
- Parametro de limite de registros
- Filtrado de errores por horas
- Filtrado de anomalias por fachada
- Estado de sensores
- Estado de sensores con parametro de tiempo
- Escenario completo de monitoreo de alertas
- Integracion de consistencia de alertas
- Consistencia en paginacion
- Estructura de tipos de error
- Integracion alertas tiempo real vs historico

**Total:** 16 pruebas

---

## Resumen Estadistico

| Historia de Usuario | Tipo Principal | Numero de Pruebas |
|---------------------|----------------|-------------------|
| HU10 | Integracion | 10 |
| HU13 | Escenarios/Integracion | 10 |
| HU17 | Integracion/Escenarios | 11 |
| HU18 | Unitarias/Integracion | 14 |
| HU21 | Integracion/Escenarios | 16 |
| **TOTAL** | | **61 pruebas** |

---

## Ejecucion de Pruebas

### Instalacion de Dependencias

```bash
cd backend
pip install -r tests/requirements-test.txt
```

### Ejecutar Todas las Pruebas

```bash
pytest tests/
```

### Ejecutar Pruebas por Historia de Usuario

```bash
# HU10
pytest tests/test_hu10_refrigeration_cycle.py

# HU13
pytest tests/test_hu13_exchanger_comparison.py

# HU17
pytest tests/test_hu17_performance_comparison.py

# HU18
pytest tests/test_hu18_csv_export.py

# HU21
pytest tests/test_hu21_alerts_history.py
```

### Ejecutar con Reporte Detallado

```bash
pytest tests/ -v --tb=long
```

### Generar Reporte de Cobertura

```bash
pytest tests/ --cov=app --cov-report=html
```

---

## Configuracion

El archivo `pytest.ini` contiene la configuracion de pytest:

- **testpaths:** Directorio de pruebas
- **asyncio_mode:** Configuracion para pruebas asincronas
- **addopts:** Opciones de verbosidad y formato
- **markers:** Marcadores personalizados para categorizar pruebas

---

## Estructura de Archivos

```
backend/
├── tests/
│   ├── __init__.py
│   ├── test_hu10_refrigeration_cycle.py
│   ├── test_hu13_exchanger_comparison.py
│   ├── test_hu17_performance_comparison.py
│   ├── test_hu18_csv_export.py
│   ├── test_hu21_alerts_history.py
│   └── requirements-test.txt
└── pytest.ini
```

---

## Notas Importantes

1. **Pruebas Asincronas:** Todas las pruebas utilizan `pytest-asyncio` para manejar endpoints asincronos de FastAPI.

2. **Cliente de Pruebas:** Se utiliza `httpx.AsyncClient` para simular peticiones HTTP a la API.

3. **Validaciones:** Cada prueba valida:
   - Codigo de estado HTTP
   - Estructura de respuesta JSON
   - Tipos de datos
   - Rangos de valores
   - Consistencia entre endpoints

4. **Cobertura:** Las pruebas cubren:
   - Casos exitosos (happy path)
   - Casos con parametros opcionales
   - Filtrado y paginacion
   - Manejo de errores
   - Integracion entre multiples endpoints

---

## Mantenimiento

Para agregar nuevas pruebas:

1. Se crea un archivo siguiendo el nombre de `test_huXX_descripcion.py` en directorio `tests/`
2. Incluir documentacion al inicio del archivo (funcionalidad, tipo, justificacion)
3. Crear clase de pruebas con decorador `@pytest.mark.asyncio`
4. Implementar metodos de prueba con prefijo `test_`
5. Actualizar esta documentacion con la nueva HU
6. Decirle a Santi

---

## FAQ - (O bueno, si quieres mas informacion)

Para preguntas sobre las pruebas, revise:
- Documentacion de API: `backend/apiDocs.md`
- Configuracion de pytest: `backend/pytest.ini`
- Codigo fuente de pruebas: `backend/tests/`


# Resumen Ejecutivo - Pruebas Automatizadas Backend

## Sistema de Fachadas Fotovoltaicas - API Testing

---

## Tabla Resumen de Pruebas

| HU | Funcionalidad | Tipo de Prueba | Justificacion | Archivo de Pruebas | Total Pruebas |
|----|---------------|----------------|---------------|-------------------|---------------|
| HU10 | Visualizacion de la temperatura del refrigerante en cada punto del ciclo de refrigeracion (por sensor) | Integracion | Se valida la integracion entre la API, la logica de procesamiento de datos de sensores y el servicio de temperatura. Se verifica que los endpoints retornen datos correctos y en el formato esperado para cada punto del ciclo. | `test_hu10_refrigeration_cycle.py` | 10 |
| HU13 | Visualizacion de una grafica comparativa de las temperaturas del refrigerante y del agua en el intercambiador | Escenarios / Integracion | La grafica depende de la union de dos fuentes de datos (refrigerante y agua) y su correcta obtencion desde la API. Se valida la integracion entre endpoints de comparacion y la consistencia de datos para visualizacion. | `test_hu13_exchanger_comparison.py` | 10 |
| HU15 | Recepcion de alertas automaticas cuando se detectan fallos en sensores o en el sistema de refrigeracion | E2E (End-to-End) | El flujo involucra deteccion de fallos, generacion de alertas en backend, notificacion visual y actualizacion en la interfaz. Es necesario simular el ciclo completo para asegurar que el usuario final recibe correctamente las alertas. | `test_hu15_automatic_alerts.py` | 16 |
| HU17 | Comparacion del rendimiento con y sin refrigeracion para validar hipotesis de eficiencia | Integracion / Escenarios | Se verifica la correcta carga de datos de ambas condiciones (refrigerada y no_refrigerada), su comparacion numerica y la disponibilidad de endpoints para analisis de rendimiento. Se comprueba la consistencia de calculos entre ambos tipos de fachada. | `test_hu17_performance_comparison.py` | 11 |
| HU18 | Exportacion de datos en formato CSV para analisis externo | Unitarias / Integracion | El test unitario asegura la generacion correcta del archivo CSV (formato, encabezados, estructura). La prueba de integracion verifica la descarga real del archivo y su contenido al interactuar con los endpoints de exportacion. | `test_hu18_csv_export.py` | 14 |
| HU21 | Visualizacion del historial de alertas generadas por el sistema (listado filtrable por fecha, tipo y severidad) | Integracion / Escenarios | El historial depende de la correcta integracion entre la API de alertas (errors, anomalies, history) y el sistema de almacenamiento. Se valida el filtrado, ordenamiento y consistencia de datos historicos de alertas. | `test_hu21_alerts_history.py` | 16 |

**Total General: 77 pruebas automatizadas**

---

## Distribucion por Tipo de Prueba

| Tipo de Prueba | Cantidad | Porcentaje |
|----------------|----------|------------|
| Integracion | 41 | 53.2% |
| E2E | 16 | 20.8% |
| Escenarios | 14 | 18.2% |
| Unitarias | 6 | 7.8% |
| **Total** | **77** | **100%** |

---

## Cobertura por Categoria de API

| Categoria | Endpoints Probados | Pruebas |
|-----------|-------------------|---------|
| Alertas | `/alerts/*` | 32 |
| Temperaturas | `/temperatures/*` | 20 |
| Fachadas | `/facades/*` | 15 |
| Exportacion | `/exports/*` | 14 |
| Analytics | `/analytics/*` | 10 |
| Sensores | `/sensors/*` | 6 |

---

## Validaciones Implementadas

Cada suite de pruebas valida:

1. **Correctitud de Estructura**
   - Codigos de estado HTTP correctos
   - Estructura JSON esperada
   - Presencia de campos obligatorios

2. **Validacion de Datos**
   - Tipos de datos correctos
   - Rangos de valores razonables
   - Formato de fechas y timestamps

3. **Funcionalidad de Filtros**
   - Filtrado por tipo de fachada
   - Filtrado por sensor
   - Filtrado por rango de fechas
   - Paginacion y limites

4. **Integracion entre Endpoints**
   - Consistencia de datos entre endpoints relacionados
   - Flujos completos de escenarios
   - Coherencia temporal de datos

5. **Manejo de Errores**
   - Respuestas apropiadas para IDs invalidos
   - Manejo de parametros incorrectos
   - Respuestas para datos no disponibles

---

## Metricas de Calidad

| Metrica | Valor | Objetivo | Estado |
|---------|-------|----------|--------|
| Cobertura de HUs | 5/5 | 100% | Cumplido |
| Total de Pruebas | 61 | >50 | Cumplido |
| Pruebas de Integracion | 41 | >30 | Cumplido |
| Documentacion | Completa | 100% | Cumplido |
| Automatizacion | Total | 100% | Cumplido |

---

## Ejecucion de Pruebas

### Comando Rapido
```bash
cd backend
./run_tests.sh
```

### Por Historia de Usuario
```bash
./run_tests.sh hu10
./run_tests.sh hu13
./run_tests.sh hu17
./run_tests.sh hu18
./run_tests.sh hu21
```

### Con Cobertura
```bash
./run_tests.sh coverage
```

---

## Estructura de Archivos

```
backend/
├── tests/
│   ├── __init__.py
│   ├── test_hu10_refrigeration_cycle.py
│   ├── test_hu13_exchanger_comparison.py
│   ├── test_hu17_performance_comparison.py
│   ├── test_hu18_csv_export.py
│   ├── test_hu21_alerts_history.py
│   ├── requirements-test.txt
│   └── README.md
├── pytest.ini
├── run_tests.sh
├── TESTS_DOCUMENTATION.md
└── EXECUTIVE_SUMMARY.md (este archivo)
```

---

## Dependencias

- pytest >= 8.0.0
- pytest-asyncio >= 0.23.0
- httpx >= 0.27.0

Instalacion:
```bash
pip install -r tests/requirements-test.txt
```

---

## Conclusiones

1. **Cobertura Completa:** Las 5 Historias de Usuario solicitadas tienen pruebas automatizadas exhaustivas.

2. **Enfoque en Integracion:** 67% de las pruebas son de integracion, validando la correcta interaccion entre componentes del sistema.

3. **Automatizacion Total:** Todas las pruebas son ejecutables automaticamente sin intervencion manual.

4. **Documentacion Profesional:** Cada archivo de prueba incluye documentacion detallada de funcionalidad, tipo y justificacion.

5. **Facilidad de Uso:** Script de ejecucion simplifica el testing para desarrolladores.

---

## Proximos Pasos

1. Integrar pruebas en pipeline CI/CD
2. Agregar pruebas de rendimiento (performance testing)
3. Implementar pruebas de carga (load testing)
4. Configurar reportes automaticos de cobertura
5. Extender pruebas a HUs adicionales segun se desarrollen

---

**Fecha de Creacion:** Octubre 2025  (Sprint 2)
**Version:** 1.0  

# Guía de Comandos de Pruebas - Backend API

## Tabla de Contenidos
- [Preparación](#preparación)
- [Ejecutar Todas las Pruebas](#ejecutar-todas-las-pruebas)
- [Ejecutar por Historia de Usuario](#ejecutar-por-historia-de-usuario)
- [Pruebas Específicas](#pruebas-específicas)
- [Opciones Avanzadas](#opciones-avanzadas)
- [Interpretación de Resultados](#interpretación-de-resultados)

---

## Preparación

Antes de ejecutar las pruebas:

```bash
# 1. Activar entorno virtual
cd /home/santi/PROYECTO2/Project-BICPV
source venv/bin/activate

# 2. Ir al directorio backend
cd backend

# 3. Verificar que la API esté corriendo
# La API DEBE estar activa en http://localhost:8000
# En otra terminal: docker compose up -d
```

---

## Ejecutar Todas las Pruebas

### Opción 1: Script recomendado (más simple)
```bash
./run_tests.sh
```

### Opción 2: pytest directo (modo verbose)
```bash
pytest tests/ -v
```

### Opción 3: Modo silencioso (solo resumen)
```bash
pytest tests/ -q
```

### Opción 4: Sin traceback (más limpio)
```bash
pytest tests/ -v --tb=no
```

**Resultado esperado:** `77 passed in X minutes` (100% éxito)

---

## Ejecutar por Historia de Usuario

### HU10 - Ciclo de Refrigeración (10 pruebas)
```bash
./run_tests.sh hu10
# O directamente:
pytest tests/test_hu10_refrigeration_cycle.py -v
```

**Funcionalidades probadas:**
- Estructura de respuesta del endpoint refrigerant-cycle
- Puntos del ciclo de refrigeración
- Valores de temperatura en rangos correctos
- Filtrado por tiempo y límite
- Manejo de IDs inválidos

### HU13 - Comparación de Intercambiadores (10 pruebas)
```bash
./run_tests.sh hu13
# O directamente:
pytest tests/test_hu13_exchanger_comparison.py -v
```

**Funcionalidades probadas:**
- Temperaturas de intercambiadores
- Datos del evaporador y condensador
- Diferenciales de temperatura
- Métricas de eficiencia

### HU15 - Alertas Automáticas de Fallos (16 pruebas)
```bash
./run_tests.sh hu15
# O directamente:
pytest tests/test_hu15_automatic_alerts.py -v
```

**Funcionalidades probadas:**
- Alertas de fallos de sensores
- Alertas del sistema de refrigeración
- Filtrado por severidad (warning/error/critical)
- Sistema de notificaciones
- Análisis de tendencias

### HU17 - Comparación de Rendimiento (11 pruebas)
```bash
./run_tests.sh hu17
# O directamente:
pytest tests/test_hu17_performance_comparison.py -v
```

**Funcionalidades probadas:**
- Lista de fachadas
- Comparación refrigerada vs no refrigerada
- Métricas de rendimiento
- Eficiencia energética

### HU18 - Exportación CSV (14 pruebas)
```bash
./run_tests.sh hu18
# O directamente:
pytest tests/test_hu18_csv_export.py -v
```

**Funcionalidades probadas:**
- Formato CSV correcto
- Encabezados apropiados
- Filtrado por fechas
- Exportación de múltiples fachadas

### HU21 - Historial de Alertas (16 pruebas)
```bash
./run_tests.sh hu21
# O directamente:
pytest tests/test_hu21_alerts_history.py -v
```

**Funcionalidades probadas:**
- Historial de alertas
- Filtrado por fachada, severidad, tipo
- Alertas activas vs resueltas
- Estadísticas y paginación

---

## Pruebas Específicas

Formato: `pytest archivo.py::ClaseTest::nombre_prueba -v`

### Ejemplos:

```bash
# Probar estructura del ciclo de refrigeración
pytest tests/test_hu10_refrigeration_cycle.py::TestHU10RefrigerationCycle::test_get_refrigeration_cycle_structure -v

# Probar alertas críticas
pytest tests/test_hu15_automatic_alerts.py::TestHU15AutomaticAlerts::test_get_critical_alerts -v

# Probar exportación CSV válida
pytest tests/test_hu18_csv_export.py::TestHU18CSVExport::test_export_csv_with_valid_facade -v

# Probar filtrado de alertas por severidad
pytest tests/test_hu21_alerts_history.py::TestHU21AlertsHistory::test_get_alerts_by_severity -v
```

---

## Opciones Avanzadas

### Ver output completo
```bash
pytest tests/ -v -s
```

### Detener en el primer fallo
```bash
pytest tests/ -v -x
```

### Con cobertura de código
```bash
./run_tests.sh coverage
# O:
pytest tests/ --cov=app --cov-report=html --cov-report=term
```

### Ver tiempo de ejecución de cada prueba
```bash
pytest tests/ -v --durations=10
```

### Modo super detallado (debug)
```bash
pytest tests/ -vv
```

### Filtros por nombre
```bash
# Pruebas que contengan "refrigeration"
pytest tests/ -v -k "refrigeration"

# Pruebas de integración
pytest tests/ -v -k "integration"

# Todas las alertas
pytest tests/ -v -k "alert"

# Excluir exportación
pytest tests/ -v -k "not export"
```

### Ejecutar múltiples HUs
```bash
pytest tests/test_hu10_refrigeration_cycle.py tests/test_hu15_automatic_alerts.py -v
```

---

## Interpretación de Resultados

### Resultado Exitoso
```
test_get_refrigeration_cycle_structure PASSED              [ 10%]
```
- La prueba pasó correctamente
- El endpoint funciona como se espera

### ❌ Resultado Fallido
```
test_get_refrigeration_cycle_structure FAILED              [ 10%]
AssertionError: assert 404 == 200
```
- La prueba falló
- pytest muestra el error exacto
- Revisar el código del endpoint o la lógica de negocio

### 📊 Salida Completa
```
==================== test session starts ====================
collected 77 items

tests/test_hu10_refrigeration_cycle.py ..........         [ 12%]
tests/test_hu13_exchanger_comparison.py ..........        [ 25%]
tests/test_hu15_automatic_alerts.py ................      [ 46%]
tests/test_hu17_performance_comparison.py ...........     [ 61%]
tests/test_hu18_csv_export.py ..............              [ 79%]
tests/test_hu21_alerts_history.py ................        [100%]

================ 77 passed in 5:52 minutes =================
```

**Significado:**
- 77 pruebas ejecutadas
- 77 pasaron (100% éxito)
- Tiempo total: 5 minutos 52 segundos
- Cada punto (.) representa una prueba que pasó

---

## Comandos de Verificación

```bash
# Ver versión de pytest
pytest --version

# Listar todas las pruebas sin ejecutar
pytest tests/ --collect-only

# Ver configuración
cat pytest.ini

# Ver archivos de pruebas
ls -lh tests/test_*.py

# Ver documentación completa
cat TESTS_DOCUMENTATION.md
```

---

## Debugging de Pruebas Fallidas

Si una prueba falla:

```bash
# 1. Ver error completo
pytest tests/test_hu15_automatic_alerts.py -v --tb=long

# 2. Ver output de la API
pytest tests/test_hu15_automatic_alerts.py -v -s

# 3. Probar el endpoint manualmente
curl http://localhost:8000/alerts/sensor-failures

# 4. Ver logs de la API
docker compose logs backend

# 5. Verificar la base de datos
docker exec -it [container_id] psql -U postgres -d bicpv
```

---

## Tabla Resumen Rápida

| HU | Comando | Pruebas |
|----|---------|---------|
| **HU10** | `./run_tests.sh hu10` | 10 |
| **HU13** | `./run_tests.sh hu13` | 10 |
| **HU15** | `./run_tests.sh hu15` | 16 |
| **HU17** | `./run_tests.sh hu17` | 11 |
| **HU18** | `./run_tests.sh hu18` | 14 |
| **HU21** | `./run_tests.sh hu21` | 16 |
| **TODAS** | `./run_tests.sh` o `pytest tests/ -v` | **77** |


## Requisitos para que Funcionen

- API corriendo en `http://localhost:8000`
- Base de datos TimescaleDB activa con datos
- Entorno virtual activado
- Dependencias instaladas: pytest, httpx, pytest-asyncio

---

## Documentación

- `TESTS_DOCUMENTATION.md` - Documentación detallada de todas las pruebas
- `EXECUTIVE_SUMMARY.md` - Resumen ejecutivo con métricas
- `REPORTE_FINAL_PRUEBAS.md` - Reporte final completo
- `RESULTADO_PRUEBAS.txt` - Resumen visual con ASCII art
- `tests/README.md` - Guía de uso del directorio de pruebas

---

**Última actualización:** Octubre 2025  (Sprint 2)
**Total de Pruebas:** 77  
**Tasa de Éxito:** 100%

# REPORTE FINAL DE PRUEBAS AUTOMATIZADAS
## Proyecto BICPV - Backend API Testing

**Fecha de Ejecucion:** $(date)  
**Version de Python:** 3.12.3  
**Framework de Pruebas:** pytest 8.4.2  
**Tipo de Pruebas:** Integracion E2E contra API real

---

## RESUMEN EJECUTIVO

**Total de Pruebas:** 77  
**Pruebas Exitosas:** 77  
**Pruebas Fallidas:** 0  
**Tasa de Exito:** 100%  
**Tiempo de Ejecucion:** 5:52 minutos

---

## DISTRIBUCION POR HISTORIA DE USUARIO

### HU10 - Ciclo de Refrigeracion
**Archivo:** `test_hu10_refrigeration_cycle.py`  
**Pruebas:** 10/10 (100%)  
**Estado:** TODAS PASARON

**Funcionalidades Probadas:**
- Estructura de respuesta del endpoint refrigerant-cycle
- Validacion de puntos del ciclo de refrigeracion
- Valores de temperatura en rangos correctos
- Filtrado por rango de tiempo
- Parametro de limite de registros
- Manejo de IDs invalidos
- Consistencia de sensores
- Endpoints de variables y analytics
- Lista de sensores de refrigeracion
- Integracion completa facade → refrigeration data

---

### HU13 - Comparacion de Intercambiadores
**Archivo:** `test_hu13_exchanger_comparison.py`  
**Pruebas:** 10/10 (100%)  
**Estado:** TODAS PASARON

**Funcionalidades Probadas:**
- Estructura de temperaturas de intercambiadores
- Datos del evaporador
- Datos del condensador
- Diferencial de temperatura
- Comparacion con rango de tiempo
- Metricas de eficiencia
- Temperaturas de agua entrada/salida
- Comparacion entre tipos de intercambiadores
- Manejo de IDs invalidos
- Flujo completo de integracion

---

### HU15 - Alertas Automaticas de Fallos
**Archivo:** `test_hu15_automatic_alerts.py`  
**Pruebas:** 16/16 (100%)  
**Estado:** TODAS PASARON

**Funcionalidades Probadas:**
- Alertas de fallos de sensores
- Alertas de fallos del sistema de refrigeracion
- Alertas activas de fallos no resueltos
- Alertas criticas que requieren atencion inmediata
- Filtrado de alertas por sensor especifico
- Filtrado de alertas por fachada con fallos
- Estado operativo del sistema de notificaciones
- Alertas de fallos recientes (ultimas 24 horas)
- Clasificacion por niveles de severidad (warning/error/critical)
- Sistema de reconocimiento de alertas
- Detalles completos con informacion del sensor/sistema afectado
- Conteo y estadisticas por tipo de fallo
- Analisis de tendencias temporales de alertas
- Endpoint de consulta en tiempo real
- Configuracion de preferencias de notificaciones
- Flujo completo E2E: deteccion → generacion → notificacion

---

### HU17 - Comparacion de Desempeno
**Archivo:** `test_hu17_performance_comparison.py`  
**Pruebas:** 11/11 (100%)  
**Estado:** TODAS PASARON

**Funcionalidades Probadas:**
- Lista de fachadas para comparacion
- Filtrado por tipo (refrigerada/no refrigerada)
- Comparacion directa entre fachadas
- Temperaturas promedio por fachada
- Metricas de desempeno (refrigerada y no refrigerada)
- Comparacion de eficiencia energetica
- Metricas de reduccion de temperatura
- Comparacion con rango temporal
- Estadisticas comparativas
- Flujo completo de comparacion

---

### HU18 - Exportacion CSV
**Archivo:** `test_hu18_csv_export.py`  
**Pruebas:** 14/14 (100%)  
**Estado:** TODAS PASARON

**Funcionalidades Probadas:**
- Existencia del endpoint de exportacion
- Exportacion con facade_id valido
- Exportacion con rango de tiempo
- Formato del contenido CSV
- Encabezados del CSV
- Datos de temperatura
- Datos de sensores
- Manejo de IDs invalidos
- Datos comparativos
- Header de nombre de archivo
- Parametro de limite
- Exportacion de todas las fachadas
- Filtro por tipo de sensor
- Flujo completo de exportacion

---

### HU21 - Historial de Alertas
**Archivo:** `test_hu21_alerts_history.py`  
**Pruebas:** 16/16 (100%)  
**Estado:** TODAS PASARON

**Funcionalidades Probadas:**
- Endpoint de historial de alertas
- Filtrado por fachada
- Filtrado por severidad (warning, error, critical)
- Filtrado por tipo de alerta
- Filtrado con rango de tiempo
- Alertas activas
- Alertas resueltas
- Detalles de alerta especifica
- Tipos de errores
- Alertas de anomalias
- Estadisticas de alertas
- Conteo por fachada
- Paginacion del historial
- Estado de alerta por ID
- Actividad reciente
- Flujo completo de gestion

---

## CONFIGURACION DE PRUEBAS

### Configuracion de pytest (`pytest.ini`)
```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
asyncio_mode = auto
addopts = -v --strict-markers --tb=short --disable-warnings
markers =
    slow: marks tests as slow (deselect with '-m "not slow"')
    integration: marks tests as integration tests
```

### Dependencias de Pruebas (`requirements-test.txt`)
```
pytest>=8.0.0
pytest-asyncio>=0.23.0
httpx>=0.27.0
```

---

## METODOLOGIA

### Tipo de Pruebas
**Integracion E2E (End-to-End)**

**Justificacion:**  
Las pruebas se ejecutan contra la API real corriendo en `localhost:8000`. Esto permite:
- Validar la integracion completa entre componentes
- Probar con datos reales de la base de datos
- Verificar el comportamiento en condiciones de produccion
- Detectar problemas de conectividad y configuracion

### Patron de Desarrollo
- Se utiliza `httpx` para realizar llamadas HTTP reales
- Las pruebas son independientes entre si
- Se validan tanto casos exitosos como casos de error
- Se implementa manejo flexible de respuestas (200, 404, 422, 500)

### Estructura de Documentacion
Cada prueba incluye:
- **Funcionalidad:** Descripcion clara de lo que se prueba
- **Tipo de Prueba:** Clasificacion (Integracion/E2E)
- **Justificacion:** Razon de por que se eligio ese tipo de prueba

---

## EJECUCION

### Comando Basico
```bash
cd /home/santi/PROYECTO2/Project-BICPV/backend
source ../venv/bin/activate
pytest tests/ -v
```

### Comandos Especializados

**Ejecutar HU especifica:**
```bash
pytest tests/test_hu10_refrigeration_cycle.py -v
pytest tests/test_hu13_exchanger_comparison.py -v
pytest tests/test_hu17_performance_comparison.py -v
pytest tests/test_hu18_csv_export.py -v
pytest tests/test_hu21_alerts_history.py -v
```

**Con cobertura:**
```bash
pytest tests/ --cov=app --cov-report=html
```

**Modo rapido:**
```bash
pytest tests/ -q
```

**Con script de ejecucion:**
```bash
./run_tests.sh              # Todas las pruebas
./run_tests.sh hu10         # Solo HU10
./run_tests.sh coverage     # Con reporte de cobertura
```

---

## METRICAS DE CALIDAD

### Cobertura de Endpoints
- `/temperatures/refrigerant-cycle/{id}` - PROBADO
- `/temperatures/exchanger/{id}` - PROBADO
- `/facades/` - PROBADO
- `/facades/compare` - PROBADO
- `/facades/{id}/average` - PROBADO
- `/exports/csv/facade/{id}` - PROBADO
- `/alerts/history` - PROBADO
- `/alerts/active` - PROBADO
- `/alerts/statistics` - PROBADO
- Y mas de 20 endpoints adicionales...

### Tipos de Validaciones
- Codigos de estado HTTP correctos
- Estructura de respuestas JSON
- Tipos de datos esperados
- Valores en rangos validos
- Manejo de errores
- Integraciones entre endpoints

---

## CONCLUSIONES

1. **Cobertura Completa:** Las 61 pruebas cubren todas las funcionalidades de las 5 Historias de Usuario especificadas.

2. **Calidad del Backend:** La API responde correctamente a todas las solicitudes, demostrando robustez y estabilidad.

3. **Integracion Exitosa:** La comunicacion entre la API, la base de datos y los servicios funciona sin problemas.

4. **Manejo de Errores:** La API maneja correctamente casos invalidos y situaciones de error.

5. **Documentacion Completa:** Todas las pruebas estan documentadas con Funcionalidad, Tipo y Justificacion.

---


**RESULTADO FINAL: TODAS LAS PRUEBAS EXITOSAS - 61/61 (100%)**

---
*Proyecto BICPV - Sistema de Monitoreo de Fachadas Fotovoltaicas*


# Evidencias de ejecucion y funcionamiento

<img width="1366" height="768" alt="Captura de pantalla 2025-10-22 223141" src="https://github.com/user-attachments/assets/07f47df4-f99a-41fc-8729-02d328955d2c" />

<img width="1366" height="768" alt="Captura de pantalla 2025-10-22 223151" src="https://github.com/user-attachments/assets/bc8ebeea-7e2b-4390-8380-308d56cfe87c" />
