8. Riesgos y contingencias

Análisis de Riesgos
A continuación, se presentan los principales riesgos que pueden influir en el desarrollo, la implementación y la operación del Sistema de Monitoreo para Fachadas Fotovoltaicas Inteligentes (BICPV). Cada uno se analiza considerando su probabilidad de ocurrencia y el impacto que podría generar en el proyecto.

| Categoría     | Riesgo                                          | Probabilidad | Impacto | Descripción |
|---------------|--------------------------------------------------|--------------|---------|-------------|
| Técnicos      | Fallos en la integración hardware-software       | Media        | Alto    | Incompatibilidades entre los sensores IoT (Raspberry Pi, DS18B20, INA219) y la plataforma de software (FastAPI, React), generando pérdida de datos o mediciones incorrectas. |
| Técnicos      | Baja precisión o calibración de sensores         | Media        | Alto    | Los sensores pueden desviarse o no cumplir con el margen de error requerido (<2%), comprometiendo la validez científica de los datos y la propuesta de valor central del sistema. |
| Técnicos      | Problemas de escalabilidad de la infraestructura cloud | Baja | Medio | La arquitectura de microservicios o la base de datos PostgreSQL/TimescaleDB podrían no escalar ante un crecimiento rápido, afectando el rendimiento y aumentando la latencia. |
| Operacionales | Retrasos en el cronograma de desarrollo          | Alta         | Medio   | La disponibilidad del equipo y la complejidad técnica pueden retrasar el MVP y afectar la planificación financiera. |
| Operacionales | Falta de adopción por parte del usuario final    | Media        | Alto    | Los investigadores o técnicos podrían percibir la plataforma como compleja o poco intuitiva, reduciendo su uso y afectando la retención. |
| Operacionales | Dependencia de recursos institucionales (Grupo GRID) | Media | Medio | Cambios en prioridades, disponibilidad de laboratorio o apoyo financiero del Grupo GRID pueden impactar la continuidad y el avance del desarrollo. |
| Financieros   | Costos operativos superiores a lo proyectado     | Media        | Alto    | Los costos fijos mensuales de infraestructura cloud ($6.3M) o los costos variables de producción de kits ($5.7M) podrían aumentar, reduciendo el margen y retrasando el punto de equilibrio. |
| Financieros   | Dificultad para captar los primeros clientes      | Media        | Alto    | El proceso de venta en el sector académico e institucional puede ser más lento de lo esperado, afectando ingresos iniciales y prolongando el flujo de caja negativo. |
| Financieros   | Insuficiencia de financiamiento pre-operacional   | Baja         | Alto    | No asegurar la totalidad de los $24.1M previstos limitaría la capacidad de ejecutar el proyecto según lo planeado. |
| Externos      | Evolución de la competencia                        | Baja         | Medio   | La entrada de soluciones similares o más económicas en el mercado local podría disminuir la ventaja competitiva del sistema. |
| Externos      | Cambios en políticas de apoyo a energías renovables | Baja | Baja | El apoyo gubernamental a la transición energética parece estable, por lo que el impacto sería limitado. |
