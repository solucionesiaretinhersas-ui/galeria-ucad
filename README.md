# Galería · Escuela del Paciente · UCAD · Te Veo y Ves

Presentación automática con 50 fotos de las brigadas y jornadas de la Escuela del Paciente (2026), 30 frases y música de fondo. Está pensada para proyectar.

## Uso

1. Abre la página y pulsa **▶ Iniciar proyección**. Se pone en pantalla completa y empieza la música.
2. Controles del teclado:

| Tecla | Acción |
|---|---|
| `Espacio` | Pausa / reanuda |
| `←` `→` | Foto anterior / siguiente |
| `M` | Activa / silencia la música |
| `F` | Pantalla completa |
| `H` | Oculta / muestra los textos |

La presentación vuelve a empezar sola al terminar: portada, 50 fotos y cierre. Dura unos 7 minutos.

## Música

La música se genera en el navegador (Web Audio), así que no hace falta ningún archivo de audio.
Para usar una canción propia, agrega un archivo llamado `musica.mp3` en la raíz del proyecto (junto a `index.html`). Si ese archivo existe, la galería lo usa en lugar de la música generada.

## Estructura

```
index.html     → la galería (HTML + CSS + JS, sin dependencias)
fotos/         → 01.jpg … 50.jpg, en orden de fecha
img/           → logo Retinher · Te Veo y Ves y favicon
vercel.json    → configuración de caché para Vercel
```

## Publicar en Vercel

1. En [vercel.com/new](https://vercel.com/new), importa este repositorio.
2. Framework Preset: **Other**. No hace falta comando de build ni carpeta de salida.
3. Pulsa **Deploy**. Cada `git push` a `main` vuelve a publicar la página.

Para probarla en local: `python -m http.server` en esta carpeta y abre http://localhost:8000.
