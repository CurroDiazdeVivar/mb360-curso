# 🚀 Guía de Introducción Tecnológica — MB360

> **Para:** Equipo MB360 (Agencia de Comunicación Estratégica)
> **Por:** Curro + Hermes (Agente de IA)
> **Objetivo:** Entender las herramientas básicas que multiplican el trabajo de una agencia de comunicación sin necesidad de saber programar.

---

## 📋 Índice

1. [¿Qué es un agente de IA?](#1-¿qué-es-un-agente-de-ia)
2. [Markdown — El idioma universal](#2-markdown--el-idioma-universal)
3. [HTML — Powerpoints que se ven en todos sitios](#3-html--powerpoints-que-se-ven-en-todos-sitios)
4. [Obsidian — La memoria de la agencia](#4-obsidian--la-memoria-de-la-agencia)
5. [Telegram — WhatsApp con superpoderes](#5-telegram--whatsapp-con-superpoderes)
6. [Automatizaciones — Que el ordenador trabaje solo](#6-automatizaciones--que-el-ordenador-trabaje-solo)
7. [Flujo de trabajo integrado](#7-flujo-de-trabajo-integrado)
8. [Primeros pasos — Por dónde empezar](#8-primeros-pasos--por-dónde-empezar)

---

## 1. ¿Qué es un agente de IA?

### Definición sencilla

Un agente de IA es como un **becario digital** que:
- No necesita dormir
- Trabaja 24/7
- Lee, escribe, busca información, envía emails
- Se le puede enseñar a hacer tareas repetitivas
- Y lo más importante: **entiende el contexto de vuestra agencia**

### No es "otro ChatGPT"

| ChatGPT / Copilot | Agente de IA (Hermes) |
|---|---|
| Respondes tú, escribe él | **Él solo** ejecuta tareas |
| Conversación suelta | Sigue **órdenes complejas** |
| Se olvida de todo al cerrar | Tiene **memoria persistente** |
| No usa tus herramientas | Se conecta a **tus emails, archivos, web** |
| No automatiza | Programa **tareas recurrentes** |

### Ejemplo real

> **Tú:** "Hermes, redacta un email para todos los inscritos en La Salinera, diles que el sábado hay recogida de dorsales a las 8:00, mándalo en tandas de 25 con copia oculta, y programa un recordatorio para el viernes."
>
> **Yo:** Lo hago. Sin más instrucciones.

---

## 2. Markdown — El idioma universal

### ¿Qué es?

Markdown es una forma de escribir **texto plano con símbolos** que luego se convierte automáticamente en texto formateado. Como los SMS con emoticonos, pero para documentos.

### Lo básico (se aprende en 5 minutos)

```markdown
# Título grande
## Título mediano
### Título pequeño

**Texto en negrita**
*Texto en cursiva*

- Elemento de lista
- Otro elemento

1. Primer paso
2. Segundo paso

[Texto del enlace](https://ejemplo.com)

![Descripción de imagen](https://ejemplo.com/foto.jpg)

> Cita destacada
```

### ¿Por qué es importante?

| Documento Word | Markdown |
|---|---|
| 500 KB | **1 KB** |
| Se necesita Word | **Cualquier editor de texto** |
| Formato propietario | **Texto plano universal** |
| Difícil de versionar | **Se compara con Git** |
| Lento de escribir | **Se escribe en segundos** |

> **Regla para MB360:** Todo briefing, guión, nota o documento interno se escribe primero en Markdown. Luego, si hace falta, se exporta a PDF, HTML o lo que sea.

---

## 3. HTML — Powerpoints que se ven en todos sitios

### El problema del PowerPoint

- Ocupa megas
- No se ve bien en móvil
- Hay que tener PowerPoint instalado
- Cada versión es un archivo diferente ("presentacion_v3_definitiva_FINAL.pptx")

### La alternativa: HTML

Un archivo HTML es una página web que:

- ✅ Se ve en **cualquier dispositivo** (móvil, tablet, PC)
- ✅ Se comparte con **un enlace**
- ✅ Pesa **kilobytes**, no megas
- ✅ Se puede **incrustar** en un email o web
- ✅ No necesita **ningún programa** para abrirse

### Ejemplo visual

```html
<!DOCTYPE html>
<html>
<head>
  <title>Informe Cliente X</title>
  <style>
    body { font-family: Arial; padding: 40px; }
    h1 { color: #2c3e50; }
    table { width: 100%; border-collapse: collapse; }
    td, th { padding: 8px; border: 1px solid #ddd; }
  </style>
</head>
<body>
  <h1>📊 Informe Campanya Cliente X</h1>
  <p><strong>Periodo:</strong> Julio 2026</p>
  <table>
    <tr><th>Métrica</th><th>Valor</th></tr>
    <tr><td>Alcance</td><td>45.230</td></tr>
    <tr><td>Interacciones</td><td>3.412</td></tr>
  </table>
</body>
</html>
```

Eso es **una web**. Y la puede escribir un agente de IA en **5 segundos**.

> **Regla para MB360:** Presentaciones a clientes = HTML. Se maqueta, se sube a GitHub Pages o cualquier hosting, y se comparte el enlace.

---

## 4. Obsidian — La memoria de la agencia

### ¿Qué es Obsidian?

Es una aplicación de notas, pero **potenciada**:

- Cada nota es un archivo **Markdown**
- Las notas se **enlazan entre sí** como Wikipedia
- Tiene un **mapa** visual de todas las conexiones
- El agente de IA puede **leer todo** y responder con contexto

### El concepto RAG

RAG (Retrieval Augmented Generation) suena técnico pero es simple:

> El agente lee vuestra base de conocimientos antes de responder.

**Sin RAG:**
- "Hermes, redacta una propuesta para un cliente de turismo"
- → Escribe algo genérico, sin vuestro tono, sin vuestros casos de éxito

**Con RAG (Obsidian):**
- "Hermes, redacta una propuesta para un cliente de turismo"
- → Busca en Obsidian: campañas anteriores, tono de voz, clientes similares
- → Escribe algo **coherente con vuestra agencia**

### Estructura sugerida para MB360

```
📁 MB360/
├── 📁 Clientes/
│   ├── Cliente A.md
│   ├── Cliente B.md
│   └── ...
├── 📁 Campañas/
│   ├── Campaña X.md
│   └── ...
├── 📁 Briefings/
├── 📁 Plantillas/
│   ├── Plantilla propuesta.md
│   ├── Plantilla informe.md
│   └── ...
├── 📁 Reuniones/
│   └── 2026-07-15 - Reunión semanal.md
└── 📁 Recursos/
    ├── Tarifas.md
    └── Proveedores.md
```

> **Regla para MB360:** Todo lo que se genera (briefings, informes, guiones) acaba en Obsidian. El agente lo lee. La agencia acumula conocimiento que no se pierde cuando alguien se va.

---

## 5. Telegram — WhatsApp con superpoderes

### Lo que WhatsApp NO puede hacer

| Característica | Telegram | WhatsApp |
|---|---|---|
| **Bots como yo** | ✅ | ❌ |
| **Tablas en chats** | ✅ nativo | ❌ |
| **Mapas embebidos** | ✅ | ❌ |
| **Desplegables** | ✅ | ❌ |
| **32.000 caracteres** | ✅ | ❌ |
| **Canales ilimitados** | ✅ | ❌ |
| **Nube gratis** | ✅ | ❌ |
| **Multi-dispositivo real** | ✅ | ❌ |

### Para MB360, Telegram es:

- 🏢 **Canal interno** de comunicación con el agente
- 📊 **Dashboard** de campañas, clientes, tareas
- 📨 **Emisora** de contenido a clientes
- 🤖 **Interfaz** del agente de IA

No hace falta que vuestros clientes usen Telegram. El agente puede enviar emails, generar HTML y hacer informes. Telegram es **vuestra herramienta interna**.

---

## ⚙️ Automatizaciones — Que el ordenador trabaje solo

<img class="section-img" src="https://images.unsplash.com/photo-1518432031352-d6fc5c10da5a?w=800&q=80" alt="Automation gears" loading="lazy">

### Límites del agente: cómo buscamos información

Cuando el agente necesita buscar noticias o información de internet (lo que llamamos "scraping"), tiene varias formas de hacerlo. Es importante entender las limitaciones:

#### 1. Búsqueda directa (contexto del agente)
El agente usa el navegador o comandos `curl` para descargar páginas web. Esto **consume espacio en su memoria de trabajo** (contexto). Si la página es muy grande (ej: un periódico entero), se llena y el agente funciona peor.

#### 2. Sub-agentes (delegación)
Para tareas pesadas, el agente puede **crear un sub-agente temporal** que hace el trabajo en su propio contexto aislado y solo devuelve el resultado resumido. Es como pedirle a un compañero que investigue por ti y te traiga solo lo importante.

#### 3. Fuentes que funcionan y fuentes que no

| Fuente | ¿Funciona? | Motivo |
|--------|:----------:|--------|
| Google News RSS | ✅ Sí | Es XML estructurado, fácil de parsear |
| Wikipedia | ✅ Sí | No tiene bloqueo antiscraping |
| X (Twitter) | ❌ No | API de pago, bloquea bots |
| El País, ABC, El Mundo | ❌ No | Tienen DataDome/Cloudflare |
| El Confidencial, Vozpopuli | ⚠️ A veces | Bloqueo intermitente |
| Google (búsqueda) | ⚠️ Limitado | Bloquea tras varias consultas |

#### 4. Para una agencia: herramientas externas
Si MB360 quiere hacer **monitorización profesional** de medios y redes sociales, necesitarán herramientas específicas:

| Herramienta | Coste | Para qué |
|-------------|:-----:|----------|
| **Brand24 / Mention** | ~50€/mes | Monitorizar menciones en redes y medios |
| **API de X (Twitter)** | 100€/mes | Buscar posts y tendencias reales |
| **NewsAPI** | Gratis-400€ | Acceder a artículos completos de periódicos |
| **Google Alerts** | Gratis | Alertas básicas por correo |

**Conclusión:** El agente puede hacer monitorización básica (titulares, fuentes RSS) pero para algo profesional como seguimiento de crisis en tiempo real, se necesitan herramientas específicas. El agente complementa, no sustituye.

| Tarea | Manual | Automatizado |
|---|---|---|
| 📧 Email de bienvenida a nuevo cliente | 10 min | **0 min** |
| 📅 Recordatorio de reunión semanal | 5 min | **0 min** |
| 📊 Informe de resultados semanal | 30 min | **30 seg** |
| 📋 Encuesta post-proyecto | 10 min | **0 min** |
| 🔍 Investigación de competencia | 2h | **10 min** |
| ✍️ Primer borrador de propuesta | 1h | **5 min** |

### Cómo funciona

Un agente puede tener **tareas programadas** (cronjobs):

- "Cada lunes a las 9:00, revisa si hay noticias de los clientes"
- "Cada viernes a las 14:00, genera el informe semanal y envíalo por email"
- "Cuando un cliente nuevo entre en Obsidian, envía email de bienvenida"

> **Regla para MB360:** Si haces algo más de 2 veces igual, se puede automatizar. Si haces algo más de 5 veces igual, **debería** estar automatizado.

---

## 7. Flujo de trabajo integrado

### Cómo funciona todo junto

```
1. 📝 Cliente da un briefing
        ↓
2. 📁 Curro lo pasa a Markdown y lo guarda en Obsidian
        ↓
3. 🤖 El agente lee el briefing de Obsidian
        ↓
   ├── 📧 Envía confirmación de recepción al cliente
   ├── 📊 Genera escaleta / plan de trabajo
   ├── 🔍 Investiga referencias del sector
   └── 📅 Programa recordatorios de entregas
        ↓
4. 🎬 Curro edita el vídeo / hace la consultoría
        ↓
5. 🤖 El agente:
   ├── 📧 Envía el entregable al cliente
   ├── 📋 Genera encuesta de satisfacción (7 días)
   ├── 📁 Guarda todo en Obsidian
   └── 📊 Actualiza el informe de resultados
```

> El agente no hace el trabajo creativo. Hace **todo el trabajo administrativo** que rodea al trabajo creativo.

---

## 8. Primeros pasos — Por dónde empezar

### Semana 1 — Toma de contacto

- [ ] Leer esta guía (ya estáis 😄)
- [ ] Instalar **Telegram** (si no lo tenéis)
- [ ] Probar **Markdown** — escribir un briefing en 5 min
- [ ] Ver a Curro hacer una demo con el agente

### Semana 2 — Herramientas básicas

- [ ] Instalar **Obsidian**
- [ ] Crear la estructura de carpetas de la agencia
- [ ] Escribir 3 notas en Markdown y enlazarlas
- [ ] Pedir al agente que genere un HTML sencillo

### Semana 3 — Primeras automatizaciones

- [ ] Automatizar un email de bienvenida
- [ ] Crear un recordatorio semanal
- [ ] Generar un informe básico automático

### Semana 4 — Integración real

- [ ] Todo briefing nuevo → Obsidian
- [ ] Todo informe a cliente → HTML
- [ ] Tareas repetitivas → agente
- [ ] Revisar y ajustar

---

## 🎯 Resumen para MB360

| Herramienta | Para qué sirve | Tiempo de aprender |
|---|---|---|
| **Agente de IA** | Hacer tareas por ti | 1 día |
| **Markdown** | Escribir documentos universales | 5 minutos |
| **HTML** | Presentaciones que se ven en todo | 1 hora |
| **Obsidian** | Base de conocimiento de la agencia | 2 horas |
| **Telegram** | Interfaz con el agente | 10 minutos |
| **Automatización** | Que pase solo | Configurar una vez |

> **La tecnología no reemplaza a los creativos. Los creativos que usan tecnología reemplazan a los que no.**
>
> Hemos pasado de la era de "saber hacer" a la era de "saber pedir". El que mejor le explica a la máquina lo que necesita, gana.

---

*Guía generada el 18 de julio de 2026 por Hermes Agent para MB360*
*Cualquier duda, preguntad a Curro que os pone en contacto conmigo.*
