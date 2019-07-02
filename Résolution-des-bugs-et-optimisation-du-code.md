# Résolution des bugs

Dans le projet il y avait deux bugs à corriger et voici ma proposition pour leur résolution.

***

* Le premier est une faute de frappe.

L'erreur se situait dans le fichier `controller.js`, il était écrit `adddItem` au lieu de `addItem`.

Ma solution fut de simplement corriger l'erreur de syntaxe.

![faute de frappe](https://user-images.githubusercontent.com/22304958/59882212-e612d880-93b1-11e9-8441-f545c6a1d90c.PNG)

***

* Le deuxième introduit un conflit éventuel entre deux IDs identiques.

L'erreur se situait dans le fichier `store.js`, il n'y avait aucune vérification lors de la génération d'un nouvel ID, d'où la possibilité qu'au moins 2 IDs soient identiques.

J'ai donc mis en place une vérification pour que deux `todos` ne se retrouvent pas avec le même ID.

![conflit id](https://user-images.githubusercontent.com/22304958/60094219-bb2ada80-974b-11e9-8c6a-07e699498680.PNG)

***

* Un troisième bug était présent dans le code lorsqu'un nouveau todo était créé.

L'erreur se situait dans le fichier `index.css`, les couleurs utilisées pour l'affichage du cercle à gauche des nouveaux todos et de l'icône qui indique leurs validations ne s'affichaient pas.

Ma solution fut de remplacer les couleurs utilisées ( syntaxe hexadécimal ) par des couleurs simples et fonctionnelles.

![bug de couleur toggle](https://user-images.githubusercontent.com/22304958/60001995-12f01580-9668-11e9-9e73-4e3c8e3e1e31.PNG)

# Optimisations

Il était aussi possible d'optimiser certaines parties du code pour ainsi rendre l'application plus performante.

***

* La même boucle `for` était utilisée dans le fichier `store.js` pour parcourir deux conditions.

J'ai donc supprimé l'une d'entre elles, une seule suffit pour les deux conditions. Cela améliore la performance de notre application puisque l'on ne rentre que dans une seule boucle.

![Boucle modifier 1](https://user-images.githubusercontent.com/22304958/60002954-fa80fa80-9669-11e9-90a6-88f2f798b7ce.PNG)

Il est possible de faire encore mieux. Les deux conditions ne sont pas nécessaires, une seule suffit pour obtenir le même résultat.

![suppression du if](https://user-images.githubusercontent.com/22304958/60513368-5f29fe00-9cd7-11e9-8af1-2d39a53157f6.PNG)

***

* Un `console.log` indiquant qu'un todo était supprimé dans le fichier `controller.js`.

J'ai simplement supprimé la partie du code servant au traitement.

![suppression d'un console log](https://user-images.githubusercontent.com/22304958/60003687-80517580-966b-11e9-88a7-f087d2dc86e5.PNG)

***

* La fonction `getFile` dans le fichier `learn.js` était appelée une seule fois pour récupérer un fichier n'existant pas, cela générait une erreur `404`.

J'ai donc supprimé l'appel à la fonction ainsi que la fonction en elle-même.

![suppression de getFile](https://user-images.githubusercontent.com/22304958/60004046-2bfac580-966c-11e9-8546-c09ba80db9ee.PNG)

***

* Une boucle `for` dans le fichier `template.js` n'était pas définie de la meilleure manière.

J'ai défini la variable `i` dans la boucle et utilisé directement `data.length` au lieu de le faire passer par la variable `l`.

![boucle améliorée](https://user-images.githubusercontent.com/22304958/60020156-b9034600-968f-11e9-84c1-adddf0a005ae.PNG)

***

* L'application ne possédait pas de `favicon` ce qui générait une erreur `404`.

Je lui en ai donc ajouté un que j'ai préalablement dessiné.

![favicon](https://user-images.githubusercontent.com/22304958/60093889-d9440b00-974a-11e9-9d5e-f2e35178dcd2.PNG)

***
