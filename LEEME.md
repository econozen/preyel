# Preyel · Juego de preguntas de Economía en directo

Juego tipo concurso en directo para clase. Las preguntas salen de **PDFs que prepara el profesor/a**: en cada pregunta, la respuesta correcta va en **negrita**.

- **El alumnado no necesita ninguna cuenta**: entra con el PIN (o el código QR) y un apodo inventado.
- **25 segundos por pregunta**. Se puntúa de 500 a 1000 según la rapidez, con un bonus por racha de aciertos.
- Después de cada pregunta: reparto de votos, respuesta correcta, clasificación (top 5) y, al final, el podio (verde el 1º, azul el 2º y marrón el 3º, cada uno con su copa de oro, plata o bronce) con la clasificación completa del 4º puesto hacia abajo a su derecha.
- De 2 a 4 respuestas por pregunta.

Está construido sobre la misma base que «¿Quién lo propone?».

## Cómo preparar un PDF

Organiza los PDFs en `pdfs/`, una carpeta por materia, por ejemplo `pdfs/Economía 1º Bach/Tema 3 - El mercado.pdf`. Cada PDF es un juego. La carpeta `pdfs/` **no se sube a GitHub** (está en `.gitignore`), así que las respuestas no quedan publicadas.

Formato que entiende el lector:

```
Título del juego (opcional, primera línea)

1. ¿Texto de la pregunta?
a) Respuesta
b) Respuesta correcta        ← en negrita
c) Respuesta
d) Respuesta
```

- La pregunta puede empezar por `1.`, `1)`, `1.-` o `Pregunta 1:`.
- Las respuestas pueden empezar por `a)`, `A.`, `(a)`, `a-` o por viñetas.
- Si no llevan letra, se toma cada línea que sigue a la pregunta (terminada en `?` o `:`) como una respuesta.
- Las preguntas y respuestas pueden ocupar varias líneas.
- El PDF debe tener texto seleccionable (exportado desde Word, Pages o Google Docs), no una imagen escaneada.

Si una pregunta no tiene exactamente una respuesta en negrita, o tiene más de 4 respuestas, **no entra en el juego** y aparece en amarillo en la revisión para que la corrijas.

## Usarlo en clase

1. **Profesor/a:** abre `https://econozen.github.io/preyel/#profe` en el ordenador del proyector.
2. Pulsa **Elegir PDF…** y elige el juego. El PDF se lee en tu navegador y no se sube a ningún sitio.
3. Revisa la lista: la respuesta en verde (✓) es la que el juego dará por buena. Puedes pulsar **Probar yo solo** para jugarlo antes.
4. Pulsa **Crear partida**. Aparecen el PIN y el código QR.
5. **Alumnado:** escanea el QR o entra en `https://econozen.github.io/preyel/` y escribe el PIN. En el móvil ven las respuestas; la pregunta se lee en la pantalla grande.
6. Pulsa **Empezar** cuando estén todos. Cada pregunta se cierra sola a los 25 s o cuando ha respondido todo el mundo.

**Música:** mientras está abierta una pregunta suena una música de fondo en el ordenador del profesor/a (en los móviles no suena), y se acelera en los últimos 5 segundos. Se activa o desactiva con el botón **🔊 Música** de arriba o con la tecla **M**; el navegador recuerda la elección. Al llegar al **podio final** (y al resultado de **Probar yo solo**) suena una fanfarria corta con aplausos del público; respeta el mismo botón y la tecla **M**, y se corta al silenciar o al salir. La música y la fanfarria se generan en el propio navegador (Web Audio API) con melodías originales, y los aplausos son ruido filtrado: no hay archivos de audio ni música con derechos de autor.

**No cierres ni recargues la pestaña del profesor** durante la partida: la partida terminaría.

## Cómo funciona por dentro

El ordenador del profesor dirige la partida. Los móviles y el ordenador se comunican por un canal en tiempo real de **Supabase**. Se reutiliza el proyecto gratuito `econozen-juegos` de la cuenta de Supabase (organización `econozen`, región UE Frankfurt), con canales propios de Preyel, así que las partidas de los dos juegos no se mezclan.

- **Pausa por inactividad:** el plan gratuito de Supabase pausa el proyecto tras una semana sin uso. Antes de la clase entra en supabase.com → proyecto `econozen-juegos` y, si aparece pausado, pulsa **Restore project** (tarda un par de minutos). Si al crear la partida sale «No se pudo crear la partida (network)», casi seguro es esto.
- El lector de PDF es **pdf.js** (Mozilla, versión 3.11, licencia Apache 2.0 en `pdfjs-LICENSE.txt`). Funciona con la ejecución de código del PDF desactivada.

## Privacidad y protección de datos

Igual que en «¿Quién lo propone?»:

- **Apodo inventado**, nunca el nombre real. Se bloquean correos, teléfonos y enlaces, y en la sala de espera puedes pulsar un apodo para quitarlo.
- **Nada se guarda:** apodos, respuestas y puntos viven solo en la pestaña del profesor y se borran al cerrarla. Sin cookies, analítica ni servicios de Google.
- **El PDF no sale del ordenador del profesor.** Por el canal solo viajan el texto de la pregunta en curso y sus respuestas; la correcta se envía al cerrar la pregunta.
- Aviso al alumnado: `privacidad.html`, enlazado desde el juego.

## Publicarlo en GitHub Pages (una sola vez)

1. En la organización **econozen** de GitHub, crea el repositorio `preyel` como **Public**, sin README.
2. Sube los archivos de esta carpeta (todo menos `pdfs/`).
3. Ve a **Settings → Pages**, elige *Deploy from a branch*, rama `main`, carpeta `/ (root)`, y pulsa **Save**.
4. En uno o dos minutos estará en `https://econozen.github.io/preyel/`.
