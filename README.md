# Seguridad en codificación con IA

Material abierto del curso de [JMD Learning](https://jmd-learn.online): cada sesión en orden, con su grabación, sus videos y el material de la clase.

> El código que escribe la IA funciona, pero no siempre es seguro. Aprende a revisarlo: los agujeros más comunes del código generado, las vulnerabilidades típicas de PHP y Node, y las dependencias que nadie actualiza (como Brotli) y que dejan la puerta abierta. Clases en vivo por Zoom los miércoles 18 (7:30 a 9:00 pm), 25 de noviembre y 2 de diciembre de 2026 (7:45 a 9:15 pm), hora de Lima.

**3 sesiones** · 2 dictadas · 2 con grabación · 2 con video resumen

## Sesiones

| # | Grupo | Fecha (hora de Lima) | Sesión | Grabación | Videos |
|---|---|---|---|---|---|
| 1 | Grupo 1 | mié 18 nov 2026, 7:30 p. m. | [Sesión 1 · Lo que la IA no te dice: revisar código generado](#sc-01) | [▶ ver](https://us06web.zoom.us/rec/share/OWOAO1BQV0hxfvHT3akbYeLWDisiraCaLx5WeaS-qr__3aEdmNFH29dtfjQoo8Rg.sU0P1Z7pmXfJ7fiS?pwd=DFDiWbZA7g52_KMFGQAAIAAAAPmfTWdr9lO_zm187XCdaocLEqCPqVfFmNN2aEMmmJAUzCLYYCnaFj5ZoPl8vfFk8TAwMDAwNA) | 1 |
| 2 | Grupo 1 | mié 25 nov 2026, 7:45 p. m. | [Sesión 2 · PHP y Node: las vulnerabilidades de siempre](#sc-02) | [▶ ver](https://us06web.zoom.us/rec/share/C5HNVb2LqgpEtgCvlhYqkf3lQQSqhxZ20nfhSdVMNhvVEfmsFHOOoCz9lOX6L0Us.MXXFKRjmCUXL41SG?pwd=DCqgVfcX3jYHZ48UFQAAIAAAAMGkjW37hxmaKjSjh4hClN5Jzwt9vSx81fRqxlaaYC3gGFPxrnVxbZZCd1PefP76yDAwMDAwNA) | 1 |
| 3 | Grupo 1 | mié 2 dic 2026, 7:45 p. m. | [Sesión 3 · Brotli y las dependencias que se olvidan](#sc-03) | próxima | — |

<a id="sc-01"></a>
### Grupo 1 · Sesión 1 · Lo que la IA no te dice: revisar código generado

**mié 18 nov 2026, 7:30 p. m.** · guía: [seguridad-codificacion-ia/lessons/01-revisar-codigo-generado.md](seguridad-codificacion-ia/lessons/01-revisar-codigo-generado.md)

Lo que aprendes:
- Reconocer los fallos de seguridad más frecuentes del código que genera la IA (claves expuestas, entradas sin validar, permisos de más)
- Usar el OWASP Top 10 como lista de revisión
- Pedirle a la IA una revisión de seguridad y comprobar lo que responde

▶ **Grabación:** [ver en Zoom](https://us06web.zoom.us/rec/share/OWOAO1BQV0hxfvHT3akbYeLWDisiraCaLx5WeaS-qr__3aEdmNFH29dtfjQoo8Rg.sU0P1Z7pmXfJ7fiS?pwd=DFDiWbZA7g52_KMFGQAAIAAAAPmfTWdr9lO_zm187XCdaocLEqCPqVfFmNN2aEMmmJAUzCLYYCnaFj5ZoPl8vfFk8TAwMDAwNA) · código `V0eE6&f?`

🎬 **Videos:**
- [Resumen de la sesión](https://github.com/davrv93/curso-seguridad-codificacion-ia/releases/download/videos/sc-01-resumen.mp4)

📂 **Material:**
- [OWASP Top 10:2025 · los riesgos más críticos de las aplicaciones web](https://owasp.org/Top10/2025/)

🖥️ **Escenas de la clase en vivo:** [seguridad-codificacion-ia/live/sc-01/](seguridad-codificacion-ia/live/sc-01/)

<a id="sc-02"></a>
### Grupo 1 · Sesión 2 · PHP y Node: las vulnerabilidades de siempre

**mié 25 nov 2026, 7:45 p. m.** · guía: [seguridad-codificacion-ia/lessons/02-php-y-node.md](seguridad-codificacion-ia/lessons/02-php-y-node.md)

Lo que aprendes:
- Encontrar y corregir inyección SQL y XSS en PHP y en Node
- Entender la contaminación de prototipos en Node y la deserialización insegura en PHP
- Auditar las dependencias con npm audit y composer audit

▶ **Grabación:** [ver en Zoom](https://us06web.zoom.us/rec/share/C5HNVb2LqgpEtgCvlhYqkf3lQQSqhxZ20nfhSdVMNhvVEfmsFHOOoCz9lOX6L0Us.MXXFKRjmCUXL41SG?pwd=DCqgVfcX3jYHZ48UFQAAIAAAAMGkjW37hxmaKjSjh4hClN5Jzwt9vSx81fRqxlaaYC3gGFPxrnVxbZZCd1PefP76yDAwMDAwNA) · código `aR+@Ls3n`

🎬 **Videos:**
- [Resumen en 1 minuto](https://github.com/davrv93/curso-seguridad-codificacion-ia/releases/download/videos/sc-02-resumen-1min.mp4)

📂 **Material:**
- [npm audit · revisar las dependencias de Node](https://docs.npmjs.com/cli/commands/npm-audit)
- [composer audit · revisar las dependencias de PHP](https://getcomposer.org/doc/03-cli.md#audit)

🖥️ **Escenas de la clase en vivo:** [seguridad-codificacion-ia/live/sc-02/](seguridad-codificacion-ia/live/sc-02/)

<a id="sc-03"></a>
### Grupo 1 · Sesión 3 · Brotli y las dependencias que se olvidan

**mié 2 dic 2026, 7:45 p. m.** · 75 min · guía: [seguridad-codificacion-ia/lessons/03-brotli-y-dependencias.md](seguridad-codificacion-ia/lessons/03-brotli-y-dependencias.md)

Lo que aprendes:
- Entender cómo una librería de compresión desactualizada (como Brotli) pone en riesgo a todo el servidor
- Buscar vulnerabilidades conocidas en las dependencias con OSV-Scanner
- Pedir la corrección a la IA y probar que la vulnerabilidad quedó cerrada

📂 **Material:**
- [Brotli · el repositorio oficial de Google](https://github.com/google/brotli)
- [OSV-Scanner · buscar vulnerabilidades conocidas en tus dependencias](https://google.github.io/osv-scanner/)

## Repositorios que usa el curso

- [google/brotli](https://github.com/google/brotli)

## Bajar todos los videos

```bash
gh release download videos -R davrv93/curso-seguridad-codificacion-ia
```

O desde la pestaña **Releases** de este repositorio.

## De dónde sale

El material de cada grupo está en su carpeta (`seguridad-codificacion-ia/`), copiado del LMS de JMD Learning ([davrv93/jmd](https://github.com/davrv93/jmd), commit `c0f75fd4`).
