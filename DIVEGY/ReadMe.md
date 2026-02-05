###### &nbsp;		**Division Égyptienne en Assembleur MC6809**



Ce projet implémente l'algorithme de la Division Égyptienne (aussi appelée méthode par duplication) sur le microprocesseur Motorola 6809. Le code a été écrit et testé sur le simulateur ETERM 6.1.

**Auteurs** : Arsène NGUENANG. 

&nbsp;			

###### &nbsp;			**Description du Projet**

L'objectif est de réaliser la division entière d'un nombre n1 par n2 sans utiliser d'instruction de division matérielle (comme DIV), mais en utilisant uniquement des additions, des soustractions et des décalages de bits (shifts).



Le principe repose sur la décomposition du quotient en puissances de 2, une méthode historiquement utilisée dans l'Égypte antique, qui s'adapte parfaitement à l'informatique binaire.



###### &nbsp;			**Algorithme utilisé**

1. On cherche des multiples du diviseur par des puissances de 2 ($n2 \\times 1, n2 \\times 2, n2 \\times 4...$) tant qu'ils restent inférieurs au dividende.
2. On soustrait le plus grand multiple trouvé au dividende.
3. On ajoute la puissance de 2 correspondante au quotient.
4. On répète l'opération sur le reste jusqu'à ce qu'il soit inférieur au diviseur initial.

&nbsp;		



###### &nbsp;			**Environnement de Développement**

* **Langage :** Assembleur MC6809
* **Simulateur :** ETERM 6.1
* **Fichier source :** EXAM\_DIVEGY.s09 



&nbsp;	

###### &nbsp;			**Cartographie Mémoire (Memory Map)**

&nbsp;

|Label|Adresse|Description|
|-|-|-|
|n1|$1200|Dividende (Initialisé à 47 dans l'exemple)|
|n2|$1201|Diviseur (Initialisé à 5 dans l'exemple)|
|cmpt|$1202|Compteur de puissance de 2 (1, 2, 4, 8...)|
|soustract|$1203|Valeur temporaire à soustraire|
|quotient|$1204|Résultat final de la division|
|reste|$1205|Reste de la division|

###### 

			**Analyse du Code**

Le programme est structuré en plusieurs blocs logiques :

* Initialisation : Configuration des registres et chargement des données depuis $1200.
* Label bcl (Boucle Principale) : Vérifie si la division est terminée (si n1 < n2).
* Label iter (Itération de Doublage) :

&nbsp;    **.** Effectue des décalages à gauche (LSL) pour multiplier le diviseur par 2.

&nbsp;    **.** Incrémente le compteur de puissance (cmpt) parallèlement.

&nbsp;    **.** Compare avec le dividende actuel.

* Soustraction et Mise à jour :

     **.** Soustrait la valeur trouvée au dividende.

     **.** Ajoute le poids binaire (cmpt) au quotient.

     **.** Réinitialise le compteur pour le tour suivant.

* Fin (FIN) : Stocke le reste final en mémoire et arrête le programme (SWI).





###### &nbsp;			**Exemple d'Exécution**

Tel que configuré dans le code source (FCB 47, 5) :

* Entrée :

     **.** n1 (Dividende) = 47

     **.** n2 (Diviseur) = 5

* Calcul :

     **.** 47 = 5 \* 9 + 2

* Résultat attendu en mémoire :

     **.** quotient ($1204) : 9 (soit $09)

     **.** reste ($1205) : 2 (soit $02)



######  			**Comment Lancer**

1. Ouvrir ETERM 6.1.
2. Charger le fichier EXAM\_DIVEGY.s09.
3. Assembler le fichier (Menu Assemble).
4. Lancer la simulation (Pas à pas ou Run).
5. Observer la fenêtre mémoire (Memory View) aux adresses $1200 - $1205 pour voir le résultat.
