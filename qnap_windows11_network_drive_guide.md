# Guía sencilla: mapear una unidad de red de un NAS QNAP en Windows 11 Pro

## 1. Qué significa “mapear una unidad de red”

Mapear una unidad de red significa hacer que una carpeta compartida del NAS aparezca en Windows como si fuera un disco más.

Por ejemplo:

```text
Este equipo
├── Disco local (C:)
├── Datos NAS (Z:)
```

La unidad `Z:` realmente no está dentro del ordenador. Es una carpeta del NAS accesible por red.

---

## 2. Qué necesitas antes de empezar

Antes de tocar Windows, conviene tener estos datos:

| Dato | Ejemplo | Comentario |
|---|---:|---|
| IP del NAS | `192.168.1.50` | Es lo más fiable |
| Nombre del NAS | `QNAP-OFICINA` | Cómodo, pero puede fallar si Windows no lo resuelve |
| Nombre de la carpeta compartida | `Documentos` | Debe existir en QNAP |
| Usuario del NAS | `alex` | Mejor no usar el usuario `admin` |
| Contraseña del NAS | `********` | La del usuario creado en QNAP |
| Letra de unidad deseada | `Z:` | Puede ser cualquier letra libre |

La ruta tendrá este formato:

```text
\\IP_DEL_NAS\CARPETA
```

Ejemplo:

```text
\\192.168.1.50\Documentos
```

O usando el nombre del NAS:

```text
\\QNAP-OFICINA\Documentos
```

---

## 3. Comprobaciones previas en el NAS QNAP

### 3.1. El NAS debe estar encendido

Comprueba que:

- El NAS está encendido.
- No está reiniciándose.
- Los discos están en estado correcto.
- El cable de red está conectado.
- El ordenador y el NAS están conectados a la misma red.

---

### 3.2. SMB / Microsoft Networking debe estar activado

En el panel web del QNAP:

1. Abre el navegador.
2. Entra a la IP del NAS, por ejemplo:

```text
http://192.168.1.50
```

3. Inicia sesión.
4. Ve a:

```text
Panel de control > Servicios de red y archivos > Win/Mac/NFS/WebDAV > Redes Microsoft
```

5. Activa la opción equivalente a:

```text
Enable file service for Microsoft networking
```

---

### 3.3. La carpeta debe estar compartida

En el NAS:

1. Ve a:

```text
Panel de control > Privilegios > Carpetas compartidas
```

2. Comprueba que existe la carpeta que quieres mapear.
3. Comprueba que el usuario tiene permisos de acceso.

Ejemplo:

| Carpeta | Usuario | Permiso |
|---|---|---|
| `Documentos` | `alex` | Lectura / escritura |
| `Backups` | `alex` | Lectura / escritura |
| `Multimedia` | `alex` | Solo lectura |

---

## 4. Método recomendado: mapear desde el Explorador de archivos

Este es el método más sencillo para una persona no técnica.

### Paso 1: abrir “Este equipo”

1. Pulsa `Windows + E`.
2. Se abrirá el Explorador de archivos.
3. En la barra lateral izquierda, pulsa:

```text
Este equipo
```

---

### Paso 2: abrir “Conectar a unidad de red”

En la parte superior del Explorador:

1. Pulsa en los tres puntos `...`, si aparece.
2. Selecciona:

```text
Conectar a unidad de red
```

También puede aparecer directamente como botón en la barra superior.

---

### Paso 3: elegir la letra de unidad

En “Unidad”, elige una letra.

Recomendación:

```text
Z:
```

¿Por qué `Z:`?

Porque suele estar libre y es fácil recordar que corresponde a una unidad de red.

---

### Paso 4: escribir la ruta del NAS

En “Carpeta”, escribe la ruta.

Recomendado usar IP:

```text
\\192.168.1.50\Documentos
```

También podría funcionar con el nombre del NAS:

```text
\\QNAP-OFICINA\Documentos
```

Pero para usuarios no técnicos recomiendo **usar la IP**, porque falla menos.

---

### Paso 5: marcar las opciones correctas

Marca:

```text
Reconectar al iniciar sesión
```

Esto hace que Windows intente montar la unidad automáticamente cada vez que se encienda el ordenador.

Marca también:

```text
Conectar con otras credenciales
```

Esto es importante si el usuario de Windows no es el mismo que el usuario del NAS.

---

### Paso 6: introducir usuario y contraseña

Windows pedirá credenciales.

Aquí debes introducir el usuario del NAS, no necesariamente el usuario de Windows.

Puede probarse así:

```text
Usuario: alex
Contraseña: ********
```

Si falla, usar este formato:

```text
Usuario: NOMBRE_DEL_NAS\alex
Contraseña: ********
```

Ejemplo:

```text
Usuario: QNAP-OFICINA\alex
Contraseña: ********
```

O usando la IP:

```text
Usuario: 192.168.1.50\alex
Contraseña: ********
```

Marca:

```text
Recordar mis credenciales
```

---

### Paso 7: finalizar

Pulsa:

```text
Finalizar
```

Si todo va bien, aparecerá una nueva unidad en:

```text
Este equipo
```

Ejemplo:

```text
Documentos (\\192.168.1.50) (Z:)
```

---

## 5. Método alternativo: acceder primero y luego mapear

A veces es más fácil comprobar primero que el acceso funciona.

### Paso 1: abrir ruta manualmente

Pulsa `Windows + R`.

Escribe:

```text
\\192.168.1.50
```

Pulsa `Enter`.

Si funciona, Windows mostrará las carpetas compartidas del NAS.

---

### Paso 2: abrir la carpeta compartida

Haz doble clic sobre la carpeta, por ejemplo:

```text
Documentos
```

Si pide usuario y contraseña, introduce los datos del usuario del NAS.

---

### Paso 3: mapear desde ahí

Sobre la carpeta compartida:

1. Clic derecho.
2. Selecciona:

```text
Conectar a unidad de red
```

3. Elige letra.
4. Marca “Reconectar al iniciar sesión”.
5. Finaliza.

---

## 6. Método alternativo con Qfinder Pro

QNAP tiene una herramienta llamada **Qfinder Pro** que ayuda a localizar el NAS en la red.

Útil cuando:

- No sabes la IP del NAS.
- Windows no encuentra el NAS.
- Hay varios NAS en la red.
- El usuario no sabe escribir la ruta manualmente.

### Pasos generales

1. Abrir Qfinder Pro.
2. Seleccionar el NAS detectado.
3. Usar la opción:

```text
Storage Plug & Connect
```

4. Introducir usuario y contraseña.
5. Elegir la carpeta compartida.
6. Seleccionar:

```text
Map the Network Drive
```

7. Elegir letra de unidad.
8. Finalizar.

---

## 7. Método con comando, por si hace falta

Este método es menos visual, pero útil para soporte técnico.

Abrir **Símbolo del sistema** o **PowerShell** y ejecutar:

```powershell
net use Z: \\192.168.1.50\Documentos /user:alex *
```

Windows pedirá la contraseña.

Para que sea persistente:

```powershell
net use Z: \\192.168.1.50\Documentos /user:alex * /persistent:yes
```

Para eliminar la unidad:

```powershell
net use Z: /delete
```

Para ver unidades de red existentes:

```powershell
net use
```

---

## 8. Configuración recomendada

Para un entorno doméstico o pequeña oficina:

| Elemento | Recomendación |
|---|---|
| Ruta | Usar IP fija del NAS |
| Letra | `Z:` para la carpeta principal |
| Usuario | Usuario específico del NAS |
| Contraseña | Fuerte y guardada en el administrador de credenciales |
| Permisos | Dar solo los permisos necesarios |
| SMB | SMB 2 o SMB 3 |
| SMB 1 | Evitarlo salvo NAS muy antiguo |
| Reconexión | Activar “Reconectar al iniciar sesión” |

---

## 9. Importante: IP fija del NAS

Para que la unidad no deje de funcionar, el NAS debería tener siempre la misma IP.

Ejemplo estable:

```text
192.168.1.50
```

Ejemplo problemático:

```text
Hoy: 192.168.1.50
Mañana: 192.168.1.87
```

Si la IP cambia, la unidad mapeada fallará.

### Opciones recomendadas

La mejor opción es reservar la IP desde el router:

```text
Reserva DHCP para el NAS → 192.168.1.50
```

Alternativa: configurar IP fija directamente en el QNAP.

---

## 10. Problemas habituales y solución

### Problema 1: “Windows no puede acceder a \\192.168.1.50”

#### Posibles causas

- El NAS está apagado.
- El ordenador no está en la misma red.
- La IP es incorrecta.
- SMB no está activado en el NAS.
- Firewall o antivirus bloqueando.
- El NAS no responde.

#### Comprobación sencilla

Pulsa `Windows + R` y escribe:

```text
cmd
```

Luego ejecuta:

```cmd
ping 192.168.1.50
```

Si responde:

```text
Respuesta desde 192.168.1.50
```

El NAS está visible en red.

Si no responde:

```text
Tiempo de espera agotado
```

Hay un problema de red, IP, conexión o firewall.

---

### Problema 2: pide usuario y contraseña una y otra vez

Esto suele pasar por credenciales incorrectas o guardadas mal.

#### Solución

1. Abre el menú Inicio.
2. Busca:

```text
Administrador de credenciales
```

3. Entra en:

```text
Credenciales de Windows
```

4. Busca entradas relacionadas con:

```text
192.168.1.50
QNAP-OFICINA
NAS
```

5. Elimínalas.
6. Vuelve a mapear la unidad.

---

### Problema 3: Windows 11 24H2 no accede a QNAP antiguo

En Windows 11 24H2 pueden aparecer problemas de acceso a carpetas compartidas en NAS antiguos si las credenciales no se han introducido previamente en el Administrador de credenciales de Windows, debido a requisitos de autenticación más estrictos.

#### Solución recomendada

Añadir manualmente la credencial:

1. Inicio.
2. Buscar:

```text
Administrador de credenciales
```

3. Entrar en:

```text
Credenciales de Windows
```

4. Pulsar:

```text
Agregar una credencial de Windows
```

5. Rellenar:

```text
Dirección de red: 192.168.1.50
Usuario: alex
Contraseña: ********
```

6. Guardar.
7. Volver a mapear la unidad.

---

### Problema 4: aparece “Acceso denegado”

#### Posibles causas

- El usuario existe, pero no tiene permisos sobre esa carpeta.
- La contraseña es correcta, pero el permiso en QNAP está mal.
- La carpeta está cifrada o bloqueada.
- Se está usando otro usuario guardado en Windows.

#### Solución

En el QNAP:

```text
Panel de control > Privilegios > Carpetas compartidas > Permisos
```

Comprobar que el usuario tiene acceso.

Ejemplo:

```text
alex → Lectura / escritura
```

---

### Problema 5: la unidad aparece con una X roja

Una X roja no siempre significa error grave.

Puede pasar cuando Windows arranca antes de que la red esté lista.

#### Qué hacer

1. Abrir la unidad con doble clic.
2. Esperar unos segundos.
3. Si abre, está bien.

Si no abre, revisar:

- IP del NAS.
- Conexión de red.
- Credenciales.
- Permisos.
- Estado del NAS.

---

### Problema 6: funciona por IP pero no por nombre

Ejemplo:

Funciona:

```text
\\192.168.1.50\Documentos
```

No funciona:

```text
\\QNAP-OFICINA\Documentos
```

#### Recomendación

Usar la IP.

El nombre del NAS depende de resolución de nombres en la red local, que puede fallar según router, configuración de Windows, DNS o NetBIOS.

---

### Problema 7: el NAS no aparece en “Red”

Esto es bastante común en Windows.

No es imprescindible que aparezca ahí.

Puedes mapear directamente usando:

```text
\\192.168.1.50\Documentos
```

Aunque no aparezca visualmente en “Red”, puede funcionar perfectamente.

---

## 11. Sobre SMB 1.0

SMB es el protocolo que Windows usa para acceder a carpetas compartidas.

Versiones comunes:

| Versión | Estado |
|---|---|
| SMB 1.0 | Antiguo, inseguro, evitar |
| SMB 2 | Correcto |
| SMB 3 | Recomendado |

No recomiendo activar SMB 1.0 salvo que sea un NAS muy antiguo y no haya alternativa.

Para un QNAP moderno, lo normal es usar SMB 2 o SMB 3.

---

## 12. Checklist rápido para soporte

Antes de dar el trabajo por terminado:

- [ ] El NAS está encendido.
- [ ] El PC y el NAS están en la misma red.
- [ ] Se conoce la IP del NAS.
- [ ] El servicio SMB/Microsoft Networking está activado en QNAP.
- [ ] La carpeta compartida existe.
- [ ] El usuario del NAS tiene permisos.
- [ ] Se puede abrir `\\IP_DEL_NAS`.
- [ ] La unidad aparece en “Este equipo”.
- [ ] Se ha marcado “Reconectar al iniciar sesión”.
- [ ] Se han guardado las credenciales correctas.
- [ ] Se ha probado reiniciar Windows.
- [ ] Tras reiniciar, la unidad sigue funcionando.

---

## 13. Procedimiento recomendado final

Para una persona no técnica, usaría este procedimiento:

1. Confirmar la IP del NAS.
2. Confirmar usuario y contraseña del NAS.
3. Abrir `Windows + E`.
4. Entrar en `Este equipo`.
5. Pulsar `Conectar a unidad de red`.
6. Elegir `Z:`.
7. Escribir:

```text
\\192.168.1.50\Documentos
```

8. Marcar:

```text
Reconectar al iniciar sesión
Conectar con otras credenciales
```

9. Introducir credenciales del NAS.
10. Guardar credenciales.
11. Comprobar que aparece la unidad en “Este equipo”.
12. Reiniciar el PC y verificar que sigue conectando.

---

## 14. Plantilla para entregar al usuario

Puedes rellenar esto antes de dárselo a la persona que va a configurar Windows:

```text
IP del NAS:
192.168.1.___

Nombre del NAS:
_________________

Carpeta compartida:
_________________

Ruta completa:
\\192.168.1.___\_________________

Usuario del NAS:
_________________

Contraseña:
_________________

Letra de unidad:
Z:

Marcar “Reconectar al iniciar sesión”:
Sí

Marcar “Conectar con otras credenciales”:
Sí
```

La forma más robusta suele ser mapear usando la IP del NAS, no el nombre. Para un usuario no técnico, eso reduce muchos problemas.
