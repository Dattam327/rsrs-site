# RSRS landing page

Single-file marketing site for RSRS, a voice agent that answers inbound calls for independent auto repair shops and calls back customers who declined a repair to book them in. It exists to explain the product and collect free-pilot requests from Houston shops.

## How it works

- One static `index.html`: inline CSS and vanilla JavaScript, no build step, no framework, no backend. Fonts load from Google Fonts.
- Sections: problem statement, a win-back calculator (declined repairs per month x average ticket x assumed win-back rate), how it works, pricing, FAQ and a pilot request form.
- An animated example call shows the outbound flow. It is labeled as an illustration on the page.
- The pilot form validates name, shop and phone client-side, then opens a prefilled `mailto:` draft, so no form data is stored anywhere.

## Run it locally

```bash
git clone https://github.com/Dattam327/rsrs-site.git
cd rsrs-site
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly in a browser also works.
