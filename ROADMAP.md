# ROADMAP - Hito #1: Newsletter Automatizada (Usuario Único)

## Visión General

**Objetivo:** Generar y distribuir automáticamente una newsletter curada a partir de feeds RSS y newsletters existentes, donde el único usuario inicial es el fundador.

**Producto:** La newsletter misma (no la aplicación).

**Timeline Estimado:** 7-10 días de desarrollo.

---

## Estado Actual del Sistema

### ✅ Lo que YA tienes implementado:

1. **Ingesta de RSS funcional**
   - `src/ingestion/rss_ingestor.py`: Lectura y parsing de feeds RSS
   - Soporte para múltiples fuentes configurables
   - Extracción de título, contenido, fecha y metadata

2. **Pipeline de procesamiento con LangGraph**
   - Grafo de agentes definido en `src/agents/graph.py`
   - Nodos de resumen, análisis y enriquecimiento
   - Memoria a largo plazo con pgvector

3. **Arquitectura BYOK (Bring Your Own Key)**
   - Soporte multi-proveedor (OpenAI, Groq, Google)
   - Fallback automático entre proveedores
   - El usuario provee sus propias API keys

4. **Observabilidad completa**
   - Logging estructurado
   - Trazas de ejecución del agente
   - Métricas de rendimiento

5. **Infraestructura lista**
   - Docker Compose para servicios (PostgreSQL, pgvector)
   - Variables de ambiente configurables
   - Estructura de proyecto profesional

### ❌ Lo que FALTA implementar:

1. Ingesta de newsletters por email (IMAP)
2. Agente editor especializado en formato newsletter
3. Generación de output en HTML/texto para email
4. Sistema de distribución por email (Resend/SendGrid)
5. Trigger/scheduler para ejecución automática
6. Template de newsletter con branding

---

## Fases de Implementación

### Fase 1: Ingesta de Newsletters por Email (Días 1-2)

#### Objetivo
Leer automáticamente newsletters recibidas por email y convertirlas a texto procesable.

#### Tareas

**1.1 Configurar cuenta de email dedicada**
- [ ] Crear cuenta de email exclusiva para recibir newsletters (ej: `feeds@tudominio.com`)
- [ ] Habilitar acceso IMAP
- [ ] Configurar filtros/rules para organizar newsletters entrantes
- [ ] Documentar credenciales en `.env` (nunca commitear)

**1.2 Implementar servicio IMAP**
- [ ] Crear `src/ingestion/email_ingestor.py`
- [ ] Implementar conexión IMAP segura (SSL/TLS)
- [ ] Leer emails de una carpeta específica (ej: "Newsletters")
- [ ] Marcar emails como leídos después de procesar
- [ ] Manejar reconexión automática ante fallos de red

**1.3 Parser de contenido de emails**
- [ ] Extraer cuerpo del email (HTML y texto plano)
- [ ] Limpiar HTML (remover headers, footers, publicidad)
- [ ] Convertir HTML a texto plano limpio
- [ ] Extraer metadata: remitente, asunto, fecha, enlaces originales
- [ ] Detectar y manejar attachments si los hubiera

**1.4 Normalización de datos**
- [ ] Crear schema unificado `Article` que funcione para RSS y emails
- [ ] Implementar deduplicación básica (por URL o hash de contenido)
- [ ] Guardar artículos procesados en PostgreSQL
- [ ] Loggear errores de parsing para debugging

**1.5 Testing manual**
- [ ] Suscribirse 3-5 newsletters de prueba a la cuenta dedicada
- [ ] Ejecutar ingestor manualmente y verificar extracción correcta
- [ ] Ajustar reglas de limpieza según resultados

#### Archivos a crear/modificar:
- `src/ingestion/email_ingestor.py` (nuevo)
- `src/models/article.py` (modificar para unificar schemas)
- `src/config/settings.py` (agregar settings de IMAP)
- `.env.example` (agregar variables IMAP)

#### Criterios de Aceptación:
- [ ] El sistema lee automáticamente emails de una carpeta IMAP
- [ ] Extrae contenido limpio de al menos 5 newsletters diferentes
- [ ] Guarda los artículos en la base de datos sin duplicados
- [ ] Maneja gracefully emails mal formateados

---

### Fase 2: Agente Editor de Newsletter (Días 3-5)

#### Objetivo
Transformar el grafo de LangGraph actual para que produzca una newsletter curada en lugar de solo resúmenes genéricos.

#### Tareas

**2.1 Definir estructura de newsletter**
- [ ] Diseñar secciones típicas (ej: "Top 5", "Deep Dive", "Quick Links")
- [ ] Determinar tono y estilo editorial (formal, casual, técnico)
- [ ] Definir longitud objetivo (ej: 500-800 palabras)
- [ ] Crear ejemplos de newsletters de referencia para few-shot prompting

**2.2 Modificar el grafo de LangGraph**
- [ ] Revisar `src/agents/graph.py` actual
- [ ] Agregar nodo de **filtrado y scoring**: evaluar relevancia de cada artículo (1-5)
- [ ] Agregar nodo de **agrupamiento**: clustering de noticias similares
- [ ] Agregar nodo de **curaduría**: seleccionar top N artículos por categoría
- [ ] Agregar nodo de **redacción**: escribir introducción, transiciones y conclusión
- [ ] Agregar nodo de **formato**: generar estructura final con títulos y secciones

**2.3 Prompts especializados**
- [ ] Crear system prompt para rol de "editor de newsletter"
- [ ] Implementar few-shot examples con newsletters reales
- [ ] Configurar parámetros de generación (temperature, max_tokens)
- [ ] Agregar instrucciones de estilo específicas del dominio

**2.4 Contexto y memoria**
- [ ] Verificar que pgvector esté almacenando artículos históricos
- [ ] Implementar retrieval de newsletters anteriores para consistencia de estilo
- [ ] Agregar contexto de tendencias (temas recurrentes esta semana)
- [ ] Evitar repetir noticias ya cubiertas en ediciones anteriores

**2.5 Output estructurado**
- [ ] Definir Pydantic model para salida del agente
- [ ] Campos: título, secciones (lista), artículo por sección, metadata
- [ ] Validar que el output sea consistente y parseable
- [ ] Implementar fallback si el LLM produce output inválido

**2.6 Testing iterativo**
- [ ] Ejecutar pipeline completo con datos de prueba
- [ ] Revisar outputs manualmente y ajustar prompts
- [ ] Iterar hasta lograr calidad editorial aceptable
- [ ] Documentar qué funciona y qué no en prompts

#### Archivos a crear/modificar:
- `src/agents/nodes.py` (agregar nodos de filtrado, agrupamiento, redacción)
- `src/agents/prompts.py` (nuevo archivo con prompts especializados)
- `src/agents/graph.py` (modificar para nuevo flujo)
- `src/models/newsletter.py` (nuevo schema de salida)

#### Criterios de Aceptación:
- [ ] El agente produce una newsletter estructurada con 3-5 secciones
- [ ] El contenido es coherente, bien redactado y con tono consistente
- [ ] No repite noticias de ediciones anteriores
- [ ] El output es válido según el schema definido
- [ ] Tiempo de procesamiento < 2 minutos para 20 artículos de entrada

---

### Fase 3: Generación de HTML y Template (Día 6)

#### Objetivo
Convertir la salida estructurada del agente en un email HTML atractivo y responsivo.

#### Tareas

**3.1 Diseñar template de newsletter**
- [ ] Investigar mejores prácticas de email HTML (tablas, inline CSS)
- [ ] Crear estructura base con header, cuerpo y footer
- [ ] Incluir espacio para logo/branding
- [ ] Asegurar compatibilidad con clientes de email principales (Gmail, Outlook, Apple Mail)
- [ ] Diseñar versión mobile-first

**3.2 Implementar renderizador**
- [ ] Crear `src/output/html_renderer.py`
- [ ] Recibir output estructurado del agente
- [ ] Inyectar contenido en template usando Jinja2 o similar
- [ ] Generar versión alternativa en texto plano
- [ ] Validar HTML resultante (w3c validator)

**3.3 Personalización y branding**
- [ ] Agregar variables de configuración: nombre de newsletter, colores, logo URL
- [ ] Implementar firma del editor
- [ ] Agregar enlaces de unsubscribe (requerido legalmente)
- [ ] Incluir link para ver en navegador

**3.4 Testing de rendering**
- [ ] Usar herramientas como Litmus o Email on Acid (o testing manual)
- [ ] Verificar rendering en Gmail, Outlook, Apple Mail
- [ ] Testear en mobile y desktop
- [ ] Verificar que links funcionen correctamente

#### Archivos a crear/modificar:
- `src/templates/newsletter.html.jinja` (nuevo template)
- `src/templates/newsletter.txt.jinja` (versión texto plano)
- `src/output/html_renderer.py` (nuevo)
- `src/config/settings.py` (agregar settings de branding)

#### Criterios de Aceptación:
- [ ] HTML generado pasa validación básica
- [ ] Se ve bien en Gmail y al menos otro cliente de email
- [ ] Versión móvil es legible sin zoom
- [ ] Todos los enlaces funcionan
- [ ] Incluye texto alternativo para accesibilidad

---

### Fase 4: Distribución por Email (Día 7)

#### Objetivo
Enviar automáticamente la newsletter generada a una lista de destinatarios.

#### Tareas

**4.1 Elegir proveedor de email transactional**
- [ ] Investigar opciones: Resend, SendGrid, Mailgun, Amazon SES
- [ ] **Recomendación:** Resend (más simple, buen free tier, developer-friendly)
- [ ] Crear cuenta y verificar dominio
- [ ] Obtener API key

**4.2 Implementar servicio de envío**
- [ ] Crear `src/output/email_sender.py`
- [ ] Integrar con API del proveedor elegido
- [ ] Enviar email con HTML y texto plano (multipart)
- [ ] Manejar retries y errores de envío
- [ ] Loggear envíos exitosos y fallidos

**4.3 Gestión de destinatarios**
- [ ] Crear tabla simple `subscribers` en PostgreSQL
- [ ] Campos: email, nombre, fecha_suscripción, activo (boolean)
- [ ] Implementar función para obtener lista de activos
- [ ] Agregar script SQL inicial para crear tabla

**4.4 Tracking básico**
- [ ] Registrar fecha y estado de cada envío
- [ ] Opcional: implementar pixel de tracking para opens (si el proveedor lo soporta)
- [ ] Opcional: tracking de clicks en enlaces
- [ ] Guardar logs en tabla `newsletter_logs`

**4.5 Testing de envío**
- [ ] Enviar newsletter de prueba a tu propio email
- [ ] Verificar que llegue a inbox (no spam)
- [ ] Confirmar que HTML se renderice correctamente
- [ ] Probar con 2-3 emails adicionales

#### Archivos a crear/modificar:
- `src/output/email_sender.py` (nuevo)
- `src/database/models.py` (agregar modelo Subscriber)
- `migrations/003_add_subscribers.sql` (nueva migración)
- `src/config/settings.py` (agregar settings del proveedor de email)

#### Criterios de Aceptación:
- [ ] El sistema envía emails automáticamente vía API
- [ ] Los emails llegan a inbox (no spam)
- [ ] Se puede configurar lista de destinatarios
- [ ] Hay logging de todos los envíos
- [ ] Manejo graceful de errores de envío

---

### Fase 5: Automatización y Scheduling (Días 8-9)

#### Objetivo
Ejecutar todo el pipeline automáticamente en un horario definido.

#### Tareas

**5.1 Elegir estrategia de scheduling**
- **Opción A: Cron job simple** (recomendado para empezar)
  - Script CLI que ejecuta todo el pipeline
  - Cron job en el servidor que lo llama diariamente/semanalmente
  
- **Opción B: APScheduler dentro de la app**
  - Scheduler integrado en la aplicación FastAPI
  - Más complejo pero más flexible
  
- **Opción C: GitHub Actions / CI job**
  - Workflow que se ejecuta periódicamente
  - Bueno para empezar sin infra adicional

**5.2 Implementar CLI entry point**
- [ ] Crear `src/cli/generate_newsletter.py`
- [ ] Comando que ejecuta todo el pipeline end-to-end:
  1. Ingesta RSS + emails
  2. Procesa con agente
  3. Genera HTML
  4. Envía por email
- [ ] Agregar flags opcionales: `--dry-run`, `--debug`, `--force`
- [ ] Retornar códigos de salida apropiados

**5.3 Configurar scheduler**
- [ ] Si usas cron: documentar cómo configurar crontab
- [ ] Si usas APScheduler: integrar en `main.py`
- [ ] Si usas GitHub Actions: crear workflow YAML
- [ ] Configurar frecuencia (ej: todos los viernes a las 8 AM)

**5.4 Manejo de errores y alertas**
- [ ] Capturar excepciones en cada etapa del pipeline
- [ ] Loggear errores detalladamente
- [ ] Opcional: enviar email de alerta si falla la generación
- [ ] Implementar mecanismo de retry para fallos transitorios

**5.5 Monitoreo básico**
- [ ] Crear endpoint `/health` que verifique servicios críticos
- [ ] Endpoint `/last-run` que muestre cuándo se ejecutó por última vez
- [ ] Dashboard simple o logs accesibles para debugging

#### Archivos a crear/modificar:
- `src/cli/generate_newsletter.py` (nuevo)
- `src/main.py` (agendar jobs si usas APScheduler)
- `.github/workflows/newsletter.yml` (si usas GitHub Actions)
- `docs/deployment.md` (documentar configuración de cron)

#### Criterios de Aceptación:
- [ ] El pipeline se ejecuta automáticamente sin intervención manual
- [ ] Se puede ejecutar manualmente vía CLI para testing
- [ ] Hay logging claro de cada ejecución
- [ ] Los errores no rompen ejecuciones futuras
- [ ] Se puede cambiar la frecuencia fácilmente

---

### Fase 6: Lanzamiento de Primera Edición (Día 10)

#### Objetivo
Publicar la primera edición real de la newsletter y validar el flujo completo.

#### Tareas

**6.1 Preparación pre-lanzamiento**
- [ ] Suscribirse a 10-15 fuentes de calidad (RSS + newsletters)
- [ ] Configurar todas las variables de ambiente en producción
- [ ] Verificar que todos los servicios estén corriendo
- [ ] Hacer dry-run completo del pipeline

**6.2 Ejecución de prueba final**
- [ ] Ejecutar pipeline en modo dry-run
- [ ] Revisar output generado manualmente
- [ ] Ajustar prompts o configuración si es necesario
- [ ] Confirmar que el tono y calidad son aceptables

**6.3 Primera edición real**
- [ ] Ejecutar pipeline en producción
- [ ] Verificar que el email se envíe correctamente
- [ ] Revisar email recibido en múltiples clientes
- [ ] Confirmar que no haya errores en logs

**6.4 Feedback y ajustes**
- [ ] Leer la newsletter como si fueras un suscriptor
- [ ] Identificar áreas de mejora (contenido, formato, timing)
- [ ] Documentar learnings para próximas ediciones
- [ ] Ajustar configuración según sea necesario

**6.5 Documentación**
- [ ] Documentar proceso operativo estándar
- [ ] Crear checklist pre-edición
- [ ] Documentar troubleshooting común
- [ ] Actualizar README con estado del proyecto

#### Criterios de Aceptación:
- [ ] Primera newsletter enviada exitosamente
- [ ] Contenido es de calidad suficiente para publicar
- [ ] No hubo errores críticos en el proceso
- [ ] Tienes un plan para mejorar la próxima edición

---

## Stack Técnico Detallado

### Servicios Externos Requeridos

| Servicio | Propósito | Costo Estimado | Prioridad |
|----------|-----------|----------------|-----------|
| **Proveedor LLM** (OpenAI/Groq/Google) | Generación de contenido | $0.50-2/mes (uso bajo) | 🔴 Crítico |
| **Resend** | Envío de emails transactionales | Gratis (3000 emails/mes) | 🔴 Crítico |
| **Cuenta IMAP** | Recepción de newsletters | Gratis (tu propio dominio) | 🔴 Crítico |
| **PostgreSQL + pgvector** | Almacenamiento y memoria | Incluido en Docker | 🔴 Crítico |
| **Dominio personalizado** | Branding y deliverability | $10-15/año | 🟡 Recomendado |

### Librerías Python a Agregar

```python
# requirements.txt (adiciones)
imap-tools==1.5.0  # Para lectura de emails IMAP
resend==0.5.0      # SDK de Resend (o sendgrid/mailgun)
jinja2==3.1.2      # Templating para HTML
beautifulsoup4==4.12.0  # Limpieza de HTML
html2text==2020.1.16    # Conversión HTML a texto
apscheduler==3.10.0     # Scheduling (opcional)
```

### Variables de Ambiente Nuevas

```bash
# .env

# IMAP Configuration
IMAP_SERVER=imap.gmail.com
IMAP_PORT=993
IMAP_USERNAME=feeds@tudominio.com
IMAP_PASSWORD=app_password_here
IMAP_FOLDER=INBOX.Newsletters

# Email Sending (Resend)
RESEND_API_KEY=re_xxxxxxxxxxxxx
NEWSLETTER_FROM_EMAIL=noreply@tudominio.com
NEWSLETTER_FROM_NAME="Tu Newsletter"

# Branding
NEWSLETTER_NAME="Mi Newsletter Curada"
NEWSLETTER_LOGO_URL=https://tudominio.com/logo.png
NEWSLETTER_PRIMARY_COLOR=#3B82F6

# Scheduling
SCHEDULE_ENABLED=true
SCHEDULE_CRON="0 8 * * 5"  # Viernes 8 AM
```

---

## Riesgos y Mitigaciones

### Riesgo 1: Emails caen en spam
**Mitigación:**
- Verificar dominio SPF/DKIM/DMARC
- Empezar con volumen bajo (<100 emails/día)
- Usar proveedor reputado (Resend, SendGrid)
- Incluir enlace de unsubscribe claro

### Riesgo 2: Calidad de contenido inconsistente
**Mitigación:**
- Iterar sobre prompts con ejemplos reales
- Implementar validación de output antes de enviar
- Mantener revisión humana las primeras 5-10 ediciones
- Guardar historial para mejorar continuamente

### Riesgo 3: Costs de LLM se disparan
**Mitigación:**
- BYOK: tú controlas tu propia API key
- Limitar número de artículos procesados por edición
- Usar modelos más económicos (Groq con Llama, Google Gemini)
- Cachear resúmenes de artículos repetidos

### Riesgo 4: Fallos técnicos en producción
**Mitigación:**
- Logging exhaustivo en cada paso
- Mecanismos de retry automáticos
- Alertas por email si falla el pipeline
- Documentación clara de troubleshooting

### Riesgo 5: Problemas legales/copyright
**Mitigación:**
- Siempre citar fuente original con enlace
- Transformar contenido (no copiar literal)
- Incluir disclaimer de "curated content"
- Consultar abogado si escala comercialmente

---

## Métricas de Éxito (Hito #1)

### Técnicas
- [ ] Pipeline ejecuta en < 5 minutos total
- [ ] Tasa de éxito > 95% (9 de 10 ediciones sin errores)
- [ ] Emails llegan a inbox > 90% de las veces
- [ ] Cero downtime no planificado

### De Contenido
- [ ] Newsletter tiene 3-5 secciones diferenciadas
- [ ] Longitud: 500-1000 palabras por edición
- [ ] Incluye 5-10 artículos curados
- [ ] Tono consistente entre ediciones

### Operativas
- [ ] Tiempo de setup semanal < 30 minutos
- [ ] Intervención manual mínima (solo review opcional)
- [ ] Costo mensual total < $10 USD
- [ ] Puedes tomar vacaciones sin que colapse

---

## Próximos Hitos (Post-Hito #1)

Una vez consolidado este primer hito, podrías considerar:

### Hito #2: Multi-usuario Beta
- Sistema de autenticación básico
- Dashboard web para configuración
- 3-5 usuarios beta cerrados
- Feedback loop estructurado

### Hito #3: Fuentes Adicionales
- Web scraping de sitios específicos
- Integración con Twitter/X API
- LinkedIn articles
- YouTube transcripts

### Hito #4: Formatos Múltiples
- Versión web de la newsletter
- Posts automáticos para redes sociales
- Podcast script generado por IA
- PDF descargable

### Hito #5: Monetización
- Landing page pública
- Sistema de pagos (Stripe)
- Tiers de suscripción
- Analytics para suscriptores

---

## Checklist de Inicio Rápido

Para comenzar HOY mismo:

- [ ] Clonar repositorio localmente
- [ ] Copiar `.env.example` a `.env` y completar variables básicas
- [ ] Levantar servicios con `docker-compose up -d`
- [ ] Verificar que ingestion de RSS funciona (`curl` o Postman)
- [ ] Crear cuenta de email dedicada para newsletters
- [ ] Suscribirse a 3-5 newsletters de prueba
- [ ] Configurar API key de tu proveedor LLM preferido
- [ ] Crear cuenta en Resend y verificar dominio
- [ ] **Comenzar Fase 1: Ingesta de Emails**

---

## Notas Finales

Este roadmap está diseñado para ser **incremental y validable**. Cada fase entrega valor tangible y puedes detenerte en cualquier punto si necesitas pivotar.

La clave del éxito es **lanzamiento rápido → feedback → iteración**. No busques perfección en la primera edición; busca funcionalidad y aprende de los resultados reales.

¡Éxitos con tu newsletter automatizada! 🚀

---

*Última actualización: $(date)*
*Autor: Asistente de IA*
*Estado: Borrador para revisión*
