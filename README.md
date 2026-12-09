# TruckNav France — prototype 0.1
Publier index.html, app.js, manifest.json, icon.svg et sw.js à la racine d'un dépôt GitHub Pages. Activer Pages depuis Settings > Pages. Créer une clé HERE et vérifier les droits et tarifs de Geocoding et Routing (truck, traffic, tolls). Déployer worker.js séparément dans Cloudflare Workers, définir HERE_KEY comme secret et ALLOWED_ORIGIN comme origine GitHub Pages (https://UTILISATEUR.github.io, sans chemin). Entrer l'URL du Worker dans l'application. Le contrôle d'origine n'est pas une authentification : configurer des quotas et une protection d'accès avant publication publique. Ne jamais publier la clé. Aucun plafond de dépense n'est garanti. Prototype non testé contre une API réelle. La carte montre les étapes uniquement. Pas de navigation active, recalcul, GPS continu, ADR, essieux, ni calcul RSE complet. Les tarifs de péage sont affichés tels que reçus, pas additionnés. Les résultats doivent être vérifiés. Leaflet remplace MapLibre pour simplifier le prototype; fond OSM soumis à sa politique d'utilisation. Stockage localStorage. Utilisation en ligne uniquement.

## v0.2
Proxy prérempli. Tracé HERE décodé, alternatives, avertissements et fourchette indicative des péages par objet toll. Les tarifs ne sont pas certifiés et les restrictions ne sont pas localisées précisément. Pas de navigation active ni de calcul réglementaire RSE. Remplacer les fichiers statiques sur GitHub ; Worker inchangé. Vérification syntaxique uniquement.

## v0.3
Comparaison cartographique, tri, essieux et poids maximal (contrôle local), détails bruts des alertes et tarifs. Les fourchettes ne constituent pas un tarif confirmé. Aucun guidage actif. Les paramètres HERE et les réponses réelles restent à valider. Remplacer les fichiers sur GitHub Pages ; conserver le Worker existant.

## v0.4
Diagnostic JSON, restrictions critiques en rouge, limites de poids explicites, dédoublonnage des objets tarifaires identiques. Les catégories non fournies restent inconnues. Pas de localisation précise des restrictions ni de suggestions automatiques dans cette version. Usage de planification à l’arrêt.
