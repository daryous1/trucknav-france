# TruckNav France v0.5
Prototype de planification à consulter à l’arrêt.

1. Remplacer les fichiers du dépôt GitHub par ceux du ZIP.
2. Dans Cloudflare, remplacer le code du Worker par worker.js, conserver HERE_KEY et ALLOWED_ORIGIN, puis déployer.
3. Actualiser la page.

Suggestions après 450 ms, dès trois caractères, France. Les suggestions nécessitent le Worker mis à jour. La saisie manuelle reste possible.

La requête demande spans=notices. Les tronçons ne sont surlignés que si des noticeIndexes et offsets valides sont présents. Aucun emplacement exact n’est déduit d’une alerte globale. Le diagnostic fourni ne contenait pas ces références. La compatibilité de ce paramètre avec le service HERE réel reste à vérifier. Les restrictions critiques restent affichées.
