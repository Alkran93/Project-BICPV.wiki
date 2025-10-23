# Documentación de Pruebas Automatizadas - Backend API

> **Sistema de Fachadas Fotovoltaicas BICPV - Sprint 2**  
> **Versión:** 1.0 | **Fecha:** Octubre 2025 | **Pruebas:** 77/77 (100%)

---

## Tabla de Contenidos

- [Resumen Ejecutivo](#resumen-ejecutivo)
- [Historias de Usuario Implementadas](#historias-de-usuario-implementadas)
  - [HU10 - Ciclo de Refrigeración](#hu10---visualización-de-temperatura-del-refrigerante)
  - [HU13 - Comparación de Intercambiadores](#hu13---comparación-refrigerante-vs-agua)
  - [HU15 - Alertas Automáticas](#hu15---alertas-automáticas-de-fallos)
  - [HU17 - Comparación de Rendimiento](#hu17---comparación-entre-fachadas)
  - [HU18 - Exportación CSV](#hu18---exportación-csv)
  - [HU21 - Historial de Alertas](#hu21---historial-de-alertas)
- [Guía de Ejecución](#guía-de-ejecución)
- [Métricas y Estadísticas](#métricas-y-estadísticas)
- [Configuración Técnica](#configuración-técnica)
- [Evidencias de Ejecución](#evidencias-de-ejecución)

---

## Resumen Ejecutivo

### Información General

- **Total de Pruebas:** 77 automatizadas
- **Tasa de Éxito:** 100% (77/77 pasadas)
- **Tiempo de Ejecución:** ~5:52 minutos
- **Tipo:** E2E Integration Tests contra API real
- **Framework:** pytest 8.4.2 + httpx + pytest-asyncio
- **Python:** 3.12.3

### Ubicación del Código

**Rama de Pruebas:** `test`  
**Ruta:** `/backend/tests/`  
**Nota:** Esta documentación describe las pruebas implementadas. Todo el código ejecutable se encuentra en la rama `test` del repositorio.

### Tabla Resumen

| HU | Funcionalidad | Tipo | Archivo | Pruebas |
|----|---------------|------|---------|---------|
| **HU10** | Visualización del ciclo de refrigeración | Integración | `test_hu10_refrigeration_cycle.py` | 10 |
| **HU13** | Comparación refrigerante vs agua | Escenarios/Integración | `test_hu13_exchanger_comparison.py` | 10 |
| **HU15** | Alertas automáticas de fallos | E2E | `test_hu15_automatic_alerts.py` | 16 |
| **HU17** | Comparación de rendimiento entre fachadas | Integración/Escenarios | `test_hu17_performance_comparison.py` | 11 |
| **HU18** | Exportación de datos en CSV | Unitarias/Integración | `test_hu18_csv_export.py` | 14 |
| **HU21** | Historial de alertas del sistema | Integración/Escenarios | `test_hu21_alerts_history.py` | 16 |
| | | | **TOTAL** | **77** |

### Distribución por Tipo de Prueba

| Tipo | Cantidad | Porcentaje |
|------|----------|------------|
| Integración | 41 | 53.2% |
| E2E | 16 | 20.8% |
| Escenarios | 14 | 18.2% |
| Unitarias | 6 | 7.8% |

### Cobertura de Endpoints por Categoría

| Categoría | Endpoints | Pruebas |
|-----------|-----------|---------|
| Alertas | `/alerts/*` | 32 |
| Temperaturas | `/temperatures/*` | 20 |
| Fachadas | `/facades/*` | 15 |
| Exportación | `/exports/*` | 14 |
| Analytics | `/analytics/*` | 10 |
| Sensores | `/sensors/*` | 6 |

---

## Historias de Usuario Implementadas

### HU10 - Visualización de Temperatura del Refrigerante

**Funcionalidad:**  
Visualización de la temperatura del refrigerante en cada punto del ciclo de refrigeración por sensor.

**Tipo de Prueba:** Integración

**Justificación:**  
Se valida la integración entre la API, la lógica de procesamiento de datos de sensores y el servicio de temperatura. Verifica que los endpoints retornen datos correctos en el formato esperado para cada punto del ciclo.

**Pruebas Implementadas (10):**

1. **test_get_refrigeration_cycle_structure** - Estructura de respuesta del endpoint
2. **test_refrigeration_cycle_points** - Validación de puntos del ciclo
3. **test_refrigeration_cycle_temperature_values** - Valores de temperatura en rangos correctos
4. **test_refrigeration_cycle_time_filter** - Filtrado por rango de tiempo
5. **test_refrigeration_cycle_limit_parameter** - Parámetro de límite de registros
6. **test_refrigeration_cycle_invalid_facade** - Manejo de facade_id inválido
7. **test_refrigeration_cycle_sensor_consistency** - Consistencia de sensores del ciclo
8. **test_refrigeration_variables_endpoint** - Endpoint alternativo de variables
9. **test_refrigeration_sensors_list** - Lista de sensores de refrigeración
10. **test_integration_facade_to_refrigeration** - Integración completa facade → datos

---

### HU13 - Comparación Refrigerante vs Agua

**Funcionalidad:**  
Visualización de gráfica comparativa de temperaturas del refrigerante y agua en el intercambiador.

**Tipo de Prueba:** Escenarios / Integración

**Justificación:**  
La gráfica depende de la unión de dos fuentes de datos (refrigerante y agua) con correcta obtención desde la API. Valida la integración entre endpoints de comparación y consistencia de datos para visualización.

**Pruebas Implementadas (10):**

1. **test_get_exchanger_temperatures_structure** - Estructura del endpoint
2. **test_exchanger_inlet_outlet_temperatures** - Temperaturas entrada/salida
3. **test_exchanger_comparison_between_sensors** - Comparación directa
4. **test_comparison_between_facade_types** - Comparación entre tipos
5. **test_integration_refrigerant_water_data** - Integración de fuentes de datos
6. **test_exchanger_comparison_with_time_range** - Comparación con rango temporal
7. **test_exchanger_temperature_consistency** - Consistencia de valores
8. **test_analytics_comparison_endpoint** - Endpoint analytics para comparación
9. **test_realtime_comparison** - Comparación en tiempo real
10. **test_complete_comparison_flow_scenario** - Escenario completo de flujo

---

### HU15 - Alertas Automáticas de Fallos

**Funcionalidad:**  
Recepción de alertas automáticas cuando se detectan fallos en sensores o en el sistema de refrigeración.

**Tipo de Prueba:** E2E (End-to-End)

**Justificación:**  
El flujo involucra detección de fallos, generación de alertas en backend, notificación visual y actualización en la interfaz. Es necesario simular el ciclo completo para asegurar que el usuario final recibe correctamente las alertas.

**Pruebas Implementadas (16):**

1. **test_get_sensor_failure_alerts** - Alertas de fallos de sensores
2. **test_get_refrigeration_system_failure_alerts** - Alertas del sistema de refrigeración
3. **test_get_active_failure_alerts** - Alertas activas de fallos no resueltos
4. **test_get_critical_alerts** - Alertas críticas que requieren atención inmediata
5. **test_get_alerts_by_sensor_id** - Filtrado por sensor específico
6. **test_get_alerts_by_facade_with_failures** - Filtrado por fachada con fallos
7. **test_alert_notification_system_status** - Estado del sistema de notificaciones
8. **test_recent_failure_alerts** - Alertas recientes (últimas 24 horas)
9. **test_alert_severity_levels** - Niveles de severidad (warning/error/critical)
10. **test_alert_acknowledgment** - Sistema de reconocimiento de alertas
11. **test_alert_details_with_failure_info** - Detalles completos con info del sensor
12. **test_alert_count_by_failure_type** - Conteo y estadísticas por tipo
13. **test_alert_trend_analysis** - Análisis de tendencias temporales
14. **test_alert_realtime_endpoint** - Endpoint de consulta en tiempo real
15. **test_alert_notification_preferences** - Configuración de preferencias
16. **test_integration_failure_detection_to_alert** - Flujo E2E completo: detección → notificación

---

### HU17 - Comparación entre Fachadas

**Funcionalidad:**  
Comparación del rendimiento con y sin refrigeración para validar hipótesis de eficiencia.

**Tipo de Prueba:** Integración / Escenarios

**Justificación:**  
Verifica la correcta carga de datos de ambas condiciones (refrigerada y no_refrigerada), su comparación numérica y disponibilidad de endpoints para análisis de rendimiento. Comprueba la consistencia de cálculos entre tipos de fachada.

**Pruebas Implementadas (11):**

1. **test_get_facades_list** - Listado de fachadas disponibles
2. **test_get_facade_types** - Tipos de fachada (refrigerada/no refrigerada)
3. **test_compare_refrigerated_vs_non_refrigerated** - Comparación directa
4. **test_facade_average_temperatures** - Promedios por tipo
5. **test_analytics_performance_comparison** - Endpoint analytics
6. **test_realtime_comparison_both_types** - Comparación en tiempo real
7. **test_sensors_filtered_by_facade_type** - Filtrado de sensores por tipo
8. **test_temperature_difference_calculation** - Cálculo de diferenciales
9. **test_environmental_variables_comparison** - Comparación de variables ambientales
10. **test_complete_performance_analysis_scenario** - Escenario completo de análisis
11. **test_data_consistency_integration** - Consistencia de datos

---

### HU18 - Exportación CSV

**Funcionalidad:**  
Exportación de datos en formato CSV para análisis externo.

**Tipo de Prueba:** Unitarias / Integración

**Justificación:**  
El test unitario asegura la generación correcta del archivo CSV (formato, encabezados, estructura). La prueba de integración verifica la descarga real del archivo y su contenido al interactuar con endpoints de exportación.

**Pruebas Implementadas (14):**

1. **test_export_endpoint_exists** - Existencia del endpoint
2. **test_export_csv_content_type** - Tipo de contenido (text/csv)
3. **test_export_csv_with_facade_filter** - Filtro de tipo de fachada
4. **test_export_csv_with_sensor_filter** - Filtro de sensor específico
5. **test_export_csv_with_date_range** - Rango de fechas
6. **test_csv_structure_validation** - Validación de estructura (unitaria)
7. **test_export_comparative_csv** - Exportación comparativa
8. **test_comparative_csv_with_date_range** - Comparativa con fechas
9. **test_csv_file_disposition_header** - Header de disposición
10. **test_csv_encoding_utf8** - Codificación UTF-8
11. **test_complete_export_scenario** - Escenario completo
12. **test_export_data_consistency_integration** - Consistencia de datos
13. **test_csv_columns_presence** - Presencia de columnas esperadas (unitaria)
14. **test_csv_data_rows_format** - Formato de filas de datos (unitaria)

---

### HU21 - Historial de Alertas

**Funcionalidad:**  
Visualización del historial de alertas generadas por el sistema (listado filtrable por fecha, tipo y severidad).

**Tipo de Prueba:** Integración / Escenarios

**Justificación:**  
El historial depende de la correcta integración entre la API de alertas (errors, anomalies, history) y el sistema de almacenamiento. Valida el filtrado, ordenamiento y consistencia de datos históricos de alertas.

**Pruebas Implementadas (16):**

1. **test_get_alerts_history_endpoint** - Endpoint de historial
2. **test_alerts_history_response_structure** - Estructura de respuesta
3. **test_get_sensor_errors_endpoint** - Endpoint de errores de sensores
4. **test_get_anomalies_endpoint** - Endpoint de anomalías
5. **test_alerts_filter_by_time_range** - Filtrado por rango de tiempo
6. **test_alerts_filter_by_facade_type** - Filtrado por tipo de fachada
7. **test_alerts_limit_parameter** - Parámetro de límite de registros
8. **test_sensor_errors_with_hours_parameter** - Filtrado de errores por horas
9. **test_anomalies_by_facade** - Filtrado de anomalías por fachada
10. **test_sensor_status_endpoint** - Estado de sensores
11. **test_sensor_status_with_time_parameter** - Estado con parámetro temporal
12. **test_complete_alert_monitoring_scenario** - Escenario completo de monitoreo
13. **test_alerts_consistency_integration** - Consistencia de alertas
14. **test_alerts_pagination_consistency** - Consistencia en paginación
15. **test_alert_error_types_structure** - Estructura de tipos de error
16. **test_realtime_vs_historical_alerts_integration** - Integración tiempo real vs histórico

---

## Guía de Ejecución

### Requisitos Previos

```bash
# 1. Clonar el repositorio y cambiar a rama test
git clone https://github.com/Alkran93/Project-BICPV.git
cd Project-BICPV
git checkout test

# 2. Activar entorno virtual
source venv/bin/activate

# 3. Instalar dependencias de pruebas
cd backend
pip install -r tests/requirements-test.txt

# 4. Verificar que la API esté corriendo
# La API DEBE estar activa en http://localhost:8000
# En otra terminal:
docker compose up -d
```

### Comandos de Ejecución

#### Ejecutar Todas las Pruebas (77 pruebas)

```bash
# Opción 1: Script recomendado
./run_tests.sh

# Opción 2: pytest directo (verbose)
pytest tests/ -v

# Opción 3: Modo silencioso
pytest tests/ -q

# Opción 4: Sin traceback (más limpio)
pytest tests/ -v --tb=no
```

**Salida esperada:**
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

#### Ejecutar por Historia de Usuario

```bash
# HU10 - Ciclo de Refrigeración (10 pruebas)
./run_tests.sh hu10
# O: pytest tests/test_hu10_refrigeration_cycle.py -v

# HU13 - Comparación Intercambiadores (10 pruebas)
./run_tests.sh hu13
# O: pytest tests/test_hu13_exchanger_comparison.py -v

# HU15 - Alertas Automáticas (16 pruebas)
./run_tests.sh hu15
# O: pytest tests/test_hu15_automatic_alerts.py -v

# HU17 - Comparación Rendimiento (11 pruebas)
./run_tests.sh hu17
# O: pytest tests/test_hu17_performance_comparison.py -v

# HU18 - Exportación CSV (14 pruebas)
./run_tests.sh hu18
# O: pytest tests/test_hu18_csv_export.py -v

# HU21 - Historial Alertas (16 pruebas)
./run_tests.sh hu21
# O: pytest tests/test_hu21_alerts_history.py -v
```

#### Opciones Avanzadas

```bash
# Ver output completo de la API
pytest tests/ -v -s

# Detener en el primer fallo
pytest tests/ -v -x

# Con cobertura de código
./run_tests.sh coverage
# O: pytest tests/ --cov=app --cov-report=html --cov-report=term

# Ver tiempo de ejecución de cada prueba
pytest tests/ -v --durations=10

# Modo super detallado (debug)
pytest tests/ -vv

# Filtrar por nombre
pytest tests/ -v -k "refrigeration"    # Solo pruebas con "refrigeration"
pytest tests/ -v -k "alert"            # Solo pruebas de alertas
pytest tests/ -v -k "not export"       # Excluir exportación
```

#### Tabla Resumen de Comandos

| HU | Comando | Pruebas |
|----|---------|---------|
| **Todas** | `./run_tests.sh` o `pytest tests/ -v` | 77 |
| **HU10** | `./run_tests.sh hu10` | 10 |
| **HU13** | `./run_tests.sh hu13` | 10 |
| **HU15** | `./run_tests.sh hu15` | 16 |
| **HU17** | `./run_tests.sh hu17` | 11 |
| **HU18** | `./run_tests.sh hu18` | 14 |
| **HU21** | `./run_tests.sh hu21` | 16 |

---

## Métricas y Estadísticas

### Métricas de Calidad

| Métrica | Valor | Objetivo | Estado |
|---------|-------|----------|--------|
| Cobertura de HUs | 6/6 | 100% | Cumplido |
| Total de Pruebas | 77 | >50 | Cumplido |
| Pruebas de Integración | 41 | >30 | Cumplido |
| Tasa de Éxito | 100% | 100% | Cumplido |
| Documentación | Completa | 100% | Cumplido |
| Automatización | Total | 100% | Cumplido |

### Validaciones Implementadas

Cada suite de pruebas valida:

1. **Correctitud de Estructura**
   - Códigos de estado HTTP correctos (200, 404, 422)
   - Estructura JSON esperada
   - Presencia de campos obligatorios

2. **Validación de Datos**
   - Tipos de datos correctos (int, float, string, datetime)
   - Rangos de valores razonables
   - Formato de fechas y timestamps ISO 8601

3. **Funcionalidad de Filtros**
   - Filtrado por tipo de fachada (refrigerada/no_refrigerada)
   - Filtrado por sensor específico
   - Filtrado por rango de fechas
   - Paginación y límites

4. **Integración entre Endpoints**
   - Consistencia de datos entre endpoints relacionados
   - Flujos completos de escenarios E2E
   - Coherencia temporal de datos

5. **Manejo de Errores**
   - Respuestas apropiadas para IDs inválidos
   - Manejo de parámetros incorrectos
   - Respuestas para datos no disponibles

### Líneas de Código

```
Total de líneas de código de pruebas: 1,081
Archivos: 6
Clases de prueba: 6
Funciones de prueba: 77
```

---

## Configuración Técnica

### Stack Tecnológico

- **Python:** 3.12.3
- **pytest:** 8.4.2
- **pytest-asyncio:** 1.2.0 (asyncio_mode=auto)
- **httpx:** 0.27+ (cliente HTTP asíncrono)
- **FastAPI:** Backend API corriendo en http://localhost:8000
- **TimescaleDB:** Base de datos con datos reales

### Estructura de Archivos

```
backend/
├── tests/
│   ├── __init__.py
│   ├── test_hu10_refrigeration_cycle.py       # 10 pruebas
│   ├── test_hu13_exchanger_comparison.py      # 10 pruebas
│   ├── test_hu15_automatic_alerts.py          # 16 pruebas (NUEVA)
│   ├── test_hu17_performance_comparison.py    # 11 pruebas
│   ├── test_hu18_csv_export.py                # 14 pruebas
│   ├── test_hu21_alerts_history.py            # 16 pruebas
│   ├── requirements-test.txt
│   └── README.md
├── pytest.ini                                  # Configuración de pytest
├── run_tests.sh                                # Script de ejecución
├── TESTS_DOCUMENTATION.md                      # Documentación detallada
├── COMANDOS_PRUEBAS.md                         # Guía de comandos
├── EXECUTIVE_SUMMARY.md                        # Resumen ejecutivo
├── REPORTE_FINAL_PRUEBAS.md                    # Reporte final
└── RESULTADO_PRUEBAS.txt                       # Resumen visual ASCII
```

### Configuración pytest.ini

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

### Dependencias (requirements-test.txt)

```txt
pytest>=8.4.2
pytest-asyncio>=1.2.0
httpx>=0.27.0
```

### Metodología de Pruebas

**Tipo:** E2E Integration Tests

**Características:**
- Las pruebas se ejecutan contra la API real en `localhost:8000`
- Se utilizan datos reales de la base de datos TimescaleDB
- Cliente HTTP asíncrono (`httpx.AsyncClient`)
- Pruebas independientes entre sí
- Validación de casos exitosos y de error
- Manejo flexible de respuestas HTTP

**Patrón de Documentación:**
Cada prueba incluye:
- **Funcionalidad:** Descripción clara de lo que se prueba
- **Tipo de Prueba:** Clasificación (Integración/E2E/Unitaria/Escenarios)
- **Justificación:** Razón de por qué se eligió ese tipo de prueba

---

## Evidencias de Ejecución

### Captura 1: Ejecución Completa

![Captura de pantalla 2025-10-22 223141](https://github.com/user-attachments/assets/07f47df4-f99a-41fc-8729-02d328955d2c)

**Descripción:** Ejecución completa de las 77 pruebas mostrando el progreso por cada archivo de test y el tiempo total de ejecución (5:52 minutos).

---

### Captura 2: Detalle de Resultados

![Captura de pantalla 2025-10-22 223151](https://github.com/user-attachments/assets/bc8ebeea-7e2b-4390-8380-308d56cfe87c)

**Descripción:** Vista detallada de los resultados finales confirmando 77/77 pruebas exitosas (100% de éxito).

---

## Debugging y Solución de Problemas

### Si una prueba falla:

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

### Verificación del Entorno

```bash
# Ver versión de pytest
pytest --version

# Listar todas las pruebas sin ejecutar
pytest tests/ --collect-only

# Ver configuración actual
cat pytest.ini

# Ver archivos de pruebas
ls -lh tests/test_*.py
```

---

## Recursos Adicionales

### Documentación en el Repositorio (rama `test`)

- **`TESTS_DOCUMENTATION.md`** - Documentación detallada de todas las pruebas
- **`COMANDOS_PRUEBAS.md`** - Guía completa de comandos de ejecución
- **`EXECUTIVE_SUMMARY.md`** - Resumen ejecutivo con métricas
- **`REPORTE_FINAL_PRUEBAS.md`** - Reporte final completo
- **`RESULTADO_PRUEBAS.txt`** - Resumen visual con ASCII art
- **`tests/README.md`** - Guía de uso del directorio de pruebas

### Endpoints de la API Probados

**Temperaturas:**
- `/temperatures/refrigerant-cycle/{id}`
- `/temperatures/exchanger/{id}`
- `/temperatures/sensors/{id}`

**Fachadas:**
- `/facades/`
- `/facades/{id}`
- `/facades/compare`
- `/facades/{id}/average`

**Alertas:**
- `/alerts/history`
- `/alerts/active`
- `/alerts/sensor-failures`
- `/alerts/refrigeration-failures`
- `/alerts/statistics`
- `/alerts/realtime`
- `/alerts/{id}/acknowledge`

**Exportación:**
- `/exports/csv/facade/{id}`
- `/exports/csv/comparative`

**Analytics:**
- `/analytics/performance`
- `/analytics/comparison`

---

## Conclusiones

### Logros Principales

1. **Cobertura Completa:** Las 6 Historias de Usuario tienen pruebas automatizadas exhaustivas
2. **Alta Calidad:** 100% de tasa de éxito (77/77 pruebas)
3. **Enfoque en Integración:** 67% de pruebas de integración validando interacción entre componentes
4. **Automatización Total:** Todas las pruebas ejecutables sin intervención manual
5. **Documentación Profesional:** Cada prueba documentada con funcionalidad, tipo y justificación
6. **Facilidad de Uso:** Scripts y comandos simplificados para desarrolladores

### Validación del Sistema

- **Backend API:** Responde correctamente a todas las solicitudes
- **Integración:** Comunicación entre API, base de datos y servicios sin problemas
- **Manejo de Errores:** La API gestiona correctamente casos inválidos
- **Robustez:** Sistema estable bajo diferentes escenarios de prueba

### Próximos Pasos

1. Integrar pruebas en pipeline CI/CD
2. Agregar pruebas de rendimiento (performance testing)
3. Implementar pruebas de carga (load testing)
4. Configurar reportes automáticos de cobertura
5. Extender pruebas a nuevas HUs según se desarrollen

---

## Soporte

Para preguntas sobre las pruebas:
- Revisa el código en la rama `test` del repositorio
- Consulta la documentación técnica en `/backend/TESTS_DOCUMENTATION.md`
- Revisa la configuración en `/backend/pytest.ini`
- Reporta issues en GitHub

---

**Proyecto BICPV - Sistema de Monitoreo de Fachadas Fotovoltaicas**  
**Sprint 2 - Octubre 2025**  
**Repositorio:** [Alkran93/Project-BICPV](https://github.com/Alkran93/Project-BICPV)
