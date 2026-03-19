
# Running Locally

Run the extension in development mode with live reload and hot module replacement.

## Development Mode

Development mode enables:
- **Live reload** - Automatically reload when files change
- **Source maps** - Debug with original source code
- **Watch mode** - Continuous monitoring for file changes
- **Console logs** - Full debugging output

## Start Development Server

Run the development build for your target browser:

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

<Tip>
The webpack watch mode polls for changes every 1000ms with a 200ms aggregate timeout for efficient rebuilds.
</Tip>

## Loading the Extension

### Chrome & Opera

<Steps>

1. Open Chrome or Opera browser
2. Navigate to `chrome://extensions`
3. Enable **Developer Mode** toggle in the top right
4. Click **Load unpacked extension** button
5. Select the `dev/chrome` directory for Chrome or `dev/opera` directory for Opera

</Steps>

### Firefox

<Steps>

1. Open Firefox browser
2. Navigate to `about:debugging`
3. Click **This Firefox** in the sidebar
4. Click **Load Temporary Add-on** button
5. Select the `dev/firefox` directory and choose `manifest.json`

</Steps>

### Edge

Follow Microsoft Edge's official documentation for loading unpacked extensions:

[https://docs.microsoft.com/en-us/microsoft-edge/extensions/guides/adding-and-removing-extensions](https://docs.microsoft.com/en-us/microsoft-edge/extensions/guides/adding-and-removing-extensions)

## Live Reload Workflow

Once the extension is loaded:

1. Keep the webpack dev server running (`yarn dev:{browser}`)
2. Make changes to your source files
3. Webpack automatically detects changes and rebuilds
4. The extension reloads automatically in the browser
5. Refresh the extension popup or page to see changes

<CardGroup cols={2}>

<Card title="Hot Module Replacement" icon="refresh-cw">
The webpack-ext-reloader-mv3 plugin enables automatic reload of the extension when changes are detected.
</Card>

<Card title="Debugging" icon="bug">
Use browser DevTools to inspect popup, content scripts, and background pages. Source maps help debug original TypeScript code.
</Card>

</CardGroup>

## Troubleshooting

<Warning>
If the extension doesn't reload automatically:

1. Check that the webpack dev server is still running
2. Verify the `dev/{browser}` directory exists and is up to date
3. Try manually reloading the extension from the extensions page
4. Check browser console for any errors
</Warning>

## Common Issues

### Extension not loading
- Ensure you selected the correct directory (`dev/{browser}`)
- Check that the build completed successfully in your terminal
- Verify there are no console errors in the browser

### Changes not appearing
- Confirm webpack is watching for changes (look for build output in terminal)
- Try reloading the extension manually from the extensions page
- Check that you're editing files in the `src/` directory, not `dev/`

### TypeScript errors
- Run `yarn lint-fix` to automatically fix common linting issues
- Ensure all dependencies are installed (`yarn install`)
- Check tsconfig.json for strict mode settings

<CardGroup cols={2}>

<Card title="Fast Refresh" icon="zap">
Development builds are optimized for speed with no minification, enabling quick iteration cycles.
</Card>

<Card title="Console Logging" icon="terminal">
Full console output is available in development mode for debugging. Use `console.log()` freely while developing.
</Card>

</CardGroup>
