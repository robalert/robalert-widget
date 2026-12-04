<p align="center"><a href="https://www.robalert.com/insertar"><img src="https://www.robalert.com/api/widget?formato=mapa" alt="Mapa de robos en España de las últimas 24 horas" width="100%"></a></p>

# Widget de RobAlert: robos de tu zona en tu web

Pon en tu web, gratis, los robos de tu provincia o de tu ciudad, actualizados cada pocos minutos. Es ideal para asociaciones de vecinos, webs de barrio, medios locales y comercios.

- **Sin registro ni clave.** Copias una línea y listo.
- **5 idiomas:** castellano, català, euskara, galego y English.
- **Tema claro u oscuro.**
- **Ligero:** no carga cookies ni anuncios dentro del widget.

👉 Hay un configurador visual en **[robalert.com/insertar](https://www.robalert.com/insertar)**.

## 1. El widget (iframe)

```html
<iframe src="https://www.robalert.com/widget/barcelona" title="Robos en Barcelona (RobAlert)" loading="lazy" style="width:100%;max-width:400px;height:520px;border:0;border-radius:14px"></iframe>
<p style="font:13px sans-serif"><a href="https://www.robalert.com/robos/barcelona">Robos en Barcelona</a>, en RobAlert</p>
```

| Quieres… | Dirección |
|---|---|
| Una provincia | `/widget/<provincia>` → `/widget/madrid` |
| Una ciudad | `/widget/<provincia>/<ciudad>` → `/widget/barcelona/badalona` |
| Tema oscuro | añade `?tema=oscuro` |
| Otro idioma | añade `?idioma=ca`, `eu`, `gl` o `en` |

Las provincias y ciudades se escriben en minúsculas, sin tildes y con guiones: `santa-cruz-de-tenerife`, `a-coruna`, `castellon`.

## 2. Los datos en JSON

Si prefieres pintarlo a tu manera:

```
GET https://www.robalert.com/widget/valencia?formato=json
```

```json
{
  "nombre": "Valencia",
  "ruta": "/robos/valencia",
  "hoy": 3,
  "semana": 21,
  "mes": 88,
  "ultimos": [
    { "tipo": "Robo en vivienda", "municipio": "Torrent", "resumen": "…", "cuando": "2026-12-04T18:10:00.000Z" }
  ],
  "actualizado": "2026-12-04T20:00:00.000Z"
}
```

Sin parámetros (`/api/widget?formato=json`) devuelve la lista de provincias con su `slug`. Tienes un ejemplo completo en [`ejemplos/tarjeta.html`](ejemplos/tarjeta.html).

## 3. Cifras e imagen para España

| Qué | Dirección |
|---|---|
| Mapa con los robos de las últimas 24 h (SVG) | `https://www.robalert.com/api/widget?formato=mapa` |
| Insignia «robos hoy» | `https://img.shields.io/endpoint?url=https%3A%2F%2Fwww.robalert.com%2Fapi%2Fwidget%3Fformato%3Dinsignia%26dato%3Dhoy` |
| Insignia «robos esta semana» | igual, con `dato%3Dsemana` |

```markdown
[![Robos hoy en España](https://img.shields.io/endpoint?url=https%3A%2F%2Fwww.robalert.com%2Fapi%2Fwidget%3Fformato%3Dinsignia%26dato%3Dhoy)](https://www.robalert.com)
```

## Normas de uso

- Uso gratuito, también en webs comerciales. Mantén el enlace a RobAlert que trae el widget.
- Los datos se cachean entre 10 y 15 minutos: no hace falta pedirlos más a menudo.
- Por privacidad no hay nombres de personas ni ubicaciones exactas de casas.
- Los datos mezclan avisos de vecinos y noticias publicadas. Son orientativos y no son estadísticas oficiales.

## Contacto

¿Lo has puesto en tu web? Cuéntanoslo en **contacto@robalert.com** o abre un *issue*. Si quieres, te enlazamos.

[robalert.com](https://www.robalert.com) · [Instagram](https://www.instagram.com/robalertapp) · [TikTok](https://www.tiktok.com/@robalertapp) · [X](https://x.com/robalertapp)
