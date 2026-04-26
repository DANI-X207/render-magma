# Librairie Magma — Déploiement Render

## Étapes
1. Créez un compte sur https://render.com
2. New + → Web Service → connectez votre dépôt Git contenant ces fichiers.
3. Render lit automatiquement `render.yaml`:
   - Runtime: Python 3.11
   - Build: `pip install -r requirements.txt`
   - Start: `gunicorn --bind 0.0.0.0:$PORT main:app`
4. `SESSION_SECRET` est généré automatiquement par Render.
5. (optionnel) Ajoutez `SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` pour l'envoi d'emails.

## Note SQLite
La base SQLite `data/bookstore.db` est créée au démarrage. Sur le plan gratuit Render le disque est éphémère :
ajoutez un Disk dans le dashboard et montez-le sur `/opt/render/project/src/data` pour la persistance.
