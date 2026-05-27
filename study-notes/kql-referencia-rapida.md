# KQL — Referencia Rápida para SC-200

Kusto Query Language (KQL) es el lenguaje usado en Microsoft Sentinel, Defender XDR (Advanced Hunting) y Azure Monitor.

---

## 🏗️ Estructura básica de una query

```kql
NombreTabla
| where TimeGenerated > ago(7d)          // Filtro de tiempo
| where Campo == "valor"                  // Filtro de campo
| extend NuevoCampo = expresion          // Crear columna nueva
| summarize Count = count() by Campo     // Agrupar/agregar
| project Campo1, Campo2, NuevoCampo    // Seleccionar columnas
| order by TimeGenerated desc            // Ordenar
| limit 100                              // Limitar resultados
```

---

## 📅 Filtros de tiempo

```kql
| where TimeGenerated > ago(1h)     // Última hora
| where TimeGenerated > ago(7d)     // Últimos 7 días
| where TimeGenerated > ago(30d)    // Últimos 30 días
| where TimeGenerated between (datetime(2024-01-01) .. datetime(2024-01-31))
| where TimeGenerated > startofday(now())  // Hoy
```

---

## 🔍 Operadores de filtro (where)

```kql
| where Campo == "valor"           // Igual (case sensitive)
| where Campo =~ "valor"           // Igual (case INsensitive)
| where Campo != "valor"           // Diferente
| where Campo has "substring"      // Contiene (case insensitive)
| where Campo contains "substring" // Contiene (case sensitive)
| where Campo startswith "prefix"
| where Campo endswith "suffix"
| where Campo matches regex @"\d{4}"  // Expresión regular
| where Campo in ("val1", "val2")  // En lista
| where Campo !in ("val1", "val2") // No en lista
| where Campo has_any ("val1", "val2")  // Tiene alguno de
| where isnotempty(Campo)          // No vacío
| where isnull(Campo)              // Es null
```

---

## 📊 Agregaciones (summarize)

```kql
| summarize count()                         // Total de filas
| summarize Count = count() by Campo       // Contar por campo
| summarize dcount(Campo)                   // Valores únicos
| summarize sum(BytesSent)                  // Suma
| summarize avg(Duration)                   // Promedio
| summarize min(TimeGenerated)              // Mínimo
| summarize max(TimeGenerated)              // Máximo
| summarize make_set(Campo)                 // Conjunto de valores únicos
| summarize make_list(Campo)                // Lista de valores
| summarize arg_max(TimeGenerated, *)       // Fila con valor máximo
| summarize Count = count() by bin(TimeGenerated, 1h)  // Agrupar por intervalo de tiempo
```

---

## 🔗 Joins

```kql
// Inner join: solo filas que coinciden en ambas tablas
TablaA
| join kind=inner TablaB on CampoComun

// Left outer join: todas las filas de A, coincidencias de B
TablaA
| join kind=leftouter TablaB on CampoComun

// Anti join: filas de A que NO tienen coincidencia en B
TablaA
| join kind=leftanti TablaB on CampoComun

// Ejemplo práctico:
DeviceProcessEvents
| where FileName =~ "schtasks.exe"
| join kind=inner (
    DeviceNetworkEvents
    | where RemotePort == 443
) on DeviceId
```

---

## 🧮 Funciones útiles

```kql
// Strings
| extend Lower = tolower(Campo)
| extend Upper = toupper(Campo)
| extend Length = strlen(Campo)
| extend Sub = substring(Campo, 0, 10)
| extend Parts = split(Campo, "\\")           // Dividir por delimitador
| extend Extracted = extract(@"(\w+\.exe)", 1, Campo)  // Regex extract

// Tiempo
| extend Hour = datetime_part("Hour", TimeGenerated)
| extend Day = datetime_part("DayOfWeek", TimeGenerated)
| extend DateOnly = bin(TimeGenerated, 1d)

// Conversión
| extend AsInt = toint(Campo)
| extend AsString = tostring(Campo)
| extend AsDouble = todouble(Campo)

// Condicional
| extend Result = iff(Campo > 100, "Alto", "Bajo")
| extend Category = case(
    Campo < 10, "Bajo",
    Campo < 50, "Medio",
    "Alto"
  )
```

---

## 📋 Tablas principales para SC-200

### Microsoft Sentinel / Azure AD
| Tabla | Contenido |
|-------|-----------|
| `SigninLogs` | Inicios de sesión de Azure AD |
| `AADNonInteractiveUserSignInLogs` | Sign-ins no interactivos |
| `AuditLogs` | Actividad administrativa en Azure AD |
| `SecurityAlert` | Alertas generadas en Sentinel |
| `SecurityIncident` | Incidentes de Sentinel |
| `ThreatIntelligenceIndicator` | IOCs de threat intelligence |
| `Syslog` | Logs de sistemas Linux |
| `CommonSecurityLog` | Formato CEF (firewalls, proxies) |

### Defender XDR (Advanced Hunting)
| Tabla | Contenido |
|-------|-----------|
| `DeviceProcessEvents` | Procesos creados |
| `DeviceNetworkEvents` | Conexiones de red |
| `DeviceFileEvents` | Operaciones de archivos |
| `DeviceRegistryEvents` | Cambios en el registro |
| `DeviceLogonEvents` | Inicios de sesión locales |
| `DeviceAlertEvents` | Alertas de Defender |
| `EmailEvents` | Correos (Defender for Office) |
| `EmailAttachmentInfo` | Adjuntos de correo |
| `EmailUrlInfo` | URLs en correos |
| `IdentityLogonEvents` | Logons con contexto de identidad |

### Windows Security Events
| Event ID | Descripción |
|----------|-------------|
| 4624 | Logon exitoso |
| 4625 | Logon fallido |
| 4648 | Logon con credenciales explícitas |
| 4672 | Privilegios especiales asignados |
| 4688 | Nuevo proceso creado |
| 4698 | Tarea programada creada |
| 4720 | Usuario creado |
| 4728 | Miembro agregado a grupo privilegiado |
| 7045 | Nuevo servicio instalado |
| 1102 | Log de auditoría borrado |

---

## 💡 Tips para el examen SC-200

1. **`has` vs `contains`:** `has` es más rápido (busca términos completos), `contains` busca substrings. Preferir `has` cuando sea posible.
2. **`=~` para case-insensitive:** Siempre usar `=~` al comparar nombres de procesos o usuarios.
3. **`ago()` para rangos de tiempo:** Más legible que escribir fechas manuales.
4. **`extend` antes de `where`:** Si necesitas filtrar por un campo calculado, créalo primero con `extend`.
5. **`dcount()` para unicidad:** Usar para detectar "¿cuántos equipos únicos vio este proceso?".
