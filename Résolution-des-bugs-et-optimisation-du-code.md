# Résolution des bugs

Dans le projet il y avait deux bugs à corriger et voici ma proposition pour leurs résolutions.

* Le premier est une faute de frappe.

L'erreur se situer dans le fichier `controller.js`, il était écrit `adddItem` au lieu de `addItem`.

Ma solution fut de simplement corriger l'erreur de syntaxe.

![faute de frappe](https://user-images.githubusercontent.com/22304958/59882212-e612d880-93b1-11e9-8441-f545c6a1d90c.PNG)


* Le deuxième introduit un conflit éventuel entre deux IDs identiques.

L'erreur se situer dans le fichier `store.js`, il n'y avait aucune vérification de faite à la génération d'un nouvelle ID
Se qui aurai eu pour conséquence la possibilité que deux (ou plusieurs) IDs soit identiques.

Ma solution consiste à vérifier si un id existe déjà 

![erreur id](https://user-images.githubusercontent.com/22304958/59882592-e95a9400-93b2-11e9-8244-712c558b00e1.PNG)
