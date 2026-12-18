# Fase 11: Canarios de Active Directory (AD-Canaries)

Objetivo: proyecto semestral de Ciberseguridad. Se despliegan objetos señuelo en el Active Directory de la [fase 9](09-laboratorio-windows-server.md) con [AirbusProtect/AD-Canaries](https://github.com/AirbusProtect/AD-Canaries) y se detecta en el Wazuh de la [fase 10](10-wazuh.md) a quien los lea. La pregunta guía: ¿puede un defensor detectar el reconocimiento de AD sin generar miles de eventos al día, y qué se le escapa?

| Dato | Valor |
|---|---|
| Herramienta | AirbusProtect/AD-Canaries, commit `17d75e4` |
| Controlador de dominio | VM 103 `winserver` (`192.168.1.53`), dominio `empresa.local` |
| SIEM | VM 104 `wazuh` (`192.168.1.54`) |
| Equipo del "atacante" | VM 105 `win10-cliente` (`192.168.1.55`, Windows 10 en el dominio) y VM 106 `kali` (`192.168.1.56`) |
| Cuentas de prueba | Tres usuarios normales del dominio, aquí `user1`, `user2` y `user3` |
| Canarios | 5, dentro de un contenedor bajo `OU=IT` |

**Resultado:** sí, con matices. Una enumeración amplia (AdFind, bloodhound-python, búsqueda ADSI de todo el dominio) genera unos pocos eventos y una alerta de nivel 12 atribuida a la sesión y a la IP de origen. Se escapan las consultas dirigidas a un objeto ya conocido y la enumeración SAMR (`net user /domain`) queda por debajo del umbral.

## Por qué así

| Decisión | Motivo |
|---|---|
| Canarios en vez de auditar todo el directorio | Auditar cada lectura de AD genera miles de eventos al día. Con canarios solo se registran las lecturas de 5 objetos que nadie legítimo necesita |
| Contenedor bajo `OU=IT` llamado "Respaldos" | Un atacante busca primero cuentas de servicio, servidores de respaldo y plantillas de certificados; ahí es creíble |
| Lista CDB en Wazuh en vez de una regla por GUID | Añadir o quitar un canario es editar una línea, sin tocar las reglas |
| Exclusiones por SID, no por nombre | Excluir todas las cuentas que terminan en `$` dejaría ciego al defensor ante un atacante con SYSTEM en un equipo del dominio |

## 1. Cómo funciona un canario

El script aplica cuatro controles a cada objeto señuelo:

| Control | Qué hace el script | Efecto |
|---|---|---|
| DACL | ACE **Deny GenericAll** para Everyone (`S-1-1-0`) | Nadie puede leer sus atributos; la lectura falla |
| Herencia | `SetAccessRuleProtection($true,$false)` | Corta los permisos heredados de la OU; solo queda el Deny |
| Propietario | Domain Admins | Conserva el derecho de cambiar la DACL y permite el retiro |
| SACL | Auditoría de ReadProperty, éxito y fallo, para Everyone | Cada intento de lectura queda registrado |

Cada lectura genera un evento **4662** con `ObjectServer = DS`, `ObjectName = %{GUID del canario}` y *Audit Failure*. El `SubjectLogonId` del 4662 coincide con el `TargetLogonId` del 4624 (inicio de sesión por red) de esa misma sesión, que da la IP de origen. Esa unión es la base de la atribución.

## 2. Revisión del script

El script (512 líneas, en UTF-16) hace lo que promete, pero tiene defectos que conviene conocer antes de ejecutarlo:

| Defecto | Dónde | Consecuencia |
|---|---|---|
| `New-ADObject` recibe solo `Name`, `Path` y `Type` | `CreateCanary` | La descripción y los atributos del JSON se ignoran; los canarios quedan sin descripción y con un `sAMAccountName` aleatorio (`$E31000-…`) que los delata |
| El DN se arma con `CN=` también para una OU, y una OU no puede vivir en un contenedor (`possSuperiors`) | `CreateCanary` | El canario de tipo OU es imposible en esta estructura |
| `ProtectedFromAccidentalDeletion = $False` | `CreateCanary` | Cualquier administrador puede borrar un canario sin aviso |
| El CSV de salida lleva encabezado | `DeployCanaries` | Contradice la documentación; una importación ciega carga una fila basura |
| Durante `-Revert`, el propietario pasa a **Everyone** antes de quitar el Deny | `RemoveDenyAllOnCanary` | Ventana en la que cualquier usuario autenticado podría cambiar la DACL |
| `$ErrorActionPreference = "Inquire"` y sin rollback | Todo el script | Un fallo a mitad deja objetos a medio configurar: snapshot de la VM antes de ejecutarlo |

## 3. Auditoría del dominio

```powershell
auditpol /get /subcategory:"Directory Service Access"   # Success and Failure
.\ADCanaries.ps1 -AuditSACLs                              # revisa la SACL del dominio, no cambia nada
```

## 4. Despliegue

En el DC, en `C:\ADCanaries`:

```powershell
.\ADCanaries.ps1 -Deploy -Config .\canaries.json -Output .\canaries.csv
Import-Csv .\canaries.csv | Format-Table
```

| Canario | Tipo |
|---|---|
| `svc_backup_adm` | user |
| `SRV-BACKUP01` | computer |
| `GG_Backup_Operators` | group |
| `Politica_Respaldos` | domainPolicy |
| `Plantilla_VPN_Usuarios` | pKICertificateTemplate |

Los GUID salen en `canaries.csv` y no se publican aquí: con ellos cualquiera sabría qué objetos evitar.

Lo que se observó al desplegar:

- El propio despliegue genera 4662 de *éxito* del administrador: ruido esperado (regla 100402).
- `Get-ADObject -Filter *` sobre la OU no devuelve el contenedor (con el Deny no se puede evaluar `objectClass`), pero ADUC sí muestra su nombre.

## 5. Wazuh

### Los archivos `archives` no se llenaban

`ossec.conf` tenía `<logall>` y `<logall_json>` declarados dos veces, la segunda en `no`, que anulaba la primera. Se borraron las líneas duplicadas (con copia del archivo) y se reinició el manager. `logall` se activó solo para la validación: llena el disco rápido.

### Lista CDB

`/var/ossec/etc/lists/ad-canaries` (propietario `wazuh:wazuh`, modo `660`), una línea por canario con la clave tal como llega en `objectName`:

```
%{<GUID>}:svc_backup_adm
%{<GUID>}:SRV-BACKUP01
...
```

Registrada en `ossec.conf`, dentro de `<ruleset>`:

```xml
<list>etc/lists/ad-canaries</list>
```

### Reglas

En `/var/ossec/etc/rules/local_rules.xml`:

```xml
<group name="windows,ad_canaries,">
  <rule id="100400" level="5">
    <if_sid>60104</if_sid>
    <field name="win.system.eventID">^4662$</field>
    <field name="win.eventdata.objectServer">^DS$</field>
    <list field="win.eventdata.objectName" lookup="match_key">etc/lists/ad-canaries</list>
    <description>AD-Canary: lectura denegada de canario $(win.eventdata.objectName) por $(win.eventdata.subjectUserName) (LogonId $(win.eventdata.subjectLogonId))</description>
    <mitre><id>T1087.002</id><id>T1069.002</id><id>T1018</id></mitre>
  </rule>
  <rule id="100401" level="0">
    <if_sid>100400</if_sid>
    <field name="win.eventdata.subjectUserSid">^S-1-5-18$</field>
    <description>AD-Canary: acceso de SYSTEM del DC (ruido interno excluido)</description>
  </rule>
  <rule id="100402" level="3">
    <if_sid>100400</if_sid>
    <field name="win.eventdata.subjectUserSid">-500$</field>
    <description>AD-Canary: acceso del administrador de despliegue (ruido esperado)</description>
  </rule>
  <rule id="100403" level="12" frequency="3" timeframe="120" ignore="300">
    <if_matched_sid>100400</if_matched_sid>
    <same_field>win.eventdata.subjectLogonId</same_field>
    <description>AD-Canary: ENUMERACION de Active Directory por $(win.eventdata.subjectUserName) (LogonId $(win.eventdata.subjectLogonId))</description>
    <mitre><id>T1087.002</id></mitre>
  </rule>
</group>
```

| Regla | Nivel | Para qué |
|---|---|---|
| 100400 | 5 | Lectura denegada de un canario (hija de 60104, *Windows audit failure event*) |
| 100401 | 0 | Silencia al SYSTEM del DC |
| 100402 | 3 | Administrador de despliegue (SID `-500`) |
| 100403 | 12 | 3 lecturas de la misma sesión en 2 minutos: enumeración |

`sudo /var/ossec/bin/wazuh-control restart` y comprobar que el manager arranca sin errores en `/var/ossec/logs/ossec.log`.

### Validación

`wazuh-logtest` **no sirve** para eventos de Windows: los decodifica como JSON plano, sin la ubicación *EventChannel*, y caen en la regla 1002. Se validó en vivo, con un script propio (`~/canary.sh <usuario> HH:MM`) que filtra `alerts.json` por usuario y hora y cuenta las alertas AD-Canary.

En el panel web (Threat Hunting → Events, índice `wazuh-alerts-*`):

```
rule.groups: "ad_canaries" and data.win.eventdata.subjectUserName: "<usuario>"
```

## 6. Escenarios

Siempre desde una cuenta normal del dominio (`runas /user:EMPRESA\<usuario> …`), simulando credenciales robadas.

| # | Herramienta | Origen | 100400 | 100403 | Resultado |
|---|---|---|---|---|---|
| 1 | AdFind, `objectclass=*` (282 objetos) | Windows 10 | 4 | 1 | Detectado, 5 de 5 canarios |
| 2 | SharpHound | Windows 10 | — | — | Bloqueado por Defender y AMSI antes de consultar el DC |
| 2b | bloodhound-python `-c DCOnly` | Kali | 4 | 1 | Detectado, 3 de 5 canarios (usuario, grupo y equipo) |
| 7 | `net user /domain` | Windows 10 | 2 | 0 | Parcial: SAMR solo enumera cuentas y no llega al umbral |
| 8 | `[adsisearcher]'(sAMAccountName=<usuario>)'` | Windows 10 | 0 | 0 | No detectado: no toca ningún canario (0 eventos 4662 en el DC) |
| 11 | Despliegue por el administrador | DC | sí | — | Ruido clasificado (100402, nivel 3) |
| — | `[adsisearcher]'(objectClass=*)'` | Windows 10 | 4 | 1 | Detectado |
| — | AdFind dos veces seguidas | Windows 10 | 4 + 5 | 1 + 0 | La segunda sesión no generó la alerta de nivel 12 (ver hallazgos) |

Escenarios 3–6, 9 y 10 (ADRecon, PywerView, Rubeus, Certipy, enumeración de GPO): pendientes.

## 7. Atribución

Ejemplo real (búsqueda ADSI de todo el dominio):

| Hora | Fuente | Evento |
|---|---|---|
| 20:23:07 | Windows 10, Sysmon 1 | `runas` abre `powershell.exe` con la cuenta de prueba |
| 20:24:43 | Windows 10, Sysmon 3 | `powershell.exe` → DC, puerto 389 (LDAP) |
| ~20:24 | DC, 4624 | Logon tipo 3, Kerberos, IP del equipo Windows 10, `WorkstationName` vacío |
| ~20:26 | DC, 4662 ×5 | Lecturas denegadas de canarios, mismo `SubjectLogonId` |
| 20:26:31 | Wazuh | Alerta 100403, nivel 12 |

En el DC, el 4624 de una sesión a partir del LogonId de la alerta:

```powershell
$id = 0x1f8d1c9b
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4624;StartTime=(Get-Date).AddHours(-2)} |
  Where-Object { $_.Properties[7].Value -eq $id } |
  Select-Object TimeCreated, @{n='Usuario';e={$_.Properties[5].Value}}, @{n='Tipo';e={$_.Properties[8].Value}},
                @{n='Auth';e={$_.Properties[10].Value}}, @{n='IP';e={$_.Properties[18].Value}}
```

ADSI reutilizó la conexión LDAP ya abierta: durante la enumeración no hubo un Sysmon 3 nuevo. La unión fiable es el LogonId, no la conexión.

## 8. Hallazgos

- **`ignore` es global.** `ignore="300"` silencia la regla 100403 entera durante 5 minutos, no solo para el LogonId que la disparó. AdFind lanzado dos veces con 10 s de diferencia: la segunda sesión leyó los 5 canarios y solo dejó alertas de nivel 5. Un segundo atacante dentro de esa ventana pasaría desapercibido.
- **Consultas dirigidas.** Quien pregunta por un nombre que ya conoce nunca toca un canario.
- **SAMR.** `net user /domain` solo toca los canarios de tipo cuenta (2 de 5) y no llega a 3.
- **Canarios de política y plantilla.** Solo los leen herramientas que consultan esas clases; los de usuario, grupo y equipo rinden más.
- **El endpoint actúa antes.** Defender borró SharpHound al descargarlo y, aun en una carpeta excluida, AMSI bloqueó la carga en memoria de sus librerías (`BadImageFormatException`, HRESULT `0x800700E1`). ManageEngine marcó AdFind.exe, pero sin impedir la consulta. El atacante cambió a bloodhound-python desde Kali, y ahí solo los canarios lo vieron.
- **Kerberos sin nombre de equipo.** El 4624 con Kerberos deja `WorkstationName` vacío: la IP es la única pista. Kali conectó al DC por IPv6, así que la atribución debe buscar IPv4 e IPv6.
- **Canarios reconocibles.** Sin descripción, con `sAMAccountName` aleatorio y un contenedor que no se puede abrir, un atacante cuidadoso puede identificarlos.

Higiene del dominio encontrada de paso: `krbtgt` y casi todos los usuarios están en *Remote Desktop Users*, y la cuenta de una prueba de persistencia anterior sigue existiendo.

## Prueba

- `auditpol` con *Directory Service Access* en éxito y fallo ✅
- 5 canarios desplegados y visibles en `canaries.csv` ✅
- Lista CDB cargada y reglas 100400–100403 activas en Wazuh ✅
- Enumeración amplia → alerta 100403, nivel 12, con usuario y LogonId ✅
- Consulta dirigida → 0 alertas y 0 eventos 4662 (control negativo) ✅
- Despliegue del administrador → 100402, nivel 3 ✅
- Atribución LogonId → 4624 → IP → Sysmon ✅

## Pendiente

- Escenarios 3–6, 9 y 10.
- Bajar `ignore` de la regla 100403 (por ejemplo, a 30 s) y volver a probar dos sesiones seguidas.
- Regla de nivel 10 para una sola lectura de `GG_Backup_Operators` o `Plantilla_VPN_Usuarios`, sin esperar al umbral.
- Retiro: `.\ADCanaries.ps1 -Revert -Config .\canaries.json` y comprobar con `Get-ADObject -SearchBase "OU=IT,DC=empresa,DC=local" -Filter *`.
- Quitar la lista CDB y las reglas, o dejarlas comentadas.
- Volver a apagar `logall` en Wazuh.
- Sacar `krbtgt` de *Remote Desktop Users*, dejar en ese grupo solo a quien lo necesite y borrar la cuenta de la prueba de persistencia.
- Limpiar las credenciales guardadas con `runas /savecred` en el cliente Windows.
