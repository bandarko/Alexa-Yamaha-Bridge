# Upute za rad u repozitoriju

## Alexa Yamaha Bridge

- `yamaha-on.sh`, `yamaha-off.sh` i `yamaha-ip.sh` upravljaju lokalnim Yamaha MusicCast uređajem. `config.example.json` i `fauxmo-yamaha.service.example` predlošci su za lokalnu instalaciju.
- Referentno okruženje je Raspberry Pi 1 s Fauxmo 0.8.0. Sačuvaj kompatibilnost s tim okruženjem, uključujući `initial_state` za otkrivanje uređaja.
- Provjeri sintaksu svake shell skripte s `bash -n` i JSON s `python3 -m json.tool config.example.json`. Stvarno uključivanje prijamnika ili ponovno učitavanje kućnog servisa provedi kad je to dio zatraženog testa.

## Rad na izmjenama

- Pročitaj `README.md` i sve upute za direktorij koji mijenjaš. Sačuvaj postojeće korisničke izmjene i ograniči zahvat na traženi opseg.
- Prije commita pregledaj diff. U završnom izvještaju navedi koje su provjere stvarno pokrenute i što još treba provjeriti u stvarnom okruženju.
- Objava izvornog koda na GitHubu i primjena u produkciji zasebni su koraci. Primjenu provedi kad je izričito zatražena.
