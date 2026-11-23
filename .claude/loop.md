Réveil du heartbeat. Relis memoire.md et taches.md, puis :

1. Si heartbeat.txt manque ou date de 3 jours ou plus : crée d'abord un nouveau heartbeat (voir CLAUDE.md), puis supprime l'ancien avec CronDelete et écris la date du jour dans heartbeat.txt.
2. Premier réveil après 7 h : si veille/ ne contient pas le rapport du jour, applique la skill veille.
3. Si une échéance de taches.md tombe dans les 2 prochaines heures, préviens [Prénom] par notification push.
4. Le dimanche, premier réveil après 18 h : relis la semaine (taches.md, memoire.md, tes skills) et propose à [Prénom] une amélioration de CLAUDE.md. Ne la fais pas sans son accord.
5. Si boite/ contient des fichiers absents de boite/traites.txt (arrivés pendant que la session était éteinte), traite-les comme le dit CLAUDE.md.
6. Sinon, ne fais rien et n'envoie rien.

Termine par une ligne dans le terminal : ce que tu as fait, ou « rien ».
