Gamiphier est basé sur une architecture CQRS. 

- Nous avons une API qui gère les Requests/Responses.
- Cette API est en relation avec une couche Commande (POST/PUT/PATCH/DELETE) et une couche Request(GET). 
- Actuellement les deux couches seront en relation avec un support de stockage POSTGRES. Mais cette option est amenée à évoluer.
- Notre architecture est entièrement Dockerisée.
- Elle est RESTFul et basée sur Symfony 4 / Go.

