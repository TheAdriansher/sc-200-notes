# 📋 Playbook: Respuesta a Incidente de Phishing

**MITRE ATT&CK:** T1566 — Phishing  
**Severidad:** Alta  
**Tiempo de respuesta objetivo (MTTR):** < 4 horas

---

## 🚦 Criterios de Activación

Este playbook se activa cuando:
- Un usuario reporta un correo sospechoso
- Microsoft Defender for Office 365 genera una alerta de phishing
- Se detecta un clic en una URL marcada como maliciosa
- Un usuario reporta que ingresó credenciales en un sitio sospechoso

---

## FASE 1 — Contención Inicial (0-30 min)

### 1.1 Verificar si el correo llegó a otros usuarios

En Microsoft Sentinel / Defender:

```kql
EmailEvents
| where NetworkMessageId == "ID_DEL_CORREO"
| distinct RecipientEmailAddress, DeliveryAction
```

O en el portal de Defender for Office 365: `Threat Explorer → buscar por subject o sender`

### 1.2 Eliminar el correo de todos los buzones afectados

```powershell
# Requiere permisos de Search & Purge en Compliance Center
New-ComplianceSearchAction -SearchName "PhishingRemoval" -Purge -PurgeType HardDelete
```

O desde el portal: `Security Center → Email & Collaboration → Threat Explorer → Take Action → Delete`

### 1.3 Bloquear el dominio/IP del remitente

En Exchange Online:
- `Security Center → Policies → Anti-spam → Block list`
- Agregar dominio remitente y/o IP

---

## FASE 2 — Investigación (30 min - 2 horas)

### 2.1 ¿Alguien hizo clic en el link?

```kql
EmailUrlInfo
| where NetworkMessageId == "ID_DEL_CORREO"
| join kind=inner (
    UrlClickEvents
    | where Url has "dominio-malicioso.com"
) on Url
| project TimeGenerated, AccountUpn, Url, ActionType
```

### 2.2 ¿Alguien ingresó credenciales? (Entra ID Protection)

Revisar en Azure AD:
- Sign-in logs del usuario afectado en las últimas 24h
- Verificar si hay sign-ins desde IPs o ubicaciones inusuales

```kql
SigninLogs
| where UserPrincipalName == "usuario@dominio.com"
| where TimeGenerated > ago(24h)
| project TimeGenerated, IPAddress, Location, AppDisplayName, ResultType, RiskLevelDuringSignIn
```

### 2.3 Analizar el adjunto (si hay uno)

- Subir hash SHA256 a VirusTotal: https://www.virustotal.com
- Revisar en Defender: `Device Inventory → buscar hash`
- Verificar si se ejecutó en algún endpoint

```kql
DeviceProcessEvents
| where SHA256 == "HASH_DEL_ARCHIVO"
| project TimeGenerated, DeviceName, FileName, ProcessCommandLine
```

---

## FASE 3 — Erradicación

### 3.1 Si hay credenciales comprometidas

- [ ] Resetear contraseña del usuario afectado inmediatamente
- [ ] Revocar todas las sesiones activas:
  ```powershell
  Revoke-AzureADUserAllRefreshToken -ObjectId "USER_ID"
  ```
- [ ] Confirmar usuario como comprometido en Entra ID Protection
- [ ] Revisar si el atacante agregó métodos de MFA o apps OAuth

### 3.2 Si hay malware ejecutado

- [ ] Aislar el endpoint: `Defender XDR → Device page → Isolate device`
- [ ] Iniciar investigación forense / Live Response
- [ ] Verificar persistencia (tareas programadas, registro, servicios)

### 3.3 Bloquear IOCs en todo el entorno

- Agregar URL/dominio a Custom Indicators en Defender
- Agregar hash del adjunto como indicador comprometido

---

## FASE 4 — Recuperación y Documentación

### 4.1 Comunicación al usuario

Notificar al usuario afectado:
- Que se tomaron medidas
- Que cambie contraseñas de servicios personales si usó la misma
- Capacitación de phishing awareness

### 4.2 Documentar el incidente

- Cronología del ataque
- IOCs identificados (sender, URL, hash, IP)
- Usuarios afectados
- Acciones tomadas
- Lecciones aprendidas

### 4.3 Mejoras post-incidente

- [ ] ¿El correo pasó los filtros? Revisar políticas de anti-phishing
- [ ] ¿Se puede agregar una regla de detección en Sentinel?
- [ ] ¿Se informó el dominio malicioso a Microsoft?

---

## 📊 Checklist Rápida

| Acción | Responsable | Estado |
|--------|-------------|--------|
| Identificar usuarios afectados | SOC L1 | ☐ |
| Eliminar correo de buzones | SOC L1 | ☐ |
| Bloquear remitente/dominio | SOC L1 | ☐ |
| Verificar clics en URL | SOC L2 | ☐ |
| Revisar sign-ins del usuario | SOC L2 | ☐ |
| Resetear contraseña (si comprometida) | IAM/SOC | ☐ |
| Revocar sesiones activas | IAM/SOC | ☐ |
| Aislar endpoint (si hay malware) | SOC L2 | ☐ |
| Documentar y cerrar ticket | SOC L1 | ☐ |

---

## 🔗 Referencias

- [Microsoft - Investigate phishing attacks](https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-phishing)
- [MITRE T1566](https://attack.mitre.org/techniques/T1566/)
