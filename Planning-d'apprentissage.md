# Liste des concepts à apprendre

## Comment lire/récupérer des variables d'environnement 

Fournies par l'appelant ? Lues au début du programme ?
Ressources de réponses 
* https://gradot.wordpress.com/2013/12/15/prototype-de-main-en-c/
* https://levenez.com/lang/c/faq/fclc009.html
* https://medium.com/@muirujackson/the-three-prototype-of-main-2f46e82d86c5

=> int main(int argc, char *argv[], char *envp[]);

"Troisième prototype de main" où le troisième argument est l'ensemble des variables d'environnement connues. MAIS PAS dans le standard C 89, donc pas portable.
=> Si on l'utilise BIEN AJOUTER CETTE LIMITATION AU README. 

## Comment récupérer et découper proprement une chaîne de caractères 

- Découpage par espace
- Repérer les variables d'environnement avec $
- Doit-on gérer l'expansion (signe *) ? Comment ? 

## Comment lancer un programme en mode interactif ou non-interactif

Différence de lecture d'entrée ?
Sur le principe ce doit être pareil dans les deux cas on lit l'entrée standard STDIN_FILENO (confer https://pubs.opengroup.org/onlinepubs/7908799/xsh/unistd.h.html).

## Comment gérer les erreurs

Principe : propager les messages d'erreur sur le canal d'erreur standard (STDERR_FILENO).
Comment remonter le code ?
Comment détecter un programme en erreur ?
Comment récupérer le message éventuel ?
Comment bien proprement "tout libérer" avant d'utiliser exit ?

## Comment gérer les processus

Créer, affecter tâche à processus, clore processus.