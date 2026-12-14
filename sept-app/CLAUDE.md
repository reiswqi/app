# 4e app de Lucas : « Les 7 Prières Sacrées » — contexte (à lire d'abord)

Lucas (Brésil, parle portugais avec Claude, ton chaleureux, réponses courtes) vend en France des apps de prière. **Interface en français**, admin en portugais.

## Ce que c'est (13/12/2026)
Copie **exacte** du 1er app (`reiswqi/app`, commit e585f17 : Saint Antoine, programmes vturb, thème du mois, défi 21 jours, Padre Pio, entrée par e-mail sans mot de passe, admin, blocages…), **en gardant tout**, avec en plus l'axe principal de cet app : **« Les 7 Prières Sacrées »** (parcours des 7 veilles).
- `SEPT` (0 Introduction, 1 Première Veille · Le Notre Père complet, 2 Pardon, 3 Guérison, 4 Libération, 5 Prospérité, 6 Paix, 7 Alliance) + `SEPT_PLUS` (Guide rapide, Le Notre Père complet). Images de Lucas (ChatGPT) : `img/sv0–sv7.jpg`, `img/svg.jpg`, `img/svp.jpg` (600×900, sans texte).
- 1er rail de « Programmes » (+ matériel complémentaire). Pas sur l'Accueil (Lucas, 14/12/2026) ; la grande carte « La Grande Prière de Saint Antoine » de l'Accueil ouvre Programmes (où ce rail est en premier) au lieu de la prière. Numéro dans une pastille dorée (`.svnum`). Route `#7-prieres`.
- Vue `sept` (`vSept`) : **provisoire** (« Bientôt ») — Lucas va montrer le contenu de chaque prière ; à définir aussi : une par jour ou toutes ouvertes.
- Stockage local `sp1`, `sp_q`, `sp_dev`.

## Où est le code / Railway
- **Pas encore de dépôt propre** : le code vit dans le dossier `sept-app/` de la branche `claude/upbeat-darwin-zelcdd` du dépôt `reiswqi/app` (avec `benoit-app/`, sauvegarde de l'app Saint Benoît). Copie de travail locale : `/home/user/sept` (éphémère).
- Railway (même projet que le 1er app) : service **sept** (b17449e5-0bdc-45a3-9888-d0c1d460279b), source `reiswqi/app`, `rootDirectory=/sept-app`, start `node server/index.js` ; **pas de déclencheur de branche** (le jeton de projet ne peut pas le créer) → publier avec `serviceInstanceDeployV2(commitSha)` du commit de la branche. Postgres **Postgres-Sept** (dea6d501-674d-4533-bf07-59cac02eacca, volume postgres-sept-volume). Domaine provisoire https://sept-production-d7086782.up.railway.app (`API_URL` / `ADMIN_URL`). Variables : `DATABASE_URL=${{Postgres-Sept.DATABASE_URL}}`, `PORT=8080`, `ACCESS_MODE=open` (test).

## À faire (en attente de Lucas)
- Contenu intérieur des 7 prières ; nom du produit ; dépôt GitHub propre (puis rebrancher le service) ; domaine .com ; `ADMIN_PASSWORD` ; redirection contact@ + `SUPPORT` (src.html, encore l'adresse du 1er app) ; Brevo ; webhooks KashPay (principal + Padre Pio) ; `ACCESS_MODE=buyers` ; `BLOCK_COUNTRIES=BR`.
