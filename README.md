[LISEZMOI.txt](https://github.com/user-attachments/files/37089683/LISEZMOI.txt)
LISEZMOI – Création d’une compétition U14-U16
Programme : engagements_hors_ligne.html

AVANT DE COMMENCER
- Ouvrez le programme dans un navigateur.
- Une connexion Internet est nécessaire à l’ouverture de la page (pour la lecture et la création des fichiers Excel).
- Gardez une copie du txt d’origine.

1. LE FICHIER DES ENGAGÉS
Il vient de Logica (export de la compétition). Son nom est souvent de la forme filetosave_engagements.txt.
Glissez-le dans « Liste des engagements », ou cliquez pour le choisir.

2. LE RÉCAPITULATIF DES ENGAGÉS
- Nombre d’engagés par catégorie et par sexe.
- « + Récapitulatif des épreuves » : nombre d’engagés par épreuve, catégorie et sexe.
- Athlètes non licenciés (nom, prénom, club).
- Athlètes avec moins de 3 épreuves, suivis de leur nombre d’épreuves.
Une liste vide ne s’affiche pas.

3. LES HORAIRES
a) Cliquez sur « Télécharger le modèle d’horaires à remplir » (modele_horaires.xlsx).
b) Remplissez la colonne des heures. S’il y a plusieurs groupes, mettez les heures dans la même case : 14h00, 15h30
c) Déposez le fichier (Excel, ou CSV UTF-8).
d) Vérifiez le message « Toutes les épreuves ont un horaire ». Sinon, les épreuves manquantes sont listées.
« + Voir les horaires » affiche les horaires. Pour les modifier, changez le fichier Excel et déposez-le à nouveau.

Forme du CSV (exemple) :
Catégorie;Sexe;Code;Épreuve;Heures (une par groupe : 13h30, 15h30)
BE;F;301;50 m haies;13h30
BE;F;511;Hauteur;14h00
MI;F;653;Poids;14h00 15h30
Gardez la ligne de titre et l’ordre des colonnes.

4. LA GÉNÉRATION
Avant de cliquer sur « Générer le fichier » :
- Indiquez si le poids est en concours ouvert (obligatoire).
- Choisissez le classement des athlètes sans performance : alphabétique ou tirage aléatoire.
- « Ne pas générer les séries des courses » est coché par défaut. Les heures des courses comptent quand même pour les concours (la première heure de chaque course).
  Si vous décochez, indiquez le nombre de couloirs (8 proposés) ou, pour la marche et les 1000 m et plus, le nombre par course.

5. RÈGLES DE PRIORITÉ DES CONCOURS
Un conflit est détecté quand deux épreuves d’un athlète commencent à la MÊME heure.
a) Sauts à barre (hauteur, perche) et courses : prioritaires, ils ne sont pas déplacés.
b) Triple saut et longueur : en cas de conflit avec un saut à barre ou une course, l’athlète passe dans un autre groupe libre.
c) Poids par groupes : dernière priorité. L’athlète change de groupe en cas de conflit avec un autre concours ou une course.
d) Poids en concours ouvert : il ne compte pas dans les conflits.
Les chevauchements à des heures de début différentes ne sont pas détectés : à contrôler vous-même.

Composition des groupes de concours : les athlètes sont répartis à parts égales selon le nombre d’heures indiquées, dans l’ordre croissant des performances (sans performance en premier).
Séries de courses (si générées) : par ordre de temps (sans performance en dernier).

6. LES « À DÉCIDER »
C’est une information : les conflits que le programme n’a pas pu résoudre. La correction est à faire dans Logica.
Les horaires retenus pour le moment sont en gras.

7. LES FICHIERS À TÉLÉCHARGER
- Nouveau txt : « Télécharger le nouveau txt ». Il porte le MÊME NOM que l’ancien. Rangez-le à part (le navigateur peut ajouter « (1) »).
- Un fichier par épreuve : « Générer un fichier par épreuve », choisissez l’épreuve, puis « Télécharger ce txt ».
- Extraction Excel : « Horaires par club et par athlète » (un onglet par club, un onglet par athlète), avec le menu déroulant « Nouveau fichier txt » (par défaut) ou « Ancien fichier txt ».

Les épreuves sans horaire ne sont pas modifiées dans le nouveau txt.
