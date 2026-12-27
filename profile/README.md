# FlyItalyADSB

A global community network, born in Italy in 2020, with about 3,200 receivers: they send us
their data directly, ADS-B and our own multilateration (MLAT), open and unfiltered.
A free live map, a REST API, a command line for AI coding agents and an MCP server for AI assistants.

## For people building products

- Live positions of about 11,000 aircraft, updated every half second, for any point on Earth.
- Unfiltered: military, PIA and LADD aircraft are included.
- You can use the API in a product you sell on every plan, Free included, with one
  attribution line (CC BY-SA 4.0).
- Free and Starter cover your area (500 and 1,000 km). **Pro: the whole world in one
  request, €49 a month.**
- Over the limits you get a 429 or 403, never an extra charge.

```bash
curl -H "X-Api-Key: $FLYITALYADSB_KEY" \
  https://api.flyitalyadsb.com/v2/lat/40.64/lon/-73.78/dist/50
```

Building with a coding agent? Install the command line and ask in plain words; the agent logs in
by email, without the key going through the chat:

```text
/plugin install flyitalyadsb --marketplace flyitalyadsb/adsb-api   # Claude Code
npx skills add flyitalyadsb/adsb-api                               # Codex, Gemini CLI, Cursor and others
```

[Free API key](https://flyitalyadsb.com/data/api/?utm_source=github&utm_campaign=org-profile#api-key) ·
[Docs](https://flyitalyadsb.com/data/api/docs/?utm_source=github&utm_campaign=org-profile) ·
[OpenAPI 3.1](https://flyitalyadsb.com/openapi.json) ·
[CLI for coding agents](https://flyitalyadsb.com/data/api/docs/cli/?utm_source=github&utm_campaign=org-profile) ·
[MCP server](https://flyitalyadsb.com/data/mcp/?utm_source=github&utm_campaign=org-profile) ·
[Examples in curl, Python, Node.js and ESP32](https://github.com/flyitalyadsb/adsb-api)

Code written for the ADS-B Exchange v2 API works with a new host and key.

## Our MLAT server, open source

[mlat-ng](https://github.com/flyitalyadsb/mlat-ng) is the multilateration server we wrote in Rust
and published under the AGPL-3.0. It locates aircraft that send no ADS-B position, military
included. Measured against mlat-server from 26 to 31 October 2026 on the same feeder traffic,
it was closer to the ADS-B position 66% of the time, with a median error of 177 m against
273 m and 9.1% more aircraft without ADS-B. [How it was measured](https://flyitalyadsb.com/community/mlat-server/?utm_source=github&utm_campaign=org-profile).

## For feeders

The network is made of receivers like yours (a Raspberry Pi and an RTL-SDR, about €55–110).
What feeding gets you:

- **The API with the Starter plan's limits and features, free:** 60 requests a minute, 1 million
  a month, a radius up to 1,000 km, plus overflights, emergencies, tracks of the last 30 days,
  the runway in use and one area alert, on your Free keys, for non-commercial use. [Turn it on in My API](https://flyitalyadsb.com/data/api/account/?utm_source=github&utm_campaign=org-profile)
  from your receiver's network.
- **What flew past you:** [Lightcone](https://flyitalyadsb.com/community/lightcone/?utm_source=github&utm_campaign=org-profile) shows the aircraft
  that passed near you and your receiver did not receive, and how you compare with the
  receivers within 40 km. graphs1090 and tar1090 only show what you received.

Set it up with ultrafeeder following the [feeder guide](https://flyitalyadsb.com/community/feeder/?utm_source=github&utm_campaign=org-profile).
If your receiver already runs a decoder, the [fly-italy-adsb](https://github.com/flyitalyadsb/fly-italy-adsb)
script adds the feed and MLAT.

## Repositories

| Repository | What it is |
|---|---|
| [adsb-api](https://github.com/flyitalyadsb/adsb-api) | API quickstart, examples, OpenAPI spec, `llms.txt` |
| [mlat-ng](https://github.com/flyitalyadsb/mlat-ng) | Our own MLAT server, in Rust (AGPL-3.0) |
| [fly-italy-adsb](https://github.com/flyitalyadsb/fly-italy-adsb) | Install script for feeders |
| [readsb](https://github.com/flyitalyadsb/readsb), [tar1090](https://github.com/flyitalyadsb/tar1090), [mlat-client](https://github.com/flyitalyadsb/mlat-client) | Our forks of the open-source decoder, map and MLAT client |
| [flarm-ogn-to-sbs](https://github.com/flyitalyadsb/flarm-ogn-to-sbs) | FLARM/OGN glider data as an SBS stream |

[Live map](https://map.flyitalyadsb.com/?utm_source=github&utm_campaign=org-profile) ·
[Status](https://flyitalyadsb.com/status/?utm_source=github&utm_campaign=org-profile) ·
[Facts as JSON](https://flyitalyadsb.com/facts.json) ·
[Contact](https://flyitalyadsb.com/contact/?utm_source=github&utm_campaign=org-profile)

Run by Nesso Labs S.r.l., Brescia, Italy.

<details>
<summary>In italiano</summary>

Rete community globale, nata in Italia nel 2020, con circa 3.200 ricevitori: ci mandano i
dati direttamente, ADS-B e la nostra multilaterazione (MLAT), aperti e non filtrati. Mappa live gratuita, API REST, una riga di comando per gli agenti di codice e server MCP per gli assistenti AI.

**Per chi costruisce prodotti.** Posizioni di circa 11.000 aerei, aggiornate ogni mezzo secondo,
per qualsiasi punto della Terra; militari, PIA e LADD compresi. L'API si può usare in un
prodotto che vendi con ogni piano, Free compreso, con una riga di attribuzione (CC BY-SA 4.0).
Free e Starter coprono la tua zona (500 e 1.000 km); **Pro: il mondo intero in una
richiesta, €49 al mese.** Oltre i limiti ricevi un 429 o un 403, mai costi extra.
[Chiave gratuita e documentazione](https://flyitalyadsb.com/it/dati/api/?utm_source=github&utm_campaign=org-profile).

**Il nostro server MLAT, open source.** [mlat-ng](https://github.com/flyitalyadsb/mlat-ng) è il
server di multilaterazione che abbiamo scritto in Rust e pubblicato con licenza AGPL-3.0: localizza
gli aerei che non trasmettono la posizione ADS-B, militari compresi. Confrontato con mlat-server dal
26 al 31 ottobre 2026 sullo stesso traffico dei feeder, era più vicino alla posizione ADS-B nel 66%
dei casi, con un errore mediano di 177 m contro 273 m e il 9,1% di aerei senza ADS-B in più.
[Come l'abbiamo misurato](https://flyitalyadsb.com/it/community/server-mlat/?utm_source=github&utm_campaign=org-profile).

**Per i feeder.** La rete è fatta di ricevitori come il tuo (un Raspberry Pi e una chiavetta
RTL-SDR, circa €55–110). Mandandoci i dati hai in più:

- **l'API con i limiti e le funzioni del piano Starter, gratis:** 60 richieste al minuto, 1 milione
  al mese, raggio fino a 1.000 km, più sorvoli, emergenze, tracce degli ultimi 30 giorni, pista in
  uso e un avviso di zona, sulle tue chiavi Free, per uso non commerciale. [Attivali da La mia API](https://flyitalyadsb.com/it/dati/api/account/?utm_source=github&utm_campaign=org-profile)
  dalla rete del ricevitore;
- **cosa ti è passato accanto:** [Lightcone](https://flyitalyadsb.com/it/community/lightcone/?utm_source=github&utm_campaign=org-profile) mostra gli aerei
  passati vicino a te che il tuo ricevitore non ha ricevuto e come vai rispetto ai ricevitori
  entro 40 km. graphs1090 e tar1090 mostrano solo cosa hai ricevuto.

Si configura con ultrafeeder seguendo la [guida per i feeder](https://flyitalyadsb.com/it/community/feeder/?utm_source=github&utm_campaign=org-profile).
Se il ricevitore ha già un decoder, lo script [fly-italy-adsb](https://github.com/flyitalyadsb/fly-italy-adsb)
aggiunge il feed e la MLAT.

</details>
