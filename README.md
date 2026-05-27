# 🛡️ SC-200: Microsoft Security Operations Analyst — Study Repository

![Status](https://img.shields.io/badge/Status-En%20progreso-yellow?style=flat-square)
![Cert](https://img.shields.io/badge/Certificación-SC--200-0078D4?style=flat-square&logo=microsoft)
![KQL](https://img.shields.io/badge/KQL-Queries-blue?style=flat-square)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-red?style=flat-square)

Repositorio personal de estudio para la certificación **SC-200: Microsoft Security Operations Analyst**. Contiene queries KQL para Microsoft Sentinel, reglas de detección, labs documentados, playbooks de respuesta a incidentes y notas de estudio.

> 💡 Si algo te es útil, dale ⭐ al repo. Si encuentras un error o quieres contribuir, abre un Issue.

---

## 📁 Contenido

| Carpeta | Descripción |
|---------|-------------|
| [`kql-queries/`](./kql-queries/) | Queries KQL organizadas por táctica MITRE ATT&CK |
| [`analytics-rules/`](./analytics-rules/) | Reglas de Sentinel exportadas en formato ARM/JSON |
| [`workbooks/`](./workbooks/) | Workbooks de Sentinel exportados |
| [`labs/`](./labs/) | Labs documentados con capturas y paso a paso |
| [`microsoft-graph-api/`](./microsoft-graph-api/) | Queries y scripts usando Microsoft Graph |
| [`incident-response-playbooks/`](./incident-response-playbooks/) | Playbooks de respuesta a incidentes |
| [`study-notes/`](./study-notes/) | Notas por dominio del examen SC-200 |

---

## 🎯 Dominios del SC-200

| Dominio | % del Examen | Estado |
|---------|-------------|--------|
| Mitigate threats using Microsoft Defender XDR | ~25% | 🔄 En progreso |
| Mitigate threats using Microsoft Sentinel | ~50% | 🔄 En progreso |
| Mitigate threats using Microsoft Defender for Cloud | ~25% | ⏳ Pendiente |

---

## 🔍 KQL Queries — Índice rápido

### Persistencia (MITRE TA0003)
- [Detección de Tareas Programadas Sospechosas](./kql-queries/persistence/scheduled-tasks-detection.kql) — T1053
- [Claves de Registro Run/RunOnce](./kql-queries/persistence/registry-run-keys.kql) — T1547.001

### Movimiento Lateral (MITRE TA0008)
- [Pass-the-Hash](./kql-queries/lateral-movement/pass-the-hash.kql) — T1550.002
- [Uso de PsExec / herramientas de administración remota](./kql-queries/lateral-movement/remote-admin-tools.kql) — T1021

### Acceso Inicial (MITRE TA0001)
- [Indicadores de Phishing en correo](./kql-queries/initial-access/phishing-email-indicators.kql) — T1566
- [Inicio de sesión desde IP anónima/TOR](./kql-queries/initial-access/anonymous-signin.kql) — T1078

### Evasión de Defensa (MITRE TA0005)
- [Powershell con encoding sospechoso](./kql-queries/defense-evasion/powershell-encoded-commands.kql) — T1027
- [Borrado de logs de eventos](./kql-queries/defense-evasion/event-log-clearing.kql) — T1070.001

### Exfiltración (MITRE TA0010)
- [Transferencia inusual de datos](./kql-queries/exfiltration/unusual-data-transfer.kql) — T1041

---

## 🧪 Labs

- [**Sysmon + Wazuh: Detección de Tarea Programada Sospechosa**](./labs/sysmon-wazuh-lab/README.md) — Antes/después de instalar Sysmon. MITRE T1053.

---

## 📊 Microsoft Graph API

Scripts y queries para interactuar con Microsoft Graph desde una perspectiva de SecOps: listar sign-ins riesgosos, consultar alertas de Defender, revisar MFA, etc.

---

## 📖 Notas de Estudio

- [Microsoft Sentinel — Conceptos Clave](./study-notes/sentinel-conceptos.md)
- [KQL — Referencia Rápida](./study-notes/kql-referencia-rapida.md)
- [MITRE ATT&CK — Tácticas relevantes para SC-200](./study-notes/mitre-tacticas.md)

---

## 🔗 Recursos Útiles

- [Microsoft Learn — SC-200](https://learn.microsoft.com/en-us/certifications/exams/sc-200/)
- [Microsoft Sentinel GitHub](https://github.com/Azure/Azure-Sentinel)
- [KQL Quick Reference](https://learn.microsoft.com/en-us/azure/data-explorer/kql-quick-reference)
- [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/)
- [Defender XDR Advanced Hunting Schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-schema-tables)

---

*En constante actualización durante el proceso de estudio.*
