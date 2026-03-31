# 🤖 Veronica — Assistente Personale AI

Veronica è un assistente personale AI con voce italiana, installabile come app sul telefono (PWA).

## 🚀 Come pubblicare su GitHub Pages

### Passo 1 — Crea un account GitHub
Vai su [github.com](https://github.com) e registrati (è gratis).

### Passo 2 — Crea un nuovo repository
1. Clicca sul **+** in alto a destra → **New repository**
2. Nome: `veronica` (o quello che vuoi)
3. Spunta **Public**
4. Clicca **Create repository**

### Passo 3 — Carica i file
1. Nella pagina del repository clicca **uploading an existing file**
2. Trascina TUTTI questi file:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - cartella `icons/` con `icon-192.png` e `icon-512.png`
3. Clicca **Commit changes**

### Passo 4 — Attiva GitHub Pages
1. Vai su **Settings** del repository
2. Scorri fino a **Pages** nel menu a sinistra
3. In **Source** seleziona **Deploy from a branch**
4. Branch: **main** → cartella: **/ (root)**
5. Clicca **Save**

### Passo 5 — Ottieni il link
Dopo 1-2 minuti il sito sarà live su:
```
https://TUOUSERNAME.github.io/veronica/
```

## 📱 Installare sul telefono Android

1. Apri Chrome sul telefono
2. Vai all'URL sopra
3. Chrome mostra un banner **"Aggiungi alla schermata home"**
4. Tocca **Installa**
5. Veronica appare sulla home come un'app! ✅

## ⚙️ Configurazione

Al primo avvio tocca ⚙️ e inserisci:
- **API Key Anthropic** → da [console.anthropic.com](https://console.anthropic.com)
- **API Key ElevenLabs** (opzionale) → da [elevenlabs.io](https://elevenlabs.io) per voce ultra-realistica

## 🛠️ Tecnologie
- HTML/CSS/JS puro — nessuna dipendenza
- Claude Sonnet 4 (Anthropic API)
- ElevenLabs TTS (opzionale)
- PWA con Service Worker per uso offline
