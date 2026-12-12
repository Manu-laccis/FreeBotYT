# Bot WhatsApp per YouTube

Bot Node.js che riceve un link YouTube in chat privata e risponde con il video (mp4, max 720p) o l'audio (mp3).

## Requisiti

- Node.js 18 o superiore
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) nel PATH (`pip install yt-dlp` oppure il binario ufficiale)
- [ffmpeg](https://ffmpeg.org/) nel PATH (serve per unire audio/video e per l'mp3)
- Un numero WhatsApp dedicato al bot (consigliato, vedi avvertenze)

## Installazione

```bash
npm install
cp .env.example .env    # poi inserisci i numeri autorizzati
npm start
```

Al primo avvio compare un QR nel terminale: aprilo con WhatsApp > Dispositivi collegati > Collega un dispositivo. La sessione viene salvata in `.wwebjs_auth/`, quindi agli avvii successivi non serve riscansionare.

## Comandi

| Comando | Effetto |
|---|---|
| `!video <link>` | Scarica il video |
| `!audio <link>` | Scarica solo l'audio |
| `!info <link>` | Titolo, canale e durata |
| `!help` | Elenco comandi |
| link incollato | Come `!video` |

## Come funziona

- `src/index.js` gestisce il client WhatsApp, i comandi, la whitelist e il cooldown.
- `src/downloader.js` chiama yt-dlp con `spawn` e argomenti in array: niente shell, quindi nessuna command injection dai messaggi.
- `src/queue.js` limita i download simultanei (`CONCURRENCY`).
- I file stanno in una cartella temporanea e vengono cancellati subito dopo l'invio.
- Video oltre 16 MB vengono inviati come documento per evitare la ricompressione.

## Avvertenze

- `whatsapp-web.js` è un client non ufficiale: WhatsApp può bannare il numero. Usa un numero secondario. Per un uso commerciale serve la WhatsApp Business Cloud API ufficiale.
- I Termini di YouTube vietano di scaricare contenuti senza autorizzazione. Usa il bot solo per video tuoi, con licenza libera (es. Creative Commons) o per cui hai il permesso.
- Tieni yt-dlp aggiornato (`yt-dlp -U`): YouTube cambia spesso e le versioni vecchie smettono di funzionare.
