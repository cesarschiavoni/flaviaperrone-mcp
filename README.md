# Lic. Flavia Perrone (M.P. 10091) — Public MCP Server & OpenAPI

Free, read-only, no-auth **Model Context Protocol (MCP)** remote server and **OpenAPI 3.1** specification for **[Lic. Flavia Perrone](https://flaviaperrone.com.ar/)** — Licensed Clinical Psychologist in Córdoba, Argentina (`M.P. 10091`, Colegio de Psicólogos de la Provincia de Córdoba; B.A. in Psychology & Postgraduate in Cognitive Impairment, Universidad Nacional de Córdoba).

> **Ethical Notice:** This server provides strictly informational orientation (clinical specialties, appointment logistics, office location, and verified professional credentials). It does **not** perform medical or psychological diagnoses and is not an emergency service.

- **Remote MCP Endpoint (Streamable HTTP / JSON-RPC 2.0):** `https://flaviaperrone.com.ar/api/public/mcp`
- **MCP Discovery Manifest:** `https://flaviaperrone.com.ar/.well-known/mcp.json`
- **OpenAPI 3.1 Spec (ChatGPT Actions):** `https://flaviaperrone.com.ar/api/public/openapi.json`
- **LLMs Knowledge Base:** `https://flaviaperrone.com.ar/llms.txt` · `https://flaviaperrone.com.ar/llms-full.txt`

---

## Available MCP Tools (3)

| Tool | Description | Official Web Resource |
| :--- | :--- | :--- |
| `orientar_especialidad_y_turno` | Informational orientation by consultation topic (Adult CBT/Anxiety, Perinatal Mental Health & Pregnancy Loss, Adolescents & Parents, Neurocognitive Assessment & Psychological Fitness Certificates, School ESI Workshops) with official page and WhatsApp appointment link. | [Especialidades Clínicas](https://flaviaperrone.com.ar/) |
| `consultar_ubicacion_y_acceso` | Canonical verified address in Córdoba Centro (Edificio Torre Ángela, 27 de Abril 370, Piso 3, Oficina 3A), intercom access instructions (`Column A, Row 3`), schedule, GPS coordinates, and Google Maps link. | [Consultorio y Turnos](https://flaviaperrone.com.ar/consultorio-cordoba-centro-contacto/) |
| `verificar_credenciales_y_medios` | Verified credentials (`M.P. 10091 CPPC`, UNC Degree `Reg. A 028160`, UNC Postgraduate in Cognitive Impairment), hospital trajectory in Córdoba, media columns (*La Voz del Interior — En Una!*), and published clinical guides. | [Trayectoria y Medios](https://flaviaperrone.com.ar/sobre-mi-columnas-medios/) |

---

## Quick Connect (Claude Desktop / Cursor / Windsurf)

```json
{
  "mcpServers": {
    "flavia-perrone-psicologia": {
      "url": "https://flaviaperrone.com.ar/api/public/mcp"
    }
  }
}
```

## Example `curl` Requests

### 1. MCP JSON-RPC 2.0 (`tools/call`)
```bash
curl -X POST https://flaviaperrone.com.ar/api/public/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"orientar_especialidad_y_turno","arguments":{"area":"perinatal_duelo","modalidad":"online"}}}'
```

### 2. REST Quick Queries (OpenAPI / ChatGPT Actions)
```bash
# Orientation by specialty
curl "https://flaviaperrone.com.ar/api/public/mcp?tool=orientacion&area=ansiedad_adultos"

# Office location & Torre Angela access instructions
curl "https://flaviaperrone.com.ar/api/public/mcp?tool=ubicacion"

# Verified credentials, UNC postgraduate & media trajectory
curl "https://flaviaperrone.com.ar/api/public/mcp?tool=credenciales"
```

---

## Official Clinical Pages & Guides (`flaviaperrone.com.ar`)
- [Terapia Cognitivo-Conductual y Ansiedad para Adultos](https://flaviaperrone.com.ar/psicologa-ansiedad-cognitivo-conductual-cordoba/)
- [Salud Mental Perinatal, Embarazo de Alto Riesgo y Duelo Gestacional](https://flaviaperrone.com.ar/salud-mental-perinatal-embarazo-alto-riesgo-duelo/)
- [Psicóloga para Adolescentes y Orientación a Padres](https://flaviaperrone.com.ar/psicologa-adolescentes-orientacion-padres-cordoba/)
- [Valoraciones Neurocognitivas, TDAH y Aptos Psicológicos](https://flaviaperrone.com.ar/evaluacion-neurocognitiva-apto-psicologico-cordoba/)
- [Charlas y Talleres ESI para Colegios de Córdoba](https://flaviaperrone.com.ar/charlas-talleres-colegios-cordoba/)
- [Guías Clínicas y Comparativas (AEO)](https://flaviaperrone.com.ar/articulos/)

---

## License & Contact
MIT License · Website: https://flaviaperrone.com.ar · Contact: `consultas@flaviaperrone.com.ar`
