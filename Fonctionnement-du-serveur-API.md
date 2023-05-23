<p align="center">
  <img src="https://github.com/maelgangloff/scolengo-api/assets/51171251/f0211a29-2e8f-4570-9481-34f7fb713eb6" alt="Schéma global de fonctionnement de l'API Skolengo" />
</p>

## Une passerelle API

L'authentification de l'utilisateur s'effectue auprès du SSO de son ENT. Pourtant, les requêtes du client se font sur le serveur `api.skolengo.com`. On peut donc légitimement penser que ce serveur agit comme une _passerelle_ vers les serveurs API des différents ENT.  
Cette hypothèse est corroborée par la présence obligatoire de l'en-tête `X-Skolengo-Ems-Code` qui indique vers quel ENT la requête doit être redirigée.

Par exemple (pour _Mon Bureau Numérique_) :
```
X-Skolengo-Ems-Code: gdest
```

Exemple d'en-têtes d'une réponse :
```
content-type: application/vnd.api+json;charset=utf-8
version-ent: 4.12.19.4
x-content-type-options: nosniff
x-frame-options: SAMEORIGIN
x-krakend: Version undefined
x-krakend-completed: false
```

[KrakenD](https://www.krakend.io) est une passerelle API open-source et agit comme une _passerelle_ pour rediriger la requête vers l'API du bon ENT.

## Un serveur API pour chaque ENT

Chaque ENT possède sa propre API.  
Par exemple, _Mon Bureau Numérique_ possède une API sur le serveur `api.monbureaunumerique.fr`.  
En effectuant manuellement des requêtes sur ce serveur, on peut observer que certaines réponses sont identiques à celles obtenues en effectuant ces requêtes sur `api.skolengo.com`. Cependant, la présence de l'en-tête `X-Skolengo-Ems-Code` n'est cette fois-ci plus requise.
