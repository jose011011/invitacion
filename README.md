# Invitación de boda: David y Rebeca

Una sola página web (`index.html`), hecha para verse bien en el celular. No necesita instalar nada.

## Cómo subirla a GitHub y verla en línea

1. Crea un repositorio nuevo en GitHub (por ejemplo `boda-david-rebeca`).
2. Sube `index.html` y esta carpeta `fotos/` si vas a usar fotos.
3. En el repositorio entra a **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. Espera uno o dos minutos. Tu invitación quedará en `https://TU-USUARIO.github.io/boda-david-rebeca/`.

## Cómo cambiar los datos

Abre `index.html` y busca el bloque que dice `CONFIGURACIÓN` dentro de `<script>`. Ahí cambias:

- `fecha`: día y hora de la ceremonia. La fecha larga, el día, el mes y la cuenta regresiva se actualizan solos.
- `confirmarAntes`: fecha límite para confirmar.
- `whatsapp`: el número de los novios con código de país y sin signos (por ejemplo `59170000000`). Si queda vacío, WhatsApp deja elegir a quién enviar.
- `eventos`: nombre, hora, lugar y dirección de la ceremonia y la recepción.
- `programa`: los horarios del día. Iconos disponibles: `anillos`, `foto`, `cena`, `corazon`, `musica`, `copa`.
- `preguntas`: las preguntas frecuentes.
- `regalos`: si llenas `cuenta`, aparece el número con un botón para copiarlo.
- `sobre`: pon `false` si no quieres el sobre de entrada.

Los lugares de ejemplo (Capilla Santa Lucía y Jardín Los Almendros) y las direcciones son inventados. Cámbialos por los reales.

## Fotos

1. Crea una carpeta `fotos/` en el repositorio y sube tus imágenes (por ejemplo `1.jpg`, `2.jpg`, `3.jpg`).
2. En `CONFIG`, cambia `fotos: ["", "", ""]` por `fotos: ["fotos/1.jpg", "fotos/2.jpg", "fotos/3.jpg"]`.

Cada foto aparece dentro de un marco en arco. Se ve mejor con fotos verticales.

## Enlaces personalizados para cada invitado

Agrega el nombre y los lugares reservados al final del link:

```
https://TU-USUARIO.github.io/boda-david-rebeca/?invitado=María%20López&pases=2
```

El invitado verá su nombre en el sobre y en la portada, y el formulario de confirmación ya traerá su nombre y el máximo de personas.

## Qué incluye

- Sobre animado con sello que se abre al tocarlo.
- Música de fondo suave, opcional (se activa en el sobre o con el botón de arriba a la derecha).
- Pétalos que caen y destellos al tocar el monograma.
- Cuenta regresiva con giro en cada número.
- Programa con iconos que se dibujan al llegar a ellos.
- Botones para agregar al calendario (Google y archivo .ics), cómo llegar y copiar dirección.
- Preguntas frecuentes desplegables.
- Confirmación de asistencia por WhatsApp.
- Botón para compartir la invitación.
- Tema claro y oscuro con botón para cambiarlo.
- Si la persona tiene activado "reducir movimiento" en su celular, las animaciones se desactivan.
