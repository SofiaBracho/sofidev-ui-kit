# UI Kit · Pixel to Cloud

## Design system para creación de contenido audiovisual

Repositorio canónico de componentes React, tokens de marca y composiciones visuales de **Pixel to Cloud**. El kit mantiene la identidad visual y la consistencia de los elementos gráficos utilizados en publicaciones, carruseles y videos.

El flujo de trabajo actual ya no utiliza Canva como herramienta de composición o entrega. El código del repositorio es la fuente de verdad del sistema visual.

## Flujo de trabajo

La creación de contenido separa la generación audiovisual de la composición gráfica:

1. **Google Flow:** generación de footage, escenas, escenarios, movimientos y recursos audiovisuales mediante IA.
2. **Google AI Studio:** desarrollo y asistencia en la implementación del compositor audiovisual, conectado al repositorio del UI kit.
3. **React + Remotion:** composición de video con componentes React, textos precisos, animaciones, overlays, diagramas y elementos gráficos de marca.
4. **UI Kit · Pixel to Cloud:** fuente canónica de tokens, componentes y reglas visuales.
5. **Preview y render:** revisión de la composición y generación del video final.

Google Flow se utiliza para generar el material visual, no para renderizar textos editoriales ni componentes de interfaz que requieran precisión. Estos elementos se incorporan posteriormente mediante código.

El repositorio del UI kit se mantiene independiente del compositor audiovisual y del sitio del portafolio.

## Catálogo de componentes

Abre `preview.html` y elige **Componentes**. El catálogo reúne 74 muestras interactivas en nueve familias, con búsqueda por nombre. Incluye los 64 componentes instalables de Base Nova, las composiciones Date Picker, Data Table, Form y Typography, y componentes propios en **Social**.

Continuidad y los dos posts tienen sus propias vistas.

### Social

Los componentes propios viven en `src/components/social/` y reciben sus estados por props.

- `ReactionBar`: alternar reacciones.
- `SocialPoll`: votar y visualizar resultados.
- `CommentThread`: abrir y mostrar conversaciones.
- `PostCTA`: componer cierres de post con una invitación y su acción.

Los estados se pueden configurar para representar un fotograma específico de una composición audiovisual. Por ejemplo, se puede mostrar una reacción activa, resultados de una encuesta o una conversación concreta.

`PostCTA` recibe sus acciones y estados como contenido reutilizable. Puede utilizarse en carruseles, publicaciones o escenas de video.

Los ejemplos del catálogo guardan los cambios en memoria mientras están abiertos.

## Arquitectura del repositorio

```text
src/
├── components/
│   ├── ui/          # Componentes base reutilizables
│   └── social/      # Componentes propios para contenido social
├── catalog/         # Ejemplos y muestras del catálogo
├── brand.css        # Tokens y tema de marca
└── main.tsx         # Composición principal de la preview
```

`preview.html` es una vista local de revisión del catálogo.

El sistema de diseño se mantiene en este repositorio. Las composiciones audiovisuales pueden consumir sus componentes y tokens sin duplicar ni redefinir la identidad visual.

## Componentes y dependencias

La base del kit se descargó mediante la CLI oficial de shadcn 4.21.5, con el estilo `base-nova`.

Componentes incluidos:

- Button
- Input
- Textarea
- Label
- Card
- Alert
- Badge
- Avatar
- Message
- Bubble
- MessageScroller
- Questionnaire

Los componentes conservan sus primitivas y estructura. Las clases `sb-*` aplican el estilo de marca.

No se deben crear controles alternativos cuando un componente existente del kit cubra el caso de uso.

Referencias oficiales:

- [Message](https://ui.shadcn.com/docs/components/base/message)
- [MessageScroller](https://ui.shadcn.com/docs/components/base/message-scroller)
- [Questionnaire](https://ui.shadcn.com/docs/components/base/questionnaire)
- [Theming](https://ui.shadcn.com/docs/theming)

La distribución utiliza Base UI. MessageScroller y Questionnaire utilizan primitivas de `@shadcn/react`.

La conversación de ejemplo incluye mensajes, una pregunta con las opciones Diseño / Código / Ambos, respuesta libre y burbuja de escritura.

## Colores y geometría

Paleta de marca aprobada:

| Token | Valor | Uso |
|---|---|---|
| Background | `#05070F` | Fondo principal |
| Background alternate | `#0A0E1A` | Fondo alternativo |
| Surface | `#0E1422` | Superficie base |
| Elevated surface | `#121A2C` | Superficie elevada |
| Text | `#EAF6FF` | Texto principal |
| Muted | `#8AA0C8` | Texto secundario |
| Cyan | `#22D3EE` | Foco, estructura y numeración |
| Yellow | `#FFCE1F` | Acción principal y CTA |
| Error | `#FF6B6B` | Errores y alertas |

Reglas visuales:

- El amarillo es el color de acción principal.
- El cian se utiliza para foco, estructura y numeración.
- El rojo es semántico y se aplica a iconos, bordes y mensajes de error.
- El color no sustituye los textos ni los iconos que comunican estados.
- Los controles deben mantener contraste y foco de teclado visible.
- No se utiliza glow dentro de controles.
- Radio de 6 px para controles.
- Radio de 8 px para alertas.
- Radio de 12 px para tarjetas y burbujas.

## Tipografía

- **Chakra Petch:** titulares y encabezados.
- **Space Grotesk:** cuerpo y texto editorial.
- **Space Mono:** etiquetas, metadatos y numeración técnica.

La tipografía debe mantener la jerarquía editorial y la legibilidad en composiciones estáticas y audiovisuales.

## Principios de composición

El estilo Pixel to Cloud combina estructura técnica, lectura editorial y una señal de acción clara.

- Asimetría controlada.
- Jerarquía visual clara.
- Espacio negativo intencional.
- Nodos, rutas, esquinas y líneas con propósito.
- Numeración y estructura en cian.
- Acción principal en amarillo.
- Glow ambiental exclusivamente decorativo.
- Las cuadrículas y líneas de fondo no deben competir con el contenido.
- Los metadatos deben ser reales o identificarse claramente como elementos ilustrativos.

Los componentes de UI deben seguir siendo legibles, reconocibles y consistentes con el sistema de diseño.

## Uso en composiciones audiovisuales

Los componentes del UI kit se pueden reutilizar como overlays y elementos gráficos dentro de React + Remotion.

Aplicaciones previstas:

- Titulares y subtítulos.
- Etiquetas HUD y metadatos.
- Tarjetas, badges y botones.
- Diagramas, conectores y numeración.
- Code snippets.
- Estados de interfaces.
- Encuestas, comentarios y reacciones.
- CTA y cierres de publicaciones.
- Transiciones y animaciones de componentes.

El material generado en Google Flow funciona como footage o fondo audiovisual. El texto y los componentes de interfaz se incorporan desde la composición en código.

Las animaciones deben conservar los tokens, tipografía, geometría y reglas semánticas del kit.

No se deben reconstruir visualmente componentes existentes mediante generación de imágenes cuando sea posible renderizarlos directamente desde React.

## Desarrollo y revisión local

El catálogo funciona desde un archivo local.

```bash
npm ci
npm run dev
```

Abre `/?view=components` para revisar el catálogo.

Para generar la vista de catálogo dentro de `preview.html`:

```bash
npm run preview
```

Para validar la preview con Microsoft Edge:

```bash
npm run check:preview
```

Para compilar y exportar los recursos disponibles:

```bash
npm run build
npm run export
```

Los ejemplos viven en `src/catalog/` y utilizan los componentes reutilizables de `src/components/ui/` con los tokens de `src/brand.css`.

Los scripts existentes se mantienen. Las exportaciones PNG y PPTX son recursos auxiliares y no constituyen el flujo principal de composición audiovisual.

## Integración con Google AI Studio

Google AI Studio está conectado al repositorio para facilitar la implementación y evolución del sistema de composición.

Reglas para agentes de IA que trabajen con el repositorio:

- Leer los tokens y componentes existentes antes de crear elementos nuevos.
- Reutilizar los componentes y clases `sb-*`.
- Mantener `src/brand.css` como fuente canónica de los tokens.
- No introducir una paleta, tipografía o sistema visual paralelo.
- No duplicar componentes por publicación, escena o template.
- Mantener la compatibilidad con la preview local.
- Preservar las dependencias y sus versiones exactas en `package-lock.json`.
- No modificar el sitio del portafolio como parte de los cambios al UI kit.
- Separar los recursos audiovisuales del código del sistema de diseño.
- No asumir que un recurso exportado es editable como componente React.

## Historial y recursos anteriores

El repositorio tuvo anteriormente un flujo de entrega de carruseles, PNG y recursos editables en Canva.

Ese flujo está discontinuado. Las referencias a Canva, entregas anteriores, aprobaciones históricas y archivos como `CANVA-DELIVERY.json` no forman parte del workflow vigente.

Los recursos históricos pueden conservarse como referencias visuales, pero no deben utilizarse como instrucciones de ejecución ni como fuente canónica de componentes.

El sistema actual se mantiene en código y está orientado a la composición audiovisual con React + Remotion.

## Estado del sistema

- UI Kit basado en shadcn Base Nova.
- Tokens y tema de marca en `src/brand.css`.
- Componentes React reutilizables en `src/components/ui/`.
- Componentes sociales propios en `src/components/social/`.
- Catálogo local interactivo en `preview.html`.
- Repositorio conectado a Google AI Studio.
- Flujo de creación audiovisual separado del sistema de diseño.
- Google Flow reservado para generación de material audiovisual.
- React + Remotion previsto para composición gráfica, overlays y render final.

El código del UI kit es la referencia canónica para mantener la consistencia visual de Pixel to Cloud.
