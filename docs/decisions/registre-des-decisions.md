# Référentiel unique des décisions de conception — Rise of the Works

> **Document de référence vivant — phase de conception**
>
> Ce document est la source unique de vérité pour les décisions de conception de Rise of the Works. Il rassemble les décisions validées, les principes retenus dont certains paramètres restent à définir, les hypothèses de travail et les questions encore ouvertes.
>
> Pendant la phase actuelle, toute évolution de la conception doit être vérifiée par rapport à ce document et intégrée ici. Aucun document parallèle de décisions ne doit être créé ou maintenu. Les autres documents de conception déjà présents dans le dépôt sont des supports initiaux et ne prévalent pas sur le présent référentiel.
>
> Le cahier des charges détaillé ne sera rédigé qu'après la clôture de cette phase : lorsque la liste des éléments à concevoir sera suffisamment détaillée, cohérente et débarrassée de ses contradictions.

---

## 1. Règles de lecture et de mise à jour

### 1.1 Statuts

- **Validé** : décision explicitement retenue.
- **Principe validé — paramètres à définir** : l'orientation est retenue, mais les valeurs, modalités ou détails restent à déterminer.
- **Hypothèse de travail** : piste proposée pour avancer, qui ne doit pas être considérée comme une décision.
- **Ouvert** : aucune décision n'a encore été prise.
- **Remplacé** : ancienne formulation abandonnée au profit d'une décision plus récente. Elle est conservée dans l'historique pour assurer la traçabilité.

### 1.2 Règles de gouvernance

1. Toute nouvelle décision doit être comparée aux décisions déjà consignées.
2. En cas de contradiction, le conflit doit être présenté explicitement avant de modifier le référentiel.
3. Une décision remplacée n'est jamais effacée sans trace : le changement et sa raison sont consignés.
4. Les valeurs industrielles, économiques ou temporelles ne doivent pas être inventées et présentées comme réalistes. Elles devront être documentées, puis adaptées au gameplay.
5. Une proposition de l'assistant n'est pas une décision tant qu'elle n'a pas été acceptée explicitement.
6. Le présent document reste le seul document de référence des décisions pendant cette phase. Il sera enrichi au fil des échanges.

### 1.3 Historique du document

| Version | Date | Évolution |
|---|---|---|
| 0.1 | 18/11/2026 | Consolidation des décisions issues de la phase initiale de conception et des échanges sur la sucrerie betteravière, ses infrastructures, ses stockages et son approvisionnement. |
| 0.2 | 19/11/2026 | Validation globale de l'architecture industrielle initiale des neuf ateliers et de leurs capacités nominales. |
| 0.3 | 15/12/2026 | Validation de l'architecture globale des utilités : vapeur, cogénération électrique, eau, STEP, air comprimé, réseaux, pompage et maintenance centralisée. Remplacement de la production électrique indépendante au gaz par la cogénération vapeur-électricité. |
| 0.4 | 16/12/2026 | Validation de la mélasse comme coproduit commercialisable dès la V1, vendu en vrac et stocké séparément. Les capacités de stockage et les paramètres commerciaux restent à définir. |
| 0.5 | 17/12/2026 | Validation des capacités initiales de stockage du sucre et de la mélasse, ainsi que des principes de chargement et d'expédition routière des produits et coproduits. |
| 0.6 | 17/12/2026 | Validation du système commercial simplifié : contrats d'approvisionnement, contrats de vente partiels pour le sucre et la mélasse, ventes complémentaires au marché et conséquences de la saturation des stockages. |
| 0.7 | 17/12/2026 | Validation d'un marché simplifié de matières premières avec cours de la betterave, du sucre et de la mélasse, transactions immédiates et ordres à cours limite. |
| 0.8 | 17/12/2026 | Validation de l'architecture générale de gestion financière : trésorerie centralisée, recettes et dépenses, emprunts, suivi de rentabilité et mécanismes de difficultés financières pouvant conduire à un redressement ou à une faillite. |
| 0.9 | 19/12/2026 | Validation d'une gestion simplifiée du personnel de production : effectif fixe requis par atelier selon son niveau, coût salarial fixe par salarié et rémunération toute l'année. La maintenance est traitée séparément. |
| 1.0 | 19/12/2026 | Validation de l'organisation simplifiée de la maintenance : équipe centralisée, effectif global, interventions préventives et correctives, arbitrage entre coût de l'équipe et conséquences des pannes. |
| 1.1 | 19/12/2026 | Validation de l'architecture générale des pannes et de la mobilisation des techniciens selon leur gravité : 1 technicien pour une panne mineure, 2 pour une panne majeure et 3 pour une panne critique. Confirmation des mini-jeux de maintenance prioritaires et de leur effet sur le temps d'intervention. |
| 1.2 | 19/12/2026 | Validation de la maintenance préventive : suivi de l'usure par équipement, trois politiques d'entretien (économique, standard, renforcée), interventions planifiées mobilisant l'équipe centralisée et opérations de remise en état privilégiées pendant l'intercampagne. |
| 1.3 | 19/12/2026 | Validation du système d'amélioration des équipements : trois axes indépendants (capacité, fiabilité, efficacité), simulation prévisionnelle des effets sur la chaîne et les utilités, coûts et durées de travaux, immobilisation des équipements et possibilité de programmer plusieurs modernisations simultanément. |
| 1.4 | 20/12/2026 | Clarification de la séparation des ressources de main-d'œuvre : les travaux d'amélioration et d'agrandissement ne mobilisent pas l'équipe interne de maintenance, contrairement aux opérations de maintenance préventive et corrective. |
| 1.5 | 20/12/2026 | Validation du cadre général de construction et de développement du site : ajout d'équipements en parallèle, agrandissement d'ateliers et construction de nouveaux ateliers, avec simulation préalable des effets sur les capacités, les goulets, les utilités, les coûts et les délais. |
| 1.6 | 20/12/2026 | Validation du principe d'implantation des bâtiments : liberté de placement sur les parcelles acquises, encadrée par des zones recommandées selon la logique industrielle, des contraintes de raccordement et des conséquences logistiques pour les implantations éloignées ou peu cohérentes. |
| 1.7 | 20/12/2026 | Validation de la circulation visible des camions de livraison et d'expédition sur le site, avec des voies limitées à leurs accès et sans simulation des autres circulations internes. |
| 1.8 | 22/12/2026 | Clarification de la séparation entre animation visuelle des camions et flux quantitatifs réels : les contrats actifs déclenchent les circulations visibles, tandis que les volumes réels restent gérés par les systèmes économiques et de production, y compris les achats ponctuels supplémentaires. |
| 1.9 | 22/12/2026 | Validation de l'organisation visuelle des zones de réception et d'expédition : aire de manœuvre commune aux deux postes betteraves et zone d'expédition distincte pour chaque produit, sans simulation logistique des camions. |

---

## 2. Vision et identité du jeu

### 2.1 Concept général

**Validé**

Rise of the Works est un jeu solo de gestion et de développement industriel. Le joueur construit, organise et fait évoluer un site de production afin d'assurer son fonctionnement, d'améliorer ses performances et de développer sa rentabilité.

La première industrie jouable est une sucrerie betteravière. Le concept général doit pouvoir accueillir d'autres secteurs industriels dans de futures évolutions, sans élargir artificiellement le périmètre de la première expérience.

Le jeu doit associer :
- une gestion économique et entrepreneuriale ;
- la construction et l'agrandissement visibles du site ;
- l'organisation d'une chaîne de production ;
- l'optimisation des capacités et des ressources ;
- la gestion du personnel, des approvisionnements, des incidents et des investissements.

Le jeu doit rester agréable et accessible. Il ne s'agit pas d'un simulateur d'ingénierie exhaustive : le procédé industriel est simplifié, mais doit conserver une logique crédible.

### 2.2 Principes directeurs

**Validé**

- Le gameplay prime sur la simulation technique exhaustive.
- Le joueur doit voir son usine grandir et évoluer visuellement.
- Les ateliers et infrastructures sont interdépendants.
- Les capacités et les ressources disponibles créent des goulets d'étranglement.
- Les investissements doivent être réfléchis : augmenter la capacité d'un atelier peut être inutile si une autre installation limite la production.
- Les systèmes de gestion doivent rester lisibles et ne pas devenir inutilement complexes.

### 2.3 Plateforme et mode de jeu

**Validé**
- Jeu solo.
- Fonctionnement hors ligne.
- Sauvegardes locales.
- Cible initiale : PC Windows 10/11.
- Utilisation au clavier et à la souris.
- Distribution envisagée sous forme d'un programme Windows installable (.exe), sans dépendance initiale à Steam.

**Ouvert**
- Modalités précises de distribution et de mise à jour du jeu.

### 2.4 Représentation et construction

**Validé**
- Graphismes 2D isométriques pour la première version.
- Vue générale du site permettant d'observer les bâtiments et leur évolution.
- Les bâtiments sont construits sur des emplacements prédéfinis ; pas de placement entièrement libre.
- Les ateliers de production sont des bâtiments distincts.
- Le joueur doit pouvoir construire de nouveaux bâtiments ou augmenter certaines capacités au fil de sa progression.

**Validé — contrainte de production des ressources graphiques**
- Le joueur ne souhaite pas devoir apprendre un logiciel de dessin ou réaliser manuellement les cartes du jeu.
- La création du moteur et l'intégration des ressources seront prises en charge dans le développement, notamment avec Claude Code.
- Les ressources graphiques pourront provenir de bibliothèques libres ou d'images générées par IA, en veillant à conserver une cohérence visuelle.

**Ouvert**
- Direction artistique définitive, style des bâtiments, interface graphique et méthode précise de production des sprites.
- Résolution et comportement détaillé de l'interface.

---

## 3. Organisation temporelle et campagnes

### 3.1 Fonctionnement du temps

**Validé**
- Le jeu fonctionne en temps réel accéléré.
- Le joueur peut mettre le jeu en pause et choisir plusieurs vitesses d'écoulement du temps.

**Principe validé — paramètres à définir**
- Les rythmes de jeu doivent permettre de suivre l'activité industrielle sans donner l'impression que les journées défilent trop vite.
- La durée d'une journée réelle de jeu, les vitesses proposées et l'éventuelle différence de rythme entre campagne et intercampagne restent à définir.
- Les vitesses x1, x2 et x4 ont été évoquées comme piste, sans validation définitive.

### 3.2 Campagnes betteravières

**Décision validée — fonctionnement continu pendant la campagne**
- Pendant la campagne betteravière, l'usine est prévue pour fonctionner en continu, **24 heures sur 24 et 7 jours sur 7**.
- La continuité de l'exploitation est assurée par des équipes qui se relaient en postes successifs. Le nombre d'équipes, la durée des postes et l'organisation précise des rotations restent à définir.
- Les pannes, incidents, opérations de maintenance et contraintes d'approvisionnement peuvent entraîner des arrêts ou des réductions de cadence. Ils seront pris en compte dans la disponibilité réelle de l'usine.

**Décision validée — durée de la campagne initiale**
- La durée de référence d'une campagne betteravière est fixée à **120 jours calendaires**.
- Cette durée constitue le paramètre de départ de la V1 pour le calendrier d'exploitation de la sucrerie.
- Les 120 jours représentent une durée de campagne, et non 120 jours de fonctionnement garanti à pleine capacité : les arrêts, pannes, opérations de maintenance, indisponibilités et contraintes d'approvisionnement pourront réduire le tonnage réellement traité.
- La durée des campagnes pourra évoluer selon les scénarios ou les choix de gestion ultérieurs, si cette possibilité est intégrée au gameplay.

**Validé**
- L'activité sucrière est organisée en campagnes saisonnières.
- Une période d'intercampagne suit la campagne.
- L'intercampagne sert notamment à effectuer la maintenance, les travaux, les améliorations et les investissements.
- Le personnel permanent reste employé et rémunéré toute l'année, y compris pendant l'intercampagne.

**Ouvert**
- Durée d'une campagne et d'une intercampagne.
- Calendrier exact et correspondance entre temps de jeu et durée simulée.
- Éventuelles variations de cadence ou de règles entre campagne et intercampagne.

---

## 4. Site industriel et progression

### 4.1 Démarrage

**Validé**
- Le joueur commence sur un terrain vierge.
- Le budget initial doit permettre de construire les installations minimales nécessaires au lancement d'une première production.
- La progression passe par la construction, l'amélioration et le déblocage de nouvelles installations.

### 4.2 Ateliers et bâtiments

**Décision validée — système général d'amélioration des équipements**
- Les améliorations sont organisées selon trois axes indépendants, chacun comportant trois niveaux : **capacité**, **fiabilité** et **efficacité**. Il ne s'agit pas de trois niveaux globaux imposant un ensemble fixe d'avantages : le joueur fait progresser chaque axe séparément.
- Les trois axes sont proposés comme structure commune à tous les équipements. Leurs effets concrets sont adaptés à la fonction de l'équipement ; ils ne doivent pas être artificiels ou identiques partout.
- **Capacité** : augmente la capacité maximale de traitement ou de production de l'équipement.
- **Fiabilité** : améliore le comportement de l'équipement face à l'usure et aux pannes, notamment en réduisant son usure et/ou son risque de panne.
- **Efficacité** : améliore le rendement propre à l'équipement. Selon sa fonction, cela peut réduire la consommation spécifique par tonne traitée, améliorer un rendement matière ou optimiser une performance de procédé.
- La consommation totale et la consommation spécifique doivent toujours être distinguées. Une hausse de capacité peut augmenter la consommation totale de l'équipement, tandis qu'une amélioration d'efficacité peut réduire la consommation rapportée à une tonne traitée. Une amélioration d'efficacité ne signifie donc pas nécessairement une baisse de la consommation totale.
- Les trois axes évoluent indépendamment et leurs effets peuvent se cumuler. Le joueur peut privilégier un axe ou répartir ses investissements entre les trois.
- Les améliorations sont propres aux équipements et leurs effets doivent être évalués à l'échelle de la chaîne industrielle et des utilités.

**Décision validée — simulation prévisionnelle avant investissement**
- Avant de confirmer une amélioration, le joueur peut consulter une simulation de ses conséquences sur l'usine.
- La simulation distingue la capacité de l'équipement après travaux, la capacité réellement exploitable par la chaîne et les éventuels nouveaux goulots d'étranglement en amont, en aval ou au niveau des utilités.
- Elle signale les équipements et infrastructures susceptibles de limiter le gain de production, notamment les réseaux de vapeur, d'électricité, d'eau et d'air comprimé.
- Elle présente les besoins éventuels d'investissements complémentaires et leur estimation lorsqu'elle est disponible.
- La simulation ne bloque pas l'investissement : le joueur reste libre de moderniser un équipement même si le gain de production immédiat est nul, par exemple pour préparer une modernisation ultérieure du reste de l'usine.
- L'analyse doit distinguer le gain de capacité local, le gain de production réellement exploitable et les éventuels investissements complémentaires nécessaires.

**Décision validée — coûts, durée et organisation des travaux**
- Chaque amélioration possède un coût et une durée propres, déterminés notamment par la taille et l'importance de l'équipement, l'axe amélioré et le niveau visé.
- Le coût de l'investissement et ses éventuels besoins complémentaires sont présentés au joueur avant validation.
- Les travaux rendent indisponible l'équipement concerné pendant leur durée. Les équipements parallèles peuvent continuer à fonctionner selon leurs capacités restantes ; les stocks intermédiaires peuvent contribuer à maintenir temporairement une partie de la production.
- Les travaux peuvent être réalisés pendant la campagne ou l'intercampagne. Le joueur arbitre entre une modernisation immédiate avec perte potentielle de production et une intervention pendant l'intercampagne.
- Plusieurs améliorations peuvent être programmées et réalisées simultanément, sous réserve que la trésorerie permette de financer les investissements. Chaque chantier conserve sa durée et ses conséquences propres sur la disponibilité des équipements.
- Les opérations d'amélioration et d'agrandissement sont distinctes des opérations de maintenance et d'entretien du point de vue des ressources de main-d'œuvre : elles ne mobilisent pas l'équipe interne de maintenance ni ses techniciens.
- Les durées indicatives proposées pour le gameplay sont : petite modification, 1 à 3 jours ; modernisation intermédiaire, 4 à 10 jours ; modernisation lourde, 11 à 25 jours. Ces fourchettes sont des catégories de référence à ajuster selon l'équipement et l'amélioration, et non des durées industrielles universelles.

**Ouvert — paramètres à définir**
- Coûts chiffrés des améliorations par équipement, axe et niveau.
- Effets chiffrés de chaque niveau sur la capacité, la fiabilité, l'usure, les rendements et les consommations spécifiques.
- Durées exactes des travaux par équipement et type d'amélioration.
- Modalités de réalisation des travaux, ressources mobilisées et éventuelles contraintes de chantier.
- Règles de cumul et limites techniques lorsque plusieurs améliorations sont réalisées sur un même équipement.
- Conditions et coûts précis des adaptations complémentaires des utilités et des autres ateliers.

**Principe validé — paramètres à définir**
- Les bâtiments et ateliers possèdent des capacités propres.
- Les capacités des infrastructures annexes peuvent limiter les ateliers de production.
- Les capacités supplémentaires doivent avoir un coût de construction et des coûts d'exploitation cohérents.


**Décision validée — construction de nouveaux équipements et développement des ateliers**
- Le développement du site distingue trois types d'opérations :
  1. **Ajout d'un équipement en parallèle** dans un atelier existant, sous réserve de la place et des infrastructures disponibles.
  2. **Agrandissement d'un atelier existant**, afin d'augmenter sa capacité d'accueil ou d'adapter ses infrastructures pour recevoir des équipements supplémentaires.
  3. **Construction d'un nouvel atelier**, avec un nouveau bâtiment destiné à une activité ou à une ligne de production supplémentaire.
- Chaque opération nécessite un emplacement ou une emprise suffisante sur le terrain de l'usine.
- Chaque projet possède un coût d'investissement et une durée de réalisation propres. Les coûts des équipements, des bâtiments et des raccordements nécessaires sont présentés avant le lancement.
- Les besoins et capacités des réseaux industriels — vapeur, électricité, eau et air comprimé — doivent être pris en compte dans l'étude du projet.
- La mise en service intervient après la réalisation des travaux et les raccordements nécessaires ; un équipement nouvellement installé ne contribue pas à la production avant sa mise en service.
- Les travaux de construction et d'agrandissement mobilisent des ressources de chantier distinctes de l'équipe interne de maintenance. Ils ne consomment pas les techniciens réservés à la maintenance préventive et corrective.

**Décision validée — continuité de production pendant les travaux**
- L'ajout d'un équipement en parallèle ne provoque pas automatiquement l'arrêt des équipements déjà en fonctionnement.
- L'agrandissement d'un atelier peut être réalisé sans arrêt complet de l'atelier lorsque la nature des travaux le permet. Certains travaux ou raccordements peuvent toutefois nécessiter l'arrêt temporaire des installations concernées.
- La construction d'un nouvel atelier n'interrompt pas directement les ateliers existants. Ses raccordements définitifs peuvent néanmoins nécessiter des arrêts temporaires ciblés.
- Les équipements déjà en service continuent de fonctionner dans les limites de leur disponibilité et des contraintes de chantier.

**Décision validée — simulation prévisionnelle des projets de construction**
- Avant de confirmer un projet, le joueur peut consulter une simulation de ses conséquences sur l'usine.
- La simulation présente le gain de capacité théorique apporté par le projet et le débit réellement exploitable à l'échelle de la chaîne de production.
- Elle identifie les éventuels nouveaux goulets d'étranglement en amont, en aval ou au niveau des utilités, notamment les réseaux de vapeur, d'électricité, d'eau et d'air comprimé.
- Elle indique les investissements complémentaires éventuellement nécessaires, avec leur coût estimé lorsqu'il est disponible.
- La simulation présente le coût et la durée estimée du projet avant validation.
- Elle informe le joueur des éventuelles conséquences sur la disponibilité des installations existantes pendant les travaux.
- La simulation constitue une aide à la décision et ne bloque pas le lancement du projet : le joueur reste libre de construire une capacité qui ne procure pas immédiatement de gain de production exploitable.

**Ouvert — paramètres à définir**
- Coûts et durées chiffrés selon le type de projet, l'atelier et l'équipement.
- Capacité d'accueil initiale des bâtiments et limites d'agrandissement.
- Emprises au sol, règles d'occupation des emplacements et éventuelles réserves foncières.
- Conditions précises nécessitant l'arrêt temporaire d'un équipement ou d'un atelier pendant les travaux.
- Modalités de raccordement et de mise en service des nouveaux équipements et ateliers.
- Organisation détaillée des ressources de chantier, sans mobilisation de l'équipe de maintenance.


**Décision validée — terrain évolutif et implantation des bâtiments**
- Le terrain industriel est composé de parcelles constructibles que le joueur peut acquérir progressivement.
- Le joueur choisit les parcelles qu'il souhaite acheter et dispose d'une liberté de placement des bâtiments à l'intérieur des surfaces acquises, sous réserve des contraintes de construction et d'accessibilité.
- Chaque bâtiment possède une emprise au sol définie. Les bâtiments ne peuvent pas se chevaucher.
- Les accès routiers et les raccordements aux réseaux industriels nécessaires doivent être pris en compte lors de l'implantation.
- Les bâtiments ne sont pas associés à un emplacement fixe unique sur le terrain : le joueur conserve le choix de leur position.

**Décision validée — cohérence industrielle et conséquences logistiques de l'implantation**
- La liberté de placement est encadrée par la logique du procédé industriel. Chaque atelier dispose d'une zone d'implantation recommandée en fonction de sa place dans la chaîne de production et de ses flux entrants et sortants.
- Des emplacements alternatifs peuvent rester possibles afin de préserver les choix d'organisation du joueur.
- Une implantation éloignée ou peu cohérente n'est pas systématiquement interdite. Elle peut entraîner des contraintes et des coûts logistiques supplémentaires, notamment pour les convoyeurs, canalisations, réseaux et raccordements nécessaires au transport des matières ou des utilités.
- Les conséquences d'une implantation doivent rester lisibles pour le joueur : coût supplémentaire, longueur ou complexité des liaisons et éventuelles contraintes de circulation.
- L'objectif est de préserver une organisation industrielle compréhensible sans imposer un plan unique ni autoriser une implantation dépourvue de conséquences.
- À titre d'exemple, la laverie est normalement implantée à proximité de la réception des betteraves et en amont du découpage. Une implantation à l'autre extrémité du site reste envisageable si les liaisons nécessaires sont construites, mais elle entraîne les conséquences logistiques correspondantes.

**Décision validée — circulation des camions de livraison et d'expédition**
- Les camions sont représentés visuellement et circulent réellement sur le site pendant les opérations de livraison et d'expédition.
- Sont concernés les camions de livraison de betteraves et les véhicules venant charger les produits et coproduits expédiés : sucre, mélasse et pulpes.
- Les voies de circulation internes sont limitées aux trajets nécessaires entre l'entrée du site et les zones de réception ou de chargement. Il n'est pas nécessaire de créer ni de simuler un réseau routier pour les déplacements internes des salariés, techniciens ou engins.
- Les déplacements des camions, leur accès aux zones concernées et les éventuelles files d'attente sont visibles dans la représentation du site.

**Décision validée — distinction entre flux visuels de camions et flux quantitatifs réels**
- La circulation visible des camions constitue une animation destinée à renforcer le réalisme du site. Elle ne représente pas quantitativement les livraisons ou expéditions réelles.
- Pour les betteraves, la présence d'au moins un contrat d'achat actif déclenche un flux visuel continu de camions entrants. En l'absence de contrat d'achat actif, ce flux visuel s'arrête.
- Les achats ponctuels ou supplémentaires de betteraves restent pleinement pris en compte dans les quantités réellement achetées, livrées, stockées et traitées. Ils ne génèrent pas de camions visuels supplémentaires et ne modifient pas la représentation des camions.
- Pour les expéditions, le même principe visuel s'applique par catégorie de produit : un flux de camions est visible tant qu'au moins un contrat de vente correspondant est actif. En l'absence de contrat actif pour cette catégorie, le flux visuel correspondant s'arrête.
- Le nombre, la fréquence et la circulation des camions représentés à l'écran ne doivent donc jamais être utilisés pour calculer les volumes de marchandises.
- Les quantités réelles achetées, livrées, traitées, vendues et expédiées sont déterminées par les systèmes économiques et de production du jeu, et consultables dans les statistiques.

**Ouvert — paramètres à définir**
- Forme, dimensions et règles d'acquisition des parcelles.
- Dimensions au sol de chaque bâtiment et marges d'accès nécessaires.
- Définition des zones recommandées pour chaque atelier et infrastructure.
- Coûts, capacités et contraintes des convoyeurs, canalisations, réseaux et raccordements selon les distances.
- Tracé, largeur, coût et capacité des voies réservées aux camions ; organisation des accès, croisements, files d'attente et zones de manœuvre.
- Possibilité et coût de déplacement, démolition ou reconstruction d'un bâtiment déjà implanté.

---

## 5. Procédé de production du sucre

### 5.1 Chaîne principale de départ

**Principe validé — organisation retenue**

La chaîne de base comprend neuf ateliers de production distincts :

1. **Réception des betteraves** : réception, déchargement et alimentation de la chaîne.
2. **Lavage et déterrage** : retrait de la terre présente sur les betteraves. Pour la simulation V1, la terre constitue la seule catégorie d'impuretés prise en compte.
3. **Découpage** : transformation des betteraves en cossettes.
4. **Diffusion** : extraction du sucre contenu dans les cossettes. Cette étape génère également des pulpes humides.
5. **Épuration** : traitement du jus, notamment par chaulage, carbonatation et filtration.
6. **Évaporation** : concentration du jus par retrait d'une partie de l'eau.
7. **Cristallisation** : formation des cristaux de sucre.
8. **Centrifugation** : séparation des cristaux et du sirop restant.
9. **Séchage et refroidissement** : préparation du sucre cristallisé destiné au stockage en vrac.

Chaque atelier est représenté par un bâtiment distinct.

**Précision de périmètre**
- Le produit de base est le sucre cristallisé en vrac.
- Le sucre vrac peut être stocké et vendu directement, sans devoir passer par une fabrication de sucre en morceaux.
- Le conditionnement en sacs ou en petits emballages n'est pas retenu comme une étape obligatoire de la chaîne de base à ce stade.

### 5.2 Capacités et flux

**Décision validée — capacité de l'atelier de découpage**
- L'atelier de découpage comprend **deux coupe-betteraves fonctionnant en parallèle**.
- Les deux équipements se partagent le débit nominal de 312,5 tonnes de betteraves propres par heure.
- La capacité nominale retenue est de **175 t/h par coupe-racines**, soit 350 t/h au total pour un besoin nominal de 312,5 t/h de betteraves propres. La marge de capacité installée est d'environ 12 %.
- Les deux équipements sont considérés comme indépendants pour la disponibilité : si l'un est arrêté, l'autre peut continuer à fonctionner, dans la limite de sa propre capacité.
- Le bilan matière simplifié conserve une masse inchangée lors du découpage : 1 000 kg de betteraves propres donnent 1 000 kg de cossettes.

**Décision validée — capacité de l'atelier de lavage et déterrage**
- L'atelier de lavage et déterrage comprend **deux laveurs fonctionnant en parallèle**.
- Chaque laveur possède une capacité nominale de **200 tonnes de betteraves brutes par heure**, soit une capacité cumulée de 400 t/h.
- Le débit brut nominal nécessaire à l'usine est de 350 t/h au taux de terre de référence de 12 %. La capacité installée des deux laveurs offre donc une marge de 50 t/h, soit environ 14,3 %.
- Les deux laveurs sont considérés comme des équipements indépendants pour la disponibilité : si l'un est arrêté, l'autre peut continuer à fonctionner dans la limite de 200 t/h.
- Le jeu ne simule pas individuellement les équipements internes des laveurs ni chaque étape technique du circuit de lavage.

**Décision validée — capacité nominale initiale de la sucrerie**
- La capacité nominale initiale de traitement est fixée à **7 500 tonnes de betteraves propres par jour**, c'est-à-dire après lavage et retrait de la terre.
- Cette valeur constitue le débit théorique nominal de référence de l'usine, avant prise en compte des arrêts, de la maintenance, des indisponibilités, des éventuels goulets d'étranglement ou des contraintes d'approvisionnement.
- Le tonnage de betteraves brutes réceptionnées sera nécessairement supérieur au tonnage de betteraves propres traitées. Il dépendra du taux de terre par camion, qui reste à définir.
- Cette capacité journalière ne fixe pas à elle seule le nombre d'heures de fonctionnement par jour ni le taux de disponibilité de l'usine ; ces paramètres restent ouverts.

**Décision validée — cristallisation et récupération du saccharose**
- Pour le modèle simplifié de la V1, l'atelier de cristallisation représente plusieurs cycles successifs de cristallisation et de recyclage des sirops intermédiaires, sans simuler séparément chaque appareil ou chaque cycle.
- La centrifugation constitue l'étape distincte de séparation finale des cristaux de sucre et de la mélasse.
- Le rendement global de récupération du saccharose au cours de la cristallisation est fixé à 88 % du saccharose présent dans le jus épuré entrant dans cette étape.
- Sur la base actuelle de 171,5 kg de saccharose, cela représente environ 150,9 kg de saccharose cristallisé et 20,6 kg de saccharose restant dans la mélasse finale.
- Cette valeur est un paramètre de référence simplifié, choisi dans les ordres de grandeur industriels documentés ; elle ne représente pas une moyenne universelle.
- La masse finale de sucre commercialisable sera déterminée ultérieurement en tenant compte de la pureté des cristaux, du séchage et du refroidissement.

**Décision validée — centrifugation et séparation finale**
- La centrifugation constitue une étape distincte qui sépare les cristaux de sucre de la liqueur mère issue de la cristallisation.
- Le lavage des cristaux est intégré à cette étape ; les sirops récupérés sont recyclés vers le système de cristallisation.
- Le rendement global de récupération du saccharose de 88 % validé pour la cristallisation couvre l'ensemble du système de cristallisation et de séparation. Aucune perte supplémentaire de saccharose n'est appliquée arbitrairement à la centrifugation.
- L'humidité de référence du sucre en sortie de centrifugeuse est fixée à 1,23 %. Le sucre est ensuite dirigé vers l'atelier de séchage et de refroidissement.
- Pour le bilan simplifié, les cristaux sont considérés comme du saccharose pur avant prise en compte de l'humidité : 150,9 kg de saccharose correspondent ainsi à environ 152,8 kg de sucre humide à 1,23 % d'humidité.
- La mélasse finale contient les 20,6 kg de saccharose non récupérés sous forme de cristaux. En retenant une composition de référence de 77,6 % de matière sèche et 60,9 % de saccharose dans cette matière sèche, sa masse estimée est d'environ 43,6 kg.
- Ces quantités sont rapportées à la base commune de 1 000 kg de betteraves propres traitées, et non à une tonne de betteraves brutes livrées ni à une tonne de jus.
- La masse de mélasse est une estimation de bilan matière fondée sur la composition retenue ; elle constitue un paramètre simplifié de gameplay, et non une valeur universelle pour toutes les sucreries.

**Décision validée — séchage et refroidissement**
- Le sucre humide sortant de centrifugation entre dans l'atelier de séchage et de refroidissement avant son transfert vers les silos à sucre vrac.
- L'humidité de référence à l'entrée de cet atelier est de 1,23 %.
- L'humidité résiduelle cible du sucre fini est fixée à 0,04 %.
- La température de référence du sucre en sortie de refroidissement est fixée à 30 °C.
- Pour le bilan simplifié, les 150,9 kg de saccharose sont conservés pendant le séchage et le refroidissement ; seule l'eau est retirée.
- Sur la base de 1 000 kg de betteraves propres traitées, l'entrée est d'environ 152,8 kg de sucre humide. La sortie est d'environ 150,96 kg de sucre fini à 0,04 % d'humidité, soit environ 1,82 kg d'eau retirée.
- Ces valeurs sont des paramètres de référence du modèle de jeu et ne représentent pas une garantie de performance applicable à toute installation industrielle.

**Décision validée — évaporation**
- Le sirop en sortie d'évaporation est fixé à 70 % de matière sèche totale.
- Le bilan de référence est établi sur 1 079,5 kg de jus épuré entrant, contenant 184,4 kg de matière sèche totale (17,08 %).
- En supposant l'absence de perte de matière sèche pendant l'évaporation, la sortie est d'environ 263,4 kg de sirop à 70 % de matière sèche.
- La quantité d'eau évaporée correspondante est d'environ 816,1 kg.
- Le coefficient de référence est donc d'environ 0,756 kg d'eau évaporée par kg de jus épuré traité.
- Ces valeurs sont rattachées à la quantité de jus épuré traitée ; elles ne doivent pas être présentées comme des valeurs unitaires directement rapportées à une tonne de betteraves, même si le lot de jus utilisé dans le bilan provient de notre base de calcul de 1 000 kg de betteraves propres.

**Décision validée — épuration du jus**
- Pour le bilan matière simplifié de la V1, l'épuration entraîne une perte de référence de 1 kg de saccharose par tonne de betteraves propres traitées.
- Cette perte est considérée comme entraînée avec les boues d'épuration.
- La production de boues humides est représentée par une valeur de référence arrondie d'environ 90 kg par tonne de betteraves propres.
- Ces valeurs sont des simplifications de gameplay fondées sur des ordres de grandeur documentés ; elles ne prétendent pas représenter une constante universelle des sucreries.

**Décision validée — teneur en sucre de la matière première et jus brut**
- Le modèle conserve une base de 1 000 kg de betteraves propres donnant 1 150 kg de jus brut de diffusion.
- Ce jus brut est simplifié à 15 % de saccharose en masse, soit 172,5 kg de saccharose.
- Cette teneur correspond à une matière première particulièrement riche en sucre, située dans le haut des ordres de grandeur observés. Elle est néanmoins conservée volontairement comme référence de base du jeu.
- Après la perte de référence de 1 kg à l'épuration, le jus épuré contient 171,5 kg de saccharose.

**Décision validée — organisation de la diffusion**
- L'atelier de diffusion comprend également le pressage des pulpes en fin de diffusion.
- Les pulpes qui sortent de l'atelier de diffusion pour être stockées sont donc des pulpes pressées, et non les pulpes fraîches directement à la sortie du diffuseur.
- L'eau extraite lors du pressage est récupérée et réutilisée dans le circuit de diffusion ; le bilan devra distinguer les flux internes recyclés des flux sortants de l'atelier.

**Décision validée — quantité et composition des pulpes pressées**
- Sur la base de 1 000 kg de betteraves propres traitées, la production de référence est fixée à 210 kg de pulpes pressées.
- La matière sèche est fixée à 27 %, soit 56,7 kg de matière sèche et 153,3 kg d'eau.
- Ces pulpes sont celles qui sortent du pressage intégré à l'atelier de diffusion et qui sont envoyées vers les silos dédiés.
- La valeur de 210 kg est un arrondi de gameplay cohérent avec les références industrielles consultées, notamment un bilan BioBIGG/Nordic Sugar indiquant environ 213 kg à 27 % de matière sèche par tonne de betteraves propres.
- La matière sèche représente l'ensemble des constituants secs des pulpes, et non uniquement les fibres ; elle n'est pas décomposée davantage dans le bilan simplifié de la V1.
- L'eau extraite au pressage reste un flux interne récupéré et recyclé dans le circuit de diffusion ; elle ne doit pas être comptabilisée comme une sortie supplémentaire de l'usine.

**Décision validée — déshydratation des pulpes et production de pellets**
- La filière de valorisation des pulpes commence avec les 210 kg de pulpes pressées produits par tonne de betteraves propres traitées, à 27 % de matière sèche.
- La matière sèche est conservée pendant la déshydratation ; l'opération consiste à retirer de l'eau.
- La teneur en matière sèche des pulpes déshydratées est fixée à 90 %, soit 10 % d'humidité résiduelle.
- Sur la base de 1 000 kg de betteraves propres, les 56,7 kg de matière sèche donnent environ 63,0 kg de produit déshydraté à 90 % de matière sèche, contenant 6,3 kg d'eau.
- La quantité d'eau retirée lors de la déshydratation est donc d'environ 147,0 kg par tonne de betteraves propres traitées.
- Le produit déshydraté est ensuite compacté sous forme de pellets. Pour le bilan simplifié de la V1, la granulation n'entraîne ni ajout ni perte de matière : la masse de pellets produite reste fixée à environ 63,0 kg.
- Aucun ajout de mélasse n'est modélisé dans la filière de base de la V1.
- Les pellets sont transférés vers leurs silos dédiés, distincts des silos à pulpes humides.
- Les valeurs de 90 % de matière sèche et de 63,0 kg de pellets sont des paramètres de gameplay cohérents avec les références industrielles consultées ; elles ne constituent pas une garantie de performance applicable à toute installation.
- Les références énergétiques consultées conduisent à un ordre de grandeur indicatif d'environ 0,35 à 0,44 GJ d'énergie thermique par tonne de betteraves propres traitées pour cette quantité de matière sèche et d'eau évaporée. Cette estimation sert de repère documentaire ; la consommation énergétique retenue pour le gameplay reste à définir après étude globale des utilités de l'usine.

**Références industrielles de travail — valeurs à confirmer**
- Un bilan matière publié par BioBIGG à partir de données Nordic Sugar indique environ 1 150 kg de jus de diffusion et 213 kg de pulpes pressées à 27 % de matière sèche par tonne de betteraves propres.
- Une thèse de doctorat de l'University College London (2025) indique une teneur usuelle du jus brut de 10 à 15 % de saccharose en masse et une pureté saccharosique de 85 à 90 % des matières solubles.
- **Décision validée pour le modèle de jeu :** le jus brut de diffusion est simplifié à 15 % de saccharose en masse. Cette valeur désigne bien la masse de saccharose rapportée à la masse totale du jus, et non le Brix ou la teneur totale en matières solubles.
- Sur une base de 1 150 kg de jus brut, cette convention représente 172,5 kg de saccharose.
- Le jeu vise une représentation industrielle crédible et cohérente, sans chercher une simulation physico-chimique hyper précise. Les valeurs de référence seront donc simplifiées lorsque nécessaire, tout en conservant des bilans matière cohérents et des ordres de grandeur réalistes.
- Les valeurs industrielles documentées restent des références de travail ; les paramètres du jeu pourront être arrondis ou simplifiés pour le gameplay, sans être présentés comme des mesures exactes d'une usine réelle.



**Principe validé — paramètres à définir**
- Chaque atelier possède une capacité nominale exprimée dans une unité adaptée à la matière ou à l'opération qu'il traite.
- Il n'est pas nécessaire d'imposer une unité de capacité unique à toute la chaîne.
- La tonne de betteraves constitue une unité pertinente pour l'approvisionnement, la réception, le stockage des betteraves et les premières opérations qui les traitent.
- Les ateliers suivants peuvent utiliser des unités différentes : masse de cossettes, volume de jus, quantité d'eau évaporée, masse de sirop ou de sucre, etc.
- Les flux entre ateliers doivent être reliés par des coefficients de conversion et des bilans matière cohérents.
- La production réelle dépend de la capacité disponible, des matières entrantes, des ressources, du personnel et de la disponibilité des ateliers en amont et en aval.
- Les ateliers n'ont pas nécessairement les mêmes cadences.
- Pour le bilan matière de la V1, le découpage des betteraves propres en cossettes est considéré sans perte de matière : la masse de cossettes produite est égale à la masse de betteraves propres entrante.
- Les différences de capacité doivent créer des arbitrages et des goulets d'étranglement compréhensibles.
- Les stocks intermédiaires absorbent temporairement les différences de cadence.
- Une saturation ou un arrêt peut réduire le débit de toute la chaîne.
- Les investissements doivent être évalués à l'échelle de la chaîne complète.

**Ouvert**
- Les capacités nominales globales des neuf ateliers sont désormais fixées par la décision d'architecture industrielle ci-dessous. Les réglages détaillés, les performances en régime dégradé et les éventuelles extensions restent à définir.
- Bilans matière et coefficients de conversion entre chaque étape : notamment betteraves vers cossettes, cossettes vers jus et pulpes humides, jus épuré, sirop, sucre cristallisé et produits finis.
- Quantités de coproduits, teneurs en matière sèche et en sucre, humidité, taux d'extraction et pertes à chaque étape.
- Volumes et règles de gestion des stocks intermédiaires.
- Consommations de vapeur, d'électricité, d'eau et de consommables.
- Valeurs industrielles de référence et adaptations nécessaires au gameplay.

Les valeurs chiffrées déjà validées sont celles explicitement indiquées dans les décisions ci-dessus. Les autres capacités, rendements, coefficients de conversion et consommations restent à définir.

---


**Décision validée — architecture industrielle globale initiale des neuf ateliers (19/11/2026)**

L'architecture de référence de la sucrerie initiale est validée dans sa globalité pour une capacité nominale de **7 500 tonnes de betteraves propres par jour**, soit 312,5 t/h en fonctionnement continu. Avec le taux de tare de référence de 12 % appliqué à la masse de betteraves propres, le débit d'entrée correspondant est de 350 t/h de betteraves brutes.

Cette architecture constitue une **simplification de conception destinée au gameplay**. Elle vise une cohérence industrielle et économique entre les ateliers, sans reproduire à l'identique une usine existante ni inventorier ses équipements. Les nombres et capacités ci-dessous sont des paramètres de dimensionnement du jeu ; ils ne sont pas des données constructeur et ne doivent pas être présentés comme l'inventaire réel de la sucrerie d'Attin. Les références d'Attin, Boiry-Sainte-Rictrude et Connantre ont servi à éclairer l'organisation des procédés et les ordres de grandeur, mais les capacités unitaires retenues sont des choix de conception adaptés au projet.

**Atelier 1 — Réception des betteraves**
- Deux postes de déchargement indépendants de **200 t/h brut chacun**, soit 400 t/h au total.
- Un convoyeur principal d'alimentation de **400 t/h brut**.
- Le débit brut nominal de référence est de 350 t/h ; la marge installée est d'environ 14 %.
- La configuration et les capacités des postes et du convoyeur reprennent les décisions précédemment validées.

**Atelier 2 — Lavage et déterrage**
- Deux laveurs indépendants fonctionnant en parallèle, de **200 t/h brut chacun**, soit 400 t/h au total.
- Le débit brut nominal de référence est de 350 t/h ; la marge installée est d'environ 14 %.
- Le jeu ne détaille pas individuellement les équipements internes des lignes de lavage.

**Atelier 3 — Découpage**
- Deux coupe-racines fonctionnant en parallèle, de **175 t/h de betteraves propres chacun**, soit 350 t/h au total.
- Pour un besoin nominal de 312,5 t/h, la marge installée est d'environ 12 %.
- Le découpage est considéré sans perte de masse dans le bilan matière simplifié.

**Atelier 4 — Diffusion et pressage des pulpes**
- Un malaxeur en amont et **un diffuseur à contre-courant**, dimensionné pour 350 t/h de betteraves propres.
- Deux presses à pulpes indépendantes de **40 t/h de pulpes pressées chacune**, soit 80 t/h au total.
- La production nominale de pulpes pressées est d'environ 65,6 t/h sur la base de 210 kg par tonne de betteraves propres ; la capacité installée des presses offre environ 22 % de marge.
- Le pressage est intégré à l'atelier de diffusion. L'eau extraite reste un flux interne récupéré et recyclé dans le circuit de diffusion.

**Atelier 5 — Épuration du jus**
- Deux lignes de traitement parallèles de **200 t/h de jus chacune**, soit 400 t/h au total.
- Le débit de jus épuré à traiter est estimé à environ 337 t/h au régime nominal ; la marge installée est d'environ 19 %.
- Chaque ligne représente de manière simplifiée les opérations de chaulage, carbonatation et filtration. Le procédé conserve deux carbonatations successives dans sa représentation fonctionnelle ; le jeu ne cherche pas à dénombrer chaque cuve, filtre ou équipement auxiliaire.

**Atelier 6 — Évaporation**
- Un seul train d'évaporation multi-effets, comprenant un pré-évaporateur et quatre effets tubulaires.
- Capacité nominale du train : **280 t/h d'eau évaporée**.
- Le besoin nominal issu du bilan matière est d'environ 255 t/h d'eau évaporée ; la marge installée est d'environ 10 %.
- Les effets sont des étapes successives d'un même train de procédé, et non cinq ateliers ou bâtiments indépendants.

**Atelier 7 — Cristallisation**
- **Trois chaudières à cuire sous vide** dans un même atelier.
- Les appareils fonctionnent par cycles décalés et représentent de manière agrégée les opérations de cuisson, d'ensemencement, de croissance cristalline et les recyclages de sirops.
- Le modèle ne simule pas individuellement chaque jet ou chaque cycle de cristallisation. La récupération globale de saccharose déjà validée à 88 % reste applicable à l'ensemble du système de cristallisation et de séparation.
- Aucune capacité horaire unitaire indépendante n'est fixée pour les chaudières à ce stade ; le débit de l'atelier est géré par le cycle global de production.

**Atelier 8 — Centrifugation**
- **Quatre centrifugeuses** de capacité nominale simplifiée de **16 t/h de sucre humide chacune**, soit 64 t/h au total.
- Le débit nominal estimé en sortie de cristallisation est d'environ 47,8 t/h de sucre humide ; la marge installée est d'environ 34 %.
- Le lavage des cristaux est intégré à l'atelier. Les sirops récupérés sont recyclés vers la cristallisation.
- Aucune perte supplémentaire arbitraire de saccharose n'est ajoutée à cette étape : le rendement global de récupération de 88 % couvre déjà le système de cristallisation et de séparation.

**Atelier 9 — Séchage et refroidissement**
- Deux lignes intégrées sécheur-refroidisseur de **30 t/h de sucre humide chacune**, soit 60 t/h au total.
- Le débit nominal estimé en entrée est d'environ 47,8 t/h ; la marge installée est d'environ 26 %.
- Les paramètres matière déjà validés restent inchangés : humidité de 1,23 % en entrée, humidité finale de 0,04 % et température de sortie de 30 °C.

**Principes d'exploitation et de gameplay associés**
- Les équipements en parallèle sont considérés comme indépendants pour la disponibilité ; l'arrêt d'un équipement réduit la capacité disponible sans nécessairement arrêter tout l'atelier.
- Les ateliers à ligne unique, notamment le diffuseur et le train d'évaporation, constituent des points de vulnérabilité : leur indisponibilité peut interrompre ou limiter fortement la production en aval.
- La capacité nominale installée n'est pas assimilée à la production réelle garantie. Les pannes, maintenances, contraintes de personnel, ressources, approvisionnements, stocks intermédiaires et goulets d'étranglement déterminent le débit effectivement obtenu.
- Il n'est pas recherché une redondance totale de tous les ateliers. Les marges et redondances sont des arbitrages de gameplay et d'investissement.
- Les capacités des ateliers sont exprimées dans l'unité adaptée au flux traité ; elles ne doivent pas être comparées directement sans tenir compte des coefficients de conversion du bilan matière.

**Équipements auxiliaires hors des neuf ateliers**
- Les chaudières de la chaufferie, le turboalternateur, les installations de traitement des eaux, le laboratoire, la maintenance centralisée et les stockages restent des infrastructures annexes distinctes des neuf ateliers de transformation.
- La déshydratation et la granulation des pulpes restent une filière d'extension ultérieure et ne sont pas intégrées à l'architecture initiale des neuf ateliers.

## 6. Coproduits et extensions industrielles

### 6.1 Pulpes humides et pellets

**Validé — principe de filière**

- La diffusion produit des pulpes humides.
- Les pulpes humides sont stockées dans des silos dédiés avant leur traitement ou leur évacuation.
- Une durée maximale de conservation est appliquée afin d'empêcher un stockage indéfini.
- Les pulpes sont conservées par ensilage dans des silos fermés et étanches.
- Avant le déblocage de la déshydratation, le joueur doit supporter un coût pour faire évacuer les pulpes.
- Au cours de la progression, le joueur pourra investir dans un atelier de déshydratation, également appelé bâtiment de déshydratation.
- Cet atelier transforme les pulpes humides en pellets.
- Les pellets sont un véritable produit commercialisable, générateur de revenus.
- Les pellets finis disposent de silos de stockage distincts des silos à pulpes humides.
- La capacité de stockage des pulpes doit être cohérente avec le débit de production et la capacité de déshydratation.

**Décision validée — dimensionnement et organisation des silos à pulpes humides**
- La capacité nominale totale des silos à pulpes humides est dimensionnée sur 33 jours de production de pulpes pressées.
- Cette capacité comprend 30 jours de production correspondant à la phase de fermentation nécessaire avant utilisation, auxquels s'ajoutent 3 jours de réserve opérationnelle pour absorber les décalages entre production et déshydratation.
- Le coefficient de production de pulpes pressées étant fixé à 0,21 tonne par tonne de betteraves propres traitées, la capacité nominale est calculée selon la formule : capacité (t de pulpes) = débit journalier de betteraves propres (t/j) × 0,21 × 33.
- La capacité exacte en tonnes sera déterminée lorsque le débit nominal de betteraves de l'usine de départ sera validé.
- Le stockage est organisé en plusieurs cellules indépendantes afin de permettre le remplissage, la fermeture, la fermentation et le soutirage de lots distincts.
- Les lots sont gérés selon le principe FIFO (premier entré, premier sorti), en tenant compte de leur date de mise en silo et de leur durée de conservation.
- La capacité de 33 jours constitue une règle de dimensionnement du gameplay V1 ; elle ne doit pas être interprétée comme une norme universelle de conception industrielle.

**Décision validée — conservation des pulpes humides par ensilage**
- Les pulpes pressées sont stockées dans des silos fermés et étanches, selon un principe d'ensilage.
- Une phase de fermentation de référence de 30 jours est nécessaire avant que les pulpes puissent être utilisées pour la déshydratation.
- La durée maximale de conservation est fixée à 180 jours à compter de la mise en silo. Cette durée inclut donc la phase initiale de fermentation.
- En fonctionnement normal, lorsque l'ensilage est correctement réalisé et que le silo reste étanche, aucune perte de matière sèche n'est modélisée dans le bilan matière simplifié de la V1.
- Au-delà de 180 jours, les pulpes subissent une dégradation progressive de leur qualité et de leur utilisabilité. Elles finissent par devoir être évacuées ; le seuil et les modalités précises de cette dégradation restent à définir.
- La durée de 180 jours est un paramètre de gameplay retenu pour la V1, et non une limite universelle de conservation applicable à toutes les installations industrielles.
- Le joueur doit donc organiser les capacités de stockage et le débit de déshydratation afin d'éviter le dépassement de la durée de conservation.

**Principe validé — paramètres à définir**
- Les silos à pulpes humides sont des bâtiments indépendants et constructibles séparément.
- Plusieurs capacités de stockage pourront être proposées.
- En cas de dépassement de la durée maximale de conservation, la qualité et l'utilisabilité des pulpes se dégradent progressivement ; les modalités chiffrées de cette dégradation restent à définir.
- La saturation des silos doit contraindre la production ou imposer une solution d'évacuation.
- Le principe de déshydratation à 90 % de matière sèche, la masse de référence de 63,0 kg de pellets et le retrait d'environ 147,0 kg d'eau par tonne de betteraves propres sont validés. Les capacités de l'atelier, sa consommation énergétique de gameplay et les coûts de traitement restent à définir.

### 6.2 Sucre en morceaux

**Validé — principe de filière**
- Le sucre en morceaux n'est pas disponible au démarrage.
- Le joueur pourra investir ultérieurement dans un atelier dédié à la fabrication de sucre en morceaux.
- Le sucre cristallisé de base reste vendable directement en vrac.
- Le sucre en morceaux dispose d'un stockage dédié, distinct des silos à sucre vrac.

**Ouvert**
- Procédé simplifié de fabrication.
- Capacité, coût, besoins en personnel et ressources.
- Conditions de déblocage et intérêt commercial.
- Modalités de stockage détaillées.

### 6.3 Autres coproduits

**Ouvert**
- La mélasse et les écumes sont identifiées comme coproduits possibles du procédé.
- Leur stockage, leur évacuation ou leur valorisation économique ne sont pas encore décidés.
- Ne pas leur attribuer de filière ou de revenu avant décision explicite.

---

## 7. Approvisionnement et réception des betteraves

### 7.1 Fournisseurs et contrats

**Validé**
- Au démarrage, les betteraves sont achetées auprès d'agriculteurs externes.
- Le joueur peut conclure des contrats d'approvisionnement sur plusieurs campagnes.
- Les livraisons contractuelles sont planifiées et automatiques.
- Le joueur peut également commander ponctuellement des camions supplémentaires en fonction de ses besoins.
- Les achats ponctuels peuvent être plus coûteux que les volumes contractuels : cette différence est un principe retenu, mais son niveau reste à définir.

**Progression ultérieure validée**
- Le joueur pourra acquérir des terres et produire une partie de ses propres betteraves.
- Il devra alors arbitrer entre production interne et achats externes.

### 7.2 Camions et réception

**Décision validée — architecture simplifiée de réception**
- La réception des betteraves repose sur **deux postes de déchargement**.
- Chaque poste possède une capacité nominale de **200 tonnes de betteraves brutes par heure**, soit une capacité cumulée de 400 t/h.
- Un **convoyeur principal commun**, d'une capacité nominale de 400 t/h, assure le transfert des betteraves depuis la réception vers le stockage extérieur ou l'étape suivante selon l'organisation du site.
- Cette capacité offre une marge de 50 t/h par rapport au débit brut nominal de référence de 350 t/h.
- Les deux postes sont représentés comme des installations fonctionnelles simplifiées. Le jeu ne simule pas individuellement les manœuvres des camions, les chauffeurs, les temps de pesée ni chaque équipement de convoyage.
- Si un poste est indisponible, le poste restant peut continuer à réceptionner jusqu'à 200 t/h, sans garantir le maintien de la pleine cadence de l'usine.

**Décision validée — charge utile standard des camions**
- Tous les camions de betteraves sont modélisés avec une charge utile standard de **27 tonnes de betteraves brutes par livraison**, terre comprise.
- Sur la base du débit nominal de 350 tonnes brutes par heure, cela représente environ 13 livraisons chargées par heure, soit un intervalle moyen d'environ 4 minutes et 37 secondes entre deux arrivées.
- À pleine cadence continue, le besoin théorique correspond à environ 311 livraisons chargées par jour ; la valeur de 312 livraisons par jour constitue un arrondi de planification.
- Ce nombre représente les livraisons nécessaires, et non le nombre de camions distincts à posséder ou à mobiliser. La taille de la flotte dépendra notamment de la durée des rotations et de l'organisation logistique, qui restent à définir.

**Décision validée — taux de terre de référence**
- Le taux de terre de référence des betteraves livrées est fixé à **12 % du poids des betteraves propres après lavage**.
- Ce taux est une convention de calcul du jeu et non une moyenne industrielle universelle.
- Le taux réel varie d'un camion à l'autre. Pour la simulation V1, cette variabilité est représentée dans une plage de 7 à 20 %, sans simulation explicite de la météo ou des conditions de récolte.
- Le taux de terre est calculé par rapport à la masse de betteraves propres : 1 000 kg de betteraves propres correspondent donc à 1 120 kg de betteraves brutes livrées au taux de référence de 12 %.
- Pour la capacité nominale de 7 500 tonnes de betteraves propres par jour, le débit brut de référence est de 8 400 tonnes par jour, soit 350 tonnes par heure en fonctionnement nominal continu.
- La réserve tampon de 8 heures représente donc **2 800 tonnes de betteraves brutes**, terre comprise, au taux de référence de 12 %.

**Validé**
- Tous les camions sont considérés comme ayant une capacité de chargement identique.
- Le jeu n'a pas besoin de simuler le pesage individuel des camions.
- Le pont-bascule et la pesée à réception ne sont donc pas nécessaires au gameplay retenu.
- Les camions déchargent les betteraves dans les installations de réception.
- La proportion de terre présente dans les betteraves varie d'un camion à l'autre.
- Pour la simulation V1, la terre est la seule impureté prise en compte : les pierres, feuilles, herbes et autres matières étrangères ne sont pas modélisées séparément.
- Cette variabilité n'est pas liée à une simulation explicite de la météo ou des conditions de récolte.
- Une aire extérieure permet de stocker les betteraves brutes livrées, avec leur terre, avant leur alimentation vers le lavage. Le stockage de réception est donc exprimé en betteraves brutes et non en betteraves propres.
- Le stockage des betteraves chez les agriculteurs, constitué avant et pendant la campagne, est distinct du stockage tampon situé dans l'enceinte de la sucrerie.
- **Principe validé — capacité tampon initiale de l'usine :** la capacité de référence est équivalente à 8 heures de fonctionnement nominal. Elle doit être calculée en tonnes de betteraves brutes, terre comprise. Sa valeur exacte en tonnes reste à déterminer après fixation du taux moyen de terre des livraisons.

### 7.3 Stockage des betteraves et limites logistiques

**Décision validée — capacité initiale du stockage extérieur**
- Le stockage extérieur de la sucrerie est dimensionné initialement pour recevoir l'équivalent de **24 heures de production nominale**.
- Sur la base de 350 tonnes de betteraves brutes par heure, au taux de terre de référence de 12 %, cette capacité représente **8 400 tonnes de betteraves brutes**, terre comprise.
- Ce stockage extérieur est distinct du stock tampon de réception de 8 heures situé dans l'enceinte de l'usine. Les deux capacités ne doivent pas être confondues.
- La capacité pourra être augmentée ultérieurement par investissement.

**Principe validé — paramètres à définir**
- L'aire de stockage possède une capacité maximale.
- Sa capacité peut être augmentée par investissement.
- Le joueur doit équilibrer le rythme des livraisons, la capacité de stockage et le débit de transformation.
- La saturation de l'aire doit avoir une conséquence sur les livraisons et la production.

**Ouvert**
- Gestion précise des camions lorsque l'aire est pleine : report, refus, attente ou autre mécanisme.
- Éventuelles pénalités contractuelles en cas de livraison impossible.
- Capacité unitaire d'un camion et conversion en tonnes brutes de la capacité tampon de 8 heures, après fixation du taux moyen de terre des livraisons.
- Règles de conservation des betteraves et éventuelle dégradation de leur qualité.

---

## 8. Infrastructures annexes et utilités

Les infrastructures annexes ne sont pas des ateliers de transformation directe des betteraves. Elles fournissent les ressources ou services nécessaires au fonctionnement de l'usine. Elles possèdent leurs propres capacités et peuvent devenir des goulets d'étranglement.

### 8.1 Chaufferie et vapeur

**Décision validée — installation initiale et cogénération**
- La chaufferie initiale fonctionne au gaz.
- Elle comprend une chaudière d'une capacité nominale de **70 tonnes de vapeur par heure**.
- Le besoin de référence de l'usine à pleine capacité est fixé à **62,5 t/h**, soit une marge de capacité d'environ 12 %.
- La vapeur produite alimente les procédés industriels et une turbine de cogénération.
- Le système distingue deux niveaux fonctionnels : vapeur haute pression destinée à la turbine et vapeur de procédé destinée aux ateliers. Les pressions et températures exactes ne sont pas figées à ce stade.
- La turbine récupère la vapeur pour produire de l'électricité, puis la vapeur disponible en sortie contribue aux besoins thermiques de l'usine.
- Pour le modèle de gameplay, la répartition indicative de la consommation de vapeur est : évaporation 70 %, cristallisation 20 %, diffusion et chauffage des jus 2 %, épuration 4 %, séchage et auxiliaires thermiques 2 %, réseau et autres besoins 2 %. Cette répartition est une convention de simulation et non une mesure propre à une usine réelle.
- La capacité de la chaudière initiale peut être augmentée jusqu'à une limite. Au-delà, le joueur doit investir dans une seconde chaudière.
- Une évolution ultérieure vers une chaufferie biomasse est prévue.

**Filière biomasse — validée dans son principe**
- Achat de combustible biomasse.
- Stockage du combustible sur le site.
- Approvisionnement de la chaudière.
- Investissement initial plus important que la solution de départ.
- Coût de combustible et coût d'exploitation potentiellement plus avantageux.

**Ouvert**
- Type précis de combustible biomasse.
- Capacités, rendements, coûts, besoins de stockage et modalités de cohabitation entre chaudières.
- Possibilité et intérêt de conserver des chaudières gaz en complément de la biomasse.
- Pressions, températures et rendements détaillés de la chaîne vapeur-turbine, qui ne sont pas nécessaires au niveau de simulation actuellement retenu.

### 8.2 Production et distribution électrique

**Décision validée — cogénération et raccordement au réseau**
- La production électrique initiale sur site est assurée par une turbine alimentée par la vapeur de la chaudière, couplée à un alternateur.
- La puissance nominale de référence de l'alternateur est fixée à **10 MW**.
- Pour le modèle de jeu, la production électrique estimée à pleine capacité est d'environ **8,75 MW**, pour une consommation moyenne de référence de l'usine d'environ **7,81 MW**. Ces valeurs constituent des paramètres de gameplay et une estimation de dimensionnement, pas une garantie de performance industrielle.
- L'installation comprend un poste électrique central et un réseau de distribution alimentant les ateliers et les auxiliaires.
- Le site est raccordé au réseau public afin de pouvoir acheter de l'électricité lorsque la production interne est insuffisante, notamment au démarrage ou en fonctionnement dégradé. La possibilité de revendre un éventuel surplus pourra être étudiée dans le modèle économique.

**Décision remplacée**
- L'ancienne proposition d'une première production électrique indépendante au gaz est remplacée par la cogénération vapeur-électricité décrite ci-dessus. Le gaz reste le combustible de la chaudière initiale ; il n'y a pas de centrale électrique au gaz distincte dans l'architecture de départ.

**Ouvert**
- Coûts d'achat et tarif éventuel de revente de l'électricité.
- Modalités précises de fonctionnement avec le réseau public en cas de panne ou d'insuffisance de la cogénération.
- Statut et conditions de déblocage d'autres solutions énergétiques avancées, notamment nucléaire ou hydroélectrique, qui ne font pas partie de l'architecture initiale.

### 8.3 Approvisionnement, circuits et recyclage de l'eau

**Décision validée — alimentation en eau**
- L'usine est alimentée par le réseau d'eau de ville.
- La consommation d'eau neuve donne lieu à une facture.
- Aucun forage ou captage autonome n'est prévu dans le principe actuel.
- Le modèle distingue l'eau neuve prélevée, l'eau recyclée dans les circuits et l'eau apportée naturellement par les betteraves. Ces flux ne doivent pas être confondus dans le bilan hydraulique.

**Décision validée — paramètres de référence du gameplay**
- L'appoint d'eau neuve est fixé à **0,20 m³ par tonne de betteraves propres traitées**, soit **1 500 m³/jour** ou **62,5 m³/h** à la capacité nominale de 7 500 t/j.
- Le rejet d'eaux usées de référence est fixé à **0,60 m³ par tonne de betteraves propres traitées**, soit **4 500 m³/jour** ou **187,5 m³/h** à la capacité nominale.
- Ces valeurs sont des paramètres simplifiés de gameplay. Le rejet peut être supérieur à l'appoint d'eau neuve car les betteraves apportent elles-mêmes de l'eau au procédé et les circuits comportent des recyclages internes.

**Organisation des circuits — validée**
- Un circuit de lavage des betteraves comprend la circulation, la clarification mécanique et le recyclage de l'eau, avec appoint et purge.
- Un circuit de procédé récupère notamment les condensats et l'eau issue du pressage des pulpes pour les réutiliser lorsque cela est pertinent dans le procédé.
- Un circuit de refroidissement fonctionne en recirculation, avec des pertes et appoints simplifiés.
- Les circuits et leurs équipements sont représentés globalement ; le jeu ne simule pas chaque pompe, vanne ou canalisation.

**Ouvert**
- Tarifs, règles de facturation et éventuelles limites de débit du réseau public.
- Répartition détaillée des consommations et des recyclages entre circuits, si elle devient utile au gameplay.

### 8.4 Station d'épuration (STEP)

**Décision validée**
- Une station d'épuration traite les eaux usées issues de l'activité de l'usine.
- La capacité nominale initiale de la STEP est fixée à **225 m³/h**, soit **5 400 m³/jour**. Cette capacité offre une marge d'environ 20 % par rapport au rejet de référence de 187,5 m³/h à pleine production.
- La capacité de traitement est limitée et peut être augmentée par investissement.
- Une capacité de traitement insuffisante, une saturation ou une panne de la STEP doit constituer une contrainte pour l'exploitation.

**Ouvert**
- Coûts, consommations, niveau de détail du traitement et modalités précises des conséquences d'une saturation.
- Éventuelle réutilisation de l'eau traitée.

### 8.5 Laboratoire

**Validé**
- Le laboratoire assure le contrôle de la qualité des betteraves, des produits intermédiaires et du sucre fini.
- Son fonctionnement doit rester simple et évolutif.
- Il peut influencer la qualité détectée et le suivi de la production.
- La qualité commerciale du sucre peut avoir un effet sur les contrats et les prix de vente.

**Ouvert**
- Capacité d'analyse, fréquence des contrôles, améliorations et conséquences exactes d'un contrôle insuffisant.
- Niveau de détail des analyses et indicateurs présentés au joueur.

### 8.6 Maintenance centralisée

**Décision validée — organisation générale**
- La maintenance est assurée par une équipe centralisée de techniciens, dans un atelier de maintenance commun à l'usine.
- L'installation regroupe les moyens d'intervention mécanique, électrique et automatisme, ainsi qu'un stock de pièces détachées.
- Un effectif plus important améliore la capacité d'intervention et peut réduire les délais de réparation.
- Le système V1 ne repose pas sur des compétences détaillées ni sur une affectation individuelle des techniciens à chaque atelier.
- La maintenance préventive et la vétusté influencent le risque de panne.
- Une part limitée d'aléatoire demeure : une panne reste possible sur un équipement récent et bien entretenu.
- Trois catégories d'intervention sont représentées : maintenance préventive, maintenance corrective après panne et maintenance améliorative visant à moderniser les équipements ou leur fiabilité.

**Ouvert**
- Coûts, effectifs, calendrier de maintenance préventive, stock de pièces et niveaux d'amélioration.
- Présentation détaillée et organisation fonctionnelle du bâtiment de maintenance.


### 8.7 Air comprimé

**Décision validée — organisation générale**
- L'usine dispose d'une station centrale de production d'air comprimé alimentant les équipements pneumatiques et les automatismes.
- La station comprend **deux compresseurs**, chacun dimensionné pour pouvoir couvrir à lui seul le besoin nominal de l'usine (configuration 2 × 100 %).
- Une réserve d'air centralisée contribue à absorber les variations de demande et à maintenir temporairement l'alimentation lors d'un incident.
- La distribution est assurée par un réseau général.
- Les débits exacts, la pression de service et la capacité du réservoir ne sont pas figés : ils ne sont pas nécessaires au niveau de simulation actuellement retenu.

**Ouvert**
- Coût de construction et d'exploitation, consommation électrique et modalités de maintenance.
- Effets précis d'une perte partielle ou totale de l'air comprimé sur les ateliers.

### 8.8 Pompage et réseaux de distribution

**Décision validée — représentation simplifiée**
- Les pompes nécessaires aux transferts de jus, d'eau, de condensats, de boues et aux circuits de refroidissement sont intégrées aux capacités fonctionnelles des ateliers ou des circuits concernés.
- Le jeu ne simule pas chaque pompe individuellement. Les stations de pompage ne sont représentées comme équipements autonomes que lorsqu'elles constituent un enjeu de gestion identifiable.
- Les réseaux industriels sont regroupés en quatre familles : vapeur, électricité, eau industrielle et air comprimé.
- Chaque réseau possède une capacité disponible, un état général influençant sa fiabilité et un coût d'entretien.
- Une capacité de réseau insuffisante peut limiter le débit ou la disponibilité des installations raccordées. L'usure, les pertes ou les pannes peuvent dégrader son fonctionnement.
- Les réseaux sont représentés globalement à l'échelle du site ; le tracé détaillé des tuyauteries, câbles et canalisations n'est pas simulé.

**Ouvert**
- Valeurs initiales de capacité, coûts d'entretien, niveaux d'amélioration et conséquences chiffrées d'une dégradation ou d'une saturation.

---

## 9. Stockages et expédition

### 9.1 Stockages retenus

**Validé**

Les stockages suivants sont distincts :

1. **Aire extérieure à betteraves** : réserve de matière première avant transformation.
2. **Silos à pulpes humides** : stockage des pulpes issues de la diffusion avant déshydratation ou évacuation.
3. **Silos à sucre vrac** : stockage du sucre cristallisé après séchage et refroidissement. Le sucre vrac peut être vendu directement.
4. **Cuves à mélasse** : stockage séparé de la mélasse issue de la séparation finale. La mélasse est un coproduit commercialisable dès la V1 et vendue en vrac.
5. **Stockage du sucre en morceaux** : installation dédiée, disponible après investissement dans l'atelier de fabrication correspondant.
6. **Silos à pellets** : stockage du produit fini issu de la déshydratation, disponible après déblocage de cette filière.

### 9.2 Règles de stockage

**Principe validé — paramètres à définir**
- Chaque stockage possède une capacité maximale.
- Des capacités supplémentaires peuvent être construites ou ajoutées par investissement.
- La saturation d'un stockage peut bloquer ou ralentir l'installation située en amont.
- Les pulpes humides sont ensilées en silos fermés et étanches ; la fermentation dure 30 jours et la durée maximale de conservation est fixée à 180 jours à compter de la mise en silo. La capacité nominale totale est dimensionnée sur 33 jours de production de pulpes pressées, répartis entre 30 jours de fermentation et 3 jours de réserve opérationnelle. Avec la capacité initiale de 7 500 tonnes de betteraves propres par jour et une production de 0,21 tonne de pulpes pressées par tonne de betteraves propres, cette règle conduit à une capacité nominale totale de **51 975 tonnes de pulpes pressées** (7 500 × 0,21 × 33).
- Les produits finis peuvent être conservés avant leur vente ou leur expédition.

### 9.3 Capacités initiales de stockage des produits

**Décision validée — sucre cristallisé en vrac**
- La production nominale de référence est d'environ **1 132 tonnes de sucre fini par jour**.
- Le stockage initial est dimensionné pour environ cinq jours de production, soit une capacité totale arrondie de **5 700 tonnes**.
- Le site comprend initialement **trois silos indépendants d'environ 1 900 tonnes chacun**.
- Des capacités supplémentaires pourront être construites par investissement.

**Décision validée — mélasse**
- La production de référence est d'environ **327 tonnes de mélasse par jour**.
- Le stockage initial est dimensionné pour environ sept jours de production, soit une capacité totale de **2 300 tonnes**.
- Le site comprend initialement **deux cuves indépendantes d'environ 1 150 tonnes chacune**.
- La mélasse est conservée séparément du sucre et chargée en vrac pour sa commercialisation.
- Des capacités supplémentaires pourront être construites par investissement.

Ces capacités sont des paramètres de conception du jeu calculés à partir du débit nominal de l'usine. Elles ne constituent pas des prescriptions universelles pour une sucrerie réelle.

### 9.4 Chargement et expédition

**Décision validée — sucre en vrac**
- Le transport routier constitue le mode d'expédition initial.
- Le chargement s'effectue directement depuis les silos à sucre.
- La station initiale comprend **deux postes de chargement**, chacun doté d'une capacité indicative de **40 tonnes par heure**.
- La charge utile conventionnelle d'un camion est fixée à **25 tonnes** pour le modèle de jeu.
- À pleine production, l'expédition du sucre représente environ **45 camions par jour**.
- Le transport ferroviaire pourra être étudié comme une évolution ultérieure ; il ne fait pas partie des moyens initiaux.

**Décision validée — mélasse**
- La mélasse est expédiée en vrac par camions-citernes.
- La station initiale comprend **un poste de chargement** d'une capacité indicative de **40 tonnes par heure**.
- La charge utile conventionnelle d'un camion-citerne est fixée à **25 tonnes** pour le modèle de jeu.
- À pleine production, l'expédition de la mélasse représente environ **13 camions par jour**.

**Principe validé — pulpes humides**
- Les pulpes pressées sont évacuées en vrac par transport routier vers des clients agricoles ou industriels tant que la filière de déshydratation n'est pas débloquée.
- La déshydratation et la production de pellets restent une évolution ultérieure.

**Principes de gameplay**
- Les postes de chargement et les capacités de stockage constituent des contraintes logistiques.
- Les retards ou insuffisances d'expédition peuvent saturer les stockages et réduire ou interrompre la production en amont.
- Les contrats, les calendriers de livraison, les tarifs de transport et les règles de gestion des retards restent à définir.

**Ouvert**
- Durée de conservation du sucre et de la mélasse, si une mécanique de péremption ou de dégradation est jugée utile.
- Coûts de construction, d'exploitation et d'entretien des silos, cuves et postes de chargement.
- Règles détaillées de planification des camions, files d'attente, horaires et gestion des retards.
- Capacité et organisation des installations de chargement des pulpes humides.

---


### 9.5 Organisation visuelle des zones de réception et d'expédition

**Décision validée — réception des betteraves**
- Les deux postes de déchargement des betteraves sont accessibles depuis une même aire de manœuvre commune.
- La zone de réception est représentée simplement : accès des camions, aire de manœuvre commune, deux postes de déchargement et sortie.
- Aucun système détaillé de file d'attente, de stationnement, de manœuvre individuelle ou de temps de déchargement n'est simulé.

**Décision validée — zones d'expédition**
- Chaque produit dispose de sa propre zone d'expédition, distincte des autres :
  - sucre cristallisé en vrac ;
  - mélasse ;
  - pulpes humides.
- Ces zones sont des espaces visuels dédiés au chargement du produit correspondant.

**Règle générale — animation d'ambiance uniquement**
- La circulation des camions sur le site constitue une animation visuelle destinée à rendre l'usine plus vivante.
- Elle ne représente pas les quantités réellement réceptionnées ou expédiées et ne sert pas au calcul des flux de matières.
- Aucune simulation détaillée des files d'attente, des manœuvres, du stationnement ou des temps de chargement/déchargement n'est nécessaire.
- Les quantités réellement achetées, réceptionnées, stockées, traitées, vendues et expédiées restent exclusivement gérées par les systèmes économiques et de production, conformément à la règle définie en version 1.8.

## 10. Économie et commercialisation

### 10.1 Produits commercialisés

**Validé**
- Le sucre cristallisé en vrac est le produit commercial principal dès le démarrage.
- Il peut être vendu directement depuis les silos à sucre vrac.
- La mélasse issue de la centrifugation est un coproduit commercialisable dès la V1. Elle est stockée séparément dans des cuves et vendue en vrac à des clients extérieurs.
- Le sucre en morceaux devient un produit commercial après investissement dans son atelier dédié.
- Les pellets issus des pulpes sont un véritable produit commercial, avec des recettes de vente.

**Ouvert**
- Valorisation éventuelle des écumes.
- Prix, marges, demande et volumes de vente des différents produits, notamment de la mélasse.

### 10.2 Contrats et marché des matières premières

**Décision validée — principe commercial général**
- Le système commercial de la V1 reste volontairement simple et lisible. Il ne comprend ni négociations complexes, ni simulation détaillée de la concurrence entre sucreries, ni véritable simulation financière d'une bourse.
- Le joueur gère des contrats d'approvisionnement en betteraves auprès des agriculteurs et des contrats de vente avec des clients pour le sucre et la mélasse.
- En complément des contrats, un marché simplifié permet d'acheter ou de vendre les matières premières au moyen de cours évolutifs.
- Une interface commerciale centralisée présente les fournisseurs, les clients, les contrats en cours, les cours du marché, les ordres et l'historique des transactions.

**Décision validée — approvisionnement en betteraves**
- Les approvisionnements contractuels sont conclus pour une ou plusieurs campagnes, avec un volume défini et un prix d'achat fixé à la signature.
- Les livraisons contractuelles sont planifiées et réalisées automatiquement pendant la campagne, selon un calendrier à définir.
- Le joueur peut compléter ses approvisionnements par des achats ponctuels sur le marché des betteraves.
- Les quantités livrées restent exprimées en betteraves brutes, terre comprise, conformément aux règles de réception déjà validées.
- Les achats sur le marché sont soumis aux capacités disponibles de réception et de stockage des betteraves.

**Décision validée — contrats de vente de sucre et de mélasse**
- Le joueur peut conclure des contrats de vente avec des clients pour le sucre cristallisé en vrac et pour la mélasse.
- Chaque contrat définit au minimum un volume, un prix de vente convenu et des modalités ou échéances de livraison.
- Le volume total engagé par contrat doit être inférieur à la production prévisionnelle de la campagne pour le produit concerné. Le joueur ne doit donc pas considérer que toute la production est automatiquement vendue par les contrats principaux.
- Cette règle laisse volontairement une partie de la production à commercialiser sur le marché. Le taux de couverture contractuelle et la part de production à laisser hors contrat restent à définir.
- Les contrats sécurisent le prix et l'écoulement du volume engagé, sous réserve du respect des engagements de livraison. Les modalités de pénalité en cas de défaut restent à définir.

**Décision validée — cours du marché**
- Le marché comporte trois cours distincts : betteraves, sucre cristallisé et mélasse.
- Le cours de la betterave sert de référence aux achats complémentaires ; les cours du sucre et de la mélasse servent de référence aux ventes complémentaires.
- Les cours évoluent indépendamment les uns des autres et sont actualisés périodiquement. Une actualisation hebdomadaire constitue la fréquence de référence retenue pour la V1.
- Le joueur dispose d'un cours actuel, d'une tendance et d'un historique permettant de suivre les évolutions.
- Le marché reste abstrait : le jeu ne simule pas les acteurs, les salles de marché, les carnets d'ordres complexes ni les mécanismes financiers réels.

**Décision validée — transactions immédiates et ordres à cours limite**
- Pour les betteraves, le joueur peut effectuer un achat immédiat au cours actuel ou placer un ordre d'achat à un prix maximum défini par lui.
- Pour le sucre et la mélasse, le joueur peut effectuer une vente immédiate au cours actuel ou placer un ordre de vente à un prix minimum défini par lui.
- Un ordre à cours limite reste en attente tant que le cours du marché ne permet pas son exécution. Il peut être exécuté lorsque le cours atteint le seuil fixé, sous réserve des quantités disponibles sur le marché et dans les stocks du joueur.
- Le joueur peut consulter, modifier ou annuler ses ordres en attente.
- Les ordres peuvent être exécutés totalement ou partiellement. Les quantités non exécutées restent disponibles dans le stock du joueur.
- Un ordre peut expirer à la fin de sa durée de validité. La durée de validité et les règles précises d'exécution restent à définir.
- Les achats sont limités par les capacités de réception et de stockage disponibles. Les ventes sont limitées par les quantités réellement présentes dans les silos ou les cuves et non déjà engagées ou réservées.

**Décision validée — conséquences de la commercialisation et de la saturation des stockages**
- Les ventes contractuelles et les ventes sur le marché constituent les deux moyens d'écouler le sucre et la mélasse.
- Le joueur peut vendre immédiatement ou conserver temporairement les produits en stock dans l'espoir d'obtenir un cours plus favorable.
- Si les contrats et les ventes sur le marché ne permettent pas d'évacuer suffisamment de produits, les stockages se remplissent progressivement.
- Lorsqu'un stockage atteint sa capacité maximale, l'atelier produisant le produit concerné doit réduire sa cadence puis s'arrêter si aucun espace ne se libère.
- Un arrêt de l'atelier concerné peut ensuite provoquer un ralentissement ou un arrêt des ateliers situés en amont, selon les possibilités de tampon et de dérivation du procédé.
- La reprise de production devient possible lorsque des expéditions ou des ventes libèrent suffisamment de capacité de stockage.
- La capacité de stockage ne doit pas être dépassée artificiellement : le jeu doit rendre visible le risque de saturation et prévenir le joueur avant l'arrêt.

**Principe validé — simplification du marché**
- Le marché repose principalement sur l'évolution des trois cours et sur les décisions d'achat ou de vente du joueur.
- Les contrats apportent de la visibilité sur une partie des approvisionnements, des recettes et des débouchés ; les transactions sur le marché apportent de la flexibilité mais exposent le joueur aux variations de cours.
- Le système ne nécessite pas de concurrents contrôlés par l'IA ni de négociations individuelles avec chaque client.

**Ouvert**
- Valeurs initiales des trois cours, amplitude et règles d'évolution.
- Paramètres de disponibilité des quantités sur le marché et modalités d'exécution des ordres partiels.
- Durée de validité des ordres et éventuels frais de transaction.
- Part exacte de la production prévisionnelle à couvrir par les contrats principaux pour le sucre et la mélasse.
- Calendrier précis des livraisons contractuelles et traitement des écarts de qualité.
- Pénalités, tolérances, retards et conséquences financières d'un contrat non honoré.
- Modalités commerciales des pellets et du sucre en morceaux lorsqu'ils seront débloqués.
### 10.3 Gestion financière et trésorerie

**Décision validée — architecture générale**

La gestion financière repose sur une trésorerie centralisée et une comptabilité de gestion simplifiée, conçue pour aider le joueur à piloter son entreprise sans reproduire une comptabilité complète.

**Trésorerie**
- L'entreprise dispose d'un compte bancaire unique dans la V1.
- Les recettes et dépenses de l'entreprise transitent par ce compte : ventes, achats, salaires, charges, énergie, eau, maintenance, réparations, investissements et remboursements d'emprunts.
- Le solde de trésorerie est consultable à tout moment.
- L'ensemble des mouvements est conservé dans un historique consultable.

**Recettes, dépenses et investissements**
- Les recettes comprennent notamment les ventes contractuelles et les ventes sur le marché du sucre et de la mélasse, ainsi que les éventuelles recettes issues des futurs produits.
- Les dépenses d'exploitation comprennent notamment les achats de betteraves et de combustible, l'eau, l'énergie, les consommables, les salaires, la maintenance, les réparations et l'évacuation des coproduits.
- Les dépenses d'investissement comprennent la construction, les extensions, les augmentations de capacité, les modernisations et les nouvelles lignes de production.
- Le coût d'un projet d'investissement doit être présenté au joueur avant sa validation.

**Emprunts**
- Les emprunts sont disponibles dès la V1 pour financer la construction, les extensions ou un besoin temporaire de trésorerie.
- Chaque emprunt comporte un capital initial, un taux d'intérêt, une durée de remboursement, des échéances et un capital restant dû.
- La capacité d'emprunt peut être limitée selon la situation financière de l'entreprise.

**Suivi des performances**
- Le joueur dispose d'indicateurs lisibles portant notamment sur le chiffre d'affaires, les dépenses d'exploitation, le résultat d'exploitation, les investissements, le résultat net et la trésorerie disponible.
- Les résultats peuvent être consultés et comparés d'une campagne à l'autre.
- Le jeu distingue explicitement la rentabilité de l'entreprise et sa trésorerie : une entreprise peut être rentable sur une période tout en rencontrant un manque temporaire de liquidités, notamment en raison des stocks, des délais de paiement ou des investissements.

**Difficultés financières et risque de faillite**
- Une trésorerie insuffisante déclenche des alertes afin que le joueur puisse réagir avant une situation critique.
- Un découvert bancaire autorisé permet de supporter temporairement un solde négatif, dans une limite définie.
- Le dépassement de cette limite peut entraîner le blocage de certains paiements et aggraver les difficultés de l'entreprise.
- Des difficultés financières persistantes peuvent conduire à une procédure de redressement ou, si la situation ne peut être rétablie, à la faillite.
- La faillite met fin à la partie dans la V1, sauf si une mécanique de redressement permet au joueur de rétablir sa situation avant cette issue.
- Le système doit laisser une possibilité de récupération après une mauvaise période ponctuelle : une baisse temporaire de trésorerie ne doit pas provoquer automatiquement la faillite.

**Ouvert — paramètres et modalités à définir**
- Prix de vente, coûts unitaires, salaires, charges, fiscalité éventuelle et calendrier des encaissements et décaissements.
- Délais de paiement des clients et fournisseurs, et éventuelles conséquences sur la trésorerie.
- Taux, durées, échéanciers, garanties éventuelles et plafonds des emprunts.
- Montant et conditions du découvert autorisé.
- Seuils et fréquence des alertes financières, ordre de priorité et règles de blocage des paiements.
- Conditions, durée et modalités d'une éventuelle procédure de redressement, ainsi que les critères conduisant à la faillite.
- Méthodes exactes de calcul des indicateurs financiers et de comparaison des campagnes.

---

## 11. Personnel, organisation et supervision

### 11.1 Personnel de production affecté aux ateliers

**Décision validée — principe de gestion simplifiée**
- Chaque atelier de production possède un effectif requis, déterminé par son niveau de développement.
- Le passage d'un atelier à un niveau supérieur augmente son besoin en personnel et peut nécessiter des embauches supplémentaires.
- Chaque salarié représente un coût salarial fixe pour l'entreprise.
- Les salariés affectés aux ateliers sont rémunérés toute l'année, y compris pendant l'intercampagne.
- La gestion porte sur les effectifs globaux et les besoins des ateliers ; il n'y a pas de gestion individuelle des salariés, de planning de postes, de rotations ou d'horaires de travail dans la V1.
- Les effectifs indiqués dans les premières propositions sont des exemples de travail et ne constituent pas encore des valeurs validées.

**Ouvert**
- Effectif requis pour chaque atelier et chaque niveau.
- Coût salarial fixe par salarié et unité de temps retenue pour son calcul.
- Règles d'embauche et de licenciement, ainsi que le traitement d'un éventuel sous-effectif.

### 11.2 Maintenance

**Décision validée — organisation générale**
- La maintenance est assurée par une **équipe centralisée**, commune à l'ensemble du site industriel. Les techniciens ne sont pas affectés en permanence à un atelier précis.
- Le joueur choisit l'effectif global de l'équipe de maintenance en fonction de la taille de l'usine, de son niveau de développement et de ses besoins.
- La gestion reste collective : pas de gestion individuelle des techniciens, de compétences personnelles, de parcours de carrière ni de planning détaillé.
- L'effectif disponible influence la capacité à traiter plusieurs interventions simultanément, les délais moyens d'attente et la capacité à réaliser les opérations préventives.
- Une équipe plus importante représente un coût salarial supérieur, mais permet de réduire les délais d'intervention et de mieux entretenir les installations. Le joueur doit arbitrer entre ce coût permanent et les pertes de production ou financières provoquées par les pannes.
- Les salariés de maintenance suivent le principe de rémunération fixe par salarié retenu pour le personnel de production ; ils constituent un coût de personnel de l'entreprise.
- Les pièces détachées et consommables de maintenance constituent des dépenses distinctes des salaires.
- L'équipe de maintenance et ses techniciens sont réservés aux opérations de maintenance et d'entretien, préventives ou correctives. Ils ne sont pas mobilisés pour les travaux d'amélioration, de modernisation ou d'agrandissement, qui relèvent d'une catégorie de travaux distincte.

**Décision validée — types d'intervention**
- La maintenance comprend deux catégories d'intervention :
  - **Préventive** : opérations planifiées visant à réduire la probabilité de panne ou la dégradation des équipements. Certaines opérations peuvent nécessiter l'arrêt temporaire de l'installation concernée.
  - **Corrective** : interventions déclenchées à la suite d'une panne afin de remettre l'équipement en état de fonctionnement.
- Les interventions préventives et correctives mobilisent les ressources de la même équipe centralisée. Leur organisation doit donc créer un arbitrage simple entre entretenir les installations et répondre aux incidents.
- Plusieurs pannes simultanées peuvent mettre l'usine en difficulté si l'équipe ne peut pas les traiter rapidement.

**Décision validée — suivi de l'usure et politiques préventives**
- Chaque équipement dispose d'un indicateur d'usure qui évolue avec son utilisation et son entretien.
- L'usure est présentée au joueur par trois états visuels : bon état (vert), usure à surveiller (orange) et état critique (rouge).
- Le joueur choisit une politique de maintenance préventive pour chaque équipement parmi trois niveaux :
  - **Économique** : interventions plus espacées, dépenses préventives réduites, mais usure plus importante et risque de panne supérieur.
  - **Standard** : entretien régulier constituant un compromis entre dépenses et fiabilité.
  - **Renforcée** : interventions plus fréquentes, dépenses supérieures, usure et risque de panne réduits.
- Les politiques déterminent automatiquement les échéances d'intervention. Le joueur n'a pas à planifier manuellement chaque opération courante.
- Les interventions préventives mobilisent la même équipe centralisée que les réparations correctives. Elles mobilisent des techniciens pendant une durée définie et entraînent des coûts de consommables et, selon les opérations, de pièces.
- Une intervention préventive nécessite l'arrêt temporaire de l'équipement concerné. Pendant la campagne, le joueur arbitre entre la continuité de la production et l'entretien de l'installation.
- Les opérations préventives peuvent être réalisées pendant la campagne ou l'intercampagne. Les révisions importantes, remises en état des équipements usés et préparations de campagne sont privilégiées pendant l'intercampagne.
- La maintenance renforcée réduit le risque de panne sans jamais le supprimer totalement.

**Principe validé — paramètres à définir**
- Les éventuelles spécialités techniques (mécanique, électricité, automatisme) pourront être représentées de manière abstraite si cela apporte un intérêt réel au gameplay ; aucune gestion individuelle de ces compétences n'est retenue à ce stade.

**Ouvert**
- Effectif de maintenance recommandé selon la taille et le niveau de l'usine.
- Coût salarial et unité de calcul.
- Coût, disponibilité et règles de gestion des pièces détachées et consommables.
- Fréquence exacte des opérations selon chaque politique, seuils d'usure et effets chiffrés sur le risque de panne.
- Durée, coût et nombre de techniciens requis pour chaque type d'opération préventive.
- Durées et coûts des réparations, fréquence des pannes et effets chiffrés de l'effectif sur les délais.
- Les besoins en techniciens par gravité sont fixés comme base de gameplay : 1 pour une panne mineure, 2 pour une panne majeure et 3 pour une panne critique. Des besoins particuliers par équipement pourront être précisés si nécessaire.

### 11.2 Supervision

**Validé**
Le joueur dispose d'une supervision centralisée avec des onglets secondaires, couvrant notamment :
- la vue générale de l'usine ;
- la production : capacité théorique et réelle, utilisation, goulets, consommations et stocks intermédiaires ;
- la maintenance et les alarmes : pannes, interventions, techniciens disponibles et alertes préventives ;
- la gestion financière et le personnel.

Des indicateurs visuels simples peuvent signaler l'état des installations :
- vert : fonctionnement normal ;
- orange : fonctionnement dégradé ;
- rouge : panne ou arrêt ;
- bleu : travaux.

Un indicateur synthétique de l'état général de l'usine a été envisagé.

**Ouvert**
- Liste définitive des indicateurs, écrans, alertes, filtres et interactions.

---

## 12. Incidents et mini-jeux

### 12.1 Pannes

**Décision validée — fonctionnement général**
- L'apparition des pannes dépend notamment de l'usure des équipements et de l'état de la maintenance préventive. Une part limitée d'aléatoire subsiste afin qu'une panne reste possible même sur une installation correctement entretenue.
- L'état des équipements évolue avec leur utilisation et leur entretien. Le risque de panne augmente avec l'usure et un entretien insuffisant.
- Les pannes sont classées en trois niveaux de gravité :
  - **Mineure** : fonctionnement dégradé ou capacité réduite, sans arrêt systématique de l'équipement.
  - **Majeure** : arrêt de l'équipement concerné.
  - **Critique** : arrêt d'un atelier ou d'une partie importante de la chaîne de production.
- Les conséquences d'une panne peuvent se propager dans la chaîne : accumulation ou épuisement des stocks intermédiaires, ralentissement ou arrêt des ateliers en amont ou en aval, baisse de production et perte de recettes. Les stocks tampons peuvent absorber temporairement certains arrêts.
- Une panne déclenche une alerte et une intervention corrective. Le joueur peut consulter l'équipement concerné, décider de la priorité de traitement et suivre l'attente puis la réparation.
- La durée de réparation dépend principalement de la gravité de la panne et de la disponibilité de l'équipe de maintenance. Les pièces détachées et consommables constituent des coûts distincts des salaires.
- En intercampagne, le joueur peut organiser les opérations préventives, la remise en état des équipements usés et la préparation de la campagne suivante.

**Décision validée — mobilisation des techniciens**
- Chaque intervention corrective mobilise un nombre de techniciens défini selon la gravité de la panne :
  - **Panne mineure : 1 technicien**.
  - **Panne majeure : 2 techniciens**.
  - **Panne critique : 3 techniciens**.
- Ces valeurs constituent la règle de base de la V1. Des besoins spécifiques à certains équipements pourront être précisés ultérieurement si le gameplay le justifie.
- Les techniciens mobilisés restent indisponibles pour une autre intervention pendant la durée de leur réparation.
- Plusieurs pannes peuvent être traitées simultanément si l'effectif total disponible est suffisant pour couvrir les besoins cumulés. Par exemple, une équipe de quatre techniciens peut traiter simultanément une panne critique et une panne mineure, ou deux pannes majeures.
- Si l'effectif disponible ne permet pas de lancer toutes les interventions, les pannes en attente sont traitées successivement. Le joueur peut choisir leur ordre de priorité.
- Le joueur choisit librement la taille de l'équipe centralisée. Un effectif plus important augmente la capacité de traitement simultané, mais entraîne des charges salariales annuelles plus élevées.

**Principe validé — conséquences de production**
- Une panne peut réduire la capacité de l'équipement ou interrompre son fonctionnement selon sa gravité.
- L'impact sur la production dépend de la place de l'équipement dans la chaîne, des capacités restantes des équipements en parallèle et des stocks tampons disponibles.
- Les pannes simultanées peuvent donc provoquer des pertes de production plus importantes lorsque l'effectif de maintenance est insuffisant pour les traiter rapidement.

**Ouvert**
- Probabilités et fréquence des pannes, seuils d'usure et coefficients chiffrés d'influence des trois politiques de maintenance préventive.
- Durées de réparation selon les équipements et les niveaux de gravité.
- Coûts des pièces, consommables et réparations.
- Modalités détaillées de planification et de priorité des interventions préventives et correctives.

### 12.2 Mini-jeux prioritaires

**Validé**
Deux mini-jeux sont prioritaires pour la V1 :

1. **Dépannage hydraulique** : intervention sur un schéma simplifié de type P&ID, avec manœuvre de vannes et utilisation éventuelle d'une ligne de secours pour rétablir un flux.
2. **Gestion des flux** : intervention sur les convoyeurs et les circuits de circulation des matières.

Les mini-jeux sont déclenchés par certains incidents pendant la campagne. Une réussite réduit le temps d'arrêt ; un échec fait perdre du temps sans nécessairement aggraver la situation.

**Ouvert**
- Règles détaillées, fréquence, difficulté, durée et interface de chaque mini-jeu.
- Autres mini-jeux possibles à une date ultérieure : diagnostic électrique, réglages ou intervention mécanique.

---

## 13. Orientation technique

**Hypothèses de travail, non validées**
- Moteur envisagé : Godot 4.
- Langage à choisir : GDScript ou C#.
- Développement assisté par Claude Code dans VS Code.
- Génération d'un programme Windows autonome.

Aucune architecture technique définitive n'est arrêtée à ce stade.

---

## 14. Éléments explicitement hors périmètre ou non retenus à ce stade

**Validé pour la V1**
- Pas de multijoueur.
- Pas de version mobile ou console au démarrage.
- Pas de plusieurs industries jouables simultanément.
- Pas de simulation détaillée de chaque machine ou composant.
- Pas de placement totalement libre des bâtiments.
- Pas de gestion individuelle approfondie des salariés.
- Pas de simulation concurrentielle complexe entre sucreries.
- Pas de pesage individuel des camions de betteraves.
- Pas de nécessité de vendre le sucre en morceaux pour commercialiser le sucre de base.

Ces exclusions pourront être réexaminées dans une évolution ultérieure, mais ne doivent pas être réintroduites implicitement dans la conception actuelle.

---

## 15. Points restant à traiter pendant la phase de conception

La liste suivante constitue le suivi des principaux sujets ouverts. Elle ne constitue pas encore un cahier des charges.

### Procédé et dimensionnement
- Définir les capacités et cadences cohérentes des neuf ateliers.
- Établir les bilans matière et les coefficients de conversion entre chaque atelier, depuis la tonne de betteraves réceptionnée jusqu'aux produits finis et coproduits.
- Définir les stocks intermédiaires et les règles de saturation.
- Définir les besoins en vapeur, électricité, eau et consommables.
- Vérifier les cohérences entre ateliers et infrastructures.

### Approvisionnements et stockages
- Définir les volumes unitaires des camions et la capacité initiale de l'aire à betteraves.
- Définir les règles de livraison lorsque le stockage est plein.
- Définir les capacités de stockage et les règles de conservation.
- Définir la durée de conservation des pulpes humides.

### Énergie et utilités
- Définir les coûts, tarifs, consommations détaillées et modalités d'exploitation de la chaudière, de la cogénération et du raccordement électrique.
- Définir la transition vers la biomasse et ses besoins logistiques.
- Préciser les éventuelles solutions énergétiques avancées et leurs conditions de déblocage.
- Définir les coûts d'approvisionnement en eau, les modalités de recyclage et les coûts d'exploitation de la STEP.
- Définir les capacités, coûts et paramètres d'exploitation de l'air comprimé, des réseaux et des équipements de pompage.

### Produits et économie
- Définir les conditions de déblocage du sucre en morceaux et des pellets.
- Définir les capacités et coûts des ateliers de diversification.
- Définir les taux de couverture contractuelle, les cours initiaux et leur évolution, les volumes disponibles sur le marché, les ordres et les règles de livraison et de pénalité.
- Définir les coûts, prix, salaires, charges et recettes.
- Définir les paramètres financiers encore ouverts : délais de paiement, emprunts, découvert autorisé, seuils d'alerte, redressement et faillite.

### Organisation et calendrier
- Définir les effectifs nécessaires.
- Définir le calendrier des campagnes et de l'intercampagne.
- Définir l'échelle de temps et les vitesses de jeu.
- Définir les paramètres chiffrés de maintenance préventive et corrective, les incidents et les mini-jeux.
- Définir les coûts, effets chiffrés et durées des améliorations par équipement et par axe, ainsi que les modalités de travaux et les adaptations complémentaires nécessaires.
- Définir les coûts, durées, capacités d'accueil, emprises au sol, raccordements et modalités de mise en service des constructions et agrandissements.
- Définir le découpage du terrain en parcelles, les zones d'implantation recommandées, les contraintes logistiques liées aux distances et les règles d'accès et de circulation.

### Conception technique et visuelle
- Confirmer le moteur et le langage.
- Définir l'architecture technique après stabilisation de la conception fonctionnelle.
- Définir l'interface, la direction artistique et le pipeline de ressources.

---

## 16. Arbitrages et corrections de formulations antérieures

Cette section conserve les évolutions importantes pour éviter qu'une ancienne formulation soit réintroduite par erreur.

| Sujet | Ancienne formulation ou proposition | Décision de référence |
|---|---|---|
| Réception des betteraves | Réception avec pesage et suivi du poids de chaque livraison | Les camions ont une capacité standardisée ; pas de pesage individuel ni de pont-bascule nécessaire au gameplay |
| Atelier final de la chaîne de base | Séchage, refroidissement et conditionnement en sacs | Séchage et refroidissement ; le sucre vrac est stocké en silo et vendu directement |
| Sucre en morceaux | Pouvait être interprété comme une activité disponible dès le départ | Atelier de fabrication à débloquer ultérieurement ; stockage dédié |
| Pulpes | Coproduit dont la valorisation restait à définir | Stockage des pulpes humides, durée de conservation limitée, évacuation payante avant déshydratation, puis possibilité de produire et vendre des pellets |
| Stockage du sucre | Stockage générique ou entrepôt de produits finis | Silos à sucre vrac pour le produit initial ; stockage distinct pour le sucre en morceaux |
| Stockage des pellets | Stockage non défini | Silos à pellets distincts des silos à pulpes humides |
| Approvisionnement en betteraves | Contrats d'approvisionnement uniquement envisagés | Contrats à livraisons automatiques et commandes ponctuelles supplémentaires |
| Eau | Approvisionnement et traitement regroupés de manière générique | Eau de ville facturée ; STEP distincte et évolutive |
| Production d'énergie | Première production électrique indépendante au gaz | Production électrique initiale par cogénération vapeur-électricité (chaudière gaz et turbine-alternateur) ; raccordement au réseau public pour l'achat de complément et le secours. Les solutions énergétiques avancées restent à définir |

---

## 17. Règle de clôture de la phase de conception

La phase actuelle ne sera considérée comme terminée que lorsque :
- les éléments fonctionnels nécessaires auront été recensés ;
- les relations entre ateliers, ressources, stocks, personnel et économie auront été examinées ;
- les décisions incompatibles auront été identifiées et arbitrées ;
- les paramètres encore ouverts auront été clairement distingués des décisions validées ;
- aucune proposition non acceptée ne sera présentée comme une règle acquise.

À l'issue de cette phase seulement, le contenu stabilisé de ce référentiel servira de base à la rédaction du cahier des charges détaillé.