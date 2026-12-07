# Restoran — Od male kuhinje do velikog imena

Cozy multiplayer browser board game built with Node.js, Express and Socket.IO.

## Pokretanje lokalno

1. Instaliraj Node.js 18 ili noviji.
2. U folderu projekta pokreni `npm install`.
3. Pokreni `npm start`.
4. Otvori `http://localhost:3000` u browseru.
5. Jedan igrač kreira sobu, a ostali se pridružuju kodom sobe.

## Objavljivanje

### GitHub
Napravi novi repository i postavi sadržaj ovog foldera na GitHub (uključujući `package.json`, `server.js`, `README.md` i `public/`). Nemoj uploadovati `node_modules`.

### Render
1. Kreiraj **Web Service** i poveži GitHub repository.
2. Runtime: Node.
3. Build Command: `npm install`.
4. Start Command: `npm start`.
5. Deploy. Render će dodijeliti javni URL koji možeš poslati prijateljima.

Socket.IO koristi WebSocket uz fallback transport. Stanje partija trenutno živi u memoriji servera; restart/deploy servera briše aktivne sobe.

## Pravila u ovoj verziji

- 2–4 igrača, privatne sobe sa šestocifrenim kodom.
- Četiri akcije koje mijenjaju jačinu nakon korištenja.
- Mreža restorana 3×3, 60 različitih jela i 18 unapređenja.
- 12 Michelin ciljeva u 6 grupa; najviše jedna zvjezdica po grupi.
- Pobjeda na 50 reputacije ili 3 Michelinove zvjezdice.
- Validacija poteza na serveru; neuspjela akcija ne troši potez.
