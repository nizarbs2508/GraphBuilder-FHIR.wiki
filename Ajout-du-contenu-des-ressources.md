Jusqu'à présent, les ressources n'ont que des références, pas de données réelles.   
  
Pour ajouter des données, double-clique sur la ressource dans la vue pour afficher la boîte de dialogue de l'éditeur **FSH** pour cette ressource.   
  
Voici un exemple:  
  
![](https://github.com/nizarbs2508/GraphBuilder-FHIR/blob/main/image/img3.png)  
  
L'éditeur FSH permet d'entrer le texte FSH qui définit le contenu de la ressource. Comme décrit ci-dessus, l'API **Sushi** convertira ensuite cela en une "vraie" ressource FHIR (la FSH est donc la "source de vérité" pour le contenu de la ressource, y compris les références). 
  
Il existe 2 façons de mettre à jour le FSH.
  

  
À gauche dans l'éditeur se trouve une liste de tous les éléments de la ressource avec le type de données (un seul élément peut avoir plusieurs types de données possibles).   
  
En cliquant sur le type de données on appellera une autre boîte de dialogue dans laquelle nous pourrons entrer la valeur spécifique.   
  
Si le type de données est codé (par exemple CodeableConcept), il est alors possible de sélectionner la valeur à partir d'un serveur de terminologie, en fait le serveur de terminologie [Ontoserver](https://ontoserver.csiro.au/) du CSIRO.

  
L'autre façon d'ajouter du contenu consiste à le saisir directement dans la zone de texte à droite.   
  
Parfois, l'ajout de contenu via la liste de gauche peut être confus et ajouter du contenu non valide, auquel cas nous devrons le corriger manuellement.   
  
Indépendamment de la façon dont le contenu est entré, il est judicieux de générer la ressource pour nous assurer que nous avons le FSH correct, faites le en cliquant sur l'icône d'actualisation en haut à droite (ressemble à [2 flèches rondes](https://en.wikipedia.org/wiki/Ouroboros) ).   
  
Cela appellera l'API **sushi** avec le FSH de la zone de texte et remplira les onglets **Json** et **Xml** avec la ressource complète.   
  
S'il y a des erreurs, elles seront affichées au-dessus de la zone de texte et nous devrons les corriger à un moment donné.

Voici un exemple d'élément manquant:  
  
![](https://github.com/nizarbs2508/GraphBuilder-FHIR/blob/main/image/img4.png)  
  
Assurons-nous de cliquer sur le bouton **Enregistrer** en haut à droite pour enregistrer les modifications.   
  
Notons que nous pouvons enregistrer **FSH** même s'il y a des erreurs, mais elles devront être corrigées avant d'enregistrer la ressource sur le serveur FHIR.  
  
  
[![precedent.png](https://github.com/nizarbs2508/GraphBuilder-FHIR/blob/main/image/left.png)](https://github.com/nizarbs2508/GraphBuilder-FHIR/wiki/Cr%C3%A9ation-des-r%C3%A9f%C3%A9rences-entre-les-%C3%A9l%C3%A9ments)
[![suivant.png](https://github.com/nizarbs2508/GraphBuilder-FHIR/blob/main/image/right.png)](https://github.com/nizarbs2508/GraphBuilder-FHIR/wiki/Enregistrement-des-ressources-sur-le-serveur-FHIR)