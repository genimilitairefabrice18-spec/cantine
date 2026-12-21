# Ma Cantine — application de gestion

Application web en PHP pour gérer les menus, les stocks, les commandes et les paiements.

## Prérequis

- PHP 8 ou supérieur
- Extension PHP PDO SQLite activée

## Lancement local

Dans un terminal, placez-vous dans ce dossier puis lancez :

```sh
php -S localhost:8000
```

Ouvrez ensuite http://localhost:8000 dans votre navigateur. Le fichier `cantine.sqlite` est créé automatiquement au premier lancement et conserve vos données dans ce dossier.

## Utilisation

- **Menus** : ajoutez, modifiez ou retirez des plats, boissons et autres articles.
- **Stocks** : consultez les quantités disponibles. Les stocks diminuent à la création d'une commande; les articles à 5 unités ou moins sont signalés.
- **Commandes** : créez une commande avec plusieurs articles et quantités.
- **Paiements** : encaissez un paiement partiel ou le solde restant. Les montants sont affichés en FCFA.

Cette version est conçue pour une utilisation locale ou un prototype. Pour une mise en ligne multi-utilisateur, il faudra notamment ajouter une authentification et renforcer la configuration du serveur.
