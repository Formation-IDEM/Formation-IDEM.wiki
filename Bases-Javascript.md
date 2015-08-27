
## Déclaration d'une variable
`var maVariable = 123;`

## Type de variable
Il existe plusieurs types de variable : 
* Booléen, ex : true ou false
* Entier, ex : 123
* Décimal, ex : 123.2
* Chaîne de caractères; ex : "Bonjour" ( Attention "123" est également une chaîne de caractères )
* Tableau, ex [ "Hello", 10, 2.9 ]

## Opération sur les variables
* + : Addition ou Concaténation lorsque qu'il s'agit de chaînes de caractères
* \* : Mulitiplication
* - : Soustraction
* & : Condition ET
* | : Condition OU

## Déclaration d'une fonction
    function multiplier( parametre1, parametre2) {
        // return permet de retourner une valeur lors de l'appel à cette fonction
        return parametre1 * parametre2;
    }


## Appel de la fonction
`var resulat = multiplier( 34, 9 );`


## Variable locale et variable globale
Les variables définis à l'intérieur des fonctions sont "utilisables" seulement à l'intérieur de la fonction, exemple :
    
    function disBonjour() {

        var message = "Hello";

        return message;

    }

Ceci déclenchera une erreur :
`alert(message);` 

Afin d'afficher notre message, il faudra faire appel à notre fonction précédemment créée :
`alert(disBonjour());`
