Les **singletons** et **classes statiques** occupent une place importante dans le code de Factory Fall.
Le plus utilisé est le singleton `Preferences`. Celcui-ci permet de conserver la préférence d'un joueur, qu'il s'agisse du fond du jeu, de la pièce souhaitée ou s'il veut écouter la musique.

Voici la liste complète des Singletons dans le code de Factory Fall :
- `Preferences`
- `Musique`

Dans le même registre de pouvoir accéder à des informations de partour, la classe `Ressources` permet de récupérer l'intégralité des ressources (images, fonds, ...) du jeu d'un seul endroit.