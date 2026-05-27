# Microsoft Sentinel — Conceptos Clave para SC-200

---

## 🏗️ Arquitectura de Sentinel

```
Data Sources → Data Connectors → Log Analytics Workspace → Sentinel
                                                                ↓
                                              Analytics Rules (detección)
                                              Workbooks (visualización)
                                              Playbooks (automatización)
                                              Hunting (threat hunting)
                                              Incidents (gestión)
```

---

## 📥 Data Connectors

| Tipo | Descripción | Ejemplos |
|------|-------------|---------|
| **Native** | Integración directa de Microsoft | Azure AD, Defender XDR, Office 365 |
| **CEF/Syslog** | Formato estándar para dispositivos de red | Firewalls, IDS/IPS |
| **REST API** | Ingesta via API | Threat intelligence feeds |
| **Azure Monitor Agent** | Agente para VMs | Windows Events, Syslog Linux |

---

## 🎯 Analytics Rules (Reglas de Detección)

Tipos de reglas en Sentinel:

| Tipo | Descripción |
|------|-------------|
| **Scheduled** | Query KQL que corre en intervalos definidos |
| **NRT (Near Real Time)** | Alertas casi en tiempo real (latencia ~1 min) |
| **Microsoft Security** | Importa alertas de otros productos de Defender |
| **Fusion** | ML que correlaciona alertas de múltiples fuentes |
| **Anomaly** | Detecta comportamiento anómalo con ML |
| **Threat Intelligence** | Correlaciona logs con IOCs de TI |

### Componentes de una Scheduled Rule:
- **Query KQL** — Lógica de detección
- **Alert threshold** — Cuántas entidades generan alerta
- **Event grouping** — Cómo agrupar resultados en alertas
- **Query frequency** — Cada cuánto corre la query
- **Query period** — Cuánto tiempo atrás mira la query
- **MITRE ATT&CK mapping** — Táctica/técnica
- **Entity mapping** — Qué campos son Account, Host, IP, etc.

---

## 📊 Workbooks

Dashboards basados en Azure Monitor Workbooks para visualizar datos de Sentinel.

- Basados en queries KQL
- Templates preconstruidos disponibles desde la galería
- Personalizables para tu entorno

---

## ⚡ Playbooks (Automatización)

Playbooks = **Azure Logic Apps** integrados con Sentinel.

Se pueden activar:
- Cuando se crea un **Incidente**
- Cuando se crea una **Alerta**
- **Manualmente** desde un incidente

Casos de uso comunes:
- Bloquear usuario comprometido automáticamente
- Crear ticket en ServiceNow/Jira
- Enviar notificación por Teams/email
- Enriquecer incidente con info de Threat Intelligence
- Aislar endpoint comprometido

---

## 🔍 Hunting

Threat hunting proactivo usando queries KQL.

- **Bookmarks:** Guardar resultados interesantes durante la investigación
- **Livestream:** Monitorear query en tiempo real
- Los bookmarks se pueden promover a **incidentes**

---

## 📁 Incidents

Un incidente agrupa una o más alertas relacionadas.

| Elemento | Descripción |
|----------|-------------|
| **Alert** | Resultado de una Analytics Rule |
| **Incident** | Agrupación de alertas relacionadas |
| **Entity** | Cuenta, host, IP, URL identificada |
| **Investigation graph** | Vista gráfica de entidades y relaciones |
| **Comments** | Notas del analista durante la investigación |
| **Tasks** | Checklist de pasos a seguir |

### Estados de un incidente:
- **New** → **Active** → **Closed** (True/False Positive, Benign)

---

## 🏗️ UEBA (User and Entity Behavior Analytics)

- Crea líneas base de comportamiento por usuario/entidad
- Genera **Insights** y **Anomalies** automáticamente
- Se integra con los incidentes de Sentinel
- Requiere habilitación explícita y sincronización con Azure AD

---

## 🗺️ MITRE ATT&CK en Sentinel

- Las Analytics Rules se mapean a tácticas/técnicas
- El **MITRE ATT&CK coverage** muestra qué técnicas tienes cubiertas
- Disponible en: `Sentinel → Threat Intelligence → MITRE ATT&CK`

---

## 💰 Costos y Licenciamiento (SC-200 relevant)

- Se cobra por **GB ingestado** al Log Analytics Workspace
- Hay un beneficio de **datos gratuitos** (primeros GB/día)
- Los datos de Microsoft 365 Defender tienen un **beneficio especial** de costo
- Las **Commitment Tiers** son más económicas para grandes volúmenes

---

## 🔗 Referencias

- [Microsoft Sentinel Docs](https://learn.microsoft.com/en-us/azure/sentinel/)
- [SC-200 Study Guide](https://learn.microsoft.com/en-us/certifications/exams/sc-200/)
- [Azure Sentinel GitHub (Community)](https://github.com/Azure/Azure-Sentinel)
