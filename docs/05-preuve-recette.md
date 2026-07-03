# 05 - Preuve recette simulée

## Workflow de validation recette

- Workflow concerné : 03-promote.yml
- Environnement GitHub : recette
- Tag source validé : latest
- Digest observé : sha256:5d0cd67d12974461f89c1c2f6120b53ee1873e21acec51349b39277d245ed62f
- Lien du run : https://github.com/Etudiant06/project-cicd-ec06/actions/runs/28640199297

## Résultat

Lors de la validation recette, le workflow a téléchargé l'image depuis GHCR sans la reconstruire, lancé un conteneur et effectué deux tests HTTP :
- GET http://127.0.0.1:8080/ → réponse 200 OK
- GET http://127.0.0.1:8080/version.json → réponse 200 OK

La validation recette s'est terminée en une dizaine de secondes avec le statut Success. Le digest de l'image a été affiché dans le résumé du run pour prouver que c'est bien la même image que celle publiée.
