**base de données** et **UID d'origine** : en saisie d'un échantillon, si celui-ci a été créé dans une autre base de données, il est possible d'indiquer le code de la base de données initiale suivi de l'identifiant attribué. Ce code sera alors utilisé lors des recherches, ce qui permet de conserver les étiquettes apposées initialement.

**condition de stockage** : traitement fait sur l'échantillon avant de le stocker (broyé, non traité, ..).
 
**conteneur** ou **container** : tout objet qui peut en contenir un autre. À ne pas confondre avec les échantillons dérivés ou les sous-échantillons.

**échantillon dérivé** : échantillon créé à partir d'un autre, de même type ou non, identifié de manière autonome. Autrement dit : échantillon fils d'un autre. Exemple : une section de carotte est dérivée de la demi-carotte X, qui dérive elle-même de la carotte entière. 

**famille de containers** : grande catégorie de containers, pour faciliter la recherche (salle, site, caisse, bidon...).

**latitude et longitude d'un container** : pour un local, un bâtiment, un site, etc., coordonnées WGS84 sous forme décimale.

**latitude et longitude d'un échantillon** : lieu où est prélevé l'échantillon. En fait, le point géographique associé à l'échantillon. Il peut être édité en cliquant dans la carte ou sur le lien "Repérez votre position !". Cette action, *si réalisée sur le terrain*, déclenchera l'enregistrement du lieu de création/collecte de l'échantillon.

**lieu de prélèvement** : lieu où a été prélevé l'échantillon. Autre nom (suggestion) : **site**. Le site est en fait en général une façon de regrouper les échantillons vis à vis d'une organisation spatiale de la collecte. Cette notion n'a pas besoin d'un géo-référencement précis, mais est essentielle car elle codifie généralement le nom de l'échantillon et comment le chercheur recherche/regroupe ses échantillons. 

**méta-données** : des éléments (comme le nom des récolteurs, taxons, ...) que l'on souhaite ajouter à chaque échantillon d'une collection

**opération** : Une opération peut être décrite comme une action modifiant l'état d'un échantillon. Dans le cadre de CS, elle aboutit à la création d'un nouvel échantillon dérivé du précédent.

**produit utilisé** : produit utilisé pour conserver l'échantillon (par exemple éthanol). Appelé parfois "produit de stockage" dans la documentation.

**projet** : ou collection thématique d'échantillons (comme les carottes géologiques, ou les stalagmites, ou les insectes, ou les micro-mammifères, ou les escargots, ou les fèces de chauve-souris...). C'est par projet qu'on entend regrouper les personnes habilitées à renseigner, collecter et modifier des échantillons. Si tout membre de l'unité de recherche peut consulter ce qui existe dans le stock, seuls les personnels d'un projet devraient être habilités à enregistrer des informations dans la base de données. Enfin, pour des questions de confidentialité et d'informations potentiellement sensibles, celles non liées au stockage proprement dit (les données métier ou métadonnées) ne doivent pouvoir être lues que par les personnes autorisées. 
La notion de _projet _ doit donc être comprise au sens de _collection homogène dans sa thématique et les personnes qui contribuent à sa constitution_. Par exemple, le suivi d'abondance d'insectes par des écologues, ou les prélèvements de carottes sédimentaires par des géologues dans un même laboratoire font l'objet de deux projets distincts. Plusieurs contrats de recherche peuvent financer la collecte des échantillons d'insectes, mais si les contributeurs sont identiques, et même si le protocole de collecte peut varier au fil des années, cela reste le même projet, au sens Collec-Science, en terme de droits d'accès. Les membres des groupes, une fois rattachés à un projet, récupèrent les droits de modification ou de consultation des métadonnées des échantillons correspondants.

**protocole** : protocole utilisé pour collecter les données. Un protocole est une suite d'opérations qui concourent à produire (voire à conserver) des échantillons utilisables pour la recherche. Il s'agit en principe d'un document qui décrit les différentes étapes que suit un prélèvement.

**sous-échantillon** : partie d'un échantillon non identifiable individuellement (prélèvement de x matière, une écaille parmi 10 identiques). En chimie, peut être assimilé à l’aliquote.

**statut des objets** : permet d'indiquer si un objet (échantillon ou container) est toujours utilisable. Les statuts peuvent être variés et dépendre du mode opératoire local (container cassé, échantillon qui ne contient plus de matière exploitable, etc.).

**type de container** : type détaillé du container, précisant la capacité, le produit de stockage ou les conditions de stockage le cas échéant, les risques associés en cas de manipulation, etc. Cela peut être un site, un bâtiment, une salle, une armoire, une étagère, une caisse, un bidon, un tube, etc. Lors de la création d'un type de container, il est possible d'indiquer le nombre d'emplacements disponibles (nombre de lignes ou de colonnes), qui contiendront un et un seul objet. C'est une notion qui prend tout son sens pour les boites contenant de multiples tubes, ou les armoires pour lesquelles on ne souhaite pas déclarer les étagères. Si rien n'est précisé, le nombre d'emplacements est au minimum de 1 (une ligne, une colonne, donnée obligatoire pour des raisons techniques).

**type d'échantillon** : permet de définir des types génériques - par type de conteneur (tube, sachet zip, ..) avec possibilité d'associer un modèle de métadonnées.

**type d’événements** : événement qui peut survenir sur un échantillon ou sur un container. L'événement peut être extérieur (par exemple container cassé), volontaire (par exemple analyse) ou involontaire (par exemple échantillon perdu). 

**type d'identifiant ou identifiant secondaire** : il est possible de rattacher divers identifiants à un objet, par exemple des codes internationaux. Les types d'identifiant permettent de les décrire. S'ils ne sont pas numériques, ces identifiants peuvent en outre être utilisés dans les recherches ou lors des scans pour les entrées-sorties.
