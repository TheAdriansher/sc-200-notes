# Microsoft Graph API para Security Operations

Scripts y queries para interactuar con Microsoft Graph desde una perspectiva de SecOps.  
Útil para automatizar investigaciones, consultar alertas de Defender, revisar usuarios de riesgo, etc.

## Autenticación

Necesitas un App Registration en Azure AD con los permisos correspondientes o usar Graph Explorer con tu cuenta.

**Graph Explorer:** https://developer.microsoft.com/en-us/graph/graph-explorer

---

## 🔍 Queries de Seguridad

### 1. Listar alertas de seguridad activas (Microsoft Defender)

```http
GET https://graph.microsoft.com/v1.0/security/alerts_v2?$filter=status eq 'active'&$orderby=createdDateTime desc&$top=50
```

**Permisos requeridos:** `SecurityAlert.Read.All`

---

### 2. Usuarios con riesgo alto (Entra ID Protection)

```http
GET https://graph.microsoft.com/v1.0/identityProtection/riskyUsers?$filter=riskLevel eq 'high'&$select=userPrincipalName,riskLevel,riskState,riskLastUpdatedDateTime
```

**Permisos requeridos:** `IdentityRiskyUser.Read.All`

---

### 3. Eventos de riesgo de inicio de sesión recientes

```http
GET https://graph.microsoft.com/v1.0/identityProtection/riskDetections?$filter=riskLevel eq 'high'&$orderby=activityDateTime desc&$top=20
```

**Permisos requeridos:** `IdentityRiskEvent.Read.All`

---

### 4. Sign-ins fallidos de un usuario específico

```http
GET https://graph.microsoft.com/v1.0/auditLogs/signIns?$filter=userPrincipalName eq 'usuario@dominio.com' and status/errorCode ne 0&$orderby=createdDateTime desc&$top=30
```

**Permisos requeridos:** `AuditLog.Read.All`

---

### 5. Usuarios sin MFA configurado

```http
GET https://graph.microsoft.com/v1.0/reports/authenticationMethods/userRegistrationDetails?$filter=isMfaRegistered eq false
```

**Permisos requeridos:** `UserAuthenticationMethod.Read.All`

---

### 6. Aplicaciones con permisos de alto privilegio (OAuth)

```http
GET https://graph.microsoft.com/v1.0/servicePrincipals?$filter=tags/any(t:t eq 'WindowsAzureActiveDirectoryIntegratedApp')&$select=displayName,appId,oauth2PermissionScopes,keyCredentials
```

---

## 🐍 Script Python — Consultar usuarios de riesgo

```python
import requests
import json

# Requiere token de acceso obtenido via MSAL o az cli:
# az account get-access-token --resource https://graph.microsoft.com

TOKEN = "Bearer TU_TOKEN_AQUI"

headers = {
    "Authorization": TOKEN,
    "Content-Type": "application/json"
}

def get_risky_users(risk_level="high"):
    url = f"https://graph.microsoft.com/v1.0/identityProtection/riskyUsers?$filter=riskLevel eq '{risk_level}'"
    response = requests.get(url, headers=headers)
    data = response.json()
    
    print(f"\n{'='*60}")
    print(f"Usuarios con riesgo {risk_level.upper()}")
    print(f"{'='*60}")
    
    for user in data.get("value", []):
        print(f"Usuario : {user['userPrincipalName']}")
        print(f"Riesgo  : {user['riskLevel']} | Estado: {user['riskState']}")
        print(f"Última actualización: {user['riskLastUpdatedDateTime']}")
        print("-" * 40)
    
    return data.get("value", [])

if __name__ == "__main__":
    get_risky_users("high")
    get_risky_users("medium")
```

---

## 📋 Permisos necesarios por caso de uso

| Caso de uso | Permiso de Microsoft Graph |
|-------------|---------------------------|
| Leer alertas de Defender | `SecurityAlert.Read.All` |
| Gestionar alertas | `SecurityAlert.ReadWrite.All` |
| Ver usuarios de riesgo | `IdentityRiskyUser.Read.All` |
| Confirmar usuario comprometido | `IdentityRiskyUser.ReadWrite.All` |
| Ver sign-in logs | `AuditLog.Read.All` |
| Ver eventos de riesgo | `IdentityRiskEvent.Read.All` |
| Ver métodos de autenticación | `UserAuthenticationMethod.Read.All` |

---

## 🔗 Referencias

- [Microsoft Graph Security API](https://learn.microsoft.com/en-us/graph/api/resources/security-api-overview)
- [Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer)
- [Identity Protection API](https://learn.microsoft.com/en-us/graph/api/resources/identityprotection-overview)
