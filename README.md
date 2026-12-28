# Chiquilín

Un gato virtual que te acompaña mientras estudias: lo cuidas, lo vistes y duerme a tu lado durante cada bloque de enfoque de un temporizador Pomodoro.

**Demo:** https://chiquilin.vercel.app

## Funciones

- **Interacciones:** haz clic en Chiquilín para que reaccione. Arrástrale el churu para que coma, la caña para que la persiga o el cepillo para que ronronee.
- **Pomodoro:** planes 25/5, 50/10, 15/3 o personalizado. Chiquilín duerme durante el enfoque y despierta en el descanso.
- **Accesorios:** cuatro gorros y cuatro accesorios de cuello, arrastrables desde la caja.
- **Habitación:** seis colores pastel para la pared, ventana de día o de noche según la hora local (noche de 18:00 a 6:00) y juguetes que se pueden dejar sueltos.
- **Sonido:** efectos con botón para silenciar.
- **Diseño adaptable:** la barra de herramientas va abajo en móvil vertical y a un lado en el resto de pantallas.

El color de la pared, los accesorios puestos y el silencio se guardan en `localStorage`. No hay servidor ni cuentas.

## Tecnologías

React 19, Vite 8, Tailwind CSS 4, Web Audio API y ESLint.

## Instalación

Requiere Node.js 20.19 o superior de la rama 20, 22.13 o superior de la 22, o 24 en adelante, con npm.

```bash
git clone https://github.com/p-poblete/chiquilin.git
cd chiquilin
npm ci
npm run dev
```

Vite muestra en la terminal la dirección local.

## Comprobaciones

No hay pruebas automatizadas. La integración continua ejecuta el análisis estático y la compilación:

```bash
npm run lint
npm run build
npm run preview   # sirve la compilación
```

## Estructura

```
public/sounds/      efectos de sonido
src/App.jsx         estado principal y disposición
src/components/     gato, habitación, juguetes, accesorios y Pomodoro
src/data/           imágenes, medidas, estados y mensajes
src/audio/          motor de sonido
src/hooks/          disposición adaptable y localStorage
```

## Estado y autoría

- El temporizador no se conserva al recargar la página.
- Faltan los archivos `pickup.mp3` y `pause.mp3`: esas dos acciones no suenan.
- Las tipografías se cargan desde Google Fonts.

Desarrollado por [Piero Poblete](https://github.com/p-poblete). El repositorio no incluye una licencia.
