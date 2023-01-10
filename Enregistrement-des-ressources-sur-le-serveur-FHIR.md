De retour à l'écran principal de l'éditeur, cliquer sur le lien **Enregistrer sur le serveur** en haut à gauche. Cela ne s'affichera que si nous avons sélectionné un serveur lors de la création du projet, si nous l'avons oublié, nous pouvons revenir en arrière et l'ajouter, cliquer sur le **Sélecteur de projet** bleu en haut, puis sur l'icône d'édition dans le coin supérieur droit de chaque projet.  

  
La boîte de dialogue d'enregistrement des ressources affiche une liste des ressources dans la vue.   
  
En haut à droite de la liste se trouve un lien **Préparer l'enregistrement**. Cliquer dessus pour vérifier que les ressources sont prêtes à être enregistrées.   
  
GraphBuilder "reconstruira" toutes les ressources de la vue à partir du contenu FSH.   
  
Toutes les erreurs seront affichées et devront être corrigées avant de continuer. Dans certains cas, nous pouvons toujours enregistrer même s'il y a des erreurs, généralement si le bouton vert **Envoyer au serveur** apparaît, on est **OK**, bien que techniquement la ressource ne soit pas conforme.

Cliquer sur le bouton vert **Envoyer au serveur** regroupera toutes les ressources dans un [ensemble de transactions](http://hl7.org/fhir/http.html#transaction) et l'enverra au serveur FHIR.

  
Si tout se passe bien, les ressources seront enregistrées sur le serveur, toutes les erreurs seront affichées.

Nous pouvons enregistrer une vue autant de fois que nous le souhaitons.   
  
Si la ressource change, une nouvelle version sera créée sur le serveur.  
  
  
[![precedent.png](https://github.com/nizarbs2508/GraphBuilder-FHIR/blob/main/image/left.png)](https://github.com/nizarbs2508/GraphBuilder-FHIR/wiki/Ajout-du-contenu-des-ressources)
[![suivant.png](https://github.com/nizarbs2508/GraphBuilder-FHIR/blob/main/image/right.png)](https://github.com/nizarbs2508/GraphBuilder-FHIR/wiki/Conclusion)