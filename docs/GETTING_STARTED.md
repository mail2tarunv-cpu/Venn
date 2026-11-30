# Getting started

## Explore the sample

1. Open [Venn](https://venn-peach-eight.vercel.app) and choose **Try the sample**.
2. Duplicate the [Penny Figma file](https://www.figma.com/community/file/1705291296527885452).
3. Download and unzip the [plugin](https://venn-peach-eight.vercel.app/figma-plugin.zip).
4. In Figma Desktop, choose Plugins → Development → Import plugin from manifest; select the extracted manifest.json.
5. Run Venn in the duplicated file, choose **Use the sample**, review changes and apply the selected updates.
6. Select **Record in Venn** to return the receipt to the browser.

To use your own project, supply a public GitHub repository and token file path in the website and plugin. Choose the corresponding Figma variable collection.

## Local development

```sh
git clone https://github.com/mail2tarunv-cpu/Venn.git
cd Venn
python3 -m http.server 8000
```

Open http://localhost:8000. For tests, install Node.js 22 and Python 3.12 (the CI versions), then:

```sh
python3 -m pip install playwright
python3 -m playwright install chromium
npm test
npm run build:plugin
```

The plugin build copies the parser into the plugin and rebuilds figma-plugin.zip. The site is static; Vercel can import this repository as framework Other, with no build command. For the existing Vercel project, use the CLI only when authorized:

```sh
vercel link --yes --project venn
vercel deploy --prod --yes
```

If the site URL changes, update VENN_SITE in figma-plugin/code.js and rebuild the plugin. See [architecture](ARCHITECTURE.md) for the optional backend.
