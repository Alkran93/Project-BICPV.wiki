8. Riesgos y contingencias

Análisis de Riesgos
A continuación, se presentan los principales riesgos que pueden influir en el desarrollo, la implementación y la operación del Sistema de Monitoreo para Fachadas Fotovoltaicas Inteligentes (BICPV). Cada uno se analiza considerando su probabilidad de ocurrencia y el impacto que podría generar en el proyecto.

<html>
<body>
<!--StartFragment--><html><head></head><body>
Categoría | Riesgo | Probabilidad | Impacto | Descripción
-- | -- | -- | -- | --
Técnicos | Fallos en la integración hardware-software | Media | Alto | Incompatibilidades entre los sensores IoT (Raspberry Pi, DS18B20, INA219) y la plataforma de software (FastAPI, React), leading a pérdida de datos o mediciones incorrectas.
Técnicos | Baja precisión o calibración de sensores | Media | Alto | Los sensores pueden desviarse o no cumplir con el margen de error requerido (<2%), comprometiendo la validez científica de los datos y la propuesta de valor central del sistema.
Técnicos | Problemas de escalabilidad de la infraestructura cloud | Baja | Medio | La arquitectura de microservicios o la base de datos PostgreSQL/TimescaleDB podrían no escalar como se espera ante un crecimiento rápido de clientes o volumen de datos, afectando el rendimiento (latencia >100ms).
Operacionales | Retrasos en el cronograma de desarrollo | Alta | Medio | La dependencia de los tiempos del equipo (estudiantes) y la complejidad técnica podrían retrasar la entrega del MVP y el inicio de la fase operacional, impactando la proyección financiera.
Operacionales | Falta de adopción por parte del usuario final | Media | Alto | Los investigadores o técnicos podrían encontrar la plataforma compleja o no intuitiva, reduciendo su uso y la perceived value, afectando la retención de clientes.
Operacionales | Dependencia de recursos institucionales (Grupo GRID) | Media | Medio | Cambios en las prioridades, disponibilidad de laboratorio o apoyo financiero del Grupo GRID podrían afectar la capacidad de desarrollo y operación.
Financieros | Costos operativos superiores a lo proyectado | Media | Alto | Los costos fijos mensuales de infraestructura cloud ($6.3M) podrían aumentar, o los costos variables de producción de kits ($5.7M) ser mayores, reduciendo el margen y retrasando el punto de equilibrio.
Financieros | Dificultad para captar los primeros clientes | Media | Alto | El proceso de venta en el sector académico e institucional puede ser más lento de lo esperado, resultando en menores ingresos iniciales y un flujo de caja negativo prolongado.
Financieros | Insuficiencia de financiamiento pre-operacional | Baja | Alto | No lograr asegurar la totalidad de los $24.1M de financiamiento institucional/externo previstos, limitando la capacidad de ejecutar el proyecto según lo planeado.
Externos | Evolución de la competencia | Baja | Medio | La entrada de soluciones comerciales similares o más económicas al mercado local podría erosionar la propuesta de valor diferenciada del sistema BICPV.
Externos | Cambios en políticas de apoyo a energías renovables | Baja | Baja | Aunque es un riesgo, el apoyo a la transición energética en Colombia parece estable y hasta creciente, por lo que el impacto sería limitado.

</body></html><!--EndFragment-->
</body>
</html>