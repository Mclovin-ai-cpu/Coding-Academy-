# Coding Academy

Dieser Branch (`main`) wird von **GitHub Pages** veröffentlicht, öffentlich und ohne Login:

- **Aktuelle Version** (inkl. Kurse „Claude voll ausschöpfen“ und „AI Agents“): https://mclovin-ai-cpu.github.io/Coding-Academy-/
- **Med-Modul „KI in der Medizin“** (Ordner `med/`, eine einzelne `index.html`): https://mclovin-ai-cpu.github.io/Coding-Academy-/med/
- Ältere Stände: `v2/`, `v3/`, `vtest/`

Die Startseite ist ein statischer Build (`npm run build:pages`) des privaten Repos **Academy-App-** (Branch `main`), mit Verweis auf das Med-Modul. Die Vercel-Fassung bleibt davon unberührt.
`.nojekyll` sorgt dafür, dass GitHub Pages den Ordner `_next/` mit ausliefert.
