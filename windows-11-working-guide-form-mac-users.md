# Windows 11 para trabajar viniendo de macOS

## 1. Objetivo de esta guía

Esta guía está pensada para una persona que ya sabe usar un ordenador, pero que viene de macOS y necesita trabajar con comodidad en Windows 11.

No es una guía básica de informática. El objetivo es explicar las diferencias prácticas más importantes y dejar configurado Windows 11 de forma cómoda para trabajar con archivos, carpetas, unidades de red, capturas, pantallas externas y herramientas útiles como Microsoft PowerToys.

Al terminar esta guía deberías poder:

- Entender las diferencias principales entre macOS y Windows 11.
- Usar el Explorador de archivos con más comodidad.
- Ver extensiones de archivo.
- Saber dónde estás guardando realmente los documentos.
- Distinguir entre archivos locales, NAS, OneDrive y Descargas.
- Trabajar con una unidad de red como `Z:`.
- Hacer capturas de pantalla fácilmente.
- Organizar ventanas en una o varias pantallas.
- Usar PowerToys para mejorar el flujo de trabajo.
- Resolver problemas comunes sin depender siempre de soporte.

---

## 2. Equivalencias rápidas Mac vs Windows

| En macOS | En Windows 11 | Comentario |
|---|---|---|
| Finder | Explorador de archivos | Para navegar por archivos y carpetas |
| Dock | Barra de tareas | Iconos fijados en la parte inferior |
| Launchpad | Menú Inicio | Para abrir aplicaciones |
| Spotlight | Búsqueda de Windows / PowerToys Run | Para buscar apps y archivos |
| Ajustes del Sistema | Configuración | Ajustes generales del sistema |
| Papelera | Papelera de reciclaje | Archivos eliminados localmente |
| Cmd | Ctrl | La mayoría de atajos cambian de Cmd a Ctrl |
| Option | Alt | Tecla alternativa |
| Force Quit | Administrador de tareas | Para cerrar apps bloqueadas |
| iCloud Drive | OneDrive / NAS / carpeta local | Depende de la configuración usada |

La regla más importante:

```text
En macOS muchas acciones usan Cmd.
En Windows esas mismas acciones suelen usar Ctrl.
```

Ejemplo:

```text
macOS:   Cmd + C
Windows: Ctrl + C
```

---

## 3. Atajos imprescindibles

Estos son los atajos que conviene memorizar primero.

| Acción | Atajo en Windows |
|---|---|
| Copiar | `Ctrl + C` |
| Pegar | `Ctrl + V` |
| Cortar | `Ctrl + X` |
| Deshacer | `Ctrl + Z` |
| Seleccionar todo | `Ctrl + A` |
| Guardar | `Ctrl + S` |
| Buscar dentro de una app o carpeta | `Ctrl + F` |
| Cambiar entre ventanas abiertas | `Alt + Tab` |
| Cerrar ventana o aplicación | `Alt + F4` |
| Cerrar pestaña en navegador o algunas apps | `Ctrl + W` |
| Abrir Explorador de archivos | `Windows + E` |
| Abrir Configuración | `Windows + I` |
| Bloquear el ordenador | `Windows + L` |
| Captura de pantalla de una zona | `Windows + Shift + S` |
| Ver escritorios y ventanas abiertas | `Windows + Tab` |
| Abrir menú rápido de administración | `Windows + X` |
| Cambiar distribución de teclado | `Windows + Espacio` |

Atajos especialmente útiles si vienes de macOS:

```text
Alt + Tab            Cambiar entre ventanas abiertas
Windows + E          Abrir Explorador de archivos
Windows + Shift + S  Hacer captura de pantalla
Windows + L          Bloquear el ordenador
```

---

## 4. Explorador de archivos

El Explorador de archivos es el equivalente aproximado a Finder.

Sirve para:

- Abrir carpetas.
- Mover archivos.
- Copiar documentos.
- Acceder a discos internos.
- Acceder a unidades USB.
- Acceder a unidades de red como el NAS.
- Buscar archivos.
- Ordenar documentos.
- Ver rutas reales de carpetas y archivos.

Se abre con:

```text
Windows + E
```

---

### 4.1. Mostrar extensiones

Este ajuste es muy recomendable.

Permite ver el tipo real de archivo:

```text
documento.pdf
informe.docx
hoja.xlsx
foto.jpg
archivo.zip
instalador.exe
```

También ayuda a detectar archivos sospechosos:

```text
factura.pdf.exe
```

En ese ejemplo, aunque parezca un PDF por el nombre, realmente es un ejecutable `.exe`.

#### Cómo activar las extensiones

1. Abre el **Explorador de archivos**.
2. Pulsa en **Ver**.
3. Entra en **Mostrar**.
4. Activa:

```text
Extensiones de nombre de archivo
```

Recomendación:

```text
Dejar esta opción activada siempre.
```

---

### 4.2. Mostrar ocultos cuando haga falta

Windows oculta algunos archivos y carpetas del sistema para evitar cambios accidentales.

A veces puede ser útil verlos, por ejemplo para localizar carpetas como:

```text
AppData
.config
.cache
.env
```

#### Cómo mostrar elementos ocultos

1. Abre el **Explorador de archivos**.
2. Pulsa en **Ver**.
3. Entra en **Mostrar**.
4. Activa:

```text
Elementos ocultos
```

Recomendación práctica:

```text
Activar extensiones: sí, siempre.
Activar elementos ocultos: solo cuando haga falta.
```

No conviene borrar archivos ocultos si no se sabe exactamente para qué sirven.

---

### 4.3. Usar Este equipo

Por defecto, Windows 11 puede abrir el Explorador en una pantalla llamada **Inicio**, donde aparecen archivos recientes y accesos rápidos.

Para trabajar con más claridad, suele ser mejor abrir directamente en:

```text
Este equipo
```

Ahí se ven de forma más clara:

- Disco local `C:`.
- Carpetas principales.
- Unidades USB.
- Unidades de red.
- NAS mapeado, por ejemplo `Z:`.

#### Cómo hacer que el Explorador abra en Este equipo

1. Abre el **Explorador de archivos**.
2. Pulsa los tres puntos `...` de la barra superior.
3. Entra en **Opciones**.
4. Busca la opción **Abrir el Explorador de archivos en**.
5. Selecciona:

```text
Este equipo
```

6. Pulsa **Aceptar**.

Recomendación:

```text
Usar Este equipo como pantalla principal para trabajar con archivos.
```

---

### 4.4. Anclar carpetas

Anclar carpetas permite tener accesos rápidos a las ubicaciones más usadas.

Es útil para carpetas como:

```text
Documentos
Descargas
Escritorio
Unidad del NAS
Carpeta principal de trabajo
Carpeta de clientes
Carpeta de proyectos
```

#### Cómo anclar una carpeta a Acceso rápido

1. Abre el **Explorador de archivos**.
2. Localiza la carpeta que quieres tener a mano.
3. Haz clic derecho sobre la carpeta.
4. Pulsa:

```text
Anclar a Acceso rápido
```

La carpeta aparecerá en la zona izquierda del Explorador.

#### Cómo quitar una carpeta de Acceso rápido

1. Clic derecho sobre la carpeta anclada.
2. Pulsa:

```text
Desanclar de Acceso rápido
```

Consejo:

```text
Anclar pocas carpetas, solo las realmente importantes.
```

Si se anclan demasiadas, deja de ser útil.

---

### 4.5. Copiar rutas

A veces es necesario copiar la ubicación exacta de un archivo o carpeta.

Esto sirve para:

- Enviar una ubicación a otra persona.
- Pedir soporte técnico.
- Documentar dónde está guardado algo.
- Pegar rutas en una aplicación.

#### Copiar ruta de un archivo o carpeta

1. Busca el archivo o carpeta en el Explorador.
2. Mantén pulsada la tecla `Shift`.
3. Haz clic derecho sobre el archivo o carpeta.
4. Pulsa:

```text
Copiar como ruta de acceso
```

Ejemplo de ruta local:

```text
"C:\Users\Nombre\Documents\informe.docx"
```

Ejemplo de ruta en NAS mapeado:

```text
"Z:\Clientes\Cliente A\presupuesto.pdf"
```

Ejemplo de ruta de red completa:

```text
"\\192.168.1.50\Documentos\Clientes\Cliente A\presupuesto.pdf"
```

---

### 4.6. Panel de vista previa

El panel de vista previa permite ver algunos archivos sin abrirlos completamente.

Puede servir para:

- Imágenes.
- PDFs.
- Documentos compatibles.
- Archivos de texto.

No es exactamente igual que Quick Look de macOS, pero ayuda.

#### Cómo activarlo

1. Abre el **Explorador de archivos**.
2. Pulsa en **Ver**.
3. Entra en **Mostrar**.
4. Activa:

```text
Panel de vista previa
```

Si ocupa mucho espacio o resulta incómodo, se puede desactivar siguiendo los mismos pasos.

Recomendación:

```text
Activarlo si se revisan muchos documentos o imágenes.
Desactivarlo si se prefiere más espacio para la lista de archivos.
```

---

### 4.7. Ordenar archivos

El Explorador permite ordenar archivos por distintos criterios.

Los más útiles son:

| Criterio | Cuándo usarlo |
|---|---|
| Nombre | Carpetas de trabajo organizadas |
| Fecha de modificación | Descargas o documentos recientes |
| Tipo | Separar PDFs, imágenes, Word, Excel, ZIP, etc. |
| Tamaño | Localizar archivos pesados |

#### Cómo ordenar una carpeta

1. Abre la carpeta.
2. Haz clic derecho en un espacio vacío.
3. Entra en **Ordenar por**.
4. Elige el criterio.

También puedes pulsar directamente sobre las columnas:

```text
Nombre
Fecha de modificación
Tipo
Tamaño
```

Recomendación práctica:

```text
Carpetas de trabajo: ordenar por nombre.
Descargas: ordenar por fecha de modificación.
Limpieza de espacio: ordenar por tamaño.
```

---

## 5. Guardar archivos correctamente

En Windows es importante saber dónde se está guardando cada cosa.

Las ubicaciones más habituales son:

| Ubicación | Dónde está realmente |
|---|---|
| `C:\Users\Nombre\Documents` | En el ordenador |
| `C:\Users\Nombre\Downloads` | En el ordenador, normalmente temporal |
| `Z:\...` | En el NAS o unidad de red |
| `OneDrive\...` | En la nube de Microsoft |
| USB | En un pendrive o disco externo |

---

### 5.1. Local

Los archivos locales están guardados dentro del propio ordenador.

Ejemplo:

```text
C:\Users\Nombre\Documents
```

Ventajas:

- Funcionan aunque no haya red.
- Suelen abrir rápido.
- Son cómodos para trabajo personal o temporal.

Inconvenientes:

- Si el ordenador falla, se pueden perder si no hay copia de seguridad.
- No siempre están disponibles desde otros equipos.
- Pueden quedar fuera del sistema de trabajo compartido.

Uso recomendado:

```text
Borradores temporales, documentos personales o archivos que no deban estar en el NAS.
```

---

### 5.2. NAS

El NAS es almacenamiento de red.

Normalmente aparece como una unidad, por ejemplo:

```text
Z:\
```

O como ruta de red:

```text
\\192.168.1.50\Documentos
```

Ventajas:

- Centraliza documentos compartidos.
- Puede tener copias de seguridad.
- Permite trabajar desde varios ordenadores.
- Es mejor para documentación común de empresa o equipo.

Inconvenientes:

- Necesita conexión a la red.
- Puede ir más lento que el disco local.
- Si la red falla, puede desconectarse.

Uso recomendado:

```text
Documentos importantes de trabajo, carpetas compartidas, proyectos, administración, clientes y archivos que deban conservarse.
```

Regla práctica:

```text
Si es documentación de trabajo importante, guardarla en el NAS.
```

---

### 5.3. OneDrive

OneDrive es el sistema de sincronización en la nube de Microsoft.

Puede aparecer como:

```text
OneDrive
```

O dentro de rutas como:

```text
C:\Users\Nombre\OneDrive\Documents
C:\Users\Nombre\OneDrive\Desktop
C:\Users\Nombre\OneDrive\Pictures
```

Hay que tener cuidado, porque a veces Windows configura Escritorio, Documentos o Imágenes dentro de OneDrive.

Eso significa que esos archivos pueden estar sincronizándose con la nube.

Ventajas:

- Permite sincronizar archivos entre dispositivos.
- Puede proteger documentos personales si está bien configurado.
- Es útil para archivos propios.

Inconvenientes:

- Puede confundir si no se sabe qué carpetas están sincronizadas.
- Puede mezclar trabajo y cuenta personal.
- Puede generar conflictos si varias personas editan documentos sin coordinación.

Recomendación:

```text
Si la empresa o entorno de trabajo usa NAS, guardar la documentación de trabajo en el NAS, no en OneDrive personal.
```

---

### 5.4. Descargas

La carpeta Descargas suele contener archivos bajados de internet, adjuntos de correo o documentos temporales.

Ruta habitual:

```text
C:\Users\Nombre\Downloads
```

Regla importante:

```text
Descargas no debe usarse como carpeta de trabajo permanente.
```

Uso correcto:

1. Descargar el archivo.
2. Revisarlo.
3. Moverlo a la carpeta correcta.
4. Borrar lo que ya no haga falta.

Ejemplo:

```text
Descargas\contrato.pdf
```

Después moverlo a:

```text
Z:\Administración\Contratos\contrato.pdf
```

Recomendación:

```text
Limpiar Descargas de vez en cuando.
No dejar documentos importantes solo en Descargas.
```

---

## 6. Trabajar con unidades de red

Una unidad de red es una carpeta compartida que Windows muestra como si fuera un disco más.

Ejemplo:

```text
Z:\
```

Realmente no está dentro del ordenador. Está en otro dispositivo de la red, normalmente un NAS.

---

### 6.1. Qué es Z:

`Z:` suele usarse como letra para una unidad de red.

Ejemplo:

```text
Z:\Clientes
Z:\Administración
Z:\Proyectos
```

Puede apuntar a una carpeta del NAS como:

```text
\\192.168.1.50\Documentos
```

Para la persona usuaria, lo importante es entender esto:

```text
Z: es una entrada cómoda al NAS.
No es un disco interno del ordenador.
```

Si el ordenador no está conectado a la red correcta, `Z:` puede no funcionar.

---

### 6.2. Qué pasa si aparece una X roja

A veces Windows muestra una unidad de red con una X roja.

Ejemplo:

```text
NAS (Z:) ❌
```

No siempre significa que esté roto.

Puede pasar porque Windows ha arrancado antes de que la red estuviera lista.

#### Qué hacer

1. Hacer doble clic sobre la unidad `Z:`.
2. Esperar unos segundos.
3. Si se abre, no hay problema.
4. Si no se abre, revisar conexión de red.

Regla práctica:

```text
Si Z: tiene una X roja pero se abre al hacer doble clic, está funcionando.
```

---

### 6.3. Qué hacer si no conecta

Si la unidad de red no abre, seguir este orden:

#### Paso 1: comprobar internet o red local

Revisar si el ordenador está conectado por Wi-Fi o cable.

Si estás en una oficina, puede que el NAS solo esté disponible desde la red de la oficina.

#### Paso 2: comprobar si otras webs cargan

Abrir el navegador y probar una web conocida.

Si no hay internet, primero resolver la conexión de red.

#### Paso 3: abrir la ruta manualmente

Pulsar:

```text
Windows + R
```

Escribir la ruta del NAS:

```text
\\192.168.1.50
```

O la ruta completa:

```text
\\192.168.1.50\Documentos
```

#### Paso 4: revisar credenciales

Si Windows pide usuario y contraseña, introducir las credenciales del NAS.

Puede ser necesario usar formato:

```text
NOMBRE_DEL_NAS\usuario
```

O:

```text
192.168.1.50\usuario
```

#### Paso 5: pedir soporte con información útil

Si sigue sin funcionar, enviar esta información a soporte:

```text
- Estoy conectado por Wi-Fi o cable.
- La unidad que falla es Z:.
- El mensaje de error exacto es: ________.
- La ruta que intento abrir es: ________.
- Captura de pantalla del error.
```

Captura recomendada:

```text
Windows + Shift + S
```

---

## 7. Capturas de pantalla

Windows 11 tiene buenas herramientas de captura integradas.

---

### 7.1. Capturar una zona concreta

Atajo recomendado:

```text
Windows + Shift + S
```

Pasos:

1. Pulsa `Windows + Shift + S`.
2. La pantalla se oscurece ligeramente.
3. Selecciona la zona que quieres capturar.
4. La captura queda copiada al portapapeles.
5. Puedes pegarla con:

```text
Ctrl + V
```

Por ejemplo, puedes pegarla en:

- Un correo.
- Teams.
- Word.
- Paint.
- Un documento.
- Un chat de soporte.

---

### 7.2. Abrir la herramienta Recortes

También puedes abrir la app:

1. Pulsa la tecla `Windows`.
2. Escribe:

```text
Recortes
```

3. Pulsa `Enter`.

Desde ahí puedes hacer capturas con más opciones.

---

### 7.3. Captura completa de pantalla

Tecla habitual:

```text
Impr Pant
```

En algunos teclados puede aparecer como:

```text
PrtSc
Print Screen
```

Para guardar una captura directamente en archivo:

```text
Windows + Impr Pant
```

Normalmente se guarda en:

```text
Imágenes\Capturas de pantalla
```

---

### 7.4. Capturas para pedir ayuda

Cuando algo falle, una buena captura debe incluir:

- La ventana del error.
- El mensaje completo.
- La ruta o archivo si es relevante.
- La hora si puede ayudar.

Evitar capturar información sensible como:

- Contraseñas.
- Datos bancarios.
- Documentos privados.
- Información personal innecesaria.

---

## 8. Pantallas externas y organización de ventanas

Windows 11 funciona bien con monitores externos, pero conviene conocer dos ajustes clave: modo de pantalla y organización de ventanas.

---

### 8.1. Elegir cómo usar una pantalla externa

Atajo principal:

```text
Windows + P
```

Opciones habituales:

| Opción | Qué hace |
|---|---|
| Solo pantalla del PC | Usa solo la pantalla del portátil |
| Duplicar | Muestra lo mismo en ambas pantallas |
| Extender | Usa la segunda pantalla como espacio adicional |
| Solo segunda pantalla | Apaga la pantalla del portátil y usa el monitor externo |

Recomendación para trabajar:

```text
Extender
```

Así puedes tener una app en cada pantalla.

---

### 8.2. Ajustar posición de pantallas

Si el ratón no pasa correctamente de una pantalla a otra:

1. Clic derecho en el escritorio.
2. Pulsa:

```text
Configuración de pantalla
```

3. Verás las pantallas como rectángulos numerados.
4. Arrástralas para que coincidan con la posición real.
5. Pulsa **Aplicar**.

Ejemplo:

```text
[Portátil] [Monitor]
```

O:

```text
[Monitor]
[Portátil]
```

Según cómo estén colocadas físicamente.

---

### 8.3. Ajustar escala y resolución

Si todo se ve demasiado pequeño o demasiado grande:

1. Clic derecho en el escritorio.
2. Entra en:

```text
Configuración de pantalla
```

3. Revisa:

```text
Escala
Resolución de pantalla
```

Recomendación:

```text
Resolución: usar la recomendada por Windows.
Escala: probar 100%, 125% o 150% según comodidad.
```

---

### 8.4. Organizar ventanas con atajos

Atajos útiles:

| Acción | Atajo |
|---|---|
| Ventana a la izquierda | `Windows + Flecha izquierda` |
| Ventana a la derecha | `Windows + Flecha derecha` |
| Maximizar ventana | `Windows + Flecha arriba` |
| Minimizar ventana | `Windows + Flecha abajo` |
| Ver ventanas abiertas | `Alt + Tab` |
| Ver escritorios y ventanas | `Windows + Tab` |

Ejemplo práctico:

```text
Navegador a la izquierda.
Documento a la derecha.
```

1. Selecciona el navegador.
2. Pulsa `Windows + Flecha izquierda`.
3. Selecciona el documento.
4. Pulsa `Windows + Flecha derecha`.

---

## 9. PowerToys 101

---

### 9.1. Qué es PowerToys

Microsoft PowerToys es un conjunto gratuito de herramientas de Microsoft para mejorar Windows.

Añade utilidades para:

- Buscar y abrir aplicaciones más rápido.
- Previsualizar archivos.
- Organizar ventanas.
- Renombrar archivos en lote.
- Cambiar tamaño de imágenes.
- Ver qué programa está bloqueando un archivo.
- Fijar ventanas por encima de otras.
- Personalizar algunos atajos.

No sustituye a Windows. Simplemente añade funciones útiles.

Para alguien que viene de macOS, PowerToys puede ayudar especialmente con:

```text
PowerToys Run / Command Palette → parecido a Spotlight
Peek → parecido a Quick Look
FancyZones → organización avanzada de ventanas
PowerRename → renombrado masivo de archivos
```

---

### 9.2. Instalación

La forma más sencilla es instalarlo desde Microsoft Store.

#### Instalar desde Microsoft Store

1. Abre **Microsoft Store**.
2. Busca:

```text
PowerToys
```

3. Selecciona:

```text
Microsoft PowerToys
```

4. Pulsa **Instalar**.
5. Cuando termine, abre PowerToys desde el menú Inicio.

#### Instalar con winget

Solo si se tiene comodidad usando terminal:

```powershell
winget install --id Microsoft.PowerToys --source winget
```

Después de instalarlo:

1. Abre PowerToys.
2. Revisa las herramientas disponibles en el menú lateral.
3. Activa solo las que vayas a usar.

Recomendación:

```text
No activar todo sin criterio.
Activar solo las herramientas útiles para el flujo de trabajo diario.
```

---

### 9.3. Herramientas recomendadas

Estas son las herramientas de PowerToys más útiles para este perfil.

---

#### 9.3.1. PowerToys Run / Command Palette

Sirve para abrir aplicaciones y buscar rápidamente, de forma parecida a Spotlight en macOS.

Atajo habitual:

```text
Alt + Espacio
```

Uso:

1. Pulsa `Alt + Espacio`.
2. Escribe lo que quieres abrir.
3. Pulsa `Enter`.

Ejemplos:

```text
chrome
word
excel
calculadora
configuración
```

Recomendación:

```text
Usarlo como lanzador rápido de aplicaciones.
```

---

#### 9.3.2. Peek

Sirve para previsualizar archivos sin abrir la aplicación completa.

Es útil si se echa de menos Quick Look de macOS.

Uso típico:

1. Selecciona un archivo.
2. Pulsa el atajo configurado para Peek.
3. Revisa la vista previa.
4. Cierra la vista previa cuando termines.

El atajo puede revisarse en:

```text
PowerToys > Peek
```

Útil para:

```text
PDFs
Imágenes
Archivos de texto
Documentos compatibles
```

---

#### 9.3.3. PowerRename

Sirve para renombrar varios archivos a la vez.

Ejemplo:

Antes:

```text
IMG_001.jpg
IMG_002.jpg
IMG_003.jpg
```

Después:

```text
evento-001.jpg
evento-002.jpg
evento-003.jpg
```

Uso básico:

1. Selecciona varios archivos.
2. Haz clic derecho.
3. Pulsa:

```text
Cambiar nombre con PowerRename
```

4. Indica qué texto quieres buscar.
5. Indica por qué texto quieres reemplazarlo.
6. Revisa la vista previa.
7. Aplica el cambio.

Regla importante:

```text
Revisar siempre la vista previa antes de aplicar.
```

---

#### 9.3.4. FancyZones

Sirve para crear zonas personalizadas donde colocar ventanas.

Es especialmente útil con:

- Monitor externo.
- Pantalla grande.
- Varias aplicaciones abiertas.
- Trabajo con documentos y navegador a la vez.

Ejemplo de distribución:

```text
Izquierda: navegador
Centro: documento principal
Derecha: correo o chat
```

Recomendación:

```text
Activarlo si se trabaja habitualmente con monitor externo.
Si solo se usa portátil, puede bastar con Windows + flechas.
```

---

#### 9.3.5. Image Resizer

Sirve para cambiar el tamaño de imágenes desde el clic derecho.

Uso básico:

1. Selecciona una o varias imágenes.
2. Clic derecho.
3. Pulsa:

```text
Cambiar tamaño de imágenes
```

4. Elige tamaño.
5. Aplica.

Útil para:

```text
Reducir imágenes para enviar por correo.
Preparar capturas.
Bajar peso de fotografías.
Adaptar imágenes para documentos.
```

---

#### 9.3.6. File Locksmith

Sirve para saber qué programa está usando un archivo.

Es útil cuando Windows muestra mensajes como:

```text
No se puede eliminar este archivo porque está siendo usado por otro programa.
```

Uso básico:

1. Clic derecho sobre el archivo o carpeta.
2. Pulsa:

```text
¿Qué está usando este archivo?
```

3. Revisa qué aplicación lo está bloqueando.
4. Cierra esa aplicación si procede.

Recomendación:

```text
Usarlo para identificar el problema.
No cerrar procesos desconocidos si no se sabe qué son.
```

---

#### 9.3.7. Always On Top

Sirve para dejar una ventana siempre visible por encima de las demás.

Atajo habitual:

```text
Windows + Ctrl + T
```

Útil para:

```text
Calculadora
Notas rápidas
Instrucciones
Videollamada
Referencia mientras se trabaja
```

Uso:

1. Selecciona la ventana que quieres fijar.
2. Pulsa `Windows + Ctrl + T`.
3. La ventana queda por encima de las demás.
4. Vuelve a pulsar el atajo para desactivarlo.

---

#### 9.3.8. Keyboard Manager

Sirve para remapear teclas y atajos.

Puede ser útil si se quiere adaptar alguna tecla viniendo de Mac.

Ejemplos:

```text
Cambiar comportamiento de una tecla concreta.
Crear un atajo personalizado.
Desactivar una tecla molesta.
```

Recomendación:

```text
No tocarlo al principio.
Usarlo solo si hay una necesidad clara.
```

Remapear demasiadas teclas puede hacer que el ordenador sea confuso para otras personas o para soporte técnico.

---

### 9.4. Configuración recomendada de PowerToys

| Herramienta | Recomendación |
|---|---|
| PowerToys Run / Command Palette | Activar |
| Peek | Activar |
| PowerRename | Activar |
| FancyZones | Activar si usa monitor externo |
| Image Resizer | Activar si trabaja con imágenes |
| File Locksmith | Activar |
| Always On Top | Activar opcionalmente |
| Keyboard Manager | Dejar desactivado salvo necesidad |
| Awake | Dejar desactivado |
| Registry Preview | No usar salvo soporte técnico |
| Hosts File Editor | No usar salvo soporte técnico |
| Environment Variables | No usar salvo soporte técnico |

---

## 10. Problemas comunes

---

### 10.1. No encuentro un archivo

Orden recomendado:

1. Revisar la carpeta donde debería estar.
2. Revisar **Descargas**.
3. Revisar **Documentos**.
4. Revisar el **NAS**, por ejemplo `Z:`.
5. Revisar **OneDrive**, si está activo.
6. Usar búsqueda desde el Explorador.
7. Usar búsqueda desde Inicio.

Consejo:

```text
Si sabes en qué carpeta debería estar, busca dentro de esa carpeta.
Si no tienes ni idea, busca desde Inicio.
```

---

### 10.2. Un archivo no se abre

Comprobar:

- Si el archivo está completo.
- Si tiene una extensión conocida.
- Si está en una unidad de red desconectada.
- Si el programa necesario está instalado.
- Si otra persona lo tiene abierto.

Ejemplos:

```text
.docx → Word o compatible
.xlsx → Excel o compatible
.pdf  → Edge, Adobe Reader u otro lector PDF
.zip  → Explorador o 7-Zip
```

---

### 10.3. Windows dice que el archivo está en uso

Puede ocurrir al intentar borrar, mover o renombrar un archivo.

Solución básica:

1. Cerrar el archivo.
2. Cerrar la aplicación que lo estaba usando.
3. Esperar unos segundos.
4. Probar de nuevo.

Si tienes PowerToys:

1. Clic derecho sobre el archivo.
2. Usar **File Locksmith**.
3. Ver qué programa lo está usando.
4. Cerrar ese programa si procede.

---

### 10.4. No aparece la unidad Z:

Posibles causas:

- El ordenador no está conectado a la red correcta.
- El NAS está apagado o inaccesible.
- La unidad no se ha reconectado al iniciar sesión.
- Las credenciales han cambiado.
- Windows no ha cargado la red todavía.

Qué hacer:

1. Comprobar conexión a internet o red local.
2. Abrir el Explorador.
3. Entrar en **Este equipo**.
4. Hacer doble clic sobre `Z:` si aparece con una X roja.
5. Probar la ruta manual con `Windows + R`:

```text
\\192.168.1.50
```

6. Si pide contraseña, introducir credenciales del NAS.
7. Si sigue fallando, pedir soporte con captura del error.

---

### 10.5. El teclado escribe símbolos raros

Puede que haya cambiado la distribución del teclado.

Ejemplo:

```text
Pulso ñ y aparece otro carácter.
```

Solución rápida:

```text
Windows + Espacio
```

Ese atajo cambia entre idiomas o distribuciones de teclado instaladas.

Seleccionar el teclado correcto, por ejemplo:

```text
Español (España)
```

---

### 10.6. La pantalla externa se ve mal

Revisar:

1. Cable bien conectado.
2. Modo correcto con:

```text
Windows + P
```

3. Usar modo:

```text
Extender
```

4. Revisar resolución y escala:

```text
Clic derecho en escritorio > Configuración de pantalla
```

Usar:

```text
Resolución recomendada
Escala cómoda: 100%, 125% o 150%
```

---

### 10.7. El ordenador va lento

Pasos básicos:

1. Guardar el trabajo.
2. Cerrar aplicaciones que no se estén usando.
3. Cerrar pestañas innecesarias del navegador.
4. Revisar si Windows está actualizando.
5. Reiniciar el ordenador.
6. Si sigue lento, pedir soporte.

Evitar:

```text
Instalar limpiadores raros.
Tocar el registro.
Desactivar servicios sin saber para qué sirven.
Borrar carpetas ocultas al azar.
```

---

### 10.8. Hay un mensaje de error

Qué hacer:

1. No cerrar el error inmediatamente.
2. Leer si indica qué ha pasado.
3. Hacer captura con:

```text
Windows + Shift + S
```

4. Copiar el texto del error si es posible.
5. Indicar qué se estaba haciendo justo antes del error.

Información útil para soporte:

```text
- Qué aplicación estaba usando.
- Qué archivo intentaba abrir o guardar.
- Dónde estaba el archivo: local, NAS, OneDrive o USB.
- Qué mensaje aparece.
- Captura de pantalla.
```

---

## 11. Checklist de trabajo diario

### Al empezar

```text
[ ] El ordenador arranca correctamente.
[ ] Hay conexión a internet o red local.
[ ] La unidad del NAS aparece en Este equipo, si la necesito.
[ ] Las aplicaciones principales abren correctamente.
[ ] El teclado está en el idioma correcto.
[ ] La pantalla externa funciona, si la uso.
```

---

### Durante el trabajo

```text
[ ] Guardo documentos importantes en la carpeta correcta.
[ ] No dejo archivos importantes solo en Descargas.
[ ] Distingo entre archivos locales, NAS y OneDrive.
[ ] Reviso la extensión de archivos antes de abrir cosas dudosas.
[ ] Uso capturas si necesito reportar un problema.
[ ] Bloqueo el ordenador si me levanto.
```

Atajo para bloquear:

```text
Windows + L
```

---

### Al terminar

```text
[ ] Guardo todos los documentos abiertos.
[ ] Cierro aplicaciones que no necesito.
[ ] Compruebo que los archivos importantes están en el NAS o ubicación correcta.
[ ] No dejo documentos definitivos en Descargas.
[ ] Apago, suspendo o reinicio según corresponda.
```

---

## Resumen final

Para trabajar cómodo en Windows 11 viniendo de macOS, lo más importante no es aprender todo el sistema operativo, sino dominar unas pocas diferencias prácticas:

```text
Finder → Explorador de archivos
Cmd → Ctrl
Spotlight → Búsqueda de Windows o PowerToys Run
Quick Look → Peek de PowerToys
iCloud Drive → OneDrive, NAS o almacenamiento local según el caso
```

Configuración mínima recomendada:

```text
[ ] Mostrar extensiones de archivo.
[ ] Usar Este equipo como entrada principal del Explorador.
[ ] Anclar carpetas importantes.
[ ] Tener claro dónde guardar: local, NAS, OneDrive o Descargas.
[ ] Usar Windows + Shift + S para capturas.
[ ] Usar Windows + P para pantallas externas.
[ ] Instalar PowerToys si se quiere un flujo más parecido a macOS.
```

Con esos ajustes, Windows 11 resulta bastante más cómodo y predecible para trabajar a diario.
