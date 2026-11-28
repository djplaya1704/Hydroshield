# HydroShield

Site de protection d'écran **hydrogel** sur mesure pour téléphones, tablettes et ordinateurs portables (Maurice).
Bilingue français / anglais, avec un formulaire de commande.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet : design, formulaire de commande, FR / EN, catalogue des modèles |
| `404.html` | Renvoie vers l'accueil si une adresse n'existe pas |
| `robots.txt` | Autorise Google à référencer le site |
| `README.md` | Cette page |

## Réception des commandes

Quand un client valide sa commande :
1. **WhatsApp** s'ouvre avec la commande prête à envoyer au +230 5743 6393.
2. **Un email** est envoyé à `marielouisejeffpascal@gmail.com` via FormSubmit (gratuit).
   La toute première fois, FormSubmit envoie un email d'activation : clique sur **Activate Form**.

## Réglages

Dans `index.html`, bloc `CONFIGURATION` :

- `whatsapp` : numéro WhatsApp (format international, sans + ni espaces)
- `emailOrders` : email qui reçoit les commandes (`""` pour désactiver)
- `adminCode` : code de l'espace commandes (**à changer**)
- `price` : tarifs téléphone / tablette / portable
- `deliveryFee` : frais de livraison

Textes FR / EN : bloc `TRADUCTIONS`. Marques et modèles : bloc `CATALOGUE DES MODÈLES`.

## Mise en ligne avec GitHub Pages

1. Dépose les fichiers à la racine du dépôt (branche `main`).
2. **Settings → Pages → Build and deployment** : Source = *Deploy from a branch*, Branch = `main`, dossier `/ (root)`, puis **Save**.
3. Après une ou deux minutes, le site est en ligne à l'adresse `https://ton-nom.github.io/nom-du-depot/`.
