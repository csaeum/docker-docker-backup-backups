<!-- Projekt.md - Docker-Backup - START -->
# Docker Stack: Docker-Backup (shyim)

Backup-Daemon fuer Docker mit Web-Dashboard. Sichert Datenbanken (Postgres, MySQL,
ClickHouse) und Volumes/Dateien automatisch. Die einzelnen Backup-Jobs werden per
Docker-Label auf den jeweiligen Service-Containern (in deren eigenen Stacks) definiert –
dieser Stack stellt nur den Daemon, das Dashboard und das Storage-Ziel bereit.

Storage: ein lokaler Pool unter `${BACKUP_PATH}` (Standard `/Daten/Backups`).
Struktur: `<container-name>/<config-name>/<datum>/<zeit>.ext`.

## Projektseite auf GitHub
<https://github.com/shyim/docker-backup>

## Doku
<https://shyim.github.io/docker-backup/>
<!-- Projekt.md - Docker-Backup - ENDE -->
