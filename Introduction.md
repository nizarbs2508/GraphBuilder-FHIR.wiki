L'une des choses que je me retrouve à faire assez souvent est d'aider les gens à concevoir des interfaces API FHIR. Bien sûr, l'API elle-même est définie par la [norme FHIR](http://hl7.org/fhir/http.html) - mais les parties implémentées par un système donné varient énormément - en particulier en ce qui concerne les fonctionnalités de l'API telles que le [chaînage](http://hl7.org/fhir/search.html#chaining) , [le chaînage inversé](http://hl7.org/fhir/search.html#has) et le paramètre de recherche [_include .](http://hl7.org/fhir/search.html#revinclude)

Ce que je trouve très utile, c'est de créer un petit ensemble d'exemples de données et de les enregistrer sur un serveur FHIR générique (j'utilise généralement le [serveur HAPI](https://hapifhir.io/) , bien qu'il en existe d'autres de nos jours). Ensuite, je peux tester les appels d'API par rapport à cet exemple d'ensemble de données pour m'assurer que j'ai la bonne syntaxe - et qu'ils renvoient les résultats que j'attends.

Donc, il y a 2 parties à cela - créer le jeu d'échantillons et exécuter les requêtes.

J'utilise généralement [POSTMan](https://www.postman.com/) pour tester les requêtes - bien que clinFHIR dispose également d'une application de [requête de serveur](http://clinfhir.com/query.html) .

Pour créer le jeu d'échantillons, j'utilise le [clinFHIR GraphBuilder](http://gb2.clinfhir.com/) qui a été conçu à cet effet ! Eh bien, cela a commencé comme un outil pédagogique, mais est devenu plus utile que cela. La dernière version utilise une API fournie par les gens intelligents de [MITRE](https://health.mitre.org/) - essentiellement une façade de service à l' [application sushi](https://fshschool.org/docs/sushi/) qui implémente le [langage spécifique au domaine FSH](https://fshschool.org/) pour produire des artefacts FHIR.

Chaque ressource dans GraphBuilder est associée à un script FSH qui est ensuite converti en une ressource FHIR par l'API sushi.

GraphBuilder est raisonnablement compliqué (bien que simple lorsque vous y êtes habitué), et le processus global pour créer des exemples de données est le suivant.