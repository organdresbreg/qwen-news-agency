# Plan Maestro: Validación y Gestión de Fuentes (Pre-Ingesta)

## 1. Visión y Prioridades
El proyecto opera actualmente a escala personal, por lo que la prioridad absoluta es la **Experiencia de Usuario (UX), la transparencia y la organización**. El operador debe saber en todo momento qué está ocurriendo, por qué falla una fuente y tener herramientas para gestionarlas de forma simple. 

Las soluciones arquitectónicas y de infraestructura complejas se documentan aquí para mantener un estándar profesional y tener un norte claro, pero se implementarán progresivamente solo cuando la escala del proyecto lo demande.

---

## 2. Experiencia de Usuario y Organización (Prioridad Actual)
La interfaz debe ser el centro de control absoluto de la ingesta.

### A. Feedback del Pipeline en Tiempo Real
- **Estados Dinámicos sin Recarga**: Indicadores visuales en vivo ("Escaneando...", "Encontrados 5", "Ignorados 10 duplicados").
- **Exposición de Errores Específicos**: Mostrar el motivo exacto de la falla (ej. "Timeout DNS", "XML Malformado") en la tarjeta de la fuente para permitir correcciones manuales rápidas.

### B. Onboarding Interactivo (Validación en Caliente)
- **Prueba Inmediata**: Verificación de conectividad y extracción de los últimos 3 titulares antes de guardar la fuente.
- **Detección Automática de Frecuencia**: Propuesta de intervalo de consulta basada en el ritmo de publicación detectado.

### C. Organización y Transparencia
- **Grupos y Etiquetas desde el Origen**: Capacidad de asignar "Temas" o "Categorías" al momento de crear la fuente, evitando limpiar datos post-ingesta.
- **Historial de Actividad**: Una línea de tiempo por fuente mostrando: *"Último éxito: hace 10m | Items nuevos: 4 | Próximo scan: en 50m"*.

---

## 3. Arquitectura y Lógica de Ingesta (Nivel Profesional)
Estas lógicas aseguran que el backend no desperdicie recursos y sea un "buen ciudadano" en internet.

### A. Gestión Inteligente de Errores y Cumplimiento
- **Backoff Exponencial Escalonado**: Frente a fallos continuos, espaciar los reintentos (5 min, 15 min, 1h) en lugar de un bloqueo fijo, para no saturar servidores.
- **Cumplimiento Legal (Robots.txt)**: Respetar directivas de rastreo, `Crawl-delay` y proveer un `User-Agent` transparente para evitar bloqueos legales o de IP.
- **Fallback para Feeds Rotos**: Intentar lectura de sitemaps o meta-tags HTML si el parser primario de RSS falla.

### B. Deduplicación y Optimización de Tokens (Pre-IA)
- **Hashing de Contenido Normalizado**: Usar un hash determinista (SHA-256 del título y resumen) para descartar republicaciones exactas independientemente de su URL.
- **Actualización de Metadatos**: Si el hash cambia bajo la misma URL, sobreescribir y marcar como `UPDATED`.
- **Filtrado de Ruido (Lista Negra)**: Descarte local usando regex sobre el texto para frenar spam antes de gastar procesamiento de IA.

---

## 4. Hoja de Ruta de Implementación

El plan de ejecución está estructurado desde lo fundamental y necesario hoy, hasta lo avanzado para el mañana.

### Fase 1: Fundamentos Core (Completado)
- [x] Perfil de Fuente extendido en Base de Datos (Métricas de salud, `tier`, `trust_score`).
- [x] Implementación básica de Circuit Breaker para evitar bucles de error.

### Fase 2: UX y Transparencia (Actual / Prioridad Alta)
- [x] Onboarding Interactivo: Modal con validación en caliente y sugerencia de frecuencia (Endpoint `/test`).
- [x] Píldoras de estado dinámicas basadas en `health_status`.
- [ ] Organización: Implementar campos de "Temática" o "Categoría" en el modelo y formulario de fuentes.
- [ ] Transparencia: Mostrar el historial de escaneo, error exacto y próximo escaneo en la UI de cada fuente.

### Fase 3: Optimización de Recursos (Prioridad Media)
- [ ] Implementar Hashing de contenido (`content_hash`) para evitar enviar noticias repetidas al LLM.
- [ ] Agregar validación simple de `robots.txt` y configurar encabezados éticos (`User-Agent`).
- [ ] Cargar lista negra local sencilla para filtrar artículos irrelevantes por palabra clave.

### Fase 4: Resiliencia Avanzada (Prioridad Baja)
- [ ] Desarrollo de fallbacks para extraer texto de sitios sin RSS usando BeautifulSoup/Trafilatura.
- [ ] Gestión local de imágenes: Descargar y guardar en local las imágenes de portada para evitar *hotlinking* e imágenes rotas en el frontend.
- [ ] Ciclo de vida: Script automático que elimine o archive noticias de más de X días para no saturar PostgreSQL.

### Fase 5: Escala Corporativa y Datos (Visión a Futuro)
- **Orquestación**: Colas de tareas (Redis/Celery) y priorización de "Fuentes VIP" para manejar picos masivos.
- **Evasión de Bloqueos**: Integración con proxies rotativos o headless browsers para evadir Cloudflare/CAPTCHAs.
- **Búsqueda y Observabilidad**: Elasticsearch para búsquedas full-text de millones de registros y Prometheus/Grafana para métricas de rendimiento.
