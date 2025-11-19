### 1. Análisis de Riesgos

A continuación, se presentan los principales riesgos que pueden influir en el desarrollo, la implementación y la operación del Sistema de Monitoreo para Fachadas Fotovoltaicas Inteligentes (BICPV). Cada uno se analiza considerando su probabilidad de ocurrencia y el impacto que podría generar en el proyecto.

#### 1.1 Riesgos Técnicos

| Riesgo | Probabilidad | Impacto | Descripción |
|--------|--------------|---------|-------------|
| Fallos en la integración hardware-software | Media | Alto | Incompatibilidades entre los sensores IoT (Raspberry Pi, DS18B20, INA219) y la plataforma de software (FastAPI, React), generando pérdida de datos o mediciones incorrectas. |
| Baja precisión o calibración de sensores | Media | Alto | Los sensores pueden desviarse o no cumplir con el margen de error requerido (<2%), comprometiendo la validez científica de los datos y la propuesta de valor central del sistema. |
| Problemas de escalabilidad de la infraestructura cloud | Baja | Medio | La arquitectura de microservicios o la base de datos PostgreSQL/TimescaleDB podrían no escalar ante un crecimiento rápido, afectando el rendimiento y aumentando la latencia. |

#### 1.2 Riesgos Operacionales

| Riesgo | Probabilidad | Impacto | Descripción |
|--------|--------------|---------|-------------|
| Retrasos en el cronograma de desarrollo | Alta | Medio | La disponibilidad del equipo y la complejidad técnica pueden retrasar el MVP y afectar la planificación financiera. |
| Falta de adopción por parte del usuario final | Media | Alto | Los investigadores o técnicos podrían percibir la plataforma como compleja o poco intuitiva, reduciendo su uso y afectando la retención. |
| Dependencia de recursos institucionales (Grupo GRID) | Media | Medio | Cambios en prioridades, disponibilidad de laboratorio o apoyo financiero del Grupo GRID pueden impactar la continuidad y el avance del desarrollo. |

#### 1.3 Riesgos Financieros

| Riesgo | Probabilidad | Impacto | Descripción |
|--------|--------------|---------|-------------|
| Costos operativos superiores a lo proyectado | Media | Alto | Los costos fijos mensuales de infraestructura cloud ($6.3M) o los costos variables de producción de kits ($5.7M) podrían aumentar, reduciendo el margen y retrasando el punto de equilibrio. |
| Dificultad para captar los primeros clientes | Media | Alto | El proceso de venta en el sector académico e institucional puede ser más lento de lo esperado, afectando ingresos iniciales y prolongando el flujo de caja negativo. |
| Insuficiencia de financiamiento pre-operacional | Baja | Alto | No asegurar la totalidad de los $24.1M previstos limitaría la capacidad de ejecutar el proyecto según lo planeado. |

#### 1.4 Riesgos Externos

| Riesgo | Probabilidad | Impacto | Descripción |
|--------|--------------|---------|-------------|
| Evolución de la competencia | Baja | Medio | La entrada de soluciones similares o más económicas en el mercado local podría disminuir la ventaja competitiva del sistema. |
| Cambios en políticas de apoyo a energías renovables | Baja | Baja | Aunque es un riesgo el apoyo gubernamental a la transición energética parece estable, por lo que el impacto sería limitado. |

***

### 2. Estrategias de Contingencia

Para cada riesgo identificado, se definen las siguientes estrategias de mitigación y contingencia:

#### 2.1 Riesgos Técnicos

• **Para fallos de integración HW/SW:** Implementar un protocolo riguroso de pruebas de integración continua (CI/CD) y mantener una estrecha colaboración entre los desarrolladores de software y los ingenieros responsables del hardware. Se designará un "responsable de Integración".

• **Para baja precisión de sensores:** Establecer un programa de calibración periódica con laboratorios certificados y implementar algoritmos de software que detecten y corrijan (o alerten sobre) desviaciones en las lecturas de los sensores.

• **Para problemas de escalabilidad:** Realizar pruebas de carga regulares y diseñar la arquitectura con principios de escalabilidad horizontal desde el inicio. Utilizar servicios cloud auto escalables (como AWS Aurora o RDS) donde sea posible.

#### 2.2 Riesgos Operacionales

• **Para retrasos en el cronograma:** Mantener un buffer de tiempo en la planificación, utilizar metodologías ágiles (Scrum) para priorizar funcionalidades esenciales y realizar seguimientos semanales rigurosos del progreso.

• **Para falta de adopción de usuarios:** Realizar las pruebas de usabilidad planificadas durante el Sprint 3 e iterar el diseño de la interfaz (UI/UX) basándose en el feedback. Ofrecer capacitaciones y documentación clara y accesible.

• **Para dependencia del Grupo GRID:** Formalizar los acuerdos de colaboración por escrito. Diversificar progresivamente las fuentes de apoyo, buscando alianzas con otros grupos de investigación o entidades externas para reducir la dependencia de un solo aliado.

#### 2.3 Riesgos Financieros

• **Para costos operativos superiores:** Negociar precios con proveedores de cloud con compromisos de uso a largo plazo. Monitorear mensualmente las métricas de costo por cliente y ajustar la estrategia de precios si es necesario. Mantener un fondo de contingencia.

• **Para dificultad para captar clientes:** Iniciar las actividades comerciales y de marketing antes del lanzamiento formal (ej. mediante "landing pages" y lista de espera). Ofrecer precios introductorios o planes piloto a los primeros clientes para reducir la barrera de entrada.

• **Para insuficiencia de financiamiento:** Priorizar el desarrollo en función del financiamiento asegurado. Buscar activamente fuentes alternativas como convocatorias del Fondo Emprender (SENA), Ruta N, o capital ángel, presentando el avance del MVP como ventaja.

#### 2.4 Riesgos Externos

• **Para evolución de la competencia:** Mantener una vigilancia tecnológica activa. Reforzar continuamente la propuesta de valor única del sistema: la integración de variables térmicas y el análisis comparativo A/B, orientado específicamente al nicho de investigación y construcción sostenible.

• **Para cambios en políticas:** Mantener diversificación en los sectores objetivo (académico y empresarial) para no depender exclusivamente de incentivos gubernamentales.