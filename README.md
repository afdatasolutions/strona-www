# Strona afdatasolutions.pl

Każda zmiana w gałęzi main trafia automatycznie na hosting OVH (folder www) przez GitHub Actions (.github/workflows/deploy.yml).
Hasło FTP: tylko w Settings → Secrets and variables → Actions → FTP_PASSWORD.
.htaccess w repozytorium to kopia zapasowa – nie jest wysyłany (na serwerze działa obecny).
