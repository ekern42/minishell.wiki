#### Emmanuel, 27.09, parsing_v0.4 fonctionnel :
* Le parsing fonctionne ! Tout rentre bien dans cmds.
* Étapes faites :
La gestion des quotes fonctionne parfaitement s'il y a un espace ou tout autre meta-charactère, le parsing le gère et le met dans la même string. Les quotes sont après supprimées comme dans bash et les quotes seul sont aussi acceptée, mais le parsing les supprime juste.
Les pipes fonctionne aussi, dès que le parsing en voit une, il place le reste ou jusqu'à le prochaine pipe dans un autre double tableau, il fallait géré différent possibilité du genre : "ls -la | wc -la", "ls -la| wc -la", "ls -la |wc -la", "ls -la|wc -la" tout ça fonctionne.
* Étape à faire :
La gestion des $ dans les double quotes.
Les différentes possibilités des redirections du genre : "sort< list.txt", "sort <list.txt", "sort<list.txt". Non fonctionnel. 
Par contre "sort < list.txt", est fonctionnel.
#### Emmanuel, 27.09, parsing_v0.3 :
* Le parsing avance bien, évidement il y a eu des problèmes assez difficile à résoudre mais aujourd'hui ces erreurs sont corrigées.
* Les problèmes étaient relié aux placements des pipes car ils peuvent être collés aux mots avant et après le pipe, c'était assez pénible à gérer.
* Finalement il faudra faire l'étape des double tableau avant le triple et j'attaque ça demain.
Donc à nouveau, si aucun autre problèmes est détectés, le parsing sera très probablement fini demain.
#### Emmanuel, 25.09, parsing pratiquement fini :
* les split de command_line se font bien, les quotes sont bien gérées et c'était clairement pas facile à faire. 
* la suppression des quotes après split fonctionne aussi.
* Dernière étape manquante : intégré chaque split dans un triple tableau, sans passer par l'étape double tableau. (Trop fatigué pour le faire aujourd'hui). Finissable demain, si pas de problème. 

#### Emmanuel, 21.09, fc_lexer pratiquement fini :
* Hier soir, la première partie du lexer était opérationnel. Le programme arrivait à identifier et à compter les pipes et les différentes redirections.
* Aujourd'hui, le lexer est capable d'identifier et de compter les singles et doubles quotes, tout est stocké dans une liste chainée pour être utilisé lors du parsing.
* Les $ sont identifiés et comptés mais laissé en attente.

#### Angelo, 07.09 at 14:20, fc_env OK :
* Je précise que l'ensemble du projet est à nouveau norminetté ; il reste juste qq trucs qui sont uniquement des commentaires ds les fonctions

#### Angelo, 07.09 at 14:05, fc_pwd OK | add all flags :
* J'ai commenté un de tes trucs ds split je crois parce que ça foutait la merde avec les flags
* Pour l'instant je reste uniquement sur ma branche

#### Angelo, 06.09 at 12:44, pls commits, notamment fc_echo OK :
* J'ai norminetté qq trucs sur tes nouvelles fonctions de la libft
* fonction fc_echo terminée !
* J'ai rajouté au flag -g3 -fsanitize=address, histoire d'avoir plus de précisions. Pour l'instant, aucun problème sauf quand on quitte le programme.
* J'ai ajouté une fonction ds utils parce que celle que tu avais mise avait des comportements étranges

#### Angelo, 06.09 at 09:58, normiette + CFLAG | fc_echo not ok yet, weird things :
* J'ai norminetté l'ensemble du projet, à l'exception des commentaires dans les fichiers. Je pense qu'il serait préférable de mettre des commentaires au-dessus des fonctions. Pour la norminette bien-sûr, mais également parce qu'il pourrait s'avérer pertinent de laisser des commentaires dans le rendu final lorsque nous estimons cela pertinent.
* J'ai ajouté les flags usuels de compilation dans le Makefile : ainsi, j'ai mis plein de (void)qqch dans tes fonctions. Il te suffira de les supprimer lorsque tu les utiliseras.

**INTERROGATION :**
- Le compilateur ou gcc fait un truc bizarre lorsque je mets des variables static dans le .h. Je propose quand même dans un premier temps de les garder en commentaires dans le .h comme je l'ai fait pour plus de clarté pour moi

## Goal and rules :
* add comments based on commits and more general explanations
* The latest comments are at the top of the page

## Format :
* "Name contributor" "date and hour" "name commit or subjet" :
* "explanations/descriptions or ask the other contributor to do something"
* "Possibly any questions/thought"
* Voir un exemple ci-dessus