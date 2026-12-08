TD3 – Conteneurisation
#1. Frontend : un serveur web simple avec nginx
Page web

frontend/index.html

html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Frontend Islem</title>
  <style>
    body { font-family: sans-serif; background: #1e293b; color: #f8fafc;
           display: flex; justify-content: center; align-items: center;
           height: 100vh; margin: 0; }
    .card { background: #334155; padding: 40px; border-radius: 12px; text-align: center; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Frontend d'Islem 🚀</h1>
    <p>Servi par nginx, déployé sur Kubernetes</p>
  </div>
</body>
</html>
Dockerfile

frontend/Dockerfile

dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/
EXPOSE 80
FROM nginx:latest : on part de la dernière image officielle de nginx.
COPY : on place notre page dans le dossier que nginx sert par défaut.
EXPOSE 80 : on indique que le conteneur écoute sur le port 80, celui de nginx.

Quel est le point d'entrée de l'application ? Quelle commande s'exécute au démarrage du conteneur ? Notre Dockerfile ne définit ni ENTRYPOINT ni CMD, il hérite donc de ceux de l'image nginx.

Le point d'entrée est ENTRYPOINT ["/docker-entrypoint.sh"], un script qui prépare la configuration.
La commande lancée est CMD ["nginx", "-g", "daemon off;"], qui démarre nginx au premier plan.

daemon off; est indispensable : un conteneur s'arrête dès que son processus principal se termine. Nginx doit donc rester au premier plan au lieu de passer en arrière-plan.

On peut le vérifier avec :

bash
docker inspect nginx:latest --format '{{.Config.Entrypoint}} {{.Config.Cmd}}'
Construire et exécuter
bash
cd frontend
docker build . -t mon-frontend
docker run -d -p 8080:80 --name frontend mon-frontend

-p 8080:80 redirige le port 8080 de la machine vers le port 80 du conteneur. La page est accessible sur http://localhost:8080.

Modifier index.html et redéployer : que peut-on observer ? Modifier le fichier sur la machine ne change rien à la page servie, même en rafraîchissant le navigateur. Le fichier a été copié dans l'image au moment du docker build, et une image est immuable. Pour voir la modification, il faut reconstruire l'image puis recréer le conteneur :

bash
docker stop frontend && docker rm frontend
docker build . -t mon-frontend
docker run -d -p 8080:80 --name frontend mon-frontend
2. Sauvegarde de l'image dans un registre (Artifact Registry)
bash
gcloud auth activate-service-account student@polytech-dijon.iam.gserviceaccount.com --key-file="$HOME/gcp/student.json"
gcloud config set project polytech-dijon
gcloud auth configure-docker europe-west1-docker.pkg.dev

docker tag mon-frontend europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/frontend-2026:islem-mekni
docker push europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/frontend-2026:islem-mekni

Structure du tag :

europe-west1-docker.pkg.dev/polytech-dijon : le fournisseur, au format <région>-<type>.pkg.dev/<projet-gcp> ;
polytech-dijon : le nom du registre ;
frontend-2026:islem-mekni : le nom de l'image et son tag.

Lors du push, la plupart des couches sont marquées Layer already exists : ce sont celles de l'image nginx, déjà présentes dans le registre. Seule la couche contenant notre index.html est réellement envoyée (Pushed).

Vérification :

bash
gcloud artifacts docker images list europe-west1-docker.pkg.dev/polytech-dijon/polytech-dijon/frontend-2026 --include-tags

L'image avec le tag islem-mekni apparaît dans la liste.

Le fichier student.json contient une clé privée : il n'est pas versionné dans ce dépôt.
