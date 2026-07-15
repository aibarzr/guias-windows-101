# Guía completa de la actividad: miniapp con Lovable y despliegue en Vercel

> Guía preparada a partir de la ficha **“Actividad: Diseña y publica una miniapp con IA”**.  
> Actualizada: 15 de julio de 2026.

---

## 1. Qué pide exactamente la actividad

La actividad no exige desarrollar una aplicación compleja ni que la aplicación utilice un modelo de IA en producción. El requisito principal es **usar una herramienta de IA/no-code como Lovable para diseñar y construir una miniaplicación útil para el entorno educativo**, iterarla y prepararla para publicarla en Vercel.

La ficha exige dejar evidencias de todo el proceso:

1. Elegir una necesidad real del entorno educativo.
2. Definir claramente a quién va dirigida la aplicación.
3. Construirla en Lovable mediante prompts claros.
4. Registrar **tres prompts**.
5. Detectar problemas en el primer resultado.
6. Realizar y documentar **al menos dos mejoras**.
7. Desplegar o preparar la aplicación para Vercel.
8. Explicar qué ha sido fácil y difícil.
9. Identificar riesgos y limitaciones de crear aplicaciones mediante IA.
10. Proponer tres mejoras para una hipotética segunda versión.

### Qué parece importante demostrar en la entrega

Aunque la ficha no contiene una rúbrica de puntuación explícita, la estructura deja claro que conviene demostrar cuatro cosas:

- Que la app resuelve un problema concreto y comprensible.
- Que los prompts tienen intención y evolucionan entre iteraciones.
- Que se ha revisado críticamente el primer resultado en lugar de aceptar lo generado automáticamente.
- Que existe una aplicación funcional y accesible mediante un enlace público.

Por ello, la mejor estrategia es construir una aplicación **pequeña, útil y técnicamente sencilla**, evitando autenticación, bases de datos y servicios externos innecesarios.

---

# 2. Proyecto propuesto

## Nombre

**EstudiaPlan**

## Idea

Una miniaplicación para estudiantes que convierte una fecha de examen y una lista de temas en un plan de estudio diario.

El alumno introduce:

- La asignatura.
- La fecha del examen.
- Los temas que tiene que estudiar.
- El tiempo aproximado que puede dedicar cada día.

La aplicación distribuye automáticamente los temas entre los días disponibles, crea sesiones de estudio y permite marcar cada sesión como completada.

El progreso se guarda en el propio navegador mediante `localStorage`.

## Por qué es una buena elección para esta actividad

Esta idea cumple bien los requisitos porque:

- Resuelve una necesidad educativa real.
- Se entiende inmediatamente durante una presentación.
- Permite mostrar interacción real.
- No necesita usuarios ni contraseñas.
- No necesita base de datos.
- No necesita una API de IA.
- No necesita claves secretas.
- Puede funcionar como una única página.
- Es sencilla de desplegar en Vercel.
- Permite justificar fácilmente dos iteraciones de mejora.

---

# 3. Resultado final que vamos a construir

La aplicación tendrá una única pantalla principal dividida en dos zonas.

## Zona 1: configuración del examen

Campos:

- Asignatura.
- Fecha del examen.
- Temas a estudiar.
- Tiempo disponible al día.

Acciones:

- Crear mi plan.
- Cargar ejemplo.
- Borrar plan.

## Zona 2: plan de estudio

La aplicación mostrará:

- Número de días disponibles.
- Número de temas.
- Porcentaje de progreso.
- Barra de progreso.
- Una tarjeta para cada sesión.
- Fecha de la sesión.
- Temas que deben estudiarse ese día.
- Tiempo aproximado.
- Casilla para marcar la sesión como terminada.
- Diferenciación visual de la sesión correspondiente a hoy.

## Persistencia

El plan y el progreso se almacenarán en `localStorage`.

Esto significa que:

- Al recargar la página, el plan seguirá apareciendo.
- No existe una cuenta de usuario.
- Los datos solamente existen en ese navegador y dispositivo.

---

# 4. Antes de empezar en Lovable

Se recomienda utilizar una cuenta personal de GitHub para la actividad.

Necesitarás:

1. Una cuenta en Lovable.
2. Una cuenta en GitHub.
3. Una cuenta en Vercel.

El flujo que vamos a utilizar será:

```text
Lovable
   ↓ sincronización
GitHub
   ↓ despliegue automático
Vercel
```

No publiques todavía en Vercel. Primero termina las tres iteraciones de Lovable y comprueba que la aplicación funciona.

---

# 5. Prompt 1: creación de la primera versión

Crea un proyecto nuevo en Lovable y pega el siguiente prompt completo.

## Prompt 1 para copiar y pegar

```text
Quiero crear una miniaplicación web educativa llamada “EstudiaPlan”.

Objetivo:
Ayudar a estudiantes a organizar el estudio de un examen mediante un plan diario sencillo generado a partir de la fecha del examen, los temas pendientes y el tiempo disponible cada día.

Quiero una aplicación de una sola página, responsive y completamente en español.

No uses autenticación, Supabase, bases de datos, APIs externas ni servicios de terceros. Toda la aplicación debe funcionar únicamente en el frontend y guardar los datos en localStorage.

La interfaz debe incluir:

1. Un encabezado con:
- Título: “EstudiaPlan”
- Subtítulo: “Convierte tus temas y tu fecha de examen en un plan de estudio claro.”

2. Una sección llamada “Configura tu examen” con estos campos:
- Asignatura: input de texto.
- Fecha del examen: selector de fecha.
- Temas a estudiar: textarea donde se pueda introducir un tema por línea.
- Tiempo disponible al día: selector con 30, 45, 60, 90 y 120 minutos.

3. Un botón principal:
“Crear mi plan”

4. Al generar el plan:
- Calcula los días existentes entre hoy y la fecha del examen.
- No permitas seleccionar una fecha anterior o igual a hoy.
- Elimina líneas vacías de la lista de temas.
- Distribuye los temas de la forma más equilibrada posible entre los días disponibles.
- Si existen tres días o más, reserva el último día disponible antes del examen para repaso general.
- Si hay más temas que días, agrupa varios temas en una misma sesión.
- Muestra una tarjeta por cada día de estudio.
- Cada tarjeta debe incluir fecha, temas asignados y tiempo disponible.
- Permite marcar cada sesión como completada mediante un checkbox.
- Calcula el porcentaje total de sesiones completadas.
- Guarda automáticamente el formulario, el plan generado y el progreso en localStorage.
- Restaura los datos al volver a abrir o recargar la página.

5. Añade un botón secundario:
“Borrar plan”

Al pulsarlo debe pedir confirmación antes de eliminar todos los datos guardados.

Diseño:
- Limpio, moderno y académico.
- Muy fácil de entender.
- Optimizado primero para móvil y después para escritorio.
- Usa una anchura máxima cómoda para lectura.
- Evita elementos decorativos innecesarios.
- Usa tarjetas, espacios generosos y una jerarquía visual clara.
- Usa iconos solo cuando aporten información.
- Mantén un contraste accesible.
- Todos los inputs deben tener labels visibles.
- Los botones deben tener estados hover y focus.
- No añadas navegación, menú lateral, login, footer complejo ni páginas adicionales.

Añade también un pequeño texto informativo:
“Tu plan se guarda únicamente en este navegador.”

Quiero que la aplicación quede funcional desde esta primera versión, no solamente como una maqueta visual.
```

---

# 6. Qué revisar después del Prompt 1

No pases inmediatamente al segundo prompt.

Prueba manualmente la aplicación.

## Prueba 1: formulario

Introduce:

```text
Asignatura: Matemáticas
Fecha del examen: una fecha dentro de 7 días
Temas:
Ecuaciones de primer grado
Sistemas de ecuaciones
Funciones
Derivadas
Integrales
Tiempo disponible: 60 minutos
```

Comprueba:

- Que permite crear el plan.
- Que aparecen varias sesiones.
- Que los temas están repartidos.
- Que existe un día de repaso.

## Prueba 2: progreso

Marca dos sesiones como completadas.

Comprueba:

- Que cambia el porcentaje.
- Que el estado se mantiene después de recargar la página.

## Prueba 3: validaciones

Prueba:

- Un formulario sin asignatura.
- Una fecha pasada.
- Una lista de temas vacía.

La aplicación debe mostrar un mensaje comprensible y no generar un plan incorrecto.

---

# 7. Mejora 1 que documentaremos

## Problema detectado

La primera versión puede generar correctamente el plan, pero la información puede resultar demasiado uniforme y costar distinguir qué toca estudiar hoy y cuánto se ha avanzado.

## Cambio que realizaremos

Mejoraremos la visualización del progreso y la lectura del plan, especialmente en móvil.

---

# 8. Prompt 2: mejora de usabilidad y seguimiento

Pega este prompt en el mismo proyecto de Lovable.

## Prompt 2 para copiar y pegar

```text
Quiero mejorar la aplicación existente sin cambiar su objetivo ni añadir backend.

Problema detectado:
El plan funciona, pero resulta difícil identificar rápidamente qué sesión corresponde a hoy y visualizar el progreso general.

Realiza estas mejoras:

1. Añade en la parte superior del plan una sección de resumen con:
- Nombre de la asignatura.
- Días disponibles.
- Número total de sesiones.
- Número de sesiones completadas.
- Porcentaje de progreso.

2. Añade una barra de progreso visual vinculada al porcentaje real de sesiones completadas.

3. Destaca claramente la sesión correspondiente a la fecha de hoy con:
- Una etiqueta “Hoy”.
- Un borde o tratamiento visual diferenciado.
- Sin usar colores con poco contraste.

4. Ordena todas las sesiones cronológicamente.

5. Cuando una sesión se marque como completada:
- Mantén la información legible.
- Añade un estado visual de “Completada”.
- Actualiza inmediatamente la barra y el porcentaje de progreso.

6. Mejora la experiencia móvil:
- Una sola columna en pantallas pequeñas.
- Botones suficientemente grandes para interacción táctil.
- Evita textos o tarjetas demasiado estrechos.
- Evita scroll horizontal.

7. Añade un estado vacío antes de crear un plan con este texto:
“Todavía no has creado un plan. Introduce los datos de tu próximo examen para empezar.”

8. Mantén toda la persistencia actual en localStorage.

9. No añadas login, Supabase, base de datos, APIs externas ni nuevas páginas.

Antes de terminar, revisa que todos los controles tengan labels accesibles y que la interfaz pueda utilizarse mediante teclado.
```

---

# 9. Qué comprobar después del Prompt 2

Comprueba:

- Que la sesión de hoy es fácil de localizar.
- Que el progreso se actualiza.
- Que el diseño se adapta a móvil.
- Que el plan existente no ha dejado de guardarse.
- Que recargar la página conserva el estado.

Haz una captura de pantalla en este punto si quieres tener evidencia de la primera mejora.

---

# 10. Mejora 2 que documentaremos

## Problema detectado

La aplicación necesita facilitar la primera prueba del usuario y controlar mejor los datos incorrectos antes de crear el plan.

## Cambio que realizaremos

Añadiremos validaciones más claras, un ejemplo precargado y mensajes de ayuda.

---

# 11. Prompt 3: mejora de validaciones y primera experiencia

Pega este tercer prompt.

## Prompt 3 para copiar y pegar

```text
Quiero realizar una segunda mejora sobre la aplicación actual.

Problema detectado:
Un usuario nuevo no tiene un ejemplo inmediato para entender cómo funciona la aplicación y algunos errores de formulario necesitan mensajes más claros.

Implementa lo siguiente:

1. Añade un botón secundario llamado:
“Cargar ejemplo”

Al pulsarlo debe rellenar el formulario con:
- Asignatura: Matemáticas
- Fecha del examen: 7 días después de la fecha actual
- Temas:
  Ecuaciones de primer grado
  Sistemas de ecuaciones
  Funciones
  Derivadas
  Integrales
- Tiempo disponible al día: 60 minutos

El botón solamente debe rellenar el formulario. El usuario deberá pulsar “Crear mi plan” para generar el plan.

2. Mejora las validaciones:
- Asignatura obligatoria.
- Fecha del examen obligatoria.
- La fecha debe ser posterior a hoy.
- Debe existir al menos un tema válido.
- Elimina automáticamente espacios sobrantes y líneas vacías.

3. Muestra mensajes de error concretos junto al campo correspondiente.

Usa textos como:
- “Escribe el nombre de la asignatura.”
- “Selecciona la fecha del examen.”
- “La fecha del examen debe ser posterior a hoy.”
- “Añade al menos un tema para crear el plan.”

4. Si solamente existe uno o dos días disponibles antes del examen, genera igualmente un plan y muestra este aviso:
“Tienes poco tiempo disponible. El plan se ha concentrado en las sesiones restantes.”

5. Antes de borrar el plan, muestra una confirmación clara:
“¿Seguro que quieres borrar el plan y todo el progreso guardado?”

6. Revisa el resultado final y elimina cualquier elemento visual o sección que no sea necesaria para el objetivo principal.

7. Mantén:
- La aplicación en una sola página.
- El almacenamiento en localStorage.
- El diseño responsive.
- La accesibilidad.
- La funcionalidad existente.

No añadas autenticación, backend, Supabase ni servicios externos.
```

---

# 12. Textos definitivos de la aplicación

Esta sección sirve como referencia para comprobar que Lovable no haya introducido textos incoherentes.

## Encabezado

### Título

```text
EstudiaPlan
```

### Subtítulo

```text
Convierte tus temas y tu fecha de examen en un plan de estudio claro.
```

---

## Formulario

### Título de sección

```text
Configura tu examen
```

### Campos

```text
Asignatura
```

```text
Fecha del examen
```

```text
Temas a estudiar
```

Texto de ayuda:

```text
Introduce un tema por línea.
```

```text
Tiempo disponible al día
```

### Botones

```text
Crear mi plan
```

```text
Cargar ejemplo
```

```text
Borrar plan
```

---

## Información sobre privacidad

```text
Tu plan se guarda únicamente en este navegador.
```

---

## Estado vacío

```text
Todavía no has creado un plan. Introduce los datos de tu próximo examen para empezar.
```

---

## Área del plan

### Título

```text
Tu plan de estudio
```

### Etiquetas

```text
Progreso
```

```text
Hoy
```

```text
Completada
```

```text
Repaso general
```

---

## Errores

```text
Escribe el nombre de la asignatura.
```

```text
Selecciona la fecha del examen.
```

```text
La fecha del examen debe ser posterior a hoy.
```

```text
Añade al menos un tema para crear el plan.
```

---

## Aviso de poco tiempo

```text
Tienes poco tiempo disponible. El plan se ha concentrado en las sesiones restantes.
```

---

## Confirmación de borrado

```text
¿Seguro que quieres borrar el plan y todo el progreso guardado?
```

---

# 13. Revisión final antes de desplegar

Realiza esta prueba completa.

## Caso de prueba recomendado

```text
Asignatura: Historia
Fecha: dentro de 8 días
Temas:
La Revolución francesa
La Revolución industrial
El imperialismo
La Primera Guerra Mundial
El periodo de entreguerras
La Segunda Guerra Mundial
Tiempo diario: 60 minutos
```

## Lista de comprobación

- [ ] Se puede crear el plan.
- [ ] Todos los temas aparecen en alguna sesión.
- [ ] Las sesiones están ordenadas por fecha.
- [ ] Existe repaso final cuando hay suficientes días.
- [ ] La sesión de hoy se distingue visualmente.
- [ ] Se puede marcar una sesión como completada.
- [ ] El progreso cambia correctamente.
- [ ] Al recargar, el plan permanece.
- [ ] Al recargar, las sesiones completadas permanecen.
- [ ] El botón “Cargar ejemplo” funciona.
- [ ] Las validaciones muestran mensajes comprensibles.
- [ ] “Borrar plan” solicita confirmación.
- [ ] La aplicación funciona correctamente desde un móvil.
- [ ] No existe scroll horizontal.
- [ ] No existe login.
- [ ] No se ha conectado Supabase.
- [ ] No se utilizan APIs externas.

---

# 14. Cómo conectar Lovable con GitHub

Lovable permite sincronizar el código del proyecto con un repositorio de GitHub.

La interfaz puede cambiar ligeramente con el tiempo, pero actualmente el acceso se encuentra en:

```text
Project settings → Git → GitHub
```

También puede estar disponible desde el menú `+` del chat del proyecto.

## Paso 1. Abrir la configuración de GitHub

Dentro del proyecto terminado:

1. Abre **Project settings**.
2. Entra en **Git**.
3. Selecciona **GitHub**.

## Paso 2. Conectar tu cuenta

Si todavía no existe una conexión:

1. Pulsa la opción para añadir o conectar una cuenta.
2. Lovable abrirá GitHub.
3. Autoriza la aplicación de Lovable.
4. Selecciona tu cuenta personal.
5. Completa la instalación solicitada.

Para una actividad de clase, lo más sencillo es utilizar una cuenta personal de GitHub.

## Paso 3. Conectar el proyecto

Una vez autorizada la cuenta:

1. Regresa a la configuración de GitHub del proyecto.
2. Pulsa **Connect** junto a la cuenta correspondiente.
3. Lovable creará un repositorio de GitHub para el proyecto.
4. La sincronización comenzará automáticamente.

El repositorio creado por Lovable es privado por defecto.

## Paso 4. Verificar la sincronización

Desde la misma configuración:

1. Comprueba que el estado aparezca como conectado.
2. Utiliza **View on GitHub**.
3. Verifica que el repositorio contiene el código del proyecto.

No es necesario descargar el proyecto manualmente para desplegarlo en Vercel.

---

# 15. Cómo publicar la aplicación en Vercel

Para este proyecto no necesitamos variables de entorno porque hemos evitado deliberadamente:

- Supabase.
- APIs externas.
- Autenticación.
- Claves privadas.

El despliegue será, por tanto, especialmente sencillo.

---

## Paso 1. Entrar en Vercel

1. Accede a tu cuenta de Vercel.
2. Es recomendable iniciar sesión utilizando la misma cuenta de GitHub en la que Lovable ha creado el repositorio.

---

## Paso 2. Crear un proyecto

En el dashboard de Vercel:

1. Pulsa **Add New** o **New Project**.
2. Busca el repositorio creado por Lovable.
3. Pulsa **Import**.

Si el repositorio no aparece:

1. Revisa la integración de GitHub de tu cuenta de Vercel.
2. Concede acceso al repositorio.
3. Regresa a la pantalla de importación.

---

## Paso 3. Revisar la configuración

Vercel suele detectar automáticamente un proyecto generado con Vite.

Comprueba los valores antes de desplegar.

### Framework Preset

Normalmente:

```text
Vite
```

### Build Command

Normalmente se detectará automáticamente:

```text
npm run build
```

### Output Directory

Para un proyecto Vite estándar:

```text
dist
```

### Root Directory

Déjala en la raíz del repositorio salvo que el código se encuentre dentro de una subcarpeta.

En un proyecto normal de Lovable no debería ser necesario modificarla.

### Environment Variables

Para la versión de EstudiaPlan descrita en esta guía:

```text
No añadir ninguna.
```

La documentación actual de Lovable recomienda Node.js 22 para su flujo estándar de despliegue externo si el proveedor solicita configurar manualmente una versión.

---

## Paso 4. Desplegar

Pulsa:

```text
Deploy
```

Vercel:

1. Instalará las dependencias.
2. Ejecutará el proceso de compilación.
3. Publicará el contenido generado.
4. Asignará una URL pública.

La dirección tendrá un formato similar a:

```text
https://nombre-del-proyecto.vercel.app
```

Guarda esta URL porque es la que debes escribir en la ficha.

---

# 16. Prueba obligatoria después del despliegue

No entregues únicamente porque Vercel muestre un despliegue correcto.

Abre la URL pública en una nueva pestaña.

## Comprueba lo siguiente

1. La página carga sin errores.
2. Se puede cargar el ejemplo.
3. Se puede generar un plan.
4. Se puede marcar una sesión como completada.
5. La página se puede recargar sin perder el plan.
6. El diseño funciona en una ventana estrecha.
7. No aparecen errores visibles.

## Prueba adicional recomendada

Abre la URL en el móvil.

Esto sirve tanto para comprobar el diseño responsive como para obtener una buena captura de pantalla para la entrega.

---

# 17. Qué ocurre cuando haces cambios posteriores en Lovable

El proyecto de Lovable queda sincronizado con GitHub.

Vercel despliega desde ese repositorio.

Por tanto, el flujo habitual es:

```text
Cambio en Lovable
        ↓
Sincronización con GitHub
        ↓
Nuevo despliegue de Vercel
```

Después de una modificación importante:

1. Espera a que Lovable termine de generar el cambio.
2. Comprueba que la sincronización con GitHub ha finalizado.
3. Abre Vercel.
4. Revisa el nuevo despliegue.
5. Prueba de nuevo la URL de producción.

---

# 18. Problemas frecuentes durante el despliegue

## El repositorio no aparece en Vercel

Causa probable:

- Vercel no tiene permiso para acceder al repositorio.

Solución:

- Revisa la integración de GitHub de Vercel y concede acceso al repositorio correspondiente.

---

## El proyecto compila con error

Primero comprueba:

- Que Vercel ha detectado correctamente el framework.
- Que el comando es `npm run build`.
- Que el directorio de salida es `dist`.

No empieces a cambiar opciones al azar. Abre el log de compilación y localiza el primer error real.

---

## La página principal funciona pero una ruta devuelve 404

La aplicación propuesta en esta guía es de una sola página y no necesita rutas adicionales.

Si Lovable hubiera añadido React Router y varias rutas, la navegación directa a una ruta podría requerir una regla de fallback hacia `index.html`.

Para evitar este problema en la actividad, la recomendación es mantener EstudiaPlan como una única pantalla.

---

## Los datos no aparecen en otro dispositivo

Es el comportamiento esperado.

Los datos están almacenados en `localStorage`, por lo que pertenecen al navegador concreto en el que se crearon.

Esto no es un error.

---

# 19. Capturas de pantalla recomendadas

La ficha indica que se puede entregar el enlace y/o capturas.

Aunque dispongas del enlace, es recomendable entregar cuatro capturas.

## Captura 1

Formulario inicial.

Debe verse:

- Nombre de la aplicación.
- Campos.
- Botones.

## Captura 2

Plan generado.

Debe verse:

- Resumen.
- Progreso.
- Varias sesiones.

## Captura 3

Plan parcialmente completado.

Debe verse:

- Al menos una sesión completada.
- Barra de progreso actualizada.

## Captura 4

Vercel.

Puede mostrar:

- El despliegue correcto.
- La URL pública.

No incluyas información privada de cuentas o tokens.

---

# 20. Texto completo para rellenar la ficha de la actividad

A continuación tienes respuestas preparadas para copiar en la ficha.

Los únicos elementos que debes completar personalmente son:

- Curso / módulo.
- Fecha.
- Nombres de la pareja.
- URL real de Vercel.

---

## 3. Definición del proyecto

### Título de la app

```text
EstudiaPlan
```

### Usuario objetivo

```text
Estudiantes de secundaria, Bachillerato, Formación Profesional o universidad que necesiten organizar el estudio de un examen y distribuir los temas pendientes entre los días disponibles.
```

### Problema que resuelve

```text
Muchos estudiantes saben qué contenidos tienen que estudiar, pero les cuesta repartirlos de forma realista antes de un examen. EstudiaPlan transforma una fecha, una lista de temas y el tiempo disponible en un plan diario sencillo. De esta forma, el alumnado puede visualizar el trabajo pendiente y controlar su progreso.
```

### Qué hace la app

Primera funcionalidad:

```text
Genera automáticamente un plan de estudio a partir de la asignatura, la fecha del examen, los temas y el tiempo disponible.
```

Segunda funcionalidad:

```text
Distribuye los temas entre los días disponibles y reserva una sesión final de repaso cuando existe tiempo suficiente.
```

Tercera funcionalidad:

```text
Permite marcar las sesiones como completadas, muestra el progreso y guarda el plan en el navegador.
```

---

# 21. Prompts que escribir en la ficha

La ficha tiene poco espacio. No es necesario copiar los prompts completos utilizados en Lovable.

Puedes utilizar estas versiones resumidas.

## Prompt 1

```text
Crear EstudiaPlan, una app responsive en español para generar un plan de estudio a partir de la asignatura, fecha de examen, temas y tiempo diario. Debe distribuir los temas por días, permitir completar sesiones y guardar todo en localStorage, sin backend ni autenticación.
```

## Prompt 2

```text
Mejorar la usabilidad mostrando un resumen y una barra de progreso, destacando la sesión de hoy y haciendo más clara la visualización de sesiones completadas. Optimizar también la experiencia en móvil y la accesibilidad.
```

## Prompt 3

```text
Añadir un botón para cargar datos de ejemplo y mejorar las validaciones del formulario con mensajes claros. Gestionar también los casos con muy pocos días disponibles y mejorar la confirmación antes de borrar el plan.
```

---

# 22. Texto para “Iteraciones y mejoras”

## Mejora 1: problema detectado y cambio realizado

```text
El primer resultado permitía crear el plan, pero era difícil identificar rápidamente la sesión del día y el progreso conseguido. Se añadió un resumen, una barra de progreso, un estado visual para las sesiones completadas y una indicación específica para la sesión de hoy.
```

## Mejora 2: problema detectado y cambio realizado

```text
La primera experiencia no explicaba suficientemente cómo probar la aplicación y las validaciones eran poco claras. Se añadió un botón para cargar un ejemplo, mensajes de error específicos y una mejor gestión de fechas o formularios incompletos.
```

---

# 23. Texto para “Despliegue en Vercel”

Marca:

```text
[X] App desplegada y accesible mediante enlace.
```

Cuando hayas terminado realmente el despliegue.

## Enlace a la app

```text
PEGAR AQUÍ LA URL REAL DE VERCEL
```

Por ejemplo:

```text
https://estudiaplan.vercel.app
```

No copies este ejemplo como si fuera tu URL real.

## Comentarios técnicos

```text
La aplicación se ha creado con Lovable y se ha sincronizado con un repositorio de GitHub para desplegarla en Vercel. Funciona completamente en el navegador, no utiliza backend ni base de datos y almacena el plan y el progreso mediante localStorage.
```

---

# 24. Texto para la reflexión final

## ¿Qué parte ha sido más fácil y cuál más difícil?

```text
La parte más fácil fue crear la estructura inicial de la interfaz mediante un prompt detallado. La parte más difícil fue revisar el resultado generado, detectar problemas de uso y explicar con precisión a la IA qué cambios debía realizar sin modificar funcionalidades que ya funcionaban correctamente.
```

---

## ¿Qué riesgos o limitaciones ves en usar IA para crear aplicaciones?

```text
La IA puede generar código o comportamientos incorrectos aunque el resultado visual parezca funcionar. También puede añadir dependencias o funcionalidades innecesarias y no siempre interpreta exactamente los requisitos. Por eso es necesario probar la aplicación, revisar cada cambio y no introducir datos sensibles sin comprender cómo se almacenan o procesan.
```

---

## Si tuvieras una semana más, ¿qué tres mejoras importantes harías?

### Mejora 1

```text
Permitir editar manualmente las sesiones y mover temas de un día a otro.
```

### Mejora 2

```text
Añadir diferentes niveles de dificultad para dedicar más tiempo a los temas que el estudiante considere más complicados.
```

### Mejora 3

```text
Crear un sistema opcional de cuentas para sincronizar el plan entre diferentes dispositivos.
```

---

# 25. Guion breve para explicar el proyecto al profesor

Si tienes que presentarlo oralmente, puedes utilizar esta estructura.

## 1. Problema

```text
Elegimos el problema de la planificación antes de un examen. Muchas veces un estudiante conoce los temas pendientes, pero no sabe cómo repartirlos entre los días que quedan.
```

## 2. Solución

```text
Creamos EstudiaPlan. El usuario introduce la fecha del examen, los temas y el tiempo diario disponible, y la aplicación genera un plan organizado por sesiones.
```

## 3. Uso de IA

```text
Utilizamos Lovable para generar la primera versión mediante un prompt detallado. Después probamos el resultado y realizamos dos iteraciones mediante nuevos prompts: una para mejorar la visualización del progreso y otra para mejorar las validaciones y la primera experiencia de uso.
```

## 4. Tecnología

```text
La aplicación funciona únicamente en el navegador y guarda los datos mediante localStorage. La sincronizamos con GitHub y la desplegamos públicamente en Vercel.
```

## 5. Limitaciones

```text
El plan solamente se guarda en el navegador actual y el reparto de temas es automático pero sencillo. En una versión futura permitiríamos ajustar la dificultad de cada tema y sincronizar los datos entre dispositivos.
```

---

# 26. Checklist final de entrega

Antes de dar la actividad por terminada:

## Lovable

- [ ] Se ha utilizado el Prompt 1.
- [ ] Se ha probado el primer resultado.
- [ ] Se ha utilizado el Prompt 2.
- [ ] Se ha comprobado la primera mejora.
- [ ] Se ha utilizado el Prompt 3.
- [ ] Se ha comprobado la segunda mejora.
- [ ] La aplicación funciona en móvil.
- [ ] No se ha añadido backend innecesario.

## GitHub

- [ ] Lovable está conectado con GitHub.
- [ ] El repositorio existe.
- [ ] El código está sincronizado.

## Vercel

- [ ] El repositorio está importado.
- [ ] El despliegue ha finalizado correctamente.
- [ ] Existe una URL pública.
- [ ] La aplicación se ha probado desde la URL de Vercel.

## Ficha

- [ ] Título.
- [ ] Usuario objetivo.
- [ ] Problema.
- [ ] Tres funcionalidades.
- [ ] Tres prompts.
- [ ] Dos mejoras.
- [ ] Estado de despliegue.
- [ ] URL real.
- [ ] Comentarios técnicos.
- [ ] Reflexión.
- [ ] Tres mejoras futuras.

## Evidencias

- [ ] Captura del formulario.
- [ ] Captura del plan generado.
- [ ] Captura del progreso.
- [ ] Captura o enlace del despliegue.

---

# 27. Fuentes técnicas consultadas

Documentación oficial consultada para verificar el flujo actual de despliegue:

- Lovable: sincronización de proyectos con GitHub  
  https://docs.lovable.dev/integrations/github

- Lovable: despliegue y alojamiento fuera de Lovable Cloud  
  https://docs.lovable.dev/tips-tricks/external-deployment-hosting

- Vercel: despliegue desde repositorios Git  
  https://vercel.com/docs/git

- Vercel: proyectos Vite  
  https://vercel.com/docs/frameworks/frontend/vite

---

# 28. Ruta mínima recomendada

Si necesitas completar la actividad rápidamente, sigue exactamente este orden:

1. Crear el proyecto en Lovable.
2. Pegar el Prompt 1.
3. Probar el resultado.
4. Pegar el Prompt 2.
5. Probar el progreso.
6. Pegar el Prompt 3.
7. Hacer una prueba final.
8. Conectar Lovable con GitHub.
9. Importar el repositorio en Vercel.
10. Pulsar Deploy.
11. Probar la URL pública.
12. Hacer las capturas.
13. Copiar en la ficha los textos del apartado 20 en adelante.
14. Sustituir la URL de ejemplo por la URL real.
15. Entregar la ficha, el enlace y las capturas.
