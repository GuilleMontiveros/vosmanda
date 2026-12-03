# Landing de vosmandá: instrucciones para Claude

Esta es la página que les vende vosmandá a los locales de comida de San Juan. Se publica en https://guillemontiveros.github.io/vosmanda/ con GitHub Pages: cada cambio en `main` sale publicado en uno o dos minutos. La app está en otro repo (`GuilleMontiveros/manda`, privado).

## Cómo trabajar con Guillermo

- Respondé en español rioplatense, simple y directo, sin jerga.
- Antes de un cambio grande, decí qué vas a hacer.
- `index.html` es una sola página con todo adentro (estilos y código). La carpeta `marca/` tiene el logo en todas sus versiones.

## La marca

- Se escribe **vosmandá**, todo junto, en minúscula y con tilde.
- Colores: fucsia `#EC2D74`, fucsia oscuro `#D61F69` (botones), fucsia texto `#B3124F`, negro `#111111`, rosa suave `#FDE8F0`.
- Letra: Inter / Inter Tight; el logo usa Outfit 600.
- Frase de la portada: "Pedidos, ya. Comisión, nunca."
- Prueba gratis: 7 días. No usar verde, azul, rojo ni naranja.

## El estilo de la página

- Inspirada en owner.com: frase que cambia en la portada, teléfono sobre un panel con líneas que se mueven, carruseles de tarjetas, pestañas que avanzan solas y paneles grandes. Esto lo eligió Guillermo; se mantiene.
- Animaciones con criterio (Emil Kowalski): curvas `--ease-out` y `--ease-io` del `:root`, solo `transform` y `opacity`, hover solo con mouse, botones que se hunden al apretar, nada de fundidos en cada sección.
- Todo lo que se mueve tiene pausa (botón "Pausar animaciones") y respeta el movimiento reducido del celular.
- Botones y links de al menos 44 px, foco visible, link "Saltar al contenido".
- Nada de etiquetas chiquitas arriba de los títulos, salvo la frase de la portada.
- Nunca inventar reseñas, clientes ni cifras: los montos de ejemplo dicen "Ejemplo" o "Estimado".
- La página no promete funciones que la app todavía no tiene.

## Antes de subir un cambio

Probar con Playwright (skill `webapp-testing`) en 1440, 1024, 768, 390 y 320 px de ancho: sin errores en la consola, nada que se salga de la pantalla, ningún botón de menos de 44 px, y con movimiento reducido todo visible.

## Skills de este repo (`.claude/skills/`)

- `impeccable`: diseñar, criticar y pulir (`critique`, `audit`, `polish`, `animate`, `typeset`, `layout`).
- `emil-design-eng`, `animate`, `review-animations`, `choreograph`, `animation-performance`, `find-animation-opportunities`: animaciones con criterio.
- `frontend-design`: criterio visual general.
- `webapp-testing`: pruebas con Playwright.
- `mobile-native`, `fix-layout-shift`, `break-ui`: celular, saltos al cargar y datos extremos.
