# 🔍 KQL Queries

Queries KQL organizadas por táctica MITRE ATT&CK, listas para usar en **Microsoft Sentinel** y **Defender XDR (Advanced Hunting)**.

## Convención de cada archivo

Cada archivo `.kql` incluye un header con:
- **Tabla(s):** Dónde ejecutar la query
- **MITRE:** Técnica/Sub-técnica
- **Táctica:** Fase del ataque
- **Descripción:** Qué detecta y cómo

## Estructura

```
kql-queries/
├── persistence/          # TA0003
│   ├── scheduled-tasks-detection.kql
│   └── registry-run-keys.kql
├── lateral-movement/     # TA0008
│   ├── pass-the-hash.kql
│   └── remote-admin-tools.kql
├── initial-access/       # TA0001
│   ├── phishing-email-indicators.kql
│   └── anonymous-signin.kql
├── defense-evasion/      # TA0005
│   ├── powershell-encoded-commands.kql
│   └── event-log-clearing.kql
└── exfiltration/         # TA0010
    └── unusual-data-transfer.kql
```

## ⚠️ Nota importante

Las queries usan **valores de umbral** (ej. `> 500 MB`, `> 3 intentos`) que debes ajustar según el comportamiento normal de tu entorno para reducir falsos positivos.
