# Big White snow call

A family tracker of what the popular forecasts (weather.com, MSN, Big White's
RWDI forecast, Refill.ski and the raw weather models) said about snowfall at
Big White, against what the mountain's morning snow report actually said.

Live at **https://jonathancarlson.github.io/big-white-snow/**

## How access works

The page is public; the data is not. The dashboard is encrypted
(PBKDF2-SHA256 250k → AES-GCM-256) into `data/snow.enc.json`. The key travels in
the link's `#k=` fragment, which browsers never send to the server, and phones
remember it after the first visit. A five-word family passphrase also works:
`data/snow.unlock.json` holds the same key encrypted under that phrase.

Neither the key nor the passphrase is in this repository. They live on the
machine that runs the collector, which rebuilds and pushes `data/snow.enc.json`
after each collection (about twice a day in winter). This repo contains only
the page shell and ciphertext; the collector and its tests live elsewhere.

Forecast values belong to their providers and are shown for private family
comparison. Refill's forecast audit is CC BY 4.0 — credit Refill
(https://refill.ski).
