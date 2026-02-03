# Brevo MCP Server Setup

Configuración de MCP (Model Context Protocol) para integrar Brevo con Claude Code.

## Requisitos

- Node.js 18+
- Cuenta Brevo con API key v3

## Obtener API Key de Brevo

1. Inicia sesión en [Brevo Dashboard](https://app.brevo.com)
2. Ve a **Settings** (esquina superior derecha) > **SMTP & API**
3. En la pestaña **API Keys**, haz clic en **Generate a new API key**
4. Nombra la key y cópiala (empieza con `xkeysib-`)

## Configuración

El archivo `.mcp.json` en la raíz del proyecto configura el servidor MCP de Brevo.

Reemplaza `YOUR_BREVO_API_KEY_HERE` en `.mcp.json` con tu API key real:

```json
{
  "mcpServers": {
    "brevo": {
      "command": "npx",
      "args": ["-y", "@houtini/brevo-mcp"],
      "env": {
        "BREVO_API_KEY": "xkeysib-tu-key-aqui"
      }
    }
  }
}
```

## Herramientas disponibles

Una vez conectado, las siguientes herramientas MCP están disponibles:

| Herramienta | Descripción |
|---|---|
| `get_account_info` | Info de la cuenta Brevo |
| `get_contacts` | Listar contactos |
| `get_contact_analytics` | Analíticas de contactos |
| `create_email_campaign` | Crear campaña de email |
| `send_campaign_now` | Enviar campaña |
| `send_test_email` | Enviar email de prueba |
| `get_email_campaigns` | Listar campañas |
| `get_campaign_analytics` | Analíticas de campañas |
| `send_email` | Enviar email transaccional |

## Alternativa: Servidor oficial Brevo MCP (Early Access)

Brevo también ofrece un servidor MCP remoto oficial:

```json
{
  "mcpServers": {
    "brevo": {
      "url": "https://mcp.brevo.com/v1/brevo/mcp/YOUR_MCP_TOKEN"
    }
  }
}
```

El token MCP se genera desde el mismo panel SMTP & API en el dashboard de Brevo.
