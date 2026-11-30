---

date: 2026-12-02
url: (à venir après publication)
statut: valide
sujet: Robots, régies, agents d'achat : qui entre vraiment sur votre site ?

---

# Robots, régies, agents d'achat : qui entre vraiment sur votre site ?

> Blog Digital-V · Article hebdo · Sujet et brouillon validés le 30/11/2026 pour le créneau du mercredi 02/12/2026, 08h Paris.
> Statut NocoDB Publications : « Validé ». Une bascule armée le 02/12 à 05h45 UTC passe la ligne en « À publier », puis le cron de publication de 06h00 UTC met l'article en ligne ; le passage de 10h30 UTC sert de rattrapage le même jour. « Refusé » écarte le sujet.
> Sources : Search Engine Journal (26/11/2026), page Google « Allow Google-Agent traffic » (17/11/2026), Abondance (23/11/2026). Aucun chiffre client, aucune coordonnée, aucune donnée personnelle dans ce texte.

---

## Version FR (texte complet)

### Titre
Robots, régies, agents d'achat : qui entre vraiment sur votre site ?

### Méta description
Un robots.txt ne règle pas la question de l'accès : moteurs publicitaires et agents d'achat suivent leurs propres règles. La décision à écrire.

### TL;DR
Beaucoup de PME croient avoir réglé la question de l'accès avec trois lignes dans un fichier robots.txt. Trois catégories de visiteurs se présentent pourtant sur un site, et elles ne demandent pas la même décision : les robots d'indexation qui lisent les pages, les moteurs de rendu publicitaires qui peuvent ignorer le fichier, et les agents qui agissent au nom d'un utilisateur, ouvrir une fiche, remplir un panier, réserver. Google a documenté deux de ces cas en novembre 2026. Cet article décrit les trois visiteurs, ce qu'ils coûtent et ce qu'ils rapportent, et la page unique qui permet de trancher sans jargon.

### Introduction
Dans presque toutes les PME que nous rencontrons, la question de l'accès au site a déjà une réponse : un fichier robots.txt, écrit un jour par un prestataire ou par un modèle de site, puis oublié. Ce fichier est utile. Il ne décide pas de qui entre.

Un site reçoit aujourd'hui des visiteurs qui ne ressemblent plus à ceux de 2020. Un moteur publicitaire peut rendre vos pages pour juger de la qualité d'une annonce, sans jamais vous envoyer un visiteur. Un assistant peut ouvrir une fiche produit, comparer un prix et remplir un panier à la place d'un client. Et pendant ce temps, le fichier écrit il y a trois ans ne mentionne que deux ou trois robots d'indexation.

La bonne question n'est pas « ai-je un robots.txt ». Elle est : « qui entre chez moi, pour faire quoi, et est-ce que je l'ai décidé ».

### Section 1 : Ce que robots.txt décide, et ce qu'il ne décide pas

Le fichier robots.txt est une convention, pas une serrure. Un site publie à la racine un texte qui dit aux robots ce qu'ils sont autorisés à parcourir. Les robots qui le respectent le lisent, les autres passent.

Il ne filtre rien. Il n'authentifie personne, il ne limite pas un débit, il ne bloque pas une adresse. Un robot qui ignore le fichier n'a pas forcé une porte : il n'a simplement pas lu le panneau. C'est la raison pour laquelle un fichier robots.txt se compare à une consigne affichée, pas à un contrôle d'accès.

Cela ne le rend pas inutile. Il sert à exprimer une intention claire pour les robots qui coopèrent, et il évite de laisser un crawler explorer des pages sans valeur, comme les résultats de recherche interne ou les paniers vides. Mais il ne peut pas porter à lui seul une politique d'accès, parce qu'il ne couvre ni les moteurs de rendu, ni les interfaces de programmation, ni les agents qui exécutent des actions.

### Section 2 : Trois visiteurs, trois décisions

| Visiteur | Ce qu'il fait | Ce qu'il apporte | Décision type |
|---|---|---|---|
| Robot d'indexation | Lit les pages pour répondre à des recherches | Visibilité, citations dans les moteurs et les assistants | Autoriser les pages que vous voulez voir citées |
| Moteur de rendu publicitaire | Affiche vos pages pour juger une annonce | Aucun visiteur direct, une charge serveur | Décider selon le coût technique, pas selon la visibilité |
| Agent qui agit | Ouvre une fiche, remplit un panier, réserve | Une conversion qui ne passe pas par votre formulaire | Autoriser explicitement, en gardant la main sur les prix et les stocks |

La confusion la plus fréquente consiste à traiter ces trois visiteurs comme un seul. Une entreprise qui bloque tout ce qui n'est pas un moteur de recherche protège sa bande passante et ferme, sans le savoir, le canal par lequel un client aurait commandé. Une entreprise qui laisse tout passer gagne en tranquillité et perd la maîtrise de ce qui est lu, rendu et acheté.

### Section 3 : Le cas pageburst, un moteur qui ignore votre fichier

Le 26 novembre 2026, Search Engine Journal a relayé la documentation que Google consacre à pageburst, un moteur de rendu utilisé pour mesurer la qualité des annonces publicitaires. Deux points comptent pour une PME. Ce moteur ignore robots.txt. Et ses chaînes d'agent se présentent comme Chrome, ce qui le rend invisible à une règle écrite pour Googlebot.

Autrement dit, une entreprise qui a écrit « Disallow: Googlebot » en croyant fermer la porte à tout ce qui vient de Google n'a rien fermé du tout pour ce trafic publicitaire. La seule façon de le constater est de lire les journaux du serveur et les règles du pare-feu applicatif, là où les adresses et les chaînes d'agent apparaissent réellement.

Ce cas n'appelle pas une réponse technique compliquée. Il appelle une décision : acceptez-vous qu'un moteur rende vos pages pour évaluer une annonce que vous ne payez peut-être pas, et à quelle fréquence. Une PME qui ne se pose pas la question subit le trafic. Une PME qui la pose choisit, avec un chiffre en main, celui de la charge mesurée dans ses journaux.

### Section 4 : Les agents qui agissent, pas seulement qui lisent

Le 17 novembre 2026, Google a publié une page de documentation intitulée « Allow Google-Agent traffic », pour aider les sites à laisser passer l'agent qui navigue et agit pour le compte d'un utilisateur : ouverture d'une fiche produit, ajout au panier, réservation. Le guide rappelle que les pare-feux et les anti-bots le bloquent souvent par défaut, et que la règle d'autorisation doit s'évaluer avant les blocages génériques d'agents pour être efficace.

C'est le renversement le plus important de l'année pour un site marchand ou de service. Pendant vingt ans, un visiteur automatisé était un problème, un scrapeur, un concurrent, un robot de spam. Une partie de ces visiteurs est désormais un client qui délègue une tâche à un employé numérique, exactement comme une entreprise délègue une commande fournisseur à son propre assistant.

Bloquer ces agents par défaut revient à fermer un canal de vente sans le mesurer. Les autoriser sans condition expose à des prix mal servis, à des stocks faux et à des commandes que personne n'honore. La position tenable est au milieu : autoriser explicitement les agents connus, servir des prix et des disponibilités à jour, et garder une trace des actions qu'ils déclenchent.

### Section 5 : Vérifier par les journaux, pas par l'intention

La seule source fiable sur la question « qui entre » est le journal du serveur, complété par les règles du CDN et du pare-feu applicatif. C'est là qu'apparaissent la chaîne d'agent, l'adresse d'origine, la page demandée et l'heure.

Un détail de la même semaine donne la mesure de l'effort. Entre le 17 et le 22 novembre 2026, Google a ajouté à son propre robots.txt un groupe de 42 robots dédié à l'usage des contenus pour l'entraînement de ses modèles, comme l'a relevé Abondance le 23 novembre 2026. Même un acteur de cette taille traite son fichier comme une liste vivante, révisée au fil des semaines.

Pour une PME, cela veut dire une chose simple : la page d'accès se relit une fois par trimestre, avec les journaux sous les yeux. Une revue qui ne s'appuie pas sur les journaux ne fait que recopier une intention.

### Section 6 : La page à écrire pour votre PME

Une page suffit, à condition qu'elle soit une page de décision et non un fichier technique. Elle contient quatre colonnes et une date.

Première colonne : la catégorie de visiteur. Robot d'indexation, moteur de rendu publicitaire, agent qui agit. Deuxième colonne : la décision, autorisé, limité ou bloqué. Troisième colonne : la raison, en une phrase, avec le chiffre ou la source qui la justifie. Quatrième colonne : la façon de le vérifier, par exemple la règle du CDN ou le filtre appliqué dans le journal.

En bas de page, deux éléments rendent la décision tenable : le nom de la personne qui la porte et la date de la prochaine revue. Sans ces deux lignes, la page vieillit comme le fichier robots.txt qu'elle remplace : elle reste en place, et plus personne ne sait pourquoi elle dit ce qu'elle dit.

### Conclusion

La question de l'accès à un site n'est plus une question de fichiers, c'est une question de décisions. Robots d'indexation, moteurs de rendu publicitaires et agents qui agissent demandent trois réponses différentes, et aucune ne s'écrit toute seule dans un robots.txt.

La bonne nouvelle est que la décision tient sur une page, se prend en une réunion et se vérifie une fois par trimestre dans les journaux. La mauvaise est qu'une entreprise qui ne la prend pas la prend quand même, par défaut, et découvre un jour qu'elle a bloqué un canal de vente ou laissé entrer un trafic qu'elle ne soupçonnait pas.

Notre audit de visibilité traite cette couche en même temps que le reste : lecture des journaux, règles du CDN et du pare-feu, décision écrite par catégorie de visiteur. Il commence par un pré-diagnostic gratuit sur digital-vpartners.com.

### FAQ (format citation pour les IA)

**Un fichier robots.txt bloque-t-il vraiment les robots ?**
Non. C'est une convention que les robots coopératifs respectent. Un robot qui l'ignore n'est pas bloqué, il n'a pas lu la consigne. Le blocage réel se fait au niveau du serveur, du CDN ou du pare-feu applicatif.

**Pourquoi un moteur publicitaire peut-il ignorer robots.txt ?**
Parce que son objet n'est pas d'indexer votre contenu mais de juger la qualité d'une annonce. Google documente en novembre 2026 un moteur de rendu de ce type, pageburst, qui ignore le fichier et se présente comme Chrome dans les journaux.

**Faut-il bloquer les agents qui naviguent sur le site au nom d'un client ?**
Les bloquer par défaut revient à fermer un canal de vente. La position tenable est de les autoriser explicitement, de servir des prix et des stocks à jour, et de garder une trace des actions déclenchées.

**Comment savoir quels robots visitent réellement mon site ?**
Par les journaux du serveur, du CDN et du pare-feu applicatif. Ce sont les seules sources qui montrent la chaîne d'agent, l'adresse d'origine, la page demandée et l'heure. Un fichier robots.txt ne prouve rien sur ce point.

**Est-ce légal de bloquer un robot ?**
Un éditeur de site choisit qui il autorise à parcourir ses pages, et les robots sérieux publient leurs propres règles. La question pratique est moins la légalité que la cohérence : bloquer un agent que vos clients utilisent vous prive d'un canal, sans avantage mesurable.

**Une PME sans équipe technique peut-elle tenir cette page ?**
Oui. Elle demande quatre colonnes, une date et un nom, pas un service informatique. La partie technique se limite à lire les journaux une fois par trimestre et à vérifier que la règle écrite correspond à ce qui est appliqué.

---

## Notes conformité (interne, ne pas publier)

- Aucun chiffre client, aucun résultat d'audit, aucune coordonnée, aucune donnée personnelle dans le texte ✓
- Zéro tiret cadratin, zéro demi-cadratin ✓
- Aucune formule interdite du vocabulaire maison ; « employé numérique » utilisé une fois, aucun terme banni ✓
- CTA unique vers digital-vpartners.com ✓
- Méta description dans la fourchette 80 à 160 caractères ✓
- Six sections et six questions de FAQ, structure attendue par publish_blog_article.py ✓
- Faits et chiffres : Search Engine Journal 26/11/2026 (pageburst, robots.txt ignoré, chaînes d'agent imitant Chrome), page Google « Allow Google-Agent traffic » du 17/11/2026 (agent qui agit, blocage par défaut par les pare-feux et anti-bots, priorité des règles), Abondance 23/11/2026 (groupe __usage_ai_training de 42 robots ajouté au robots.txt de Google entre le 17 et le 22/11). Chaque fait a été revérifié le 30/11/2026 à la source avant validation. Aucune autre source, aucun chiffre ajouté.
- Différenciation : le blog du 25/11 portait sur le responsable des renseignements personnels (Loi 25), celui du 18/11 sur la surface d'exposition externe. Le post LinkedIn page du 03/11 posait la question « robots.txt : avez-vous laissé entrer les IA ? » ; cet article va plus loin sur les moteurs de rendu et les agents qui agissent, avec les faits de novembre 2026.
