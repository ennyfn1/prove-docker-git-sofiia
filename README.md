# Docker Compose Nginx prosjekt

## Starte prosjektet
```bash
docker compose up -d
# Hvordan sjekke status
For å se om containeren kjører:
docker-compose ps
# Hvordan se logger
For å feilsøke eller se logger fra Nginx:
docker-compose logs
# Hvordan stoppe
For å stoppe og fjerne containeren:
docker-compose down
# Vanlige feil og løsninger
1.	Port er opptatt: Hvis port 8080 er opptatt, endre 8080:80 til f.eks. 8081:80 i docker-compose.yml.
2.	Siden oppdateres ikke: Husk å lagre index.html og oppdater nettleseren (F5). Siden volume-mapping brukes, trenger du ikke starte docker på nytt for HTML-endringer.

