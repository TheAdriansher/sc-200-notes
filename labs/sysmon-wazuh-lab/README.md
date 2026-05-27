# 🧪 Lab: Detección de Tarea Programada Sospechosa con Sysmon + Wazuh

**MITRE ATT&CK:** T1053.005 — Scheduled Task/Job: Scheduled Task  
**Tácticas:** Persistencia (TA0003), Ejecución (TA0002)  
**Dificultad:** Intermedio  
**Tiempo estimado:** 45 minutos

---

## 🎯 Objetivo

Demostrar la diferencia en visibilidad de detección **con y sin Sysmon**, usando una tarea programada sospechosa como vector de persistencia. El lab prueba que Windows sin configuración adicional es prácticamente ciego ante este tipo de técnica.

---

## 🛠️ Requisitos

- Windows 10/11 (VM recomendado)
- Agente Wazuh instalado y conectado al manager
- Acceso de Administrador en el endpoint

---

## 📋 Escenario

Un atacante obtiene acceso inicial a un equipo Windows y crea una tarea programada con nombre legítimo que ejecuta PowerShell oculto con privilegios SYSTEM. Queremos ver si los logs nativos de Windows + Wazuh sin configuración adicional detectan esto, y qué cambia al agregar Sysmon.

---

## FASE 1 — El ANTES: Sin Sysmon

### Paso 1: Crear la tarea programada sospechosa

Abre `cmd.exe` como Administrador y ejecuta:

```cmd
schtasks /create /tn "WindowsUpdateHelper" /tr "powershell.exe -WindowStyle Hidden -Command whoami" /sc onlogon /ru SYSTEM
```

Esto simula persistencia real:
- Nombre legítimo: `WindowsUpdateHelper`
- Ejecuta PowerShell **oculto** al iniciar sesión
- Corre con privilegios **SYSTEM**

### Paso 2: Verificar que la tarea existe

```cmd
schtasks /query /tn "WindowsUpdateHelper"
```

### Paso 3: Buscar en Wazuh

Ve al dashboard de Wazuh y filtra eventos del endpoint en los últimos 15 minutos.

**Resultado esperado:** ⚠️ Pocas o ninguna alerta relacionada con la creación de la tarea.

### Paso 4: Buscar Event ID 4698 en el Visor de Eventos

`Visor de eventos → Windows Logs → Security → Filtrar por Event ID 4698`

**Resultado esperado:** ❌ Ningún evento. Windows no tiene habilitada la auditoría de tareas programadas por defecto.

### Limpieza

```cmd
schtasks /delete /tn "WindowsUpdateHelper" /f
```

---

## FASE 2 — Instalar y configurar Sysmon

### Paso 1: Descargar Sysmon

```
https://download.sysinternals.com/files/Sysmon.zip
```

Extrae en `C:\Tools\Sysmon\`

### Paso 2: Descargar la configuración de SwiftOnSecurity

```
https://github.com/SwiftOnSecurity/sysmon-config
```

Descarga `sysmonconfig-export.xml` y ponlo en `C:\Tools\Sysmon\`

### Paso 3: Instalar Sysmon

```cmd
cd C:\Tools\Sysmon
sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

Verifica:

```cmd
sc query sysmon64
```

Debe aparecer `RUNNING`.

### Paso 4: Configurar Wazuh para leer eventos de Sysmon

Edita `C:\Program Files (x86)\ossec-agent\ossec.conf` y agrega dentro de `<ossec_config>`:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Reinicia el agente:

```cmd
net stop wazuh
net start wazuh
```

---

## FASE 3 — El DESPUÉS: Con Sysmon

### Paso 1: Ejecutar la misma tarea sospechosa

```cmd
schtasks /create /tn "WindowsUpdateHelper" /tr "powershell.exe -WindowStyle Hidden -Command whoami" /sc onlogon /ru SYSTEM
```

### Paso 2: Buscar en Wazuh

Filtra eventos del endpoint en los últimos 15 minutos.

**Resultado esperado:** ✅ Múltiples alertas con telemetría completa:

| Regla Wazuh | Descripción | Nivel |
|-------------|-------------|-------|
| 92031 | Discovery activity executed | 3 |
| 92205 | PowerShell created executable in Windows root | 9 ⚠️ |
| 92021 | PowerShell used to delete files/directories | 3 |

### Paso 3: Revisar el detalle de la alerta en el Visor de Eventos

`Microsoft-Windows-Sysmon/Operational`

| Event ID | Qué muestra |
|----------|-------------|
| **ID 1** | Proceso schtasks.exe con línea de comandos completa, proceso padre, usuario, hash |
| **ID 11** | Archivo XML de la tarea creado en `C:\Windows\System32\Tasks\` |

### Limpieza

```cmd
schtasks /delete /tn "WindowsUpdateHelper" /f
sysmon64.exe -u force  # Solo si quieres desinstalar
```

---

## 📊 Resumen de Resultados

| | Sin Sysmon | Con Sysmon |
|---|---|---|
| Wazuh alertas | ❌ Pocas/ninguna | ✅ Alertas con contexto |
| Event ID 4698 | ❌ No se registra | — |
| Línea de comandos completa | ❌ | ✅ |
| Proceso padre visible | ❌ | ✅ |
| Hash del binario | ❌ | ✅ |
| Argumento `-WindowStyle Hidden` | ❌ | ✅ |

---

## 🔑 Lecciones Aprendidas

1. **Windows por defecto no tiene habilitada la auditoría de tareas programadas.** Sin Group Policy configurado, el Event ID 4698 no se genera.
2. **Sysmon proporciona visibilidad que los logs nativos no dan:** línea de comandos completa, proceso padre, hashes, y eventos de creación de archivos.
3. **Herramientas legítimas pueden ser usadas maliciosamente (LOLBins):** `schtasks.exe`, `powershell.exe` son herramientas nativas de Windows.
4. **La detección depende de la configuración del agente:** Wazuh necesita saber que debe leer el canal de Sysmon.

---

## 🔗 Referencias

- [MITRE T1053.005](https://attack.mitre.org/techniques/T1053/005/)
- [SwiftOnSecurity Sysmon Config](https://github.com/SwiftOnSecurity/sysmon-config)
- [Wazuh - Integrating Sysmon](https://documentation.wazuh.com/current/user-manual/capabilities/system-calls-monitoring/use-cases/monitoring-sysmon.html)
