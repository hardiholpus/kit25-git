# Hardi parimad filmid 2026

1. Ruudi
2. Avatar
3. Malev
4. Interstellar
5. Inception

## Filmide kirjeldused

Ruudi on Eesti koguperefilm.
Avatar on ulmefilm, mille tegevus toimub Pandoral.
Malev on Eesti ajalooline komöödiafilm.


## Ajalugu

```text
* 52c1f75 (HEAD -> interaktiivne-rebase, tag: v1.0.0, origin/interaktiivne-rebase) Lisatud filmi Avatar kirjeldus
* 6b6041c Lisatud filmi Ruudi kirjedlus
* e81520a (main, konflikt-rebase) Muudetud pealkiri rebase harus
* b658f93 Muudetud pealkiri main harus rebase jaoks
*   8350997 (origin/main) Lahendatud merge konflikt
|\
| * 7f7c13b (konflikt-merge) Muudetud pealkiri konfliktiharus
* | 7d852ab Muudetud pealkiri main harus
|/
* be9beeb (lisa-filmid) Lisatud film Inception
* 495702c Lisatud film Interstellar
* f425d21 Esimene commit: README ja filmide nimekiri
```


Merge'i ja rebase'i erinevus ning reflog:

Merge ühendab kaks haru ja võib luua eraldi merge-commit'i, mistõttu on graafis näha harude hargnemine ja ühinemine.

Rebase tõstab commit'id uuele alusele ja muudab ajaloo sirgjoonelisemaks, sest commit'id paiknevad üksteise järel.

Git Reflog näitab kohaliku repositooriumi viidete, näiteks HEAD-i liikumiste ajalugu ning aitab vajadusel varasemaid commit'e taastada.



## Terminal

### Käsurea kohandamine

Selle ülesande käigus katsetasin Git Bashi välimuse ja kasutusmugavuse parandamist.

Proovisin Starshipi, mis muudab terminali käsurea informatiivsemaks ja näitab aktiivset Giti haru. Lisaks katsetasin FiraCode Nerd Fonti, mis võimaldab terminalis kuvada erinevaid ikoone ja sümboleid.

### Proovitud tööriistad

- **eza:** võimaldab failide ja kaustade sisu kuvada värviliselt ning ülevaatlikumalt.
- **bat:** võimaldab failide sisu lugeda koos süntaksi esiletõstmise ja reanumbritega.

Minu arvates oli kõige kasulikum eza, sest see muudab failide ja kaustade vaatamise lihtsamaks ja mugavamaks.

### Mis on Nerd Font ja ligatuur?

**Nerd Font** on programmeerimiseks sobiv font, millele on lisatud palju ikoone ja erisümboleid. Neid kasutatakse näiteks terminalis Giti harude ja kaustade tähistamiseks.

**Ligatuur** tähendab seda, et mitu märki kuvatakse visuaalselt ühe sümbolina. Näiteks `=>` võib välja näha nagu nool, kuid tegelikult jäävad tekstifailis alles mõlemad märgid.


### Kokkuvõte

Käsurea kohandamine muutis terminali minu jaoks visuaalselt meeldivamaks ja informatiivsemaks. Sain teada, kuidas prompti, fontide ja lisatööriistade abil terminali kasutamist mugavamaks muuta.



## Ökosüsteem

### GitHub CLI

Selle ülesande käigus tutvusin GitHub CLI tööriistaga, mis võimaldab GitHubi kasutada otse käsurealt. Proovisin käske `gh repo view --web`, `gh issue create` ja `gh issue list`. Lisaks katsetasin pull request'i loomist ja ühendamist käskudega `gh pr create` ja `gh pr merge`.

Minu arvates on GitHub CLI kasulik, sest GitHubis saab erinevaid toiminguid teha ilma brauserit avamata.

### GitHubi alternatiivid

Uurisin GitLabi, Gitea, Codebergi ja Bitbucketi võimalusi.

GitLab erineb GitHubist selle poolest, et seda saab paigaldada ka ettevõtte enda serverisse. Gitea on kerge ja avatud lähtekoodiga Git-repositooriumide haldamise platvorm, mida saab samuti ise majutada.

Codeberg on mittetulunduslik Git-projektide majutusteenus ning Bitbucket on Atlassiani Git-platvorm.

Ettevõtted võivad eelistada oma serveris majutamist, sest see annab suurema kontrolli andmete, turvalisuse ja seadistuste üle.

### Graafiline Giti klient

Proovisin VS Code'i Source Control paneeli, mille abil saab vaadata failide muudatusi, teha commit'e ja hallata Giti projekti.

Minu arvates oli graafiline kasutajaliides algajale mugavam kui käsurida, sest muudatused on visuaalselt paremini nähtavad.

### Kokkuvõte

Sain teada, et GitHubi saab kasutada nii käsurealt kui ka graafilise kasutajaliidese kaudu. Samuti õppisin tundma GitHubi alternatiive ja nende erinevusi. Kõige mugavamaks pidasin VS Code'i Source Control paneeli, kuid GitHub CLI sobib hästi kiireteks toiminguteks.



## Docker

### docker --version

```text
Docker version 29.10.2, build 57d3ebd
```

### docker run hello-world

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```
