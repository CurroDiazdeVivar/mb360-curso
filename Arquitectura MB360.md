# 🏗️ Arquitectura MB360 — Cómo conecta todo

> **Visión general** del sistema de IA para la agencia: componentes, flujos de información y cómo se relacionan.

---

## 🧩 Diagrama de componentes

```
                    ☁️ INTERNET
                         │
            ┌────────────┴────────────┐
            │   OpenRouter (IA)       │
            │   Email SMTP            │
            └────────────┬────────────┘
                         │ API
                         │
              ┌──────────┴──────────┐
              │   HERMES AGENT      │ ←── Máquina local (Ubuntu)
              │                     │     4GB RAM, 20GB disco
              │  ┌───────────────┐  │     Encendida 24/7 en la agencia
              │  │  🤖 Soul      │  │
              │  │  📁 Skills    │  │
              │  │  ⏰ Cronjobs   │  │
              │  └───────┬───────┘  │
              └──────────┼──────────┘
                         │
            ┌────────────┴────────────┐
            │   📁 OBSIDIAN VAULT     │ ←── Carpeta compartida en red
            │   (MB360-Vault/)        │     (Samba / NAS / Dropbox)
            │                         │
            │  Clientes/              │
            │  Campañas/              │
            │  Plantillas/            │
            │  Recursos/              │
            └─────────────────────────┘
                         │
            ┌────────────┴────────────┐
            │      RED LOCAL          │
            │                         │
            │  💻 PC Curro            │
            │  💻 PC María   ←── Cada uno abre Obsidian
            │  💻 PC Ana      sobre la misma carpeta
            │  💻 PC Carlos           │
            └─────────────────────────┘
                         │
            ┌────────────┴────────────┐
            │      TELEGRAM           │
            │                         │
            │  📱 Grupo MB360         │
            │     ├── #general        │
            │     ├── #clientes       │
            │     ├── #proyectos      │
            │     └── #automatizaciones│
            │                         │
            │  💬 DM con Curro        │
            └─────────────────────────┘
```

---

## 🔄 Flujo de información

### 1. Briefing de un cliente

```
Cliente habla con Carlos
        ↓
Carlos escribe briefing en Obsidian (app visual)
        ↓
El agente detecta el archivo nuevo o recibe el texto por Telegram
        ↓
Agente procesa: estructura, guarda en Obsidian, avisa al equipo
```

### 2. Edición de vídeo (con Curro)

```
Briefing en Obsidian
        ↓
Curro lo lee y edita el vídeo
        ↓
Agente envía email al cliente: "tu vídeo está en proceso"
        ↓
Curro termina → Agente envía el entregable + guarda en Obsidian
```

### 3. Informe a cliente

```
"Agente, genera el informe del cliente X"
        ↓
Agente busca en Obsidian: briefings, resultados, métricas
        ↓
Genera HTML con diseño profesional
        ↓
Lo comparte por enlace o lo envía por email
```

### 4. Automatización diaria

```
Cada viernes a las 14:00
        ↓
Agente genera informe semanal de campañas
        ↓
Lo guarda en Obsidian
        ↓
Lo envía por email al equipo
```

---

## 🛡️ Seguridad y privacidad

| Componente | Dónde está | ¿Es seguro? |
|---|---|---|
| 🤖 **Agente** | Máquina local (red interna) | ✅ No sale a internet (solo API IA) |
| 📁 **Obsidian** | Carpeta en red local | ✅ Solo accesible desde la red de la agencia |
| 📱 **Telegram** | En la nube de Telegram | La conversación está cifrada en tránsito |
| 🌐 **OpenRouter** | API externa | Las consultas se envían cifradas (HTTPS) |

**Datos sensibles de clientes:** quedan en Obsidian (red local). El agente solo envía a la API de IA el texto necesario para procesar, no archivos completos ni datos personales.

---

## 💡 Buenas prácticas

- **Backups:** la carpeta Obsidian debería tener backup automático diario
- **Cortes de luz:** si la máquina se apaga, el agente no responde hasta que se encienda de nuevo. Considerar un UPS (SAI)
- **Actualizaciones:** revisar cada mes que Hermes Agent esté en la última versión (`git pull`)
- **Curro es admin:** solo él toca la máquina, los demás usan Telegram y Obsidian

---

## 📎 Enlaces relacionados

- [[Curso MB360 - Plan y temario]]
- [[Setup y despliegue MB360]]
- [[Guia Introduccion Tecnologica MB360]]
- [[MOC - Consultoría]]
