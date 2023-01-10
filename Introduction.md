GraphBuilder2 est une application conçue pour aider les gens à comprendre [HL7 FHIR](http://hl7.org/fhir/index.html), en particulier la façon dont les instances de ressources individuelles sont reliées entre elles par des références entre elles pour représenter un scénario spécifique.   
  
Par défaut, il crée des instances de ressources basées sur la norme principale FHIR R4, mais peut également prendre en charge un certain nombre de guides de mise en œuvre, avec des types de ressources profilés.

L'API FHIR est définie par la [norme FHIR](http://hl7.org/fhir/http.html), mais les parties implémentées par un système donné varient énormément, en particulier en ce qui concerne les fonctionnalités de l'API telles que le [chaînage](http://hl7.org/fhir/search.html#chaining), [le chaînage inversé](http://hl7.org/fhir/search.html#has) et le paramètre de recherche [_include](http://hl7.org/fhir/search.html#revinclude)

Ce qui est très utile, c'est de créer un petit ensemble d'exemples de données et de les enregistrer sur un serveur FHIR générique (Utiliser généralement le [serveur HAPI](https://hapifhir.io/)). Ensuite, nous pouvons tester les appels d'API par rapport à cet exemple d'ensemble de données pour s'assurer qu'on a la bonne syntaxe et qu'ils renvoient les résultats qu'on s'attend.

Donc, il y a 2 parties à cela, créer le jeu d'échantillons (the sample set) et exécuter les requêtes.

On utilise généralement [POSTMan](https://www.postman.com/) pour tester les requêtes, bien que **clinFHIR** dispose également d'une application de [requête de serveur](http://clinfhir.com/query.html) .

Pour créer le jeu d'échantillons, on utilise le [clinFHIR GraphBuilder](http://gb2.clinfhir.com/) qui a été conçu à cet effet! Eh bien, cela a commencé comme un outil pédagogique, mais il est devenu plus utile que cela. La dernière version utilise une API fournie de [MITRE](https://health.mitre.org/), essentiellement est une façade de service à l'[application sushi](https://github.com/nizarbs2508/SUSHI-FHIR/wiki) qui implémente le [langage spécifique au domaine FSH](https://github.com/nizarbs2508/OUTILS-FHIR-FSH/wiki) pour produire des artefacts FHIR.

Chaque ressource dans **GraphBuilder** est associée à un script **FSH** qui est ensuite converti en une ressource FHIR par l'API sushi.

GraphBuilder est raisonnablement compliqué, et le processus global pour créer des exemples de données est expliqué dans les sections qui suivent.
  
  
[![precedent.png](https://github.com/nizarbs2508/GraphBuilder-FHIR/blob/main/image/left.png)](https://github.com/nizarbs2508/GraphBuilder-FHIR/wiki)
[![suivant.png](https://github.com/nizarbs2508/GraphBuilder-FHIR/blob/main/image/right.png)](https://github.com/nizarbs2508/GraphBuilder-FHIR/wiki/Cr%C3%A9ation-d'un-nouveau-projet)