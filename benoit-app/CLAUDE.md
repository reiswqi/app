# Prière Sacrée de Saint Benoît — contexte du projet (à lire d'abord)

Lucas (Brésil, parle portugais avec Claude, ton chaleureux, réponses courtes, sans jargon) vend en France l'app **« Prière Sacrée de Saint Benoît »**. C'est le 3e app de Lucas (1er : `reiswqi/app` « Temps d'Abondance / Prière Sacrée » ; 2e : `reiswqi/salomon-app`, en pause). Autre dépôt, autre domaine, autre base. **Interface en français**, admin en portugais.

## Ce que Lucas veut (05/12/2026) : **le même app que le 1er, à l'identique**
Copie exacte de `reiswqi/app` au commit e585f17 (programmes vturb, thème du mois, défi 21 Jours de Renouveau, Père Michel, prière du jour scellée, entrée par e-mail sans mot de passe, blocage manuel/pays, upsell Padre Pio, couleurs bleues, mot « Temps d'Abondance » en haut). **Seule différence : les prières de Saint Antoine sont remplacées par les « Prières de Saint Benoît »** (`SA` : Grande Prière de Saint Benoît, Prière de la Médaille de Saint Benoît (formule traditionnelle de la médaille, domaine public), Maison et Famille, Travail et Provision, Guérison et Paix ; route `#saint-benoit`, alias `#saint-antoine` / `#grande-priere`). Couvertures `img/sa1–sa5.jpg` provisoires (générées avec `../salomon-app/design/cover.html`) : à remplacer par les images ChatGPT de Lucas. Quand le 1er app change, reporter la même modification ici (sauf les prières).
- `src.html` → `python3 build.py` → `temps-abondance.html` (servi sur `/`). Stockage local `sb1`, `sb_q`, `sb_dev`.
- E-mails (server/mail.js, funnel.js) et admin : nom du produit « Prière Sacrée de Saint Benoît » ; étape 4 du funnel = Grande Prière de Saint Benoît (route `saint-benoit`).

## À configurer (en attente de Lucas)
- Dépôt GitHub (Lucas le crée), domaine (Lucas l'achète dans Railway, de préférence .com), service Railway + Postgres séparés (Claude), puis `API_URL` (src.html, vide pour l'instant), `SUPPORT` (src.html, encore contact@app-parcoursdefoi.online), `ADMIN_URL` (admin.html, vide), défauts `DOMAINE-A-DEFINIR` dans server/mail.js, texte « respostas … contact@… » dans admin.html, `ADMIN_PASSWORD` (Lucas), redirection contact@, Brevo (même compte, nouveau domaine, `BREVO_API_KEY=${{app.BREVO_API_KEY}}`), webhooks KashPay (principal + `kashpay-pio`), `ACCESS_MODE=buyers`, `BLOCK_COUNTRIES=BR` + `GEO_ALLOW_EMAILS`.

- **E-mail d'accès automatique** (05/12/2026, demandé par Lucas) : `autoAccessTick` (toutes les minutes) envoie l'e-mail d'accès (`accessEmail`, kind `acces`, une seule fois) **15 min après** un achat `order.paid`/`subscription.created` du produit principal (`product='main'`, hors tests), si la personne n'a pas encore de compte et n'est pas bloquée, dans la limite Brevo du jour. **Seulement les achats reçus après la mise en route** (`settings.auto_acces_since`, posé au 1er passage) : pas d'envoi aux anciens acheteurs. Variables : `AUTO_ACCESS_MAIL=off` pour couper, `ACCESS_MAIL_DELAY_MIN` (défaut 15). Admin Vendas : « automático ✓ ». Les libérations manuelles (`manual.grant`) restent envoyées à la main.

## Règles de travail
- Garder `<meta charset="utf-8">` et le viewport ; `html,body{margin:0}` ; tester iPhone 13 (Playwright) avant de publier ; vérifier les accents.
- Contenu toujours original. Jamais de token ni de données client dans le dépôt (public).
