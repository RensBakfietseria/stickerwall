# Sticky Wall — lokale bouwafspraken

- Werk op stickerwall-local-stable; behoud main en de oorspronkelijke Photoboot-code. Lees de actuele kennisbank indien beschikbaar; vraag bij ontbrekende ontwerpbesluiten.
- Persoonlijke foto's blijven uitsluitend lokaal. Geen uploads naar externe AI, servers, galerijen, analytics, GitHub of Vercel. Gebruik synthetische testbeelden voor gedeelde tests. Controleer staged bestanden en netwerkverkeer vóór vrijgave; gitignore is geen volledige beveiliging.
- Gebruik uitsluitend de geïsoleerde Sticker Wall-entrypoint: npm run stickerwall:dev, npm run stickerwall:build en npm run stickerwall:preview. Behoud localhost-binding en bestaande tests. Gebruik nooit het oorspronkelijke Photoboot-deployscript.
- Bundel samenhangende wijzigingen, test lokaal vóór commit, behoud werkende printer- en cameraflow. Test echte hardware lokaal; rapporteer wat niet getest is.
- Vercel-kijkdemo blijft als reserve; automatische builds worden overgeslagen. Geen publicatie zonder expliciete toestemming en privacycontrole; herstel dan eerst bewust de Ignored Build Step. Gebruik uitsluitend niet-persoonlijke demobeelden.
- Geen nieuwe hosting, database of externe beeldverwerking zonder expliciet besluit. Houd overdrachten compact.
