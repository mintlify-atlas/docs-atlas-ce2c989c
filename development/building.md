
# Building

Learn how to build the extension for different browsers and environments using Webpack.

## Build Process Overview

The extension uses **Webpack** as the build tool with different configurations for various environments:

- **Development** - Includes source maps, watch mode, and hot module replacement
- **Profile** - Includes bundle analyzer for performance optimization
- **Production** - Minified and optimized code with ZIP packaging
- **Upload** - Minified code ready for store submission

## Webpack Configuration

The build process leverages several Webpack plugins and configurations:

- **ts-loader** - Transpiles TypeScript to JavaScript
- **sass-loader & css-loader** - Process stylesheets
- **copy-webpack-plugin** - Copies static assets
- **clean-webpack-plugin** - Cleans output directories
- **webpack-ext-reloader-mv3** - Enables live reload in development
- **webpack-bundle-analyzer** - Analyzes bundle size
- **terser-webpack-plugin** - Minifies production code
- **zip-webpack-plugin** - Creates distribution packages

## Development Build

Build for development with source maps and watch mode enabled:

<CodeGroup>

```bash
npm run dev:chrome
```

```bash
npm run dev:firefox
```

```bash
npm run dev:opera
```

```bash
npm run dev:edge
```

```bash yarn
yarn dev:chrome
yarn dev:firefox
yarn dev:opera
yarn dev:edge
```

</CodeGroup>

<Warning>
Development builds are not optimized and include source maps. Avoid using these in production.
</Warning>

## Production Build

Create minified, production-ready builds optimized for distribution:

<CodeGroup>

```bash
npm run build:chrome
```

```bash
npm run build:firefox
```

```bash
npm run build:opera
```

```bash
npm run build:edge
```

```bash yarn
yarn build:chrome
yarn build:firefox
yarn build:opera
yarn build:edge
```

</CodeGroup>

Build all browsers at once:

<CodeGroup>

```bash
npm run build
```

```bash yarn
yarn build
```

</CodeGroup>

The production build outputs to the `dist/{browser}` directory and creates a `.zip` file ready for store submission.

## Profile Build

Generate builds with bundle analysis to optimize performance:

<CodeGroup>

```bash
npm run profile:chrome
```

```bash
npm run profile:firefox
```

```bash
npm run profile:opera
```

```bash
npm run profile:edge
```

```bash yarn
yarn profile:chrome
yarn profile:firefox
yarn profile:opera
yarn profile:edge
```

</CodeGroup>

<Tip>
Use profile builds to analyze bundle size and identify optimization opportunities before production builds.
</Tip>

## Upload Build

Create minified builds ready for direct upload to browser extension stores:

<CodeGroup>

```bash
npm run upload:chrome
```

```bash
npm run upload:firefox
```

```bash
npm run upload:opera
```

```bash
npm run upload:edge
```

```bash yarn
yarn upload:chrome
yarn upload:firefox
yarn upload:opera
yarn upload:edge
```

</CodeGroup>

Upload all browsers at once:

<CodeGroup>

```bash
npm run upload
```

```bash yarn
yarn upload
```

</CodeGroup>

## Build Output Directories

After building, your extension files will be in:

- **Development**: `dev/{browser}/`
- **Production**: `dist/{browser}/`

## TypeScript Configuration

The project uses strict TypeScript configuration for type safety:

- Target: ES2017
- Module: CommonJS
- JSX: React
- Strict mode enabled
- Path aliases for cleaner imports

<CardGroup cols={2}>

<Card title="Build Mode" icon="code">
Development mode uses `watch: true` with polling to enable automatic rebuilds when files change.
</Card>

<Card title="Minification" icon="zap">
Production builds use TerserPlugin with parallel processing for fast and efficient minification.
</Card>

</CardGroup>
