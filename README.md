# Drone Duel

Ett tvåspelarspel för mobilen: varje spelare har en bas och flyger en drönare åt gången mot motståndaren, men när larmet går måste man välja mellan att fortsätta anfallet och att byta till basens försvar.

Det här är en tidig 2D-prototyp (vy ovanifrån) där man spelar mot datorn. Syftet är att testa om växlingen mellan anfall och försvar är kul.

## Spela

Spelet publiceras till GitHub Pages via GitHub Actions vid varje push till `main`.

## Regler i prototypen

- Basen tål åtta träffar. En rond är 3 minuter.
- Man flyger en svärm på tre drönare i formation. Man styr den främsta och de andra följer; dör den tar man automatiskt över nästa. Varje drönare tål 5 kulträffar. Ny svärm 8 sekunder efter att hela svärmen är borta.
- Batteriet bestämmer räckvidden. Boost är en egen tank på 3 sekunder som laddas upp igen.
- Försvar: kulspruta som överhettas, tre målsökande robotar per rond.
- En flare per drönare för att lura en inkommande robot.
- Radar och kulspruta kan slås ut i 25 sekunder. Utan radar får man inget larm.

## Kontroller

- Mobil: dra med vänster tumme för att styra, knappar för boost, flare, byt vy och robot. I försvarsvyn drar man för att sikta och håller kvar fingret för att skjuta.
- Dator: piltangenter eller WASD, mellanslag boost, F flare, E byt vy, R robot, musen siktar och skjuter.

## Installera som app

Spelet är en PWA. Öppna sidan i mobilen och välj "Lägg till på hemskärmen" (Safari) eller "Installera app" (Chrome). Det startar då i helskärm och fungerar offline.

## Struktur

- `index.html`: hela spelet (HTML, CSS och JavaScript, inga beroenden).
- `manifest.webmanifest` och `icons/`: appnamn, ikoner och helskärmsläge.
- `sw.js`: service worker som cachar spelet för offline. Höj `VERSION` i `sw.js` vid varje release.
