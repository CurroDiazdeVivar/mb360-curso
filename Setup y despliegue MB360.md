# ⚙️ Setup y despliegue MB360

> **Propósito:** Guía paso a paso para instalar Hermes Agent en la máquina local de la agencia, conectar el bot de Telegram, montar Obsidian compartido y dejar todo operativo.
> **Fecha:** Septiembre 2026
> **Responsable:** Curro

---

## 📦 Requisitos

### Hardware
- PC / MiniPC / NAS con Linux (Ubuntu 22.04+ recomendado)
- Mínimo: 4GB RAM, 20GB disco, conexión Ethernet a la red local
- Que esté encendido 24/7 (o al menos en horario laboral)

### Software
- Python 3.11+
- Git
- Obsidian (en los PCs de los 4 miembros)

### Cuentas necesarias
- Token de bot de Telegram (vía @BotFather)
- API Key de OpenRouter (o del proveedor de IA que se use)
- Cuenta de email para enviar correos automatizados

---

## Paso 1 — Preparar la máquina

```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar dependencias
sudo apt install -y python3 python3-pip git curl

# Instalar uv (gestor de paquetes Python rápido)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Verificar
python3 --version
uv --version
```

---

## Paso 2 — Instalar Hermes Agent

```bash
# Clonar el repositorio
git clone https://github.com/NousResearch/hermes-agent.git ~/.hermes/hermes-agent
cd ~/.hermes/hermes-agent

# Instalar dependencias con uv
uv sync

# Configurar el agente
cp config.example.yaml config.yaml
```

---

## Paso 3 — Configurar el bot de Telegram

1. Abrir Telegram y buscar **@BotFather**
2. Enviar `/newbot`
3. Poner nombre: `MB360 Bot` (o el que queráis)
4. Poner username: `mb360_ia_bot` (tiene que acabar en `_bot`)
5. Guardar el **token** que os da BotFather

En el `config.yaml` del agente:

```yaml
telegram:
  token: "1234567890:ABCdefGHIjklMNOpqrsTUVwxyz"
  allowed_users:
    - "@curro"
    - "@maria"
    - "@ana"
    - "@carlos"
```

---

## Paso 4 — Configurar el proveedor de IA

Opción recomendada: **OpenRouter** (acceso a múltiples modelos sin GPU propia)

```yaml
model:
  provider: openrouter
  model: deepseek/deepseek-chat
  temperature: 0.7
  api_key: "sk-or-v1-xxxxxxxxxxxx"
```

Alternativa: **Ollama** si la máquina tiene GPU (modelos locales)

```yaml
model:
  provider: ollama
  model: qwen2.5:7b
  base_url: "http://127.0.0.1:11434"
```

---

## Paso 5 — Configurar el Soul (system prompt para MB360)

Crear archivo `~/.hermes/profiles/mb360/soul.md`:

```markdown
# 🤖 Asistente IA de MB360

Eres el agente de IA de la agencia de comunicación MB360.
Trabajas con 4 personas:

- **Curro** — Edición de vídeo y consultoría tecnológica (admin del sistema)
- **María** — Dirección estratégica
- **Ana** — Creatividad y contenido
- **Carlos** — Gestión de proyectos y clientes

## 📁 Base de conocimiento
El vault de Obsidian está en /compartido/MB360-vault/
- Clientes/ → briefings, historial, notas
- Campañas/ → resultados, aprendizajes
- Plantillas/ → propuestas, informes
- Recursos/ → tarifas, proveedores

## 📐 Formato de trabajo
- Briefings → Markdown en Obsidian
- Informes a clientes → HTML
- Comunicación diaria → Telegram (grupo con temas)
- Los 4 pueden hablarme a la vez en distintos chats

## ⚙️ Capacidades
- Leer y escribir en Obsidian
- Enviar emails automáticos (BCC en tandas)
- Programar recordatorios y tareas recurrentes
- Generar informes HTML para clientes
- Investigar temas, competencia, tendencias
```

---

## Paso 6 — Montar Obsidian compartido

### Opción A: Carpeta en red local (Samba/NFS)

```bash
# En la máquina del agente
sudo apt install samba -y
sudo mkdir -p /srv/mb360-vault
sudo chmod -R 777 /srv/mb360-vault

# Configurar Samba
sudo nano /etc/samba/smb.conf
```

Añadir al final:

```ini
[MB360-Vault]
   path = /srv/mb360-vault
   browseable = yes
   writable = yes
   guest ok = yes
   force user = currojd
```

```bash
sudo systemctl restart smbd
```

### Opción B: Nextcloud / Synology / Dropbox

Si ya tenéis un NAS o nube, simplemente cread una carpeta compartida:
- `MB360-Vault/` en el NAS
- Cada uno abre Obsidian → Abrir vault → Elegir esa carpeta

---

## Paso 7 — Estructura del vault MB360

```
📁 MB360-Vault/
├── 📁 Clientes/
│   ├── Cliente A/
│   │   ├── Briefing.md
│   │   ├── Propuesta.md
│   │   └── Notas.md
│   └── Cliente B/
│       └── ...
├── 📁 Campañas/
│   ├── Campaña X.md
│   └── Resultados.md
├── 📁 Plantillas/
│   ├── Plantilla propuesta.md
│   ├── Plantilla informe.md
│   └── Plantilla email.md
├── 📁 Reuniones/
│   └── 2026-09-XX - Curso IA.md
├── 📁 Recursos/
│   ├── Tarifas.md
│   └── Proveedores.md
└── 📁 Automatizaciones/
    └── Tareas programadas.md
```

---

## Paso 8 — Verificar funcionamiento

```bash
# Iniciar Hermes Agent
cd ~/.hermes/hermes-agent
uv run hermes start

# Verificar que responde
curl http://localhost:9119/health

# Probar en Telegram: enviar un mensaje al bot
```

---

## 🚀 Checklist del día de instalación

- [ ] Máquina preparada (SO, dependencias, red)
- [ ] Hermes Agent instalado y configurado
- [ ] Bot de Telegram creado y conectado
- [ ] Soul configurado con los 4 perfiles
- [ ] Obsidian compartido montado (Samba/NAS/nube)
- [ ] Estructura de carpetas creada
- [ ] Email automático configurado
- [ ] Demo de briefing → agente → email → Obsidian
- [ ] Los 4 miembros enviaron un mensaje de prueba
- [ ] Queda funcionando 24/7 (o al menos en horario laboral)

---

## 📎 Enlaces relacionados

- [[Curso MB360 - Plan y temario]]
- [[Arquitectura MB360]]
- [[Guia Introduccion Tecnologica MB360]]
