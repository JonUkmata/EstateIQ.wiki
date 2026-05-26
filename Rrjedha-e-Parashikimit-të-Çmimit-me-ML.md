<p align="center">
  <img src="https://raw.githubusercontent.com/JonUkmata/EstateIQ/main/docs/images/ml.png" width="850">
</p>

Ky diagram paraqet rrjedhën se si agjenti vendos të dhënat e pronës në frontend, frontend-i dërgon kërkesën te backend-i, backend-i i validon dhe i transformon të dhënat, pastaj i dërgon te ML Service për parashikim. ML Service kthen çmimin e parashikuar te backend-i, backend-i ia kthen frontend-it si `suggestedPrice`, `formattedPrice` dhe `mlWarnings`, dhe në fund agjenti e sheh çmimin e parashikuar në UI.


Ky diagram paraqet rrjedhën e gjenerimit të çmimit të parashikuar për një pronë në EstateIQ.

Procesi fillon kur agjenti plotëson të dhënat e pronës në frontend, si sipërfaqja, numri i dhomave, banjot, katet, viti i ndërtimit, koordinatat dhe zip code. Pas klikimit për gjenerim çmimi, frontend-i dërgon një kërkesë POST te endpoint-i i backend-it /api/properties/generate-price.

Backend-i pranon kërkesën, validon të dhënat hyrëse dhe i transformon ato në formatin që kërkon modeli ML. Për shembull, të dhënat nga forma konvertohen në fusha teknike si sqft_living, sqft_lot, yr_built, lat, long dhe fusha të tjera që përdoren nga modeli. Pas përgatitjes së payload-it, backend-i dërgon një kërkesë POST /predict te ML Service, i cili ndodhet në një repo/shërbim tjetër.

ML Service ekzekuton modelin e parashikimit, kalkulon çmimin dhe kthen përgjigjen me predicted_price dhe predicted_price_formatted. Backend-i e merr këtë përgjigje, e përshtat për frontend-in dhe e kthen si suggestedPrice, formattedPrice dhe mlWarnings. Në fund, frontend-i e shfaq çmimin e parashikuar te agjenti, i cili mund ta përdorë si sugjerim gjatë krijimit të pronës.