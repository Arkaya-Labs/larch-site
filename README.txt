Larch site (larch-engine.com)

Plain static HTML with no build step. Serve this folder, e.g. `python3 -m http.server 8000`, then open
http://localhost:8000. Opening index.html straight from disk also works, but browsers block WebGL from
reading files there, so the stars and the lit tower window will not move.

- vercel.json: no build step. /install.sh and /install.ps1 redirect with a 302 (Windows PowerShell 5.1
  follows 301/302/303/307 but not 308, so never make these permanent) to the installers in the
  latest GitHub release of Arkaya-Labs/Larch. Larch is presented for macOS, Windows and Linux. Version 0.1.0
  ships for Macs only, so the install note and the hardware answer say the Windows and Linux installers
  follow soon; when they ship, remove those two notes and "installer coming soon" in the hardware table.
- Search and AI crawlers: the <head> has a canonical URL, Open Graph and Twitter card tags (card image
  assets/og/larch.jpg) and JSON-LD (SoftwareApplication, FAQPage, VideoObject). Keep the FAQ JSON-LD in step
  with the Questions section. robots.txt, sitemap.xml and llms.txt sit next to index.html.
- Larch is one product: an AI engine with a built-in agent. Don't present "Larch engine" and "Larch" as two
  products.
- Vercel Speed Insights and Web Analytics: index.html loads /_vercel/speed-insights/script.js and
  /_vercel/insights/script.js. Vercel serves each path only once that feature is enabled for the project in
  the dashboard; until then, and when serving locally, it is a harmless 404.
- demos.js: the demo carousel. To add a recording, set a demo's videoSrc and posterSrc and add its tab
  button in index.html. A demo without a recording shows an animated concept (assets/demos/<key>.gif).
- styles.css: the Arkaya Labs site's stylesheet plus the Larch section at the end.

Footer: "Copyright 2026 the Arkaya Labs authors". Contact on this site: larch@arkaya-labs.com (footer and the
"Who makes Larch?" answer). The Arkaya Labs site uses hello@arkaya-labs.com.
