# Lidoconsa Web — Caso de estudio técnico

Documentación técnica y arquitectura de **[lidoconsa.es](https://www.lidoconsa.es)**, el sitio web corporativo en producción de Lidoconsa (Asesoría Integral y Agencia Exclusiva de Seguros Zurich en Villarrobledo, Albacete).

> **Nota sobre el repositorio:** el código fuente completo se mantiene en un repositorio privado al tratarse de un proyecto real de cliente en producción. Este repositorio recoge las decisiones de arquitectura, configuración de seguridad, estrategia de pruebas y resultados medibles del sitio desplegado.

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

---

## Verificación en vivo

Al ser el repositorio privado, el resultado es comprobable directamente sobre el sitio publicado:

* **Sitio en producción:** [https://www.lidoconsa.es](https://www.lidoconsa.es)
* **PageSpeed Insights (Móvil / Escritorio):** [Analizar lidoconsa.es en vivo](https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fwww.lidoconsa.es%2F)
* **Cabeceras de seguridad HTTP (SecurityHeaders):** [Comprobar cabeceras en vivo](https://securityheaders.com/?q=https%3A%2F%2Fwww.lidoconsa.es&followRedirects=on)

---

## Resultados medibles

*Mediciones realizadas el 2 de diciembre de 2026 sobre la versión desplegada en producción.*

| Área | Resultado medido | Herramienta |
| :--- | :--- | :--- |
| Rendimiento (Móvil) | `100` | PageSpeed Insights |
| Accesibilidad (Móvil) | `100` | PageSpeed Insights |
| Prácticas recomendadas (Móvil) | `100` | PageSpeed Insights |
| SEO (Móvil) | `100` | PageSpeed Insights |
| Cabeceras de seguridad HTTP | `A+` | securityheaders.com |
| Suite de pruebas sobre `dist/` | `16` tests (`183` aserciones E2E + `12` Challenger) en `~114 ms` | `node --test` |

![Vista de lidoconsa.es en escritorio](./assets/hero-desktop.png)
![Resultados de PageSpeed Insights en móvil](./assets/lighthouse.png)
![Resultado A+ en SecurityHeaders](./assets/security-headers.png)
![Ejecución de npm test en terminal](./assets/tests-terminal.png)

---

## Arquitectura

```mermaid
flowchart LR
    A["Datos JSON<br/>(oficina, seguros, equipo)"] --> B["Componentes Astro<br/>+ TypeScript (strict)"]
    C["Assets locales<br/>(Imágenes + fuentes WOFF2)"] --> B
    B --> D["Build estático SSG<br/>(HTML + CSS inline + AVIF/WebP<br/>+ CSP hashes SHA-256)"]
    D --> E["Validación local antes de desplegar<br/>(npm test: e2e + challenger)"]
    E --> F["Despliegue en Vercel<br/>(Cabeceras HTTP: CSP, HSTS...)"]
    F --> G["Formularios asíncronos<br/>(Web3Forms API + honeypot)"]
```

### Decisiones técnicas (el porqué)

* **Astro en modo estático (SSG) frente a una SPA o un CMS:** para una web corporativa cuyo contenido cambia con poca frecuencia, generar HTML estático en compilación evita JavaScript innecesario en el cliente, reduce la superficie de ataque y simplifica el mantenimiento.
* **Separación de datos y vistas:** la información de oficina, catálogo de seguros y equipo vive en ficheros JSON (`src/data/`), evitando duplicar contenido en los componentes.
* **Rendimiento de carga:**
  * Fuentes locales autoalojadas en `.woff2` (`Inter` y `Lora`) con `<link rel="preload">` para evitar dependencias de CDNs externas.
  * `inlineStylesheets: 'always'` en compilación para eliminar peticiones CSS bloqueantes.
  * Generación automática de variantes `AVIF` y `WebP` en build y `fetchpriority="high"` en la imagen principal (LCP).
* **Accesibilidad implementada:**
  * Navegación por teclado con foco de alto contraste (`:focus-visible`), enlace de salto al contenido (*skip link*), atributos `alt` / `aria-label` verificados en test y contraste revisado con Lighthouse y reglas CSS dedicadas.
  * Modo de legibilidad opcional (ajuste de interlineado, pesos y contraste) con persistencia en `localStorage`.
* **SEO técnico y privacidad:**
  * Datos estructurados en `JSON-LD` (`Schema.org`), etiquetas Open Graph / Twitter Cards, URLs canónicas y generación automática de `sitemap.xml` localizado (`es-ES`) excluyendo rutas legales con `noindex`.
  * Sin cookies de rastreo, sin analítica ni iframes de terceros (el mapa se sustituyó por una tarjeta estática sin JS); los formularios incluyen aceptación explícita de privacidad y campo *honeypot* antispam.

---

## Seguridad HTTP y CSP con hashes SHA-256

La política de seguridad se divide en dos capas complementarias que el navegador aplica por intersección:

1. **Cabecera HTTP en `vercel.json`:** aplica `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, el resto de directivas CSP y `frame-ancestors 'none'`, que los navegadores solo respetan por cabecera HTTP y no por `<meta>`.
2. **CSP generada por Astro (`security.csp`) en build:** calcula automáticamente los **hashes SHA-256** de todos los scripts del sitio y los inserta en `<meta http-equiv="content-security-policy">` sin `'unsafe-inline'` en `script-src`.

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "Strict-Transport-Security", "value": "max-age=63072000; includeSubDomains; preload" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
        {
          "key": "Content-Security-Policy",
          "value": "base-uri 'self'; object-src 'none'; frame-ancestors 'none'; form-action 'self' https://api.web3forms.com; img-src 'self' data: https:; style-src 'self' 'unsafe-inline'; font-src 'self'; media-src 'self'; worker-src 'self'; manifest-src 'self'; frame-src 'self' https://*.mnprogram.net https://www.google.com https://maps.google.com; connect-src 'self' https://api.web3forms.com;"
        },
        { "key": "Permissions-Policy", "value": "camera=(), microphone=(), geolocation=()" }
      ]
    }
  ]
}
```

---

## Estrategia de testing

Para validar cada compilación sin añadir frameworks pesados, las pruebas se ejecutan en local antes de desplegar usando el runner nativo de Node.js (`node:test` y `node:assert`) sobre el HTML compilado en `dist/`, con caché en memoria para evitar lecturas repetidas de disco:

* **`tests/e2e.test.js`:** 183 aserciones distribuidas en 4 niveles sobre `dist/` (rutas, enlaces internos, SEO, formularios y contenido).
* **`tests/challenger.test.js`:** 12 pruebas que verifican atributos `alt` y `aria-label`, foco visible, opacidades de contraste del footer en CSS, carga de fuentes locales, salud de dependencias y **verificación de hashes CSP** (comprueba que cada `<script>` inline ejecutable tenga su hash SHA-256 presente en la CSP generada).

Fragmento representativo de `tests/challenger.test.js`:

```js
test('Challenger: CSP Hardening (hash-based script-src, no unsafe-inline for scripts)', () => {
  const pages = ['index.html', 'seguros/index.html', 'nosotros/index.html', '404.html'];
  for (const page of pages) {
    const html = readFile(page);
    const metaMatch = html.match(/<meta\s+http-equiv="content-security-policy"\s+content="([^"]+)"/i);
    assert.ok(metaMatch, `[${page}] Must include Astro-generated CSP meta tag`);

    const scriptDirective = metaMatch[1].match(/script-src\s+([^;]+)/i)?.[1] || '';
    assert.ok(scriptDirective.includes("'sha256-"), `[${page}] script-src must use SHA-256 hashes`);
    assert.ok(!scriptDirective.includes("'unsafe-inline'"), `[${page}] script-src must not allow unsafe-inline`);

    const scripts = html.matchAll(/<script([^>]*)>([\s\S]*?)<\/script>/gi);
    for (const [, attrs, body] of scripts) {
      if (attrs.includes('application/ld+json') || attrs.includes('src=')) continue;
      const hash = `'sha256-${crypto.createHash('sha256').update(body, 'utf8').digest('base64')}'`;
      assert.ok(scriptDirective.includes(hash), `[${page}] Inline script hash ${hash} is missing from CSP script-src`);
    }
  }
});
```

---

## Limitaciones y mejoras previstas

* **`style-src 'unsafe-inline'`:** `script-src` ya está endurecido con hashes SHA-256 generados en build y verificados por test. Queda pendiente `style-src`, que mantiene `'unsafe-inline'` para soportar los estilos incrustados (`inlineStylesheets: 'always'`) y algunos atributos `style=` puntuales en componentes. En un sitio estático sin contenido dinámico del usuario el riesgo práctico es bajo, pero la política es mejorable migrando esos atributos a clases CSS y pasando a hashes de estilos.
* **Alcance de `securityheaders.com`:** la herramienta evalúa únicamente las cabeceras HTTP de respuesta, no la etiqueta `<meta>` generada por Astro donde viven los hashes de `script-src`.
* **Auditoría manual de accesibilidad:** aunque Lighthouse marca 100 en accesibilidad, falta completar una revisión manual exhaustiva con teclado y lector de pantalla antes de hablar de conformidad plena con WCAG 2.1 AA.
* **Testing sin navegador real ni CI:** las pruebas actuales inspeccionan el HTML/CSS compilado en `dist/` de forma muy rápida, pero no ejecutan un navegador real ni corren todavía en CI (se ejecutan en local antes de desplegar). El siguiente paso lógico sería integrar los tests en GitHub Actions y añadir comprobaciones con `Playwright` y `axe-core`.

---

## Cómo trabajé

Desarrollo y mantengo el sitio de principio a fin: requisitos, estructura, pruebas, despliegue y mantenimiento. En el día a día me apoyo en agentes de IA (Claude Code / Antigravity) para acelerar la implementación y ampliar la suite de pruebas.

Lo que decido y verifico yo: la arquitectura, la configuración de cabeceras y CSP, qué se prueba y cómo, y la comprobación final en producción. Cada cambio pasa por `npm test` y por revisión manual antes de desplegar, y sigo profundizando en TypeScript y Node.js con cada iteración del proyecto.
