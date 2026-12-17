# Storingsmelder van Mathias Savat

Korte uitleg: wat doet de applicatie en welke database gebruikt ze (bv. Flask + PostgreSQL).

## Vereisten
- Docker en Docker Compose v2 (check met `docker --version` en `docker compose version`)
- Git

## Starten vanaf nul

1. Clone de repository
```bash
   git clone https://github.com/Amecy16/Cloud-computing.git
   cd Cloud-computing
   git switch --detach <commit-id>
```

2. Maak je eigen `.env` aan op basis van het voorbeeld
```bash
   cp .env.example .env
```

3. Vul de lege waardes in `.env` in (zelfde namen als in `.env.example`)
```bash
   nano .env
```
   Bijvoorbeeld: `DB_USER`, `DB_PASSWORD`, `DB_NAME`.

4. Bouw en start alles met één commando
```bash
   docker compose up -d --build
```

5. Controleer of alles draait
```bash
   docker compose ps
   docker compose logs -f
```

6. Open de applicatie op http://localhost:8000

## Data blijft bewaard na een herstart

De database gebruikt een named volume, dus data overleeft een herstart.

```bash
docker compose down        # stopt en verwijdert containers (volume blijft)
docker compose up -d       # opnieuw starten, data is er nog
```

## Stoppen en opruimen
```bash
docker compose down        # stoppen, data blijft
docker compose down -v     # stoppen EN data wissen (echt vanaf nul)
```
## Kubernetes gebruiken

### Vereisten
- Docker Desktop met Kubernetes aan
- `kubectl` en `helm` geïnstalleerd

### 1. Traefik installeren (eenmalig)
Traefik is de Ingress controller. Zonder Traefik doet de Ingress niets. Hij hoort bij de cluster en niet bij de applicatie, dus hij staat niet in `k8s/`.

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik --namespace traefik --create-namespace --wait
```

Controleer met:
```bash
kubectl get pods -n traefik
kubectl get ingressclass
```

### 2. Secret aanmaken
Maak eerst lokaal een Secret-bestand op basis van het voorbeeld.

In Windows PowerShell of Opdrachtprompt:
```cmd
copy k8s\secret.example.yaml k8s\secret.yaml
```
In Linux of macOS:
```bash
cp k8s/secret.example.yaml k8s/secret.yaml
```

Vul in `k8s/secret.yaml` de waarden voor `POSTGRES_PASSWORD` en `DATABASE_URL` in. Gebruik hetzelfde databasewachtwoord in beide waarden. Deel dit bestand niet en commit het niet; het staat in `.gitignore`.

### 3. Applicatie starten
```bash
kubectl apply -f k8s/
kubectl get pods
```
Wacht tot alle Pods `Running` zijn. De applicatie kan de eerste halve minuut herstarten tot de database antwoordt.

### 4. Openen in de browser
**http://storingen.localhost**

Er is geen port-forward nodig. De hostnaam werkt op poort 80 via Traefik. Gebruik een browser: `curl` herkent `.localhost` niet altijd.

### Opruimen
```bash
kubectl delete -f k8s/
```
Traefik blijft staan. Wil je die ook weghalen: `helm uninstall traefik -n traefik`.

### Bewijs
Screenshots staan in de map `bewijs/`.