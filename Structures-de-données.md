## Structures possibles pour la file d'attente de l'algorithme A*
### heap/tas - implémenté en arbre binaire ou en tableau/liste
cf. https://fr.wikipedia.org/wiki/Tas_(informatique)

ou https://en.wikipedia.org/wiki/Heap_(data_structure)
### Fibonacci heap
théoriquement meilleur que binary heap, pratiquement ce n'est pas le cas

cf. https://github.com/danielborowski/fibonacci-heap-python

### implémentations de priority queues dans python
il y en a deux: heapq et PriorityQueue

cf. https://stackoverflow.com/questions/36991716/whats-the-difference-between-heapq-and-priorityqueue-in-python

en single-thread, heapq est nettement plus efficace (cf. ci-dessus) et facile à analyser (pour la complexité algorithmique); en plus, la doc explique bien comment s'en sortir avec le genre de questions qui se posent pour l'utilisation souhaitée (en A* on veut pouvoir peut-être modifier la priorité d'un élément ou le supprimer)

cf. https://docs.python.org/3.8/library/heapq.html