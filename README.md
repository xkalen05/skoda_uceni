# Demo Prostředí (Docker Swarm + Traefik + Keycloak)

Tento repozitář obsahuje vše potřebné ke spuštění ukázkového prostředí popsaného v e-mailu. Vše bylo pro tebe připraveno do složky `skoda_uceni`.

## Krok 1: Instalace prostředí (Ansible)
Pokud ještě nemáš na svém lokálním serveru nainstalovaný Docker a aktivovaný Docker Swarm, stačí spustit přiložený Ansible playbook:

```bash
ansible-playbook install-docker-swarm.yml -K
```
*(Parametr `-K` (ask-become-pass) se tě případně zeptá na sudo heslo, protože instalujeme balíčky a startujeme systémové služby).*

## Krok 2: Spuštění prostředí (Docker Swarm)
Nyní nasadíme celou naši infrastrukturu jako tzv. Stack.
Spusť příkaz z této složky:

```bash
docker stack deploy -c docker-compose.yml demo
```

Toto nasadí 4 služby:
1. `demo_traefik`: Chytrý reverse proxy router
2. `demo_web1`: Aplikace Whoami, 1 replika
3. `demo_web2`: Aplikace Nginx, 2 repliky
4. `demo_keycloak`: Identity Provider pro centrální správu uživatelů

Zkontrolovat stav můžeš přes:
```bash
docker service ls
```

## Krok 3: Otestování funkčnosti
Traefik rozlišuje kam má traffic nasměrovat podle "Host" hlavičky. Pomocí nástroje `curl` můžeme nasimulovat požadavek z prohlížeče, aniž bychom museli složitě nastavovat soubor `hosts`.

**Zkouška Web 1 (`web1.localhost`):**
```bash
curl -H "Host: web1.localhost" http://localhost
```
*(Měl bys vidět jednoduchý textový výpis s informacemi o kontejneru Whoami).*

**Zkouška Web 2 (`web2.localhost`):**
```bash
curl -H "Host: web2.localhost" http://localhost
```
*(Měl bys vidět výchozí HTML uvítací stránku Nginxu. Jelikož máme u web2 nastaveno `replicas: 2`, Traefik za tebe automaticky dělá load-balancing mezi dvěma kontejnery).*

**Zkouška Keycloaku (`auth.localhost`):**
Tato služba po spuštění chvilku bootuje (Java), takže doporučuji minutku počkat. Následně můžeš zkusit:
```bash
curl -H "Host: auth.localhost" http://localhost
```
Pokud si na svém PC (z domova, odkud se na tento SSH server připojuješ) nastavíš lokální port forwarding (např. `ssh -L 80:localhost:80 user@server`), budeš moct normálně do prohlížeče zadat `http://auth.localhost` a vyzkoušet si grafické prostředí.
Do Keycloak administrace se přihlašuješ podle údajů v `docker-compose.yml`:
- Jméno: `admin`
- Heslo: `admin`

## Krok 4: Zastavení a úklid
Jakmile si vše otestuješ a budeš chtít uvolnit prostředky, stačí smazat celý stack příkazem:
```bash
docker stack rm demo
```
Tím se všechny nasazené kontejnery vypnou a zruší.
