# laysiakas.github.io

Ši svetainė laiko bylas, kurios turi būti pasiekiamos domeno šaknyje.

## Skaitmeninių išteklių nuorodos (Digital Asset Links)

Failas `.well-known/assetlinks.json` patvirtina, kad „Android“ programėlė
`lt.laysiakas.savaitesstalas` („Savaitės stalas“) yra susieta su šiuo domenu
ir gali atidaryti https://laysiakas.github.io/savaites-stalas/ kaip
patikimą žiniatinklio veiklą (Trusted Web Activity).

Šiuo metu faile yra įkėlimo rakto (upload key) SHA-256 piršto antspaudas.

Svarbu: po pirmojo įkėlimo į „Google Play Console“ „Play“ pasirašys
programėlę savo raktu (Play App Signing). To rakto SHA-256 piršto antspaudą
būtina pridėti į `.well-known/assetlinks.json` šalia įkėlimo rakto.
Kitaip atidarius programėlę gali matytis naršyklės juosta, o ne viso
ekrano veikla.

Kur rasti „Play“ rakto antspaudą: „Play Console“ → programėlė → Setup /
sąranka → App signing / programėlės pasirašymas → App signing key
certificate → SHA-256. Tada įrašykite jį į `sha256_cert_fingerprints`
sąrašą ir paskelbkite šį repozitoriją iš naujo.

Gyva nuoroda: https://laysiakas.github.io/.well-known/assetlinks.json
