## A*
ressource principale: http://theory.stanford.edu/~amitp/GameProgramming/index.html
mais aussi: https://fr.wikipedia.org/wiki/Algorithme_A*

c'est un "best of both worlds" entre breadth-first et depth-first quand on connait les coordonnées de la sortie du labyrinthe; l'algorithme de Dijkstra n'en devient qu'un cas particulier (avec choix d'heuristique triviale pour l'estimation de la distance restante au but, donc généralement moins bon que d'autres choix)

C'est vraisemblablement notre algorithme de travail principal

## depth-first
il a du sens si on veut simuler la situation du point de vue de quelqu'un égaré dans un labyrinthe qui ne sair pas où se trouve la sortie et ne veut pas trouver le chemin le plus court, juste arriver à sortir le plus vite possible (trouver le chemin le plus court est utile s'il sera utilisé plus d'une fois, pas pour un usage unique où c'est le temps d'exploration qui compte)

## multi-explorateurs: comme les fourmis?
on imaginait d'envoyer plusieurs "explorateurs virtuels" (programmation concurrente), ce qui pourrait ressembler à ce que font dans la réalité les fourmis; il s'avère que ceci a déjà été proposé:
https://fr.wikipedia.org/wiki/Algorithme_de_colonies_de_fourmis