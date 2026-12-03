# Conectar una actividad HTML de GitHub Pages con BoxAbalar

Manual para docentes y asistentes de IA. Revisión: 30 de noviembre de 2026. Edición ampliada tras contrastar la guía anterior de envío directo.

Todos los nombres de actividades, respuestas e identificadores de ejemplo son ficticios. No se incluyen cuentas, repositorios, enlaces de participación ni datos personales de ninguna persona. El dominio de BoxAbalar es el del servicio institucional.

## 1. Instrucciones para una persona docente

### 1.1. Qué vas a conseguir y qué necesitas

Tu alumnado verá la actividad HTML que ya tienes publicada. Al pulsar **Enviar**, su navegador enviará las respuestas directamente a Formularios de BoxAbalar. Cada envío aceptado quedará como una nueva respuesta; si vinculas una hoja de resultados, aparecerá como una fila nueva en ella. No hace falta incrustar el formulario, abrir otra pestaña ni contratar un servicio intermediario.

Necesitas poder editar el archivo de tu actividad en GitHub, conocer su dirección pública de GitHub Pages y entrar en BoxAbalar con una cuenta que tenga la aplicación **Formularios**. Tener un HTML guardado en un repositorio no equivale a tenerlo publicado como página web: abre primero la dirección pública y comprueba que la actividad funciona.

Esta receta utiliza un formulario que permite responder mediante enlace público, sin iniciar sesión. El enlace debe permitir **enviar**, sin conceder acceso a resultados ni edición. Si tu actividad exige identificar de manera fiable al alumnado o impedir que una persona responda varias veces, este sistema público por sí solo no cumple ese requisito.

**Límite importante:** la página puede enviar en segundo plano, pero, con la configuración descrita, no puede leer si BoxAbalar aceptó o rechazó la solicitud. Por eso mostrará «Solicitud enviada. El guardado se comprueba en BoxAbalar», nunca «Respuesta guardada correctamente». La configuración solo se considera terminada después de comprobar respuestas ficticias dentro de BoxAbalar.

Antes de utilizar datos reales, aplica el procedimiento del centro para el alojamiento y la recogida de información. Este manual describe una conexión técnica; no acredita por sí solo que cualquier actividad o alojamiento estén autorizados.

### 1.2. Preparar un ejemplo y conservar una copia del HTML

Usaremos la actividad ficticia **Taller creativo** con dos campos:

| Campo visible en el HTML | Pregunta de BoxAbalar | Tipo en BoxAbalar | Respuesta de prueba |
| --- | --- | --- | --- |
| Código de prueba | Código de prueba | Respuesta corta | PRUEBA-A-001 |
| Taller elegido | Taller elegido | Respuesta corta | Astronomía |

En este ejemplo ambos destinos son preguntas de texto. Aunque en el HTML el taller se elija con un desplegable, BoxAbalar recibirá su nombre como texto. Así evitamos confundir el texto de una opción con su identificador interno.

Si el editor de BoxAbalar ofrece una validación por expresión regular para la pregunta de texto, puedes limitar `Taller elegido` a `^(Astronomía|Robótica)$`. Escríbela únicamente en el ajuste destinado a esa validación, si existe, y comprueba que el servidor rechaza otro valor en una prueba ficticia. No basta con limitar el desplegable del HTML: una petición enviada fuera de tu página puede contener otro texto. Si no encuentras ese ajuste, no des por hecha la validación en el servidor.

1. Abre tu repositorio en GitHub y localiza el HTML que publica la actividad, por ejemplo `actividad.html`.
2. Anota la rama y carpeta en las que está. En **Settings → Pages** puedes consultar de dónde se publica la página. Si ya funciona, conserva esa configuración.
3. Descarga una copia del HTML mediante **Download raw file** o abre **Raw** y guarda el contenido como archivo `.html`. Conserva también los archivos JavaScript externos que vayas a modificar.
4. Anota la dirección pública de la actividad. Un ejemplo inventado de su estructura es `https://CUENTA.github.io/REPOSITORIO/actividad.html`; debes usar tu dirección real.

### 1.3. Crear el formulario receptor

1. Entra en [BoxAbalar](https://boxabalar.edu.xunta.gal/).
2. Abre **Formularios** desde el menú superior o **Más aplicaciones**.
3. Pulsa la opción para crear un formulario y ponle el título `Taller creativo`.
4. Añade una pregunta de **Respuesta corta** llamada `Código de prueba` y otra del mismo tipo llamada `Taller elegido`.
5. Marca ambas como obligatorias. No añadas otras preguntas obligatorias que el HTML no vaya a enviar.
6. En la configuración de compartición, crea un **enlace público para responder**. Los rótulos pueden variar según la versión: busca **Compartir**, **Compartición** o **Añadir enlace**.
7. Comprueba que ese enlace no permite consultar resultados ni editar el formulario. Mantén el formulario abierto, sin una fecha de inicio futura ni una fecha de cierre vencida. Para esta prueba, permite varios envíos si existe ese ajuste.
8. Copia el enlace y ábrelo en una ventana privada o de incógnito, sin iniciar sesión. Debes ver las dos preguntas y poder contestarlas. Una ventana privada no da acceso a una red institucional a la que el equipo no esté conectado.

Si pide iniciar sesión, revisa que has copiado el enlace de participación pública y no la dirección del editor. Si la institución no permite enlaces públicos, esta receta no puede aplicarse tal cual.

**No necesitas activar una API aparte ni crear una contraseña de aplicación.** Formularios proporciona el punto de recepción. Para los envíos públicos se usa el identificador del formulario y el token de participación. Las credenciales docentes se utilizan únicamente para administrar el formulario, nunca se incorporan al HTML.

### 1.4. Vincular la hoja de cálculo

Este paso es necesario si quieres una hoja que vaya recogiendo los envíos. El formulario puede recibir respuestas sin ella.

1. En tu sesión docente, abre el formulario y entra en **Resultados**.
2. Busca **Crear hoja de cálculo**, **Vincular archivo de resultados** o la opción equivalente. En la interfaz de referencia se utiliza **Crear hoja de cálculo → Crear XLSX**.
3. Elige una carpeta privada y un nombre como `Taller creativo - respuestas.xlsx`.
4. Comprueba que aparece una opción como **Abrir hoja de cálculo**, indicando que ha quedado vinculada.
5. Revisa también los permisos de la carpeta: una carpeta compartida puede dar acceso al archivo a otras personas.

Descargar un Excel una vez no establece una actualización automática. Crear un Excel vacío desde Archivos tampoco lo conecta al formulario. Debe quedar vinculado desde Formularios. Si tu versión solo permite exportar, podrás descargar los resultados, pero no debes dar por hecha la sincronización.

La actualización del archivo puede realizarse en segundo plano. Considera la hoja vinculada como salida de resultados: realiza tus cálculos en una copia independiente si necesitas conservar modificaciones propias. [Código de sincronización de Nextcloud Forms](https://github.com/nextcloud/forms/blob/main/lib/BackgroundJob/SyncSubmissionsWithLinkedFileJob.php).

### 1.5. Obtener la dirección de envío y los identificadores

No basta con pegar el enlace público en el HTML. Necesitas la dirección de recepción y saber qué número identifica cada pregunta. Los números que aparecen a continuación son ficticios.

| Valor que debes anotar | Ejemplo ficticio | Significado |
| --- | --- | --- |
| URL de envío | `https://boxabalar.edu.xunta.gal/ocs/v2.php/apps/forms/api/v3/forms/1234/submissions?format=json` | Dirección que recibe las respuestas |
| `shareHash` | `TOKEN_PUBLICO_DE_TU_FORMULARIO` | Token del enlace para responder |
| ID de Código de prueba | `201` | Número interno de la primera pregunta |
| ID de Taller elegido | `202` | Número interno de la segunda pregunta |

Para descubrirlos, observa un envío ficticio del formulario oficial:

1. Mantén abierta la ventana privada con el **enlace público de BoxAbalar**.
2. Pulsa `F12` o `Ctrl+Mayús+I`. En algunos equipos debes usar `Fn+F12`. Se abrirán las herramientas de desarrollo del navegador.
3. Abre **Red** o **Network**. Si hay un botón para conservar el registro, actívalo. Mantén este panel abierto mientras envías.
4. Escribe `PRUEBA-NATIVA-001` y `Astronomía` en las dos preguntas. Pulsa Enviar en el formulario oficial. Este envío crea una respuesta ficticia real.
5. En el filtro de Red escribe `submissions`. Selecciona la petición **POST** correspondiente al envío, no una petición GET que solo consulta información.
6. En **Encabezados / Headers**, copia la **URL de solicitud / Request URL**. Debe pertenecer a BoxAbalar y terminar en una ruta de envío, normalmente `/forms/UN_NUMERO/submissions`, quizá seguida de `?format=json`.
7. Abre **Carga útil / Payload**. Puede aparecer como JSON o como datos de formulario. Busca `shareHash` y copia su valor sin comillas.
8. Despliega `answers`. La clave cuya lista contiene `PRUEBA-NATIVA-001` es el ID de la pregunta Código. La que contiene `Astronomía` es el ID de Taller. No confundas estos números con la posición visual de la pregunta.
9. Si la carga útil está contraída, usa las flechas para expandirla o la vista de código de esa carga útil. En un envío de texto verás una estructura equivalente a:

```json
{
  "shareHash": "TOKEN_PUBLICO_DE_TU_FORMULARIO",
  "answers": {
    "201": ["PRUEBA-NATIVA-001"],
    "202": ["Astronomía"]
  }
}
```

10. En tu sesión docente, confirma que esa respuesta aparece en **Resultados**. Así compruebas que el formulario oficial funciona antes de conectar el HTML.

No copies cookies, cabeceras de autorización ni peticiones completas como cURL. Tampoco necesitas exportar un archivo HAR. Anota únicamente los cuatro valores de la tabla. Si no aparece `shareHash`, verifica que la prueba se hizo desde el enlace público sin sesión; no lo sustituyas por la cadena de la dirección de edición.

El número que sigue a `/forms/` en la URL de envío es el **FORM_ID**. Es distinto tanto del token de participación como de cualquier cadena incluida en la dirección privada del editor. El enlace público suele tener la forma `/index.php/apps/forms/s/TOKEN_PUBLICO`; úsalo para abrir las preguntas, no como URL del POST. Si necesitas una alternativa para obtener los IDs, el apartado 2.4 incluye una lectura opcional con PowerShell que también puede utilizar una persona.

La API documentada usa `POST /api/v3/forms/{formId}/submissions`, con `shareHash` para participación pública y `answers` como listas por ID de pregunta. Los tipos con opciones pueden requerir IDs de opciones. La versión instalada debe prevalecer sobre ejemplos de otra versión. [API de Nextcloud Forms](https://github.com/nextcloud/forms/blob/main/docs/API_v3.md#insert-a-submission).

### 1.6. Adaptar tu HTML existente

La siguiente receta sirve para una actividad cuyos resultados se leen de controles HTML (`input`, `select` o `textarea`). Si tu juego calcula un resultado en JavaScript, consulta también la adaptación al final de este paso.

**Abrir el editor:** en GitHub, abre el archivo de la actividad y pulsa el lápiz **Edit this file**. Trabaja sobre la rama que realmente publica Pages. No pulses todavía **Commit changes**: primero completa todos los cambios.

**Preparar el formulario visible:** localiza las preguntas de tu actividad. Para el ejemplo, su estructura mínima es esta. Puedes conservar tus clases, colores y estilos:

```html
<form id="actividad-boxabalar">
  <label for="codigo-prueba">Código de prueba</label>
  <input id="codigo-prueba" type="text" maxlength="80" required>

  <label for="taller-elegido">Taller elegido</label>
  <select id="taller-elegido" required>
    <option value="">Elige un taller</option>
    <option value="Astronomía">Astronomía</option>
    <option value="Robótica">Robótica</option>
  </select>

  <aside id="aviso-boxabalar" role="note">
    <p>Al enviar, el navegador puede pedir a este sitio
      (<span id="origen-actividad"></span>) permiso para acceder a la red local.
      Puede ocurrir si BoxAbalar se alcanza mediante una dirección interna
      desde esta red. Si aparece y lo bloqueas, puede impedir el envío.
      El permiso se concede al sitio, no únicamente a esta encuesta.
      Consulta al docente si tienes dudas.</p>
    <button id="entendido-boxabalar" type="button">Entendido</button>
  </aside>

  <button id="enviar-boxabalar" type="submit" disabled>Enviar respuesta</button>
  <p id="estado-boxabalar" role="status" aria-live="polite"></p>
  <noscript>Activa JavaScript para enviar desde esta actividad.</noscript>
</form>
```

Si ya existe un `<form>`, adapta ese mismo formulario: no metas un formulario dentro de otro. Cada `id` debe aparecer una sola vez en la página. Elimina del formulario antiguo `target="_blank"`, atributos `onsubmit` y el código que enviaba a otro servicio. Sustituye su manejador de envío por el siguiente; conservar dos manejadores puede enviar dos veces. Si está en un archivo `.js` enlazado, modifica ese archivo desde GitHub también. Conserva el código que corrige o presenta la actividad, integrando el envío después de que haya calculado el resultado.

**Añadir la conexión:** busca `</body>` al final del HTML y pega justo antes este bloque completo. Debe aparecer después de los controles anteriores.

```html
<script>
(() => {
  const CONFIG = {
    endpoint: 'PEGA_AQUI_LA_URL_DE_ENVIO',
    shareHash: 'PEGA_AQUI_EL_SHAREHASH',
    campos: [
      { idHTML: 'codigo-prueba', idPregunta: 'ID_PREGUNTA_CODIGO' },
      { idHTML: 'taller-elegido', idPregunta: 'ID_PREGUNTA_TALLER' }
    ]
  };

  const form = document.getElementById('actividad-boxabalar');
  const boton = document.getElementById('enviar-boxabalar');
  const estado = document.getElementById('estado-boxabalar');
  const aviso = document.getElementById('aviso-boxabalar');
  const claveAviso = 'aviso-boxabalar-v1:' + location.pathname;
  document.getElementById('origen-actividad').textContent = location.host;

  try { aviso.hidden = localStorage.getItem(claveAviso) === 'visto'; }
  catch { aviso.hidden = false; }
  document.getElementById('entendido-boxabalar').addEventListener('click', () => {
    aviso.hidden = true;
    try { localStorage.setItem(claveAviso, 'visto'); } catch {}
  });

  let configurado = false;
  let enviando = false;
  let intentoFinalizado = false;
  const controles = CONFIG.campos.map(c => document.getElementById(c.idHTML));
  try {
    const destino = new URL(CONFIG.endpoint);
    configurado = destino.origin === 'https://boxabalar.edu.xunta.gal'
      && /\/apps\/forms\/api\/v3\/forms\/\d+\/submissions\/?$/.test(destino.pathname)
      && CONFIG.shareHash.length > 0
      && !CONFIG.shareHash.startsWith('PEGA_AQUI')
      && CONFIG.campos.every(c => /^\d+$/.test(c.idPregunta))
      && controles.every(c => c !== null);
  } catch {}

  // También impide la navegación normal si falta configurar la conexión.
  form.addEventListener('submit', async evento => {
    evento.preventDefault();
    if (!configurado || enviando || intentoFinalizado) return;
    if (!form.reportValidity()) return;

    const valores = controles.map(c => c.value.trim());
    if (valores.some(v => v === '')) {
      estado.textContent = 'Completa todas las respuestas.';
      return;
    }

    const datos = new URLSearchParams();
    datos.append('shareHash', CONFIG.shareHash);
    CONFIG.campos.forEach((campo, i) => {
      datos.append(`answers[${campo.idPregunta}][]`, valores[i]);
    });

    enviando = true;
    boton.disabled = true;
    const desactivadosAntes = controles.map(c => c.disabled);
    controles.forEach(c => { c.disabled = true; });
    estado.textContent = 'Enviando… Espera sin cerrar esta página.';

    try {
      await fetch(CONFIG.endpoint, {
        method: 'POST',
        mode: 'no-cors',
        credentials: 'omit',
        referrerPolicy: 'no-referrer',
        body: datos
      });
      estado.textContent = 'Solicitud enviada. El guardado se comprueba en BoxAbalar.';
    } catch {
      estado.textContent = 'No se pudo comprobar el envío. Consulta al docente antes de repetirlo.';
    } finally {
      enviando = false;
      intentoFinalizado = true;
      controles.forEach((c, i) => { c.disabled = desactivadosAntes[i]; });
      // Se conserva el contenido y se evita repetir el mismo intento por doble clic.
      boton.disabled = true;
    }
  });

  boton.disabled = !configurado;
  if (!configurado) {
    estado.textContent = 'Falta configurar la conexión con BoxAbalar.';
  }
})();
</script>
```

**Sustituir los cuatro marcadores:**

1. Cambia `PEGA_AQUI_LA_URL_DE_ENVIO` por la URL completa del paso 1.5.
2. Cambia `PEGA_AQUI_EL_SHAREHASH` por el valor de `shareHash`.
3. Cambia `ID_PREGUNTA_CODIGO` por el número real de esa pregunta.
4. Cambia `ID_PREGUNTA_TALLER` por el número real de esa pregunta.

Conserva las comillas simples alrededor de los valores y las comas del ejemplo. No uses literalmente `1234`, `201` o `202` salvo que coincidan con tus identificadores reales.

Para adaptar otros campos, asigna a cada control HTML un `id` único y añade una entrada a `CONFIG.campos` con ese `idHTML` y el `idPregunta` obtenido de BoxAbalar. Por cada campo añadido, crea primero su pregunta receptora y vuelve a observar el envío nativo. Los nombres visibles pueden ser diferentes: la conexión depende de los identificadores.

Este código recoge un solo valor de texto por control. Para casillas múltiples, preguntas de opciones nativas de Forms, archivos o matrices, no basta con añadir un `id`: hay que adaptar la serialización al tipo y versión de la API. La guía para IA describe cómo abordarlo.

Si tu actividad calcula una puntuación, puedes crear una pregunta de texto `Puntuación` en BoxAbalar y un `<input type="hidden" id="puntuacion-final">` dentro de tu formulario. En la función que termina la corrección, asigna el resultado real con `document.getElementById('puntuacion-final').value = String(puntuacion);`, usando el nombre real de la variable de tu aplicación. Añade su correspondencia a `CONFIG.campos`. No envíes antes de calcularlo. Un resultado calculado en el navegador puede manipularse: esta conexión no certifica la autenticidad de una calificación.

Si existe una política `Content-Security-Policy`, comprueba que permite conectar con `https://boxabalar.edu.xunta.gal` mediante `connect-src` y ejecutar el script según la política de la página. No suprimas todas sus restricciones para resolverlo; una aplicación con una política estricta puede requerir colocar el código en su archivo JavaScript autorizado.

Si tu página es autónoma, no realiza otras conexiones JavaScript y todavía no tiene una CSP, puedes añadir dentro de `<head>`, antes de los scripts, esta restricción de conexiones:

```html
<meta http-equiv="Content-Security-Policy"
      content="connect-src https://boxabalar.edu.xunta.gal">
```

Es una opción para esa página sencilla, no una instrucción para sustituir una política existente. Puede bloquear cargas de datos u otras funciones de tu actividad; revisa sus necesidades antes de incorporarla. `connect-src` limita conexiones como `fetch`, pero por sí sola no limita todas las cargas de imágenes, scripts ni todos los posibles envíos de información. No equivale a una garantía de privacidad. [Referencia de la directiva connect-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/connect-src).

### 1.7. Qué significa el aviso de red y el mensaje de envío

El aviso propio de la página aparece antes del envío. **Entendido** solo lo oculta; no acepta el permiso del navegador. El código recuerda esa elección en `localStorage`, sin guardar respuestas. El permiso real y su duración dependen del navegador y de sus políticas. Puede volver a solicitarse en otro equipo, perfil, sesión privada o tras borrar permisos. No prometas que se concede para siempre.

El permiso de red local puede aparecer si, desde esa red, el dominio de BoxAbalar resuelve a una dirección privada. No significa necesariamente que el servidor esté en el aula. Si aparece, consulta las instrucciones del centro para autorizarlo; si se bloquea, puede impedir la conexión. No es un consentimiento de protección de datos. [Explicación de Chrome sobre acceso a red local](https://developer.chrome.com/blog/local-network-access).

`mode: 'no-cors'` permite este tipo limitado de solicitud entre sitios, con respuesta opaca. No permite saltarse permisos de red, autenticación ni validaciones. El código no puede leer el estado HTTP ni el contenido de esa respuesta; tampoco debe deducir un error del valor `response.ok`. Por ello, un rechazo del servidor puede terminar mostrando «Solicitud enviada». [MDN: modo de las solicitudes](https://developer.mozilla.org/en-US/docs/Web/API/Request/mode).

Para mostrar **guardado confirmado** en el propio HTML hace falta una respuesta legible: por ejemplo, una configuración CORS autorizada en el servidor para el origen de la actividad, o una integración servida desde el mismo origen. Un docente no puede activar CORS poniendo una cabecera en su HTML. Esta receta no necesita ese cambio, pero conserva la limitación indicada.

**Conserva el comportamiento de redirección por defecto de `fetch`.** No añadas `redirect: 'manual'` ni `redirect: 'error'` a este envío entre orígenes con `no-cors`: el algoritmo de Fetch exige `follow` en ese caso y puede rechazar la petición antes de enviarla. Seguir una redirección de la petición en segundo plano no abre una pestaña ni sustituye la actividad. Comprueba durante las pruebas que el destino sigue siendo el servicio esperado. [Estándar Fetch: Main fetch](https://fetch.spec.whatwg.org/#concept-main-fetch).

### 1.8. Guardar en GitHub y comprobar que funciona

1. Revisa en el editor que los cuatro marcadores están sustituidos y pulsa **Commit changes**. Usa un mensaje como `Conectar actividad con BoxAbalar` y confirma el guardado en la rama publicada. Si tu repositorio exige una propuesta de cambios, completa su revisión y fusión según el procedimiento del proyecto.
2. Espera al despliegue de GitHub Pages. En **Actions** o en el estado de Pages comprueba que ha terminado correctamente. No cambies el origen de publicación si ya estaba configurado.
3. Abre la URL pública real de la actividad en una ventana privada. No uses la vista de código de GitHub. Si ves una versión antigua, recarga con `Ctrl+F5`.
4. Envía `PRUEBA-HTML-001` y `Astronomía`. Atiende el permiso de red si aparece. La actividad debe permanecer visible, sin pestaña adicional.
5. En tu sesión docente, abre **Formularios → Taller creativo → Resultados**. Busca exactamente `PRUEBA-HTML-001` y comprueba que `Astronomía` está asociada a esa respuesta.
6. Abre la hoja vinculada desde Resultados y comprueba la misma fila. Si tarda, espera y vuelve a abrir la versión actual; una copia descargada antes no cambia sola.
7. Para una segunda prueba independiente, recarga la actividad y envía `PRUEBA-HTML-002` y `Robótica`. Comprueba que existen las dos respuestas y dos filas, sin sobrescribir la primera ni duplicar cada envío.
8. Haz al menos una prueba desde un equipo y una red equivalentes a los que usará el alumnado. Que funcione en el ordenador docente no demuestra que otra red permita llegar a BoxAbalar.

El botón permanece desactivado después de cada intento para evitar repetirlo por accidente. Si hay un error, comprueba Resultados antes de recargar y reenviar: el servidor podría haber recibido el primer intento. Esta precaución no garantiza una entrega única; una persona puede recargar y responder otra vez. Cada nuevo envío aceptado es un registro distinto.

No des por finalizada la configuración hasta observar las respuestas en BoxAbalar. [Edición de archivos en GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files).

Para distinguir una versión durante el diagnóstico, puedes abrir `actividad.html?v=REFERENCIA_DEL_COMMIT`, sustituyendo la referencia por la del cambio publicado; si la URL ya contiene `?`, añade `&v=...`. Esto puede evitar una copia en caché del HTML, pero no publica los cambios ni garantiza renovar los archivos JavaScript externos o la caché de un service worker. Confirma siempre que el despliegue terminó y que el código servido es el nuevo.

### 1.9. ¿Por dónde viajan los datos?

El recorrido previsto por el código de este manual es:

```text
GitHub Pages ── entrega el HTML, estilos y JavaScript ──► navegador
                                                          │
                                                se escriben respuestas
                                                          │
                                               se pulsa Enviar
                                                          │
                                            POST cifrado mediante HTTPS
                                                          ▼
                                                API de BoxAbalar
                                                          │
                                       valida y guarda en Formularios
                                                          │
                                            sincroniza resultados
                                                          ▼
                                             hoja vinculada en BoxAbalar
```

1. **Al abrir la página**, el navegador solicita los archivos a GitHub Pages. GitHub conoce datos de esa visita; su documentación indica que registra la dirección IP por seguridad. La página pública y su código pueden ser examinados por sus visitantes. [GitHub Pages: recogida de datos](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection).
2. **Al escribir**, las respuestas están en los controles y en la memoria del navegador. El código de ejemplo no las guarda en almacenamiento local ni las envía mientras se escribe. Si tu aplicación previa tiene analítica, scripts externos, autoguardado o integraciones, revísalos: este comportamiento no puede afirmarse de un HTML cualquiera sin inspeccionarlo.
3. **Al pulsar Enviar**, JavaScript prepara un cuerpo con el token público y las respuestas. El navegador establece una conexión HTTPS hacia BoxAbalar. En esta integración GitHub no actúa como intermediario del POST. La conexión pasa por la infraestructura de red y de acceso del servicio; HTTPS protege el contenido en tránsito hasta su terminación TLS. No impide que el propio equipo, el servicio receptor o sistemas autorizados de inspección puedan tratar información.
4. **Al recibirlo**, BoxAbalar comprueba el formulario, el enlace y las respuestas. Si acepta el envío, lo guarda en Formularios. El servicio puede disponer de datos técnicos de conexión; que no se pidan nombres no convierte automáticamente todas las respuestas en anónimas.
5. **Después**, el mecanismo de sincronización actualiza el archivo vinculado dentro de BoxAbalar. El navegador del alumnado no recibe permisos para abrir o editar ese archivo. Su acceso depende de los permisos que hayas configurado en BoxAbalar.
6. **Al finalizar la petición**, la página muestra un mensaje limitado porque no puede leer la respuesta del servidor. La comprobación del guardado se realiza en Resultados.

El token público estará visible en el código. Debe conceder solamente participación, nunca acceso a resultados. Quien lo copie puede intentar enviar respuestas fuera de tu interfaz; los límites del HTML no sustituyen validaciones del servidor. Protege también la cuenta de GitHub: alguien con permiso para cambiar el JavaScript publicado podría modificar el destino o añadir otra transmisión.

### 1.10. Problemas habituales y mantenimiento

| Problema | Qué revisar |
| --- | --- |
| El botón sigue desactivado al abrir | Marcadores sin sustituir, IDs no numéricos, controles con otro `id`, JavaScript desactivado o política de seguridad que bloquea el script. |
| Se abre otra pestaña o desaparece la actividad | Código de envío antiguo, `target`, `onsubmit`, llamadas a `window.open` o manejadores duplicados. |
| Se ve «Solicitud enviada» pero no aparece la respuesta | Token, URL, IDs, preguntas obligatorias, formulario cerrado y formato de respuestas. El mensaje no confirma aceptación. |
| Aparece una petición fallida | Revisa conectividad y permisos. Prueba el formulario oficial desde el mismo equipo y red; no desactives la seguridad del navegador. |
| Funciona con sesión docente pero no en privado | El enlace o la configuración dependen de autenticación. No lo soluciones añadiendo credenciales al HTML. |
| La respuesta existe pero la hoja no se actualiza | Vínculo real del archivo, versión abierta y sincronización de BoxAbalar. Si persiste, comunica la incidencia al soporte institucional. |
| Aparecen duplicados | Dos manejadores de envío, doble envío manual, reintentos o recargas. Desactivar el botón no proporciona deduplicación de servidor. |

Al duplicar el formulario o borrar y recrear preguntas, vuelve a obtener sus IDs. Al revocar el enlace, actualiza el token. Si cierras la recogida, cierra el formulario o revoca el enlace en BoxAbalar: retirar el HTML de GitHub no invalida las copias del token. Conserva un registro privado de la correspondencia de campos, la versión publicada y la fecha de la prueba, sin respuestas reales ni credenciales.

### 1.11. Diagnóstico opcional desde Windows

Este paso es avanzado y no hace falta cuando la prueba del HTML funciona. Permite comprobar si BoxAbalar acepta una petición sin que intervenga el control CORS del navegador. **Crea una respuesta ficticia real**: ejecútalo una sola vez contra el formulario de prueba y revisa Resultados antes de repetirlo.

1. Abre **PowerShell** desde el menú Inicio de Windows, sin permisos de administrador.
2. Copia el bloque siguiente en un editor de texto y sustituye sus cuatro marcadores por los valores obtenidos en el paso 1.5. No añadas contraseñas ni datos de alumnado.
3. Pega y ejecuta el bloque completo en PowerShell. El contenido y el token pueden quedar en el historial del terminal; utiliza únicamente el enlace público de participación y los datos ficticios indicados.

```powershell
$urlEnvio = 'PEGA_AQUI_LA_URL_DE_ENVIO'
$tokenPublico = 'PEGA_AQUI_EL_SHAREHASH'
$idCodigo = 'ID_PREGUNTA_CODIGO'
$idTaller = 'ID_PREGUNTA_TALLER'

$destino = [uri]$urlEnvio
if (!$destino.IsAbsoluteUri -or $destino.Scheme -ne 'https' -or
    $destino.Host -ne 'boxabalar.edu.xunta.gal' -or
    $destino.AbsolutePath -notmatch '/apps/forms/api/v3/forms/\d+/submissions/?$' -or
    $tokenPublico -like 'PEGA_AQUI*' -or [string]::IsNullOrWhiteSpace($tokenPublico) -or
    $idCodigo -notmatch '^\d+$' -or $idTaller -notmatch '^\d+$') {
    throw 'Sustituye los cuatro marcadores con los datos del formulario de prueba.'
}
$argumentosCurl = @(
    '--disable', '--silent', '--show-error', '--include', '--max-time', '30',
    '--data-urlencode', "shareHash=$tokenPublico",
    '--data-urlencode', "answers[$idCodigo][]=PRUEBA-API-001",
    '--data-urlencode', "answers[$idTaller][]=Astronomía",
    $urlEnvio
)
& curl.exe @argumentosCurl
```

4. Examina el estado HTTP y el cuerpo de la respuesta. En una respuesta OCS puede haber además un estado de aplicación dentro de `ocs.meta`. No exijas literalmente `201` en todas las versiones ni consideres suficiente ver un `200` si el cuerpo indica error. Si aparece HTML de inicio de sesión o una redirección, revisa la URL y la participación pública.
5. Busca `PRUEBA-API-001` en Resultados. Si existe y falla el HTML, centra el diagnóstico en el código publicado, las restricciones del navegador y la red. Si tampoco existe, revisa el formulario, sus IDs, el token y la validación de los campos.

Una salida de error o un tiempo de espera agotado no descartan que el servidor haya guardado la respuesta. Esta prueba no verifica el permiso de red local del navegador ni demuestra que GitHub Pages pueda enviar desde el equipo del alumnado. La validación final sigue siendo el paso 1.8.

## 2. Instrucciones para un LLM o asistente de IA

### 2.1. Objetivo y criterios de finalización

Conectar la actividad HTML existente con Formularios de BoxAbalar para que cada envío aceptado cree una respuesta independiente. Mantener el envío directo navegador → BoxAbalar y la actividad en la misma pestaña. Vincular una hoja de resultados si se solicita. Aplicar la receta técnica de la sección 1 y verificarla en la instalación concreta.

No declarar el trabajo terminado por haber escrito el código, recibido una respuesta opaca o probado con una herramienta de servidor. Deben observarse al menos dos envíos ficticios distintos desde la página publicada en Resultados y, si está vinculada, en la hoja. Registrar por separado lo verificado y lo pendiente.

### 2.2. Datos, accesos y decisiones que necesitas

Revisa primero el contexto, los archivos y las conexiones autorizadas disponibles. Solicita únicamente lo que falte:

| Necesidad | Qué obtener del usuario o del entorno |
| --- | --- |
| Código fuente | Acceso al HTML y a los JS/CSS asociados mediante repositorio conectado, archivos locales o archivos facilitados por el usuario. |
| Destino de publicación | Repositorio exacto, rama, ruta del HTML, método de despliegue y URL pública vigente. No inferirlos por el nombre de otra actividad. |
| Acceso institucional | Sesión de BoxAbalar iniciada por el usuario y herramientas autorizadas para operar en ella. El usuario introduce contraseña y segundo factor en la interfaz oficial. |
| Alcance | Crear un formulario nuevo o reutilizar uno identificado; autorización para modificar el HTML y publicarlo en el destino indicado. |
| Campos | Preguntas, respuestas o resultados calculados que se enviarán; tipos, obligatoriedad y correspondencia con las variables o controles de la actividad. |
| Participación | Confirmar que se admite respuesta mediante enlace público sin sesión y que no se exige identidad certificada o un único intento por alumno. |
| Hoja | Si se necesita, carpeta privada y nombre del archivo vinculado. |
| Validación | Permiso para crear respuestas ficticias y posibilidad de consultar Resultados y el archivo asociado. |

No pidas contraseñas, cookies ni tokens de sesión en el chat. No publiques credenciales docentes. Si la herramienta exige una autorización explícita para crear un enlace público, presenta el formulario concreto y explica que el acceso será solo para responder; respeta esa autorización antes de ampliar acceso. No vuelvas a pedir permisos que ya cubra inequívocamente la solicitud y que la herramienta no requiera renovar.

Si solo tienes acceso de lectura al repositorio, puedes preparar un parche, pero no afirmar que está desplegado. Si no tienes acceso a Resultados, informa de que falta la comprobación del guardado. Pide esos accesos al principio, no después de producir una integración que no puedes completar.

### 2.3. Inspeccionar y preparar la aplicación

1. Lee las instrucciones aplicables del proyecto y conserva una referencia al estado inicial o commit para poder recuperar el archivo.
2. Inspecciona el flujo real: controles, estado JavaScript, corrección, botón final, validaciones, scripts externos, llamadas de red y posibles envíos existentes.
3. Establece una tabla de correspondencias: etiqueta visible → selector o variable → tipo → pregunta de BoxAbalar → serialización. No asumas que un campo existe porque lo menciona una etiqueta.
4. Para resultados calculados, conecta el envío cuando termina el cálculo, usando su valor actualizado. Define si una fila representa una actividad completa o un intento. No conviertas cada pulsación o cambio de campo en un envío.
5. Conserva la experiencia de la aplicación; integra un solo manejador de envío. Retira únicamente la integración que se sustituye y evita duplicar listeners, formularios o peticiones.
6. Revisa las dependencias que puedan transmitir respuestas a otros servicios. No afirmes que los datos viajan exclusivamente a BoxAbalar si el código o la observación de red no lo sostienen.

### 2.4. Preparar BoxAbalar y obtener el contrato real de envío

1. Abre la sesión autorizada y comprueba que Formularios está disponible. Si falta, identifica el bloqueo; no intentes instalar aplicaciones ni cambiar permisos administrativos por tu cuenta.
2. Crea o abre el formulario acordado. Usa texto corto para el ejemplo básico; para una actividad real, selecciona tipos coherentes y documenta cómo se codifica cada uno.
3. Establece la participación pública con permiso de envío y comprueba que no se conceden lectura de resultados ni edición. Revisa apertura, cierre, obligatoriedad y reglas de varios envíos.
4. Vincula la hoja desde Resultados si forma parte del encargo. Comprueba el archivo y los permisos de la carpeta, sin abrir otros documentos privados ajenos a la tarea.
5. Realiza un envío ficticio desde el enlace nativo público y observa con las herramientas autorizadas URL, método, `shareHash` y estructura de `answers`. Registra la correspondencia exacta de IDs con las preguntas. Consulta la documentación de la versión instalada cuando difiera del ejemplo.
6. Si tu herramienta no puede inspeccionar la red, utiliza una alternativa de lectura permitida para obtener el modelo público del formulario. Algunas versiones lo incluyen codificado en un elemento `initial-state-forms-form`; es un detalle de implementación, no una API estable. Extrae solo IDs, textos, tipos y opciones necesarios, contrástalos y valida después con un envío. No inventes herramientas ni extraigas cookies para compensar limitaciones de acceso.
7. Si no puedes obtener esos valores con las herramientas disponibles, solicita al usuario los valores mínimos siguiendo el paso 1.5. No solicites un HAR completo ni respuestas de alumnado real.

**Alternativa concreta de lectura pública con PowerShell.** Utilízala solo si tus herramientas permiten lectura HTTP y el equipo tiene acceso a BoxAbalar. Sustituye la dirección por el enlace público del formulario autorizado. No usa la sesión docente ni crea respuestas; limita la salida a los identificadores, textos y tipos. No debe utilizarse para eludir restricciones de las herramientas de navegación.

```powershell
$enlacePublico = [uri]'https://boxabalar.edu.xunta.gal/index.php/apps/forms/s/TOKEN_PUBLICO'
if (!$enlacePublico.IsAbsoluteUri -or $enlacePublico.Scheme -ne 'https' -or
    $enlacePublico.Host -ne 'boxabalar.edu.xunta.gal' -or
    $enlacePublico.AbsolutePath -notmatch '/apps/forms/(s|embed)/[^/]+/?$' -or
    $enlacePublico.AbsolutePath -match 'TOKEN_PUBLICO') {
    throw 'Introduce el enlace público real del formulario autorizado.'
}
$paginaPublica = Invoke-WebRequest -UseBasicParsing -Uri $enlacePublico -TimeoutSec 20 -MaximumRedirection 0 -ErrorAction Stop
$patronEstado = '(?is)<input\b(?=[^>]*\sid="initial-state-forms-form")[^>]*\svalue="([^"]+)"[^>]*>'
$estadoPublico = [regex]::Match($paginaPublica.Content, $patronEstado)
if (!$estadoPublico.Success) {
    throw 'Modelo público no localizado. Utiliza el método de Red del apartado 1.5.'
}
$base64Publico = [Net.WebUtility]::HtmlDecode($estadoPublico.Groups[1].Value)
$modeloPublico = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($base64Publico)) |
    ConvertFrom-Json
if (!$modeloPublico.id -or !$modeloPublico.questions) {
    throw 'El modelo no contiene los campos esperados. Comprueba el formulario y su versión.'
}
[pscustomobject]@{
    formId = $modeloPublico.id
    preguntas = @($modeloPublico.questions | Select-Object id, text, type)
} | ConvertTo-Json -Depth 5
```

El patrón presupone el formato de atributo con comillas dobles de la implementación de referencia. Si cambia el HTML, falta el modelo o aparece una redirección, usa el método nativo del paso 1.5; no interpretes un fallo de extracción como ausencia del formulario. El token de esta clase de enlace suele ser su último segmento: contrástalo con `shareHash` antes de publicar. Para preguntas con opciones, este script básico no proporciona sus IDs; obtén y comprueba también las opciones cuando sean necesarias.

Evita sondear endpoints OCS administrativos con autenticación incompleta para descubrir estos datos públicos. La guía anterior registró una pérdida de sesión durante una consulta de ese tipo; es una incidencia observada, no una afirmación de que toda consulta OCS cierre la sesión. Si ocurre, pide al usuario que vuelva a entrar en la interfaz oficial y continúa con el método público.

La configuración mínima que debes completar es:

```text
PAGE_URL = dirección pública verificada de la actividad
SOURCE = repositorio + rama + ruta, o archivo fuente autorizado
ENDPOINT = URL de recepción observada
FORM_ID = identificador numérico del formulario receptor
SHARE_HASH = token del enlace público con permiso de enviar
FIELDS = [{ origen_en_HTML_o_JS, questionId, tipo, codificacion }]
RESULTS_FILE = archivo vinculado, si procede
```

El token público es necesario en el cliente de esta arquitectura; no equivale a una contraseña administrativa. Su publicación implica que se puede reutilizar para participar. No lo copies a manuales genéricos ni amplíes sus permisos.

### 2.5. Implementar el envío

Usa como base el bloque de la sección 1.6, adaptándolo al código real. Mantén estos requisitos:

- Destino HTTPS institucional, método POST y datos en el cuerpo; nunca respuestas en parámetros de URL, nombres de archivo o mensajes de commit.
- `URLSearchParams` para texto y campos `shareHash` y `answers[QUESTION_ID][]`. Los corchetes representan listas. Un ejemplo de cuerpo lógico es `shareHash=TOKEN&answers[201][]=PRUEBA&answers[202][]=Astronomía`; deja la codificación de caracteres a `URLSearchParams`.
- `mode: 'no-cors'` y `credentials: 'omit'` en el camino público descrito. No añadir `Authorization`, `OCS-APIRequest`, `X-Requested-With` ni `Content-Type: application/json` al fetch de esta receta. Las cabeceras y los tipos admitidos en este modo están restringidos.
- Conserva la redirección por defecto (`follow`); no añadas `redirect: 'manual'` ni `redirect: 'error'` al envío no-cors entre orígenes. Revisa el destino de la petición durante la prueba, como explica el apartado 1.7.
- Construye el cuerpo antes de desactivar controles. Si cambias la implementación por `new FormData(form)`, los controles necesitan un atributo `name` correcto, y los desactivados quedan excluidos. El código de este manual usa sus `id` y construye `URLSearchParams` explícitamente: no mezcles ambos métodos sin adaptar el mapeo.
- Sin iframe, popup, redirección de la página, proxy, Sites o servicio externo que reciba las respuestas. Si la instalación impide la receta, documentar el bloqueo antes de proponer otra arquitectura.
- Bloqueo de doble clic durante el envío, conservación de respuestas y ausencia de reintentos automáticos. Un fallo de red no demuestra que no se haya guardado. No prometer entrega exactamente una vez.
- Mensaje honesto ante la respuesta opaca. No usar `response.ok`, `status === 0` ni `fetch()` resuelto como confirmación de aceptación. No interpretar un timeout como rechazo seguro.
- Aviso previo de red local con el origen real de la página, botón Entendido y almacenamiento exclusivo de la preferencia del aviso. Explicar que no equivale a conceder el permiso real, que su alcance es el sitio y que puede reaparecer. No simular detección del permiso sin una API compatible comprobada.
- Revisar la CSP existente y mantener las restricciones compatibles. No introducir una política que rompa recursos necesarios sin adaptar la aplicación.

Para preguntas de selección nativas de Forms, descubre los IDs de opciones y el formato que acepta esa versión. Para varias selecciones, añade varias entradas para el mismo `answers[ID][]`. No extrapoles esta receta a adjuntos: requieren su propio flujo de subida y referencias. Si el esquema exige cabeceras o formatos incompatibles con no-cors, no declares viable este camino solo porque funciona una petición desde servidor.

### 2.6. Publicar y verificar de extremo a extremo

1. Revisa el cambio: marcadores sustituidos, mapeo completo, ausencia de credenciales y datos personales, un único envío y conservación de la lógica previa.
2. Publica en la rama y ruta acordadas usando el despliegue existente. Espera a que finalice y comprueba que la página pública carga la versión nueva. No confundas una previsualización local con el despliegue.
3. Desde un navegador sin sesión de BoxAbalar, envía dos juegos ficticios distinguibles en intentos separados. Verifica que no cambian de pestaña, que no se repite el POST y que los cuerpos van al destino esperado. Prueba el comportamiento del aviso y del botón.
4. Comprueba ambos registros en Resultados con los valores en las preguntas correctas. Si procede, comprueba ambas filas en el archivo vinculado después de la sincronización. No borres registros ajenos para facilitar la prueba.
5. Prueba una validación vacía y una situación de bloqueo que pueda reproducirse sin alterar infraestructura; comprueba que los mensajes no afirman un guardado inexistente. No cambies políticas del navegador o del servidor para hacer pasar la prueba.
6. Si falla el HTML pero funciona el formulario nativo, compara formato, endpoint, token, permisos, CORS y acceso de red. Una prueba opcional desde un cliente HTTP puede aislar la API, pero no sustituye la prueba desde GitHub Pages en un navegador.
7. Si hay respuesta opaca y falta el registro, diagnostica antes de reenviar. Si faltan herramientas o acceso, entrega el estado real y el paso pendiente; no inventes evidencia.

Para aislar el servidor puedes utilizar la prueba del apartado 1.11, adaptada a los IDs reales y dentro del alcance autorizado de pruebas. Comprueba el estado de aplicación OCS además del transporte HTTP y el registro persistido. Para una versión antigua de la página, aplica el diagnóstico de caché del apartado 1.8. No traslades al HTML las credenciales o cabeceras de una herramienta administrativa que sí pueda leer respuestas autenticadas.

### 2.7. Entrega al docente y continuidad

Entrega la URL pública verificada, la referencia de la versión publicada, la ubicación del formulario y de la hoja, los campos conectados y los resultados de las pruebas ficticias. Explica la limitación de confirmación y cómo comprobar envíos. Conserva la configuración del proyecto en un lugar autorizado, sin credenciales ni datos del alumnado en informes o repositorios públicos.

Indica cómo cerrar la recogida y revocar el enlace. Explica que duplicar formularios, recrear preguntas o cambiar tipos requiere revisar IDs y repetir las pruebas. No conviertas el formulario en un sistema de calificación autenticada si el usuario solo ha autorizado una recogida pública.

La guía técnica de referencia está en la [documentación de Nextcloud Forms](https://github.com/nextcloud/forms/tree/main/docs). El [manual institucional de BoxAbalar](https://centros.edu.xunta.gal/abalar/aulavirtual/course/view.php?id=132) permite contrastar las opciones de la interfaz. Las versiones cambian: conserva como criterio final el comportamiento observado y verificado en la instalación destinataria.

### 2.8. Notas de consolidación con la guía anterior

Se han incorporado la lectura pública opcional con PowerShell, la prueba de diagnóstico con `curl.exe`, la precaución sobre redirecciones de Fetch, la validación opcional en el servidor y el diagnóstico de caché. Los ejemplos siguen siendo ficticios y se conserva la separación entre instrucciones para docentes e instrucciones para IA.

Al repetir el procedimiento, utiliza esta edición de forma consistente: la plantilla actual mantiene bloqueado el botón después de cada intento hasta recargar, mientras que una plantilla anterior lo reactivaba al cambiar una respuesta. No combines ambos comportamientos sin definir cómo se previenen envíos accidentales. Tampoco presupongas un estado HTTP `201` universal ni una estructura interna de página invariable. No se han trasladado enlaces a repositorios personales ni identificadores de formularios reales.
