# Patacon-DS

Librería de componentes propia. Vite (library mode) + React + TypeScript + Storybook.
El objetivo es tener la implementación en código de un design system, con
documentación viva en Storybook.

## Stack
- Vite en library mode, entry `src/index.ts`, formato `es`
- React 18 + TypeScript (strict)
- Storybook para documentación
- CSS custom properties (sin CSS-in-JS)

## Estructura
src/
  tokens/       primitivos → semánticos → componente
  components/   un folder por componente: Component.tsx, .css, .stories.tsx, index.ts
  index.ts      exports públicos

## Convenciones no negociables
- Prefijo CSS: `--pds-`
- Nomenclatura de tokens: `--pds-{categoría}-{nombre}-{escala}`
- Capas de tokens: primitivos → semánticos → componente. Nunca saltar capas.
  Un componente jamás consume un primitivo directo.
- Props de variante: union types (`'primary' | 'secondary'`), nunca `string`
- Los componentes extienden los HTML attributes nativos correspondientes
- Todo componente lleva su `.stories.tsx` con una story por estado relevante
- Estados accesibles: `aria-*` explícito, no solo cambios visuales
- `react` y `react-dom` son peerDependencies y van como `external` en el build

## Cómo trabajar conmigo
- Antes de generar código nuevo, muéstrame el plan y espera aprobación
- Cambios incrementales, un componente o una capa por vez
- No instales dependencias sin preguntar
- Español para explicaciones, inglés para código y nombres de archivo
