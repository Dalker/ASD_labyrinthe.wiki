# Slides d'introduction
* Les labyrinthes on plusieurs formes, mais ils sont toujours équivalents à des graphes cependant on va se limiter à des grilles rectangulaires pour tous les exemples et implémentations
* Quelle connaissance le "solveur" est-il sensé avoir au départ? Toute la grille ou que son environnement immédiat? Connait-il les coordonnées de la sortie?
* Veut-on juste trouver la sortie au plus vite, ou bien trouver le meilleur chemin? (autrement dit: le chemin sera-t-il utilisé une fois ou plusieurs?)
* Hyp de travail: on connait les coordonnées de la sortie et on veut trouver le chemin le plus court
# Types d'algorithmes
* illustrer la différence entre une philosophie "depth first" ou "breadth first" (dessins/animaations?)
* BFS+ = Dijkstra: prendre en compte le coût des chemins connus
* BFS++ = A*: prendre en compte le coût des chemins connus et la distance au but
# Explication de A* (pseudo-code)
* comment ça marche
* pourquoi on est sûr de trouver un chemin s'il y en a un (garantie que le programme termine)
* pourquoi si on ne sur-estime pas la distance on trouvera le chemin le plus court
# Approche pratique / implémentation
* montrer visuellement une simulation ou deux
* montrer l'ordre de complexité expérimental dans les deux implémentation (dict et heapq)
# "data structures matter"
* petit laïus sur les priority queues et le coût d'insertion/extration/vérification de contenu
* brève tentative d'expliquer l'ordre de complexité observé vs. le worst case
# conclusion et ouverture
* robot-aspirateur de JCB
* fourmis et approche concurrente