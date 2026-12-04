# Upute za rad u repozitoriju

## Alexa Yamaha Bridge

- `yamaha-on.sh`, `yamaha-off.sh` i `yamaha-ip.sh` upravljaju lokalnim Yamaha MusicCast uređajem. `config.example.json` i `fauxmo-yamaha.service.example` predlošci su za lokalnu instalaciju.
- Referentno okruženje je Raspberry Pi 1 s Fauxmo 0.8.0. Sačuvaj kompatibilnost s tim okruženjem, uključujući `initial_state` za otkrivanje uređaja.
- Provjeri sintaksu svake shell skripte s `bash -n` i JSON s `python3 -m json.tool config.example.json`. Stvarno uključivanje prijamnika ili ponovno učitavanje kućnog servisa provedi kad je to dio zatraženog testa.

## Rad na izmjenama

- Pročitaj `README.md` i sve upute za direktorij koji mijenjaš. Sačuvaj postojeće korisničke izmjene i ograniči zahvat na traženi opseg.
- Prije commita pregledaj diff. U završnom izvještaju navedi koje su provjere stvarno pokrenute i što još treba provjeriti u stvarnom okruženju.
- Objava izvornog koda na GitHubu i primjena u produkciji zasebni su koraci. Primjenu provedi kad je izričito zatražena.

## Zajednički rad Codexa i Claudea

- Codex i Claude održavaju isti projekt i isti GitHub repozitorij. `AGENTS.md` je jedini izvor uputa, a `CLAUDE.md` samo uključuje `@AGENTS.md`.
- Prije rada provjeri remote, trenutnu granu, radno stablo i druge worktree kopije. Preuzmi GitHub novosti i čistu granu osvježi samo s `git pull --ff-only`.
- Koristi postojeću zajedničku radnu kopiju. Ne stvaraj drugi repozitorij ili paralelnu kopiju istog projekta bez izričitog zahtjeva.
- Sačuvaj tuđe i nedovršene promjene. Ako se grane razilaze, prvo usporedi promjene; ne koristi reset ili force push za njihovo uklanjanje.
- Nakon autoriziranih izmjena provjeri diff, pokreni relevantne provjere, pošalji namjeravane commitove na isti remote i provjeri da lokalni HEAD odgovara udaljenoj grani.
- GitHub kod, lokalni kod i produkcijska instalacija provjeravaju se zasebno. Razgovori Codexa i Claudea nisu automatski zajednički kontekst; odluke potrebne obojici zapiši u zajedničku dokumentaciju projekta.
