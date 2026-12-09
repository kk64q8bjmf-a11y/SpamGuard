# SpamGuard
Nom : MESSI OVAH FRED (IR)
Nom binome : HALIMATOU (RC)

## Questions de compréhension

1. Pour passer de l'API locale à l'API hébergée, une seule ligne Java a changé. Pourquoi le reste du code (modèles, ViewModel, écrans) n'a-t-il pas eu besoin d'être modifié ?

   Les modèles, le ViewModel et les écrans utilisent les mêmes objets Java et les mêmes états, indépendamment de l'adresse du serveur. Le contrat HTTP reste identique : seule l'URL de base de Retrofit change.

2. Pourquoi l'adresse 10.0.2.2 fonctionnait-elle dans l'émulateur, mais pas sur un vrai téléphone ?

   10.0.2.2 est une adresse spéciale de l'émulateur Android qui redirige vers l'hôte PC. Sur un vrai téléphone, cette adresse désigne un autre appareil ou réseau et ne pointe donc pas vers le PC de développement.

3. Quelle est la différence entre un appel qui arrive dans onFailure et une réponse 404 ou 422 qui arrive dans onResponse ?

   onFailure signifie que la requête HTTP n'a pas pu être exécutée ou que la réponse n'a pas pu être obtenue, par exemple en cas de perte réseau ou de domaine invalide. onResponse signifie que le serveur a répondu ; 404 ou 422 sont alors des réponses HTTP reçues et peuvent être traitées comme des erreurs métier ou de routage.

4. Pourquoi n'avez-vous plus besoin du fichier network_security_config.xml ?

   Après le passage à HTTPS, toutes les communications sont chiffrées avec un certificat valide. Le fichier network_security_config.xml n'est donc plus nécessaire pour autoriser explicitement le trafic HTTP local en clair.

## Bonus

- Le temps écoulé pendant une analyse est affiché sous la carte de résultat.
- Le menu permet de sélectionner le serveur hébergé ou une API locale saisie avec son adresse réseau.
