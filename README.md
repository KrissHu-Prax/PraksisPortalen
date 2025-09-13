# Yrkesfag Pilot – klikkbar demo (Akershus)

Dette repoet simulerer kjerneflyten:
- **Elev** søker praksisplass hos en **bedrift**
- **Bedrift** viser profil, oppdrag og ledige plasser
- **Lærer** ser en oversikt over koblinger og kan "godkjenne" (simulert)

## Lokalt
```bash
python -m http.server 3000
# eller
npx serve . -l 3000
```

## GitHub Pages
1. Opprett nytt public repo, legg inn filene.
2. Settings → Pages → Source: **Deploy from a branch** → velg `main` og `/root`.
3. Del URL-en med testbrukere.
