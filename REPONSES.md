# REPONSES

## Partie A : routes de l'API

| Méthode | URL | Corps envoyé (JSON) | Code HTTP reçu | Réponse (JSON) |
|---|---|---|---|---|
| GET | /api/sante | aucun | 200 | {"statut":"ok"} |
| GET | /api/modele | aucun | 200 | {"algorithme":"Naive Bayes","exactitude":0.9874,"precision_spam":0.9927,"rappel_spam":0.9128,"f1_spam":0.951,"nb_entrainement":4459,"nb_test":1115,"date_entrainement":"2026-11-11 19:17"} |
| POST | /api/analyser | {"texte":"WIN a free prize click now"} | 200 | {"spam":true,"label":"spam","probabilite_spam":0.975} |
| POST | /api/analyser (texte vide) | {"texte": ""} | 422 | {"status":422,"message":"Le texte doit contenir entre 1 et 1000 caractères."} |

Interface Java qui décrit les appels : ApiService (dossier network).
Classe Java de la réponse de /api/analyser : ReponseAnalyse (dossier model).

## Partie D : erreurs réseau

| Situation provoquée | Méthode appelée (onResponse ou onFailure) | Message ou exception obtenue | Explication en une phrase |
|---|---|---|---|
| Téléphone en mode avion | onFailure | UnknownHostException : Unable to resolve host spamguard.sikapal.org | Aucun réseau n'est disponible, donc Retrofit ne peut pas joindre le domaine ni établir une connexion. |
| Faute de frappe dans le nom de domaine | onFailure | UnknownHostException : Unable to resolve host | Le nom de domaine incorrect ne correspond à aucun hôte DNS resolvable. |
| URL en http:// au lieu de https:// | onFailure | UnknownServiceException : CLEARTEXT communication to spamguard.sikapal.org not permitted | Android refuse le trafic HTTP en clair et exige une connexion HTTPS sécurisée. |
| Chemin erroné dans ApiService (api/sant) | onResponse | Code 404 avec {"detail":"Not Found"} | Le serveur est joignable, mais aucun endpoint ne correspond au chemin demandé. |
| Analyse d'un texte composé uniquement d'espaces, envoyé sans vérification côté app | onResponse | Code 422 avec {"status":422,"message":"Le texte doit contenir entre 1 et 1000 caractères."} | Le serveur valide le modèle Pydantic et rejette la chaîne vide après suppression des espaces. |

Note : les tests de mode avion, de nom de domaine erroné et d'URL HTTP doivent être effectués sur le téléphone. Les colonnes indiquent les exceptions Android attendues ; les valeurs exactes peuvent dépendre du niveau Android et de la version d'OkHttp utilisée.

## Bonus

### Temps de réponse

La durée est calculée entre le clic sur le bouton Analyser et la réponse reçue dans le LiveData. Elle s'affiche sous la carte de résultat au format « Réponse en X ms ».

| Type de réseau | Temps mesuré |
|---|---|
| Wi-Fi | À mesurer sur le téléphone |
| 4G | À mesurer sur le téléphone |

### Bascule locale / serveur

Le menu contient les options « Utiliser le serveur hébergé » et « Utiliser l'API locale ». L'option locale demande l'adresse IP du PC sur le réseau local et mémorise l'URL choisie.