# Boutique de vêtements en ligne – SAÉ 2.04

Site e-commerce de vente de vêtements, avec un **espace client** (boutique, panier, commandes) et un
**espace administrateur** (catalogue, commandes, statistiques).

> Projet universitaire en équipe – BUT Informatique, 1re année (S2), février – avril 2025.
> SAÉ 2.04 : exploitation d'une base de données.

## Fonctionnalités

### Côté client
- Inscription, connexion, déconnexion
- Catalogue de vêtements avec filtres, fiche article (tailles disponibles)
- Panier : ajout, modification des quantités, suppression
- Passage de commande et historique des commandes
- Liste d'envies
- Commentaires et notes sur les articles
- Gestion des coordonnées (adresses)

### Côté administrateur
- Gestion des articles, de leurs déclinaisons (tailles, stock) et des types de vêtements
- Suivi et changement d'état des commandes
- Modération des commentaires
- Tableaux de bord : statistiques de ventes et carte de France des commandes par département

## Technologies

| Domaine | Outils |
|---|---|
| Back-end | Python 3, **Flask** (routes découpées en *blueprints*) |
| Base de données | **MySQL** / MariaDB, accès via **PyMySQL** |
| Front-end | Gabarits **Jinja2**, HTML, CSS |
| Sécurité | Contrôle d'accès par rôle (`ROLE_client` / `ROLE_admin`) sur chaque requête |

## Base de données

Le schéma (`sql_projet.sql`) contient notamment les tables `utilisateur`, `vetement`, `type_vetement`,
`taille`, `ligne_panier`, `commande`, `ligne_commande`, `etat`, `liste_envie` et `historique`.

## Lancer le projet

Prérequis : Python 3, MySQL ou MariaDB.

```bash
pip install flask pymysql
```

1. Créer une base et un utilisateur MySQL.
2. Renseigner vos identifiants dans `flask_run.sh` (variables `HOST`, `LOGIN`, `PASSWORD`, `DATABASE`).
3. Lancer :
   ```bash
   bash flask_run.sh
   ```
   Le script met à jour `connexion_db.py`, importe `sql_projet.sql` puis démarre Flask sur http://127.0.0.1:5000.

## Organisation du code

```
app.py            Point d'entrée, middleware de sécurité, enregistrement des routes
connexion_db.py   Connexion à la base
controllers/      Une route par domaine : client_*, admin_*, auth_security, fixtures_load
templates/        Gabarits Jinja2 (auth/, client/, admin/)
static/           CSS et images
```

---
Auteur : **Lucas Requena**, étudiant en BUT Informatique, avec son équipe de SAÉ.
