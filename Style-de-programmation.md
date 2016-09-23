* **Déclaration de variables :**
 Les noms des variables sont écrits en  lowerCamelCase exemple: int employeEnChef.
 Les variables qui ont le même type doivent être déclaré ensemble exemple : int a, b;
 La déclaration et l'initialisation d'une variable peuvent être faites sur la même ligne.
 Deux sauts de ligne entre la déclaration de variable et les méthodes.
 
* **Déclaration de classe :**
 Les noms des classes doivent être écrits en  UpperCamelCase exemple: public class Employe.
 
* **Déclaration des méthodes :**
Les noms de méthode sont écrits en lowerCamelCase.
 Les noms de méthodes sont généralement des verbes ou expression verbales.
 Un saut de ligne entre deux méthode qui se suive. 
 
* **Déclaration des tableaux :**
Toute initialisation d'un tableau peut éventuellement être formaté comme si elle était une "construction en forme de bloc." Par exemple,
o	new int [] {           
  0, 1, 2, 3
}                   
o	new int []
{0, 1, 2, 3}
 
* **Une instruction par ligne :**
Chaque déclaration est suivie d'un saut de ligne.
 
* **Utilisations des accolades:**
 Les accolades sont utilisés lors de la déclarations avec if, else, for, do et while, même lorsque le corps est vide ou ne contient qu'une seule déclaration.
 Aucun saut de ligne avant l'accolade d'ouverture.
Il n'y a pas de saut de ligne après l'accolade si elle est suivie par else ou une virgule.
Exemple : 
	return new MyClass() {
	@Override public void method() {
	if (condition()) {
  	try {
        something();
  	} catch (ProblemException e) {
    	recover();
  	}
	} else if (otherCondition()) {
  	somethingElse();
	} else {
  	lastThing();
	}
·           }};
