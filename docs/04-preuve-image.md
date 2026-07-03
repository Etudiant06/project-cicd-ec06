# 04 - Preuve image GHCR

## Image publiée

- Nom de l'image : ghcr.io/etudiant06/project-cicd-ec06
- Tag principal : latest / sha-3e8fc15
- Digest : sha256:5d0cd67d12974461f89c1c2f6120b53ee1873e21acec51349b39277d245ed62f
- Lien run publication : https://github.com/Etudiant06/project-cicd-ec06/actions/runs/28640015023
- Lien GHCR : https://github.com/Etudiant06/project-cicd-ec06/pkgs/container/project-cicd-ec06

## Explication

Le **tag** (sha-3e8fc15) permet d'identifier lisiblement quelle version du code correspond à l'image. Il est lié au SHA du commit Git, ce qui garantit la traçabilité entre le code source et l'image produite.

Le **digest** (sha256:5d0cd67d...) est une empreinte cryptographique unique de l'image. Contrairement au tag qui peut être réattribué, le digest est immuable : il identifie exactement le contenu de l'image. C'est ce qui permet de garantir qu'on promeut en production exactement la même image qui a été testée en recette, sans aucune modification.
