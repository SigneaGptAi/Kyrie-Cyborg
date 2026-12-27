# KYRIE CYBORG V2.0

Aplicație web progresivă (PWA) pentru conversație text și vocală.

## Ce include
- Interfață adaptată telefonului și calculatorului.
- Sinteză vocală și recunoaștere vocală prin API-urile browserului (suportul diferă în funcție de browser/dispozitiv).
- Română, italiană, engleză, franceză, spaniolă și germană.
- Istoric și setări salvate local, cu opțiune de dezactivare.
- Export JSON și ștergerea memoriei locale.
- Cache PWA pentru deschiderea aplicației offline după prima încărcare.
- Mod local cu răspunsuri de bază.
- Server AI opțional; cheia API rămâne pe server, nu în codul public.

## Pornire simplă / GitHub Pages
1. Încarcă fișierele din acest folder în repository-ul GitHub.
2. În Settings → Pages, publică branch-ul `main`, folderul `/ (root)`.
3. Deschide adresa GitHub Pages pe telefon. Pentru instalare, folosește meniul browserului „Add to Home screen / Instalează aplicația”.
4. Permite microfonul când browserul solicită. Recunoașterea vocală poate necesita internet și nu este disponibilă în toate browserele.

## Conectare AI (opțional)
GitHub Pages găzduiește doar partea statică; nu poate păstra în siguranță o cheie API secretă. Pentru AI conectat:
1. Publică separat folderul `server` pe un serviciu backend Node.js.
2. În acel mediu configurează `OPENAI_API_KEY` și, opțional, `OPENAI_MODEL` folosind variabile secrete ale platformei.
3. Configurează `ALLOWED_ORIGIN` cu originea exactă a site-ului tău (exemplul din `.env.example` este domeniul GitHub Pages al proiectului).
4. Instalează dependențele cu `npm install` și pornește cu `npm start`.
5. Configurează în KYRIE CYBORG adresa HTTPS completă către endpoint-ul `/api/chat`.
6. Pentru producție, configurează CORS pentru domeniul tău GitHub Pages, limitare de trafic, autentificare și protecție anti-abuz. Exemplul serverului este un punct de pornire, nu un serviciu gata securizat pentru public.

`.replace(/\n$/,'')
