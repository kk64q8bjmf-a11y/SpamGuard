Parie A:
1. La réponse est : {"statut":"ok"}
2. ![alt text](image-2.png)
3.![alt text](image-1.png)
4. Tableau des routes :

| Méthode | URL | Corps envoyé (JSON) | Code HTTP reçu | Réponse (JSON) |
|---|---|---|---:|---|
| GET | `/api/sante` | Aucun | 200 | `{"statut":"ok"}` |
| GET | `/api/modele` | Aucun | 200 | `{"algorithme":"Naive Bayes","exactitude":0.9874,"precision_spam":0.9927,"rappel_spam":0.9128,"f1_spam":0.951,"nb_entrainement":4459,"nb_test":1115,"date_entrainement":"2026-11-11 19:17"}` |
| POST | `/api/analyser` | `{"texte":"WINNER!! As a valued network customer you have been selected to receive a 900 prize reward! To claim call 09061701461. Claim code KL341."}` | 200 | `{"spam":true,"label":"spam","probabilite_spam": à recopier depuis Swagger}` |
| POST | `/api/analyser` (texte vide) | `{"texte":""}` | 422 | `{"status":422,"message":"Le texte doit contenir entre 1 et 1000 caractères."}` |

5. ’interface ApiService.java décrit les appels aux routes, et la classe ReponseAnalyse.java représente la réponse de /api/analyser.
