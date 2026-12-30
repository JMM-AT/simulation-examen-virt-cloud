# Banque complète des questions et réponses

**ENSET Mohammedia 2CI II-CCN / GLSID**

Source : https://azeddinekhiat.github.io/Virtualisation_ENSETM-2CI-II-CCN-GLSID-P1/examen/

## Partie 1 : Data center et cloud : les bases

*36 questions*

### Q1 [Choix unique] (Niveau 1)
*Thème : Data center*

**Question :** Une coupure d’électricité doit durer trois heures. Les onduleurs tiennent quinze minutes.
Qu’est-ce qui prend le relais ?

**Options :**
- [x] 0: Les groupes électrogènes
- [ ] 1: La climatisation
  - Elle consomme de l’électricité, elle n’en produit pas.
- [ ] 2: Le réseau de secours
  - Il transporte des données, pas de l’énergie.
- [ ] 3: Les machines virtuelles
  - Elles ont elles-mêmes besoin de serveurs alimentés.

**Réponse correcte :** option 0 : Les groupes électrogènes
**Explication / Correction :** Les onduleurs couvrent les premières minutes ; les groupes électrogènes prennent ensuite le relais.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q2 [Choix unique] (Niveau 1)
*Thème : Data center*

**Question :** Une pelleteuse coupe la seule fibre d’un data center. L’électricité et le refroidissement fonctionnent.
Que constatent les utilisateurs ?

**Options :**
- [ ] 0: Les serveurs surchauffent
  - Le refroidissement fonctionne encore.
- [x] 1: Le site est injoignable, mais les serveurs tournent
- [ ] 2: Les données sont effacées
  - Une coupure réseau n’efface rien.
- [ ] 3: Rien : l’électricité suffit
  - Sans réseau, personne ne peut joindre les serveurs.

**Réponse correcte :** option 1 : Le site est injoignable, mais les serveurs tournent
**Explication / Correction :** Énergie, refroidissement, réseau : il faut les trois. Ici, c’est le réseau qui manque.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q3 [Choix unique] (Niveau 1)
*Thème : Data center*

**Question :** Une alarme signale 45 °C dans la salle serveurs. Plusieurs serveurs s’éteignent seuls.
Quel équipement vérifiez-vous en premier ?

**Options :**
- [ ] 0: Le commutateur réseau
  - Il ne règle pas la température.
- [ ] 1: La baie de stockage
  - Elle garde les données ; elle ne refroidit rien.
- [ ] 2: L’hyperviseur
  - C’est un logiciel.
- [x] 3: La climatisation

**Réponse correcte :** option 3 : La climatisation
**Explication / Correction :** Un serveur trop chaud s’arrête pour se protéger : le refroidissement est vital.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q4 [Choix unique] (Niveau 1)
*Thème : CAPEX et OPEX*

**Question :** Une clinique achète une baie de stockage 250 000 DH. Elle paie aussi un technicien chaque mois.
Comment classer ces deux dépenses ?

**Options :**
- [x] 0: Baie : CAPEX ; technicien : OPEX
- [ ] 1: Baie : OPEX ; technicien : CAPEX
  - C’est l’inverse.
- [ ] 2: Les deux en CAPEX
  - Le technicien est payé chaque mois : c’est de l’exploitation.
- [ ] 3: Les deux en OPEX
  - La baie est un achat, donc un investissement.

**Réponse correcte :** option 0 : Baie : CAPEX ; technicien : OPEX
**Explication / Correction :** On achète une fois : CAPEX. On paie régulièrement pour faire fonctionner : OPEX.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q5 [Choix unique] (Niveau 1)
*Thème : CAPEX et OPEX*

**Question :** Une société n’achète plus de serveurs : elle loue des machines virtuelles, payées chaque mois.
Que devient cette dépense ?

**Options :**
- [ ] 0: Elle reste du CAPEX
  - Il n’y a plus d’achat de matériel.
- [x] 1: Elle passe de CAPEX à OPEX
- [ ] 2: Elle passe de OPEX à CAPEX
  - C’est l’inverse : louer est une dépense courante.
- [ ] 3: Elle disparaît
  - La location se paie, mois après mois.

**Réponse correcte :** option 1 : Elle passe de CAPEX à OPEX
**Explication / Correction :** Le cloud remplace un gros achat de départ par une dépense régulière.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q6 [Choix unique] (Niveau 1)
*Thème : CAPEX et OPEX*

**Question :** Un directeur financier cherche les dépenses OPEX dans son budget.
Laquelle en est une ?

**Options :**
- [ ] 0: L’achat de dix serveurs
  - Un achat de matériel est un investissement : CAPEX.
- [ ] 1: La construction de la salle
  - C’est un investissement : CAPEX.
- [x] 2: La facture cloud du mois
- [ ] 3: L’achat d’un groupe électrogène
  - C’est un équipement acheté : CAPEX.

**Réponse correcte :** option 2 : La facture cloud du mois
**Explication / Correction :** OPEX : une dépense de fonctionnement, qui revient régulièrement.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q7 [Vrai ou faux] (Niveau 1)
*Thème : Cloud et matériel*

**Question :** Un collègue affirme : « Une application sans serveur (serverless) ne tourne sur aucun serveur physique. »
Vrai ou faux ?

**Réponse correcte :** Faux

**Explication / Correction :** Le client ne voit pas les serveurs, mais ils existent, dans un data center du fournisseur.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q8 [Vrai ou faux] (Niveau 1)
*Thème : Cloud et matériel*

**Question :** Un client crée une machine virtuelle chez un fournisseur cloud. On lui dit : « Elle s’exécute sur un serveur physique, dans un data center. »
Vrai ou faux ?

**Réponse correcte :** Vrai

**Explication / Correction :** Virtuel ne veut pas dire sans matériel : une VM a toujours besoin d’un hôte physique.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q9 [Vrai ou faux] (Niveau 1)
*Thème : Cloud et matériel*

**Question :** Un étudiant affirme : « Mes photos en ligne ne craignent aucune panne, car le cloud n’utilise pas de matériel. »
Vrai ou faux ?

**Réponse correcte :** Faux

**Explication / Correction :** Les photos sont sur des disques bien réels. Le fournisseur en garde des copies justement parce que le matériel tombe en panne.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q10 [Choix unique] (Niveau 1)
*Thème : Modèles de service*

**Contexte :** Une développeuse veut publier son application Python sans jamais s’occuper du système.

**Figure :** `of1`

**Question :** Quelle offre choisir, et de quel modèle s’agit-il ?

**Options :**
- [ ] 0: L’offre A, en SaaS
  - C’est un logiciel fini ; elle ne pourrait pas y mettre son code.
- [ ] 1: L’offre B, en IaaS
  - Il faudrait installer et corriger le système.
- [x] 2: L’offre C, en PaaS
- [ ] 3: L’offre B, en PaaS
  - L’offre B est une machine virtuelle : c’est de l’IaaS.

**Réponse correcte :** option 2 : L’offre C, en PaaS
**Explication / Correction :** Déposer son code sur une plateforme gérée, c’est de la PaaS.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q11 [Choix unique] (Niveau 1)
*Thème : Modèles de service*

**Contexte :** Le lycée veut une messagerie pour ses professeurs. Il n’a aucun informaticien.

**Figure :** `of2`

**Question :** Quelle offre choisir, et de quel modèle s’agit-il ?

**Options :**
- [ ] 0: L’offre A, en PaaS
  - Il faudrait écrire le code d’une messagerie.
- [x] 1: L’offre B, en SaaS
- [ ] 2: L’offre C, en IaaS
  - Il faudrait tout installer et administrer.
- [ ] 3: L’offre B, en IaaS
  - L’offre B est un logiciel complet, pas une machine.

**Réponse correcte :** option 1 : L’offre B, en SaaS
**Explication / Correction :** Un logiciel complet utilisé dans le navigateur, c’est du SaaS.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q12 [Choix unique] (Niveau 1)
*Thème : Modèles de service*

**Contexte :** Le club informatique veut choisir le système et régler lui-même le pare-feu.

**Figure :** `of2`

**Question :** Quelle offre choisir, et de quel modèle s’agit-il ?

**Options :**
- [ ] 0: L’offre C, en PaaS
  - C’est la bonne offre, mais un serveur virtuel est de l’IaaS.
- [ ] 1: L’offre A, en PaaS
  - Le serveur y est invisible : aucun réglage du système.
- [ ] 2: L’offre B, en SaaS
  - On ne règle pas le système d’une messagerie en ligne.
- [x] 3: L’offre C, en IaaS

**Réponse correcte :** option 3 : L’offre C, en IaaS
**Explication / Correction :** Choisir son système et l’administrer : c’est de l’IaaS.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q13 [Choix unique] (Niveau 2)
*Thème : Virtualisation et cloud*

**Question :** Une école installe Proxmox VE et crée dix VM. Pour en obtenir une, il faut écrire à l’administrateur.
Peut-on parler de cloud ?

**Options :**
- [ ] 0: Oui : dix VM suffisent pour former un cloud
  - Le nombre de VM ne change rien.
- [ ] 1: Oui : Proxmox VE est un fournisseur cloud
  - C’est un hyperviseur, pas un fournisseur.
- [x] 2: Non : il manque le libre-service et la capacité à la demande
- [ ] 3: Non : un cloud n’utilise jamais de VM
  - Le cloud s’appuie très souvent sur des VM.

**Réponse correcte :** option 2 : Non : il manque le libre-service et la capacité à la demande
**Explication / Correction :** Elle fait de la virtualisation. Le cloud ajoute une façon de fournir : seul, à la demande, à l’usage.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q14 [Choix unique] (Niveau 2)
*Thème : Virtualisation et cloud*

**Question :** Quelle phrase décrit seulement la virtualisation, et pas le cloud ?

**Options :**
- [ ] 0: On paie les heures consommées
  - Service mesuré : c’est le cloud.
- [x] 1: Un serveur physique fait tourner plusieurs systèmes
- [ ] 2: On crée un serveur seul, depuis un portail
  - Libre-service : c’est le cloud.
- [ ] 3: La capacité suit la charge automatiquement
  - Élasticité : c’est le cloud.

**Réponse correcte :** option 1 : Un serveur physique fait tourner plusieurs systèmes
**Explication / Correction :** Partager une machine est une technique. Les trois autres phrases décrivent un service.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q15 [Choix unique] (Niveau 2)
*Thème : Virtualisation et cloud*

**Question :** Quel est le lien entre la virtualisation et le cloud ?

**Options :**
- [ ] 0: Ce sont deux noms pour la même chose
  - L’une est une technique, l’autre un modèle de service.
- [ ] 1: La virtualisation a remplacé le cloud
  - Le cloud s’appuie sur elle.
- [ ] 2: Le cloud interdit la virtualisation
  - Au contraire, il l’utilise largement.
- [x] 3: Le cloud s’appuie souvent sur la virtualisation et y ajoute un service à la demande

**Réponse correcte :** option 3 : Le cloud s’appuie souvent sur la virtualisation et y ajoute un service à la demande
**Explication / Correction :** La virtualisation est une brique ; le cloud est la manière de fournir les ressources.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q16 [Question directe] (Niveau 2)
*Thème : Caractéristiques du NIST*

**Question :** À 23 h, une étudiante crée un serveur depuis un portail web, sans demander à personne.
Quelle caractéristique du cloud, selon le NIST, utilise-t-elle ?

**Réponse correcte :** Le libre-service à la demande
**Autres formes acceptées :** libre-service, libre service, self-service, on-demand, service à la demande

**Explication / Correction :** Le client se sert seul, sans intervention du fournisseur.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q17 [Question directe] (Niveau 2)
*Thème : Caractéristiques du NIST*

**Question :** Un site de billets passe de 2 à 20 serveurs le jour du concert, puis revient à 2.
Quelle caractéristique du cloud, selon le NIST, le permet ?

**Réponse correcte :** L’élasticité (rapide)
**Autres formes acceptées :** élasticité, élastique, elasticity

**Explication / Correction :** La capacité augmente puis diminue selon le besoin.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q18 [Question directe] (Niveau 2)
*Thème : Caractéristiques du NIST*

**Question :** Des centaines de clients utilisent les mêmes serveurs physiques d’un fournisseur, sans se voir.
Quelle caractéristique du cloud, selon le NIST, est décrite ?

**Réponse correcte :** La mutualisation des ressources
**Autres formes acceptées :** mutualisation, mutualisé, mise en commun, partage des ressources, ressources partagées, resource pooling

**Explication / Correction :** Les ressources sont mises en commun, mais chaque client reste isolé.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q19 [Question directe] (Niveau 2)
*Thème : Caractéristiques du NIST*

**Question :** Un tableau de bord montre à chaque département combien d’heures de VM il a consommées, et fixe une limite.
Quelle caractéristique du cloud, selon le NIST, est utilisée ?

**Réponse correcte :** Le service mesuré
**Autres formes acceptées :** service mesuré, mesuré, mesure, measured

**Explication / Correction :** On mesure, donc on peut suivre, limiter et facturer.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q20 [Choix unique] (Niveau 2)
*Thème : Modèles de déploiement*

**Question :** Un hôpital garde les dossiers des patients dans sa salle serveurs. Son site de rendez-vous est dans Azure. Les deux échangent des données.
Quel modèle utilise-t-il ?

**Options :**
- [ ] 0: Cloud privé : les dossiers restent chez lui
  - Une partie est dans Azure, et les deux sont reliées.
- [x] 1: Cloud hybride : un site privé relié à un cloud public
- [ ] 2: Multicloud : il y a deux endroits
  - Multicloud veut dire plusieurs fournisseurs ; ici, un seul.
- [ ] 3: Cloud public : le site est dans Azure
  - Les dossiers, eux, n’y sont pas.

**Réponse correcte :** option 1 : Cloud hybride : un site privé relié à un cloud public
**Explication / Correction :** Hybride = privé + public, reliés entre eux.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q21 [Choix unique] (Niveau 2)
*Thème : Modèles de déploiement*

**Question :** Une start-up n’a aucun serveur. Elle calcule chez AWS et analyse ses données chez Google Cloud.
Quel modèle utilise-t-elle ?

**Options :**
- [ ] 0: Hybride : elle mélange deux environnements
  - Hybride suppose une partie privée ; elle n’en a pas.
- [ ] 1: Privé : ses données sont à elle
  - Les infrastructures sont celles des fournisseurs, partagées.
- [x] 2: Multicloud : elle utilise deux fournisseurs
- [ ] 3: Communautaire : elle partage avec Google
  - Google est son fournisseur, pas un partenaire.

**Réponse correcte :** option 2 : Multicloud : elle utilise deux fournisseurs
**Explication / Correction :** Multicloud = plusieurs fournisseurs cloud.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q22 [Choix unique] (Niveau 2)
*Thème : Modèles de déploiement*

**Question :** Un ministère veut un cloud utilisé par lui seul, avec portail en libre-service et facturation interne.
Quel modèle choisit-il ?

**Options :**
- [x] 0: Cloud privé
- [ ] 1: Cloud public
  - Il est ouvert à tous les clients.
- [ ] 2: Multicloud
  - Il n’est pas question de plusieurs fournisseurs.
- [ ] 3: Cloud hybride
  - Aucun cloud public n’est relié ici.

**Réponse correcte :** option 0 : Cloud privé
**Explication / Correction :** Privé = réservé à une seule organisation.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q23 [Choix unique] (Niveau 2)
*Thème : Changer la capacité*

**Question :** Une base de données manque de mémoire. On fait passer sa VM de 8 à 32 Go.
Comment s’appelle cette opération ?

**Options :**
- [ ] 0: Scale out : on ajoute des ressources
  - Out ajoute des machines ; ici, il n’y en a toujours qu’une.
- [x] 1: Scale up : la même machine devient plus puissante
- [ ] 2: Scale in : on concentre la mémoire
  - In retire des machines.
- [ ] 3: Scale down : la VM sera moins chargée
  - Down réduit la puissance de la machine.

**Réponse correcte :** option 1 : Scale up : la même machine devient plus puissante
**Explication / Correction :** Up : une machine plus puissante. Out : plus de machines.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q24 [Choix unique] (Niveau 2)
*Thème : Changer la capacité*

**Question :** Après les soldes, une boutique passe de six serveurs web à deux, du même modèle.
Comment s’appelle cette opération ?

**Options :**
- [ ] 0: Scale down : on réduit
  - Down réduit la taille d’une machine, pas leur nombre.
- [ ] 1: Scale out : on sort des serveurs
  - Out en ajoute.
- [ ] 2: Scale up : chaque serveur travaille plus
  - Up augmente la puissance d’une machine.
- [x] 3: Scale in : on retire des serveurs

**Réponse correcte :** option 3 : Scale in : on retire des serveurs
**Explication / Correction :** In : moins de machines. C’est l’inverse de out.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q25 [Choix unique] (Niveau 2)
*Thème : Changer la capacité*

**Question :** Un serveur de test est trop grand. On passe de 16 à 4 processeurs, sur le même serveur.
Comment s’appelle cette opération ?

**Options :**
- [x] 0: Scale down : la machine devient plus petite
- [ ] 1: Scale in : on retire des processeurs
  - In retire des machines entières.
- [ ] 2: Scale out : on libère de la place
  - Out ajoute des machines.
- [ ] 3: Scale up : on adapte la machine
  - Up la rend plus puissante.

**Réponse correcte :** option 0 : Scale down : la machine devient plus petite
**Explication / Correction :** Up et down changent la taille ; out et in changent le nombre.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q26 [Choix unique] (Niveau 2)
*Thème : Service géré*

**Question :** Une base de données passe d’une VM louée à un service géré.
Qui installe maintenant les correctifs du système d’exploitation ?

**Options :**
- [ ] 0: L’entreprise, comme avant
  - C’était vrai sur la VM, plus maintenant.
- [x] 1: Le fournisseur cloud
- [ ] 2: Personne : un service géré n’a pas de système
  - Il en a un, mais le client ne le voit pas.
- [ ] 3: L’éditeur du navigateur
  - Il n’a aucun rôle ici.

**Réponse correcte :** option 1 : Le fournisseur cloud
**Explication / Correction :** Un service géré transfère au fournisseur le système et son entretien.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q27 [Choix unique] (Niveau 2)
*Thème : Service géré*

**Question :** Une base gérée par le fournisseur est piratée : un employé avait publié son mot de passe sur un forum.
Qui devait éviter cet incident ?

**Options :**
- [ ] 0: Le fournisseur : la base est gérée
  - Il gère le service, pas les mots de passe du client.
- [ ] 1: Personne : le risque est normal
  - Un mot de passe se protège et se change.
- [x] 2: L’entreprise : elle gère ses accès
- [ ] 3: Le fournisseur : les disques sont à lui
  - Le problème vient d’un accès, pas du matériel.

**Réponse correcte :** option 2 : L’entreprise : elle gère ses accès
**Explication / Correction :** Même avec un service géré, les données et les accès restent au client.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q28 [Choix unique] (Niveau 2)
*Thème : Service géré*

**Question :** Un directeur dit : « Avec une base gérée, nous n’avons plus rien à faire. »
Que lui répondez-vous ?

**Options :**
- [ ] 0: Exact : c’est le but d’un service géré
  - Il reste toujours une part au client.
- [x] 1: Faux : il reste à protéger les données et à choisir qui y accède
- [ ] 2: Faux : il reste à réparer les disques
  - Le matériel est au fournisseur.
- [ ] 3: Faux : il reste à installer l’hyperviseur
  - L’hyperviseur est au fournisseur.

**Réponse correcte :** option 1 : Faux : il reste à protéger les données et à choisir qui y accède
**Explication / Correction :** Le fournisseur prend plus de tâches, jamais toutes.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q29 [Choix multiples] (Niveau 3)
*Thème : Responsabilités par modèle*

**Question :** Une équipe loue des machines virtuelles (IaaS).
Quelles tâches sont faites par le fournisseur ?
(plusieurs réponses)

**Options :**
- [x] 0: Remplacer un disque physique en panne
- [ ] 1: Installer les correctifs d’Ubuntu dans la VM
  - Le système invité est au client.
- [x] 2: Mettre à jour l’hyperviseur
- [x] 3: Surveiller l’accès au bâtiment
- [ ] 4: Choisir les mots de passe de l’application
  - Les accès sont au client.

**Réponse correcte :** Remplacer un disque physique en panne | Mettre à jour l’hyperviseur | Surveiller l’accès au bâtiment
**Explication / Correction :** En IaaS, le fournisseur gère tout ce qui est sous la VM : bâtiment, matériel, hyperviseur.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q30 [Choix multiples] (Niveau 3)
*Thème : Responsabilités par modèle*

**Question :** Une équipe dépose son code sur une plateforme gérée (PaaS).
Quelles tâches doit-elle encore faire elle-même ?
(plusieurs réponses)

**Options :**
- [x] 0: Corriger les failles de son propre code
- [ ] 1: Mettre à jour le système du serveur
  - En PaaS, le fournisseur s’en charge.
- [x] 2: Protéger ses données
- [x] 3: Gérer les comptes qui accèdent à l’application
- [ ] 4: Changer la mémoire du serveur physique
  - Le matériel est toujours au fournisseur.

**Réponse correcte :** Corriger les failles de son propre code | Protéger ses données | Gérer les comptes qui accèdent à l’application
**Explication / Correction :** En PaaS, le client garde son code, ses données et ses accès.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q31 [Associer] (Niveau 3)
*Thème : Reconnaître un modèle*

**Question :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Installer Debian sur un serveur loué à l’heure → **IaaS**
- Envoyer son projet Java ; la plateforme le lance → **PaaS**
- Remplir ses factures dans un logiciel en ligne → **SaaS**
- Relier la salle serveurs de l’usine à Azure → **Cloud hybride**
- Utiliser AWS et Google Cloud ensemble → **Multicloud**

**Explication / Correction :** IaaS, PaaS, SaaS : quel service ? Hybride, multicloud : où et chez qui ?

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q32 [Associer] (Niveau 3)
*Thème : Reconnaître un modèle*

**Question :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Partager une infrastructure ouverte à tous les clients → **Cloud public**
- Garder un cloud pour une seule banque → **Cloud privé**
- Régler soi-même le système d’une machine louée → **IaaS**
- Écrire à plusieurs un document dans le navigateur → **SaaS**
- Publier son code sans voir le serveur → **PaaS**

**Explication / Correction :** On demande soit le service rendu (IaaS, PaaS, SaaS), soit le lieu (public, privé).

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q33 [Associer] (Niveau 3)
*Thème : Virtualisation ou cloud ?*

**Question :** Dit-on surtout « virtualisation » ou surtout « cloud » ?
Le même choix peut servir plusieurs fois.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Proxmox VE fait tourner quatre VM sur un serveur → **Virtualisation**
- On paie seulement les minutes utilisées → **Cloud**
- Un étudiant lance Windows dans une fenêtre d’Ubuntu → **Virtualisation**
- Un client commande un serveur seul, à minuit → **Cloud**
- Des serveurs s’ajoutent seuls pendant un pic → **Cloud**

**Explication / Correction :** Partager une machine : virtualisation. Libre-service, élasticité, paiement à l’usage : cloud.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q34 [Associer] (Niveau 3)
*Thème : Virtualisation ou cloud ?*

**Question :** Dit-on surtout « virtualisation » ou surtout « cloud » ?
Le même choix peut servir plusieurs fois.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Un portail donne un serveur en deux minutes → **Cloud**
- ESXi isole deux systèmes sur le même matériel → **Virtualisation**
- La capacité diminue seule pendant la nuit → **Cloud**
- On donne 4 Go de mémoire à une VM locale → **Virtualisation**
- Le relevé du mois détaille la consommation → **Cloud**

**Explication / Correction :** Posez-vous la question : parle-t-on de la machine partagée, ou de la façon de la fournir ?

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q35 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Choisir un modèle de service*

**Question :** Une PME hésite entre une machine virtuelle louée, une plateforme de code et un logiciel en ligne.
1. En IaaS, qui installe et met à jour le système ?
2. En PaaS, que dépose le client ?
3. En SaaS, donnez un exemple de logiciel.
4. La PME n’a pas d’administrateur et veut publier son application Python : que choisit-elle ?

**Questions :**
1. En IaaS, qui installe et met à jour le système ?
2. En PaaS, que dépose le client ?
3. En SaaS, donnez un exemple de logiciel.
4. La PME n’a pas d’administrateur et veut publier son application Python : que choisit-elle ?

**Réponse rédigée :** 1. Le client (la PME). 2. Son code. 3. Une messagerie en ligne comme Gmail. 4. La PaaS : le système est géré par le fournisseur.

**Choix possibles (un seul par question) :**
- client, pme, entreprise, ellememe, soimeme, luimeme, utilisateur
- code, application, projet
- messagerie, gmail, office365, microsoft365, googledocs, googledrive, facturation, paie, crm, salesforce, zoom, teams, outlook, dropbox
- paas, plateforme

**Explication / Correction :** Plus on va vers le SaaS, moins on administre et moins on contrôle.

*Source : Séance 1 · Du Data Center au Cloud*
---

### Q36 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Expliquer les modèles de service*

**Question :** Expliquez à un ami, avec vos propres mots :
1. ce que l’on loue en IaaS ;
2. ce que l’on fait en PaaS ;
3. ce que l’on utilise en SaaS ;
4. comment choisir entre les trois.

**Questions :**
1. ce que l’on loue en IaaS ;
2. ce que l’on fait en PaaS ;
3. ce que l’on utilise en SaaS ;
4. comment choisir entre les trois.

**Réponse rédigée :** 1. Des machines virtuelles, sur lesquelles j’installe le système. 2. Je dépose mon code sur une plateforme prête. 3. Un logiciel complet dans le navigateur. 4. Selon ce que je veux administrer moi-même.

**Choix possibles (un seul par question) :**
- machinevirtuelle, vm, serveurvirtuel, serveursvirtuels, ec2, infrastructure, machinesvirtuelles
- code, application, deploie, deploy, plateforme
- messagerie, gmail, logiciel, navigateur, pretalemploi, office
- controle, gerer, administr, maitris, responsab, competence, besoin

**Explication / Correction :** Le bon réflexe : une phrase et un exemple par modèle, puis le critère de choix.

*Source : Séance 1 · Du Data Center au Cloud*
---

## Partie 2 : Virtualisation : hyperviseurs et machines virtuelles

*34 questions*

### Cas pratique : Les quatre postes du cabinet Zellij
- Le cabinet d’architectes utilise quatre machines avec des VM.
- La figure se lit du matériel (en bas) jusqu’aux VM (en haut).

### Cas pratique : Les machines du lycée Al Khawarizmi
- Le lycée a des postes d’élèves et des serveurs.
- Un serveur porte les VM des notes et des absences.

### Q1 [Choix unique] (Niveau 1)
*Thème : Hyperviseur*

**Question :** Deux VM partagent un serveur. La première plante ; la seconde continue normalement.
Quel composant assure cette isolation ?

**Options :**
- [ ] 0: Le disque virtuel
  - Il garde les fichiers d’une VM ; il n’isole rien.
- [ ] 1: Le système invité
  - Chaque VM a le sien ; c’est justement lui qui a planté.
- [x] 2: L’hyperviseur
- [ ] 3: La carte réseau
  - Elle relie les machines, elle ne les isole pas ainsi.

**Réponse correcte :** option 2 : L’hyperviseur
**Explication / Correction :** L’hyperviseur partage le matériel et isole les VM entre elles.

*Source : Introduction à la virtualisation*
---

### Q2 [Choix unique] (Niveau 1)
*Thème : Hyperviseur*

**Question :** Un serveur a 64 Go de mémoire. On crée une VM de 8 Go.
Quel composant lui donne cette mémoire ?

**Options :**
- [x] 0: L’hyperviseur
- [ ] 1: Le système invité de la VM
  - Il utilise la mémoire reçue ; il ne la distribue pas.
- [ ] 2: Le navigateur de l’administrateur
  - Il sert seulement à commander.
- [ ] 3: L’image ISO
  - Elle sert à installer un système.

**Réponse correcte :** option 0 : L’hyperviseur
**Explication / Correction :** L’hyperviseur attribue processeur, mémoire, disque et réseau à chaque VM.

*Source : Introduction à la virtualisation*
---

### Q3 [Choix unique] (Niveau 1)
*Thème : Hyperviseur*

**Question :** Vous expliquez la virtualisation à un ami.
Quelle définition de l’hyperviseur est exacte ?

**Options :**
- [ ] 0: Un serveur plus puissant que les autres
  - C’est un logiciel, pas une machine.
- [x] 1: Un logiciel qui crée des VM et leur partage le matériel
- [ ] 2: Un système installé dans chaque VM
  - C’est la définition du système invité.
- [ ] 3: Une copie de secours des VM
  - C’est une sauvegarde.

**Réponse correcte :** option 1 : Un logiciel qui crée des VM et leur partage le matériel
**Explication / Correction :** Hôte : la machine physique. Hyperviseur : le logiciel qui partage. Invité : le système de la VM.

*Source : Introduction à la virtualisation*
---

### Q4 [Choix unique] (Niveau 1)
*Thème : Choisir un outil*

**Question :** Une société reçoit un serveur vide pour porter ses VM de production.
Quel produit installez-vous ?

**Options :**
- [ ] 0: VirtualBox
  - Il demande d’abord un système hôte ; il convient à un poste personnel.
- [x] 1: Proxmox VE
- [ ] 2: VMware Workstation
  - C’est un type 2, fait pour un poste de travail.
- [ ] 3: Docker Hub
  - C’est un registre d’images de conteneurs.

**Réponse correcte :** option 1 : Proxmox VE
**Explication / Correction :** En production, on choisit un type 1, installé directement sur le matériel.

*Source : Introduction à la virtualisation*
---

### Q5 [Choix unique] (Niveau 1)
*Thème : Choisir un outil*

**Question :** Yassine a un PC portable sous Ubuntu. Il veut tester Windows dans une fenêtre, sans perdre Ubuntu.
Quel produit doit-il installer ?

**Options :**
- [ ] 0: VMware ESXi
  - Il s’installe à la place d’Ubuntu.
- [ ] 1: Proxmox VE
  - Il s’installe à la place d’Ubuntu.
- [ ] 2: Amazon EC2
  - C’est un service en ligne, pas un programme à installer.
- [x] 3: VirtualBox

**Réponse correcte :** option 3 : VirtualBox
**Explication / Correction :** Un type 2 s’installe comme un programme et garde le système présent.

*Source : Introduction à la virtualisation*
---

### Q6 [Choix unique] (Niveau 1)
*Thème : Choisir un outil*

**Question :** Un technicien installe VMware ESXi sur un PC qui contient Windows et des fichiers importants.
Que risque-t-il ?

**Options :**
- [x] 0: ESXi remplace Windows : les fichiers peuvent être perdus
- [ ] 1: Rien : ESXi s’ouvre dans une fenêtre de Windows
  - C’est le cas de VMware Workstation ou de VirtualBox.
- [ ] 2: ESXi devient une VM de Windows
  - Il s’installe directement sur le matériel.
- [ ] 3: Windows devient plus rapide
  - Windows n’est plus là.

**Réponse correcte :** option 0 : ESXi remplace Windows : les fichiers peuvent être perdus
**Explication / Correction :** ESXi et Proxmox VE sont des type 1 : ils prennent la place du système.

*Source : Introduction à la virtualisation*
---

### Q7 [Vrai ou faux] (Niveau 1)
*Thème : Système invité*

**Question :** Un étudiant affirme : « Toutes les VM d’un même hôte doivent avoir le même système. »
Vrai ou faux ?

**Réponse correcte :** Faux

**Explication / Correction :** Chaque VM a son propre système invité : Windows, Ubuntu et Debian peuvent cohabiter.

*Source : Introduction à la virtualisation*
---

### Q8 [Vrai ou faux] (Niveau 1)
*Thème : Système invité*

**Question :** Un hôte porte une VM Ubuntu et une VM Windows. On affirme : « Mettre à jour Ubuntu met aussi à jour Windows. »
Vrai ou faux ?

**Réponse correcte :** Faux

**Explication / Correction :** Les deux systèmes sont séparés : chacun doit être mis à jour.

*Source : Introduction à la virtualisation*
---

### Q9 [Vrai ou faux] (Niveau 1)
*Thème : Système invité*

**Question :** Un PC sous Windows utilise VirtualBox. On affirme : « Une VM Debian et une VM Windows 10 peuvent y fonctionner en même temps. »
Vrai ou faux ?

**Réponse correcte :** Vrai

**Explication / Correction :** Oui, tant que le PC a assez de mémoire et de processeur.

*Source : Introduction à la virtualisation*
---

### Q10 [Question directe] (Niveau 2)
*Thème : Modes réseau*

**Question :** À la maison, votre box donne des adresses en 192.168.1.x. Votre VM doit recevoir la sienne, et votre imprimante doit la voir.
Quel mode réseau choisissez-vous dans VirtualBox ?

**Réponse correcte :** L’accès par pont (bridged)
**Autres formes acceptées :** pont, bridge, bridged

**Explication / Correction :** En pont, la VM est une machine du réseau comme les autres.

*Source : Introduction à la virtualisation*
---

### Q11 [Question directe] (Niveau 2)
*Thème : Modes réseau*

**Question :** Votre VM doit seulement télécharger des mises à jour sur Internet. Personne ne doit pouvoir la joindre depuis le réseau.
Quel mode réseau choisissez-vous dans VirtualBox ? (trois lettres)

**Réponse correcte :** NAT
**Autres formes acceptées :** NAT

**Explication / Correction :** En NAT, la VM sort grâce à l’adresse de l’hôte et reste cachée derrière lui.

*Source : Introduction à la virtualisation*
---

### Q12 [Question directe] (Niveau 2)
*Thème : Modes réseau*

**Question :** Une VM a l’adresse 10.0.2.15 et va sur Internet, mais aucun poste de la salle ne peut la joindre.
Dans quel mode réseau est-elle ? (trois lettres)

**Réponse correcte :** NAT
**Autres formes acceptées :** NAT

**Explication / Correction :** 10.0.2.15 est l’adresse habituelle d’une VM VirtualBox en NAT.

*Source : Introduction à la virtualisation*
---

### Q13 [Choix unique] (Niveau 2)
*Thème : Réseau NAT*

**Question :** Votre VM est en NAT. Vous voulez que vos camarades ouvrent son site, sans changer de mode réseau.
Que faites-vous ?

**Options :**
- [ ] 0: Ajouter de la mémoire à la VM
  - La mémoire ne change pas l’accès réseau.
- [ ] 1: Donner Internet à la VM
  - Elle l’a déjà en NAT.
- [x] 2: Ajouter une redirection de port sur le PC hôte
- [ ] 3: Prendre un snapshot
  - Il ne change rien au réseau.

**Réponse correcte :** option 2 : Ajouter une redirection de port sur le PC hôte
**Explication / Correction :** Exemple : le port 8080 du PC est redirigé vers le port 80 de la VM.

*Source : Introduction à la virtualisation*
---

### Q14 [Choix unique] (Niveau 2)
*Thème : Réseau NAT*

**Question :** Vous passez une VM du mode NAT au mode pont.
Qu’est-ce qui change ?

**Options :**
- [ ] 0: Elle perd l’accès à Internet
  - Elle le garde, par le réseau local.
- [x] 1: Elle reçoit une adresse du réseau local et devient joignable
- [ ] 2: Elle change de système invité
  - Le réseau ne touche pas au système.
- [ ] 3: Elle partage l’adresse du PC
  - C’est le principe du NAT.

**Réponse correcte :** option 1 : Elle reçoit une adresse du réseau local et devient joignable
**Explication / Correction :** Pont : la VM est visible sur le réseau. NAT : elle est cachée derrière l’hôte.

*Source : Introduction à la virtualisation*
---

### Q15 [Choix unique] (Niveau 2)
*Thème : Réseau NAT*

**Question :** Une VM en NAT ouvre des sites Internet, mais un camarade ne peut pas la joindre.
Pourquoi ?

**Options :**
- [ ] 0: Le site du camarade est en panne
  - Le problème est l’entrée vers la VM.
- [ ] 1: La VM n’a pas de carte réseau
  - Elle sort sur Internet : elle en a une.
- [ ] 2: La VM n’a pas assez de processeurs
  - Cela la ralentirait, sans la cacher.
- [x] 3: Le NAT laisse sortir la VM, mais personne n’entre sans redirection

**Réponse correcte :** option 3 : Le NAT laisse sortir la VM, mais personne n’entre sans redirection
**Explication / Correction :** Sortir et entrer sont deux choses différentes : le NAT ne permet que la sortie.

*Source : Introduction à la virtualisation*
---

### Q16 [Choix unique] (Niveau 2)
*Thème : VM lentes*

**Question :** Un hôte a 32 Go de mémoire. Ses VM en demandent 48 au total. Tout devient lent.
Quelle est la cause ?

**Options :**
- [x] 0: Les VM demandent plus que ce que possède l’hôte
- [ ] 1: Les VM n’ont pas le même système
  - Des systèmes différents cohabitent sans problème.
- [ ] 2: Le mode réseau est mauvais
  - Le réseau ne consomme pas la mémoire.
- [ ] 3: Il manque un snapshot
  - Un snapshot n’accélère rien.

**Réponse correcte :** option 0 : Les VM demandent plus que ce que possède l’hôte
**Explication / Correction :** C’est la contention : trop de demande pour une capacité physique limitée.

*Source : Introduction à la virtualisation*
---

### Q17 [Choix unique] (Niveau 2)
*Thème : VM lentes*

**Question :** Une VM lance un gros calcul. Les autres VM du même hôte ralentissent aussitôt.
Pourquoi ?

**Options :**
- [ ] 0: Les VM partagent le même système invité
  - Chacune a le sien.
- [x] 1: Les VM partagent le même processeur physique
- [ ] 2: Le calcul modifie les fichiers des autres VM
  - L’hyperviseur les isole.
- [ ] 3: Les VM ont toutes la même adresse
  - Chacune a la sienne.

**Réponse correcte :** option 1 : Les VM partagent le même processeur physique
**Explication / Correction :** Isolées, mais pas illimitées : les VM se partagent le matériel de l’hôte.

*Source : Introduction à la virtualisation*
---

### Q18 [Choix unique] (Niveau 2)
*Thème : VM lentes*

**Question :** Le processeur d’un hôte reste à 100 % depuis une semaine. Un second hôte est presque vide.
Quelle action règle le problème ?

**Options :**
- [ ] 0: Créer une VM de plus sur le premier hôte
  - Cela aggrave la situation.
- [ ] 1: Changer le mode réseau des VM
  - Le réseau n’est pas en cause.
- [x] 2: Déplacer une partie des VM vers le second hôte
- [ ] 3: Donner plus de processeurs virtuels à chaque VM
  - Le processeur physique ne grandit pas.

**Réponse correcte :** option 2 : Déplacer une partie des VM vers le second hôte
**Explication / Correction :** On répartit la charge : la capacité physique est la vraie limite.

*Source : Introduction à la virtualisation*
---

### Q19 [Choix unique] (Niveau 2)
*Thème : Déplacer une VM*

**Question :** Une VM de test peut être arrêtée ce soir. Vous l’éteignez, vous la déplacez, puis vous la rallumez ailleurs.
Que faites-vous ?

**Options :**
- [ ] 0: Une migration à chaud
  - À chaud, la VM reste allumée.
- [x] 1: Une migration à froid
- [ ] 2: Un snapshot
  - Il reste sur le même hôte.
- [ ] 3: Un scale out
  - Aucune machine n’est ajoutée.

**Réponse correcte :** option 1 : Une migration à froid
**Explication / Correction :** À froid : la VM est arrêtée pendant le déplacement.

*Source : Introduction à la virtualisation*
---

### Q20 [Choix unique] (Niveau 2)
*Thème : Déplacer une VM*

**Question :** Un hôte est trop chargé à 11 h. La VM de la caisse ne doit pas s’arrêter. Un second hôte compatible est libre.
Que faites-vous ?

**Options :**
- [ ] 0: Une migration à froid
  - La caisse s’arrêterait.
- [ ] 1: Une restauration de sauvegarde
  - On perdrait les ventes récentes.
- [ ] 2: Un redémarrage de l’hôte
  - Toutes les VM s’arrêteraient.
- [x] 3: Une migration à chaud

**Réponse correcte :** option 3 : Une migration à chaud
**Explication / Correction :** La migration à chaud déplace la VM pendant qu’elle fonctionne.

*Source : Introduction à la virtualisation*
---

### Q21 [Choix unique] (Niveau 2)
*Thème : Déplacer une VM*

**Question :** Vous préparez une migration à chaud.
De quoi avez-vous absolument besoin ?

**Options :**
- [x] 0: D’un second hôte compatible et allumé
- [ ] 1: D’une VM éteinte
  - C’est la migration à froid.
- [ ] 2: D’une clé USB
  - Le déplacement se fait par le réseau.
- [ ] 3: D’un second système invité
  - La VM garde le sien.

**Réponse correcte :** option 0 : D’un second hôte compatible et allumé
**Explication / Correction :** La VM doit avoir un endroit où aller, capable de la faire tourner.

*Source : Introduction à la virtualisation*
---

### Q22 [Choix unique] (Niveau 3)
*Thème : Snapshot*

**Question :** À 8 h, on prend un snapshot d’une VM. Jusqu’à 11 h, on y saisit des notes. À 11 h, on revient au snapshot.
Aucune autre copie n’existe. Que deviennent les notes ?

**Options :**
- [ ] 0: Elles restent : seuls les logiciels reviennent en arrière
  - Tout le disque revient à l’état de 8 h.
- [x] 1: Elles sont perdues : la VM revient à l’état de 8 h
- [ ] 2: Elles sont dans le snapshot
  - Il a été pris avant la saisie.
- [ ] 3: Elles sont sur les autres VM
  - Les VM sont isolées.

**Réponse correcte :** option 1 : Elles sont perdues : la VM revient à l’état de 8 h
**Explication / Correction :** Le retour arrière efface tout ce qui a été écrit après le snapshot.

*Source : Introduction à la virtualisation*
---

### Q23 [Choix unique] (Niveau 3)
*Thème : Snapshot*

**Question :** Une VM a dix snapshots, tous rangés sur le disque de l’hôte. Ce disque tombe en panne. Aucune sauvegarde n’existe.
Que peut-on récupérer ?

**Options :**
- [ ] 0: Le dernier snapshot
  - Il était sur le même disque.
- [ ] 1: Les dix snapshots
  - Ils ont disparu avec le disque.
- [x] 2: Rien : les snapshots étaient sur le disque perdu
- [ ] 3: Le système, mais pas les données
  - Tout était sur le même disque.

**Réponse correcte :** option 2 : Rien : les snapshots étaient sur le disque perdu
**Explication / Correction :** Un snapshot n’est pas une sauvegarde : il faut une copie hors de l’hôte.

*Source : Introduction à la virtualisation*
---

### Q24 [Choix unique] (Niveau 3)
*Thème : Snapshot*

**Question :** Vous allez installer une mise à jour risquée dans une VM.
Quelle préparation est la meilleure ?

**Options :**
- [ ] 0: Un snapshot seulement
  - Il ne protège pas d’une panne de l’hôte.
- [ ] 1: Rien : une VM ne tombe jamais en panne
  - Une mise à jour peut la bloquer.
- [ ] 2: Une migration à chaud
  - Déplacer la VM ne permet pas de revenir en arrière.
- [x] 3: Une sauvegarde hors de l’hôte, puis un snapshot

**Réponse correcte :** option 3 : Une sauvegarde hors de l’hôte, puis un snapshot
**Explication / Correction :** Snapshot : retour rapide. Sauvegarde : protection contre la perte de l’hôte.

*Source : Introduction à la virtualisation*
---

### Q25 [Choix multiples] (Niveau 3)
*Thème : Regrouper des serveurs*

**Question :** Une usine a regroupé quinze serveurs sur un seul hôte.
Quelles affirmations sont exactes ?
(plusieurs réponses)

**Options :**
- [x] 0: Une panne de l’hôte arrête les quinze VM
- [x] 1: L’usine consomme moins d’électricité
- [ ] 2: Les quinze systèmes n’ont plus besoin de mises à jour
  - Chaque système invité doit rester à jour.
- [x] 3: Un second hôte réduit le risque d’arrêt
- [ ] 4: Les snapshots remplacent les sauvegardes
  - Ils restent sur l’hôte.

**Réponse correcte :** Une panne de l’hôte arrête les quinze VM | L’usine consomme moins d’électricité | Un second hôte réduit le risque d’arrêt
**Explication / Correction :** Regrouper fait des économies, mais crée un point unique de panne.

*Source : Introduction à la virtualisation*
---

### Q26 [Choix multiples] (Niveau 3)
*Thème : Regrouper des serveurs*

**Question :** Avant de regrouper dix serveurs en VM, vous préparez le projet.
Quelles actions sont utiles ?
(plusieurs réponses)

**Options :**
- [x] 0: Mesurer le processeur et la mémoire réellement utilisés
- [x] 1: Prévoir des sauvegardes sur un autre site
- [ ] 2: Donner toute la mémoire de l’hôte aux VM
  - Il faut en garder pour l’hôte.
- [x] 3: Tester la restauration d’une VM
- [ ] 4: Choisir l’hôte le moins cher sans mesurer
  - On risque un hôte trop petit.

**Réponse correcte :** Mesurer le processeur et la mémoire réellement utilisés | Prévoir des sauvegardes sur un autre site | Tester la restauration d’une VM
**Explication / Correction :** Mesurer, prévoir la panne, tester la reprise.

*Source : Introduction à la virtualisation*
---

### Q27 [Associer] (Niveau 3)
*Thème : Techniques de virtualisation*

**Question :** Lisez chaque description, puis choisissez la technique.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- ESXi s’installe sur un serveur vide → **Hyperviseur de type 1**
- VirtualBox s’ouvre comme un programme de Windows → **Hyperviseur de type 2**
- Dix applications utilisent un seul noyau Linux → **Conteneurisation**
- Windows est installé tel quel dans la VM → **Virtualisation complète**
- Le noyau invité a été adapté pour parler à l’hyperviseur → **Paravirtualisation**

**Explication / Correction :** Trois questions : où est l’hyperviseur ? l’invité est-il modifié ? le noyau est-il partagé ?

*Source : Introduction à la virtualisation*
---

### Q28 [Associer] (Niveau 3)
*Thème : Techniques de virtualisation*

**Question :** Lisez chaque exemple, puis choisissez la technique.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Le système invité ignore qu’il est virtualisé → **Virtualisation complète**
- Le système invité sait qu’il est virtualisé et coopère → **Paravirtualisation**
- Docker lance une application en une seconde → **Conteneurisation**
- Proxmox VE démarre à la place d’un système classique → **Hyperviseur de type 1**
- Si Windows s’arrête, l’hyperviseur s’arrête aussi → **Hyperviseur de type 2**

**Explication / Correction :** Complète : invité non modifié. Paravirtualisation : invité qui coopère. Conteneur : noyau partagé.

*Source : Introduction à la virtualisation*
---

### Q29 [Associer] (Niveau 3)
*Thème : Type 1 ou type 2 ?*

**Question :** Regardez les couches. Quel type d’hyperviseur chaque poste utilise-t-il ?
Le même choix peut servir plusieurs fois.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Poste 1 → **Type 1 (bare metal)**
- Poste 2 → **Type 2 (hébergé)**
- Poste 3 → **Type 2 (hébergé)**
- Poste 4 → **Type 1 (bare metal)**

**Explication / Correction :** Un système entre le matériel et l’hyperviseur ? Oui : type 2. Non : type 1.

*Source : Introduction à la virtualisation*
---

### Q30 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Dépendance au système hôte*

**Question :** Le poste 3 redémarre pour une mise à jour de Windows 10.
1. Que devient la VM Debian ?
2. Pourquoi les postes 1 et 4 n’ont-ils pas ce problème ?

**Questions :**
1. Que devient la VM Debian ?
2. Pourquoi les postes 1 et 4 n’ont-ils pas ce problème ?

**Réponse rédigée :** 1. Elle s’arrête avec Windows. 2. Leur hyperviseur est installé directement sur le matériel (type 1).

**Choix possibles (un seul par question) :**
- arret, interromp, coup, eteint, tombe, redemarr, indisponib
- directement, surlemateriel, type1, baremetal, passeos, sanswindows, sanssysteme, pasdesysteme, aucunsysteme, natif, pasdos, sansos, pasdewindows

**Explication / Correction :** En type 2, la VM dépend du système hôte.

*Source : Introduction à la virtualisation*
---

### Q31 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Choisir l’hyperviseur*

**Question :** Le cabinet achète un serveur vide pour huit VM, utilisées toute la journée.
1. Quel produit installez-vous ?
2. De quel type est-il, et où s’installe-t-il ?
3. Que se passe-t-il si ce serveur unique tombe en panne ?
4. Que prévoyez-vous contre ce risque ?

**Questions :**
1. Quel produit installez-vous ?
2. De quel type est-il, et où s’installe-t-il ?
3. Que se passe-t-il si ce serveur unique tombe en panne ?
4. Que prévoyez-vous contre ce risque ?

**Réponse rédigée :** 1. Proxmox VE. 2. Type 1, directement sur le matériel. 3. Les huit VM s’arrêtent. 4. Un second hôte et des sauvegardes testées.

**Choix possibles (un seul par question) :**
- proxmox, esxi, hyperv, kvm, xen
- type1, baremetal, directement, natif
- arret, tombe, perdu, indisponib, toutes, pointunique, 8vm, huitvm
- second, deuxieme, autrehote, autreserveur, sauvegard, redond, cluster, replic

**Explication / Correction :** Produit, type, risque, parade : quatre phrases courtes suffisent.

*Source : Introduction à la virtualisation*
---

### Q32 [Associer] (Niveau 3)
*Thème : Type 1 ou type 2 ?*

**Question :** Regardez les couches. Quel type d’hyperviseur chaque machine utilise-t-elle ?
Le même choix peut servir plusieurs fois.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- PC élève → **Type 2 (hébergé)**
- PC professeur → **Type 2 (hébergé)**
- Serveur notes → **Type 1 (bare metal)**
- Serveur tests → **Type 1 (bare metal)**

**Explication / Correction :** Le système hôte est la clé : s’il existe sous l’hyperviseur, c’est un type 2.

*Source : Introduction à la virtualisation*
---

### Q33 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Dépendance au système hôte*

**Question :** Un élève dit : « Sur mon PC, si Windows 11 plante, ma VM Ubuntu continue. »
1. A-t-il raison ?
2. Expliquez pourquoi.

**Questions :**
1. A-t-il raison ?
2. Expliquez pourquoi.

**Réponse rédigée :** 1. Non, la VM s’arrête aussi. 2. VirtualBox est un programme de Windows : il dépend de lui (type 2).

**Choix possibles (un seul par question) :**
- non, faux, tort, pasraison, sarret
- depend, audessus, surwindows, danswindows, hote, type2, heberg, besoinde, programme

**Explication / Correction :** Commencez par Oui ou Non, puis donnez la raison visible sur la figure.

*Source : Introduction à la virtualisation*
---

### Q34 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Choisir l’hyperviseur*

**Question :** Un collègue veut mettre les VM des notes dans VirtualBox, sur un PC sous Windows.
1. Quel type d’hyperviseur est VirtualBox ?
2. Donnez un risque de ce choix en production.
3. Quel produit gardez-vous à la place ?
4. Le serveur des notes est unique : que faut-il ajouter ?

**Questions :**
1. Quel type d’hyperviseur est VirtualBox ?
2. Donnez un risque de ce choix en production.
3. Quel produit gardez-vous à la place ?
4. Le serveur des notes est unique : que faut-il ajouter ?

**Réponse rédigée :** 1. Type 2. 2. Si Windows plante ou redémarre, les VM s’arrêtent. 3. Proxmox VE. 4. Un second hôte et des sauvegardes ailleurs.

**Choix possibles (un seul par question) :**
- type2, heberg
- depend, plante, windows, redemarr, arret, panne, moinsperformant, performance, lent, stab
- proxmox, esxi, type1, hyperv
- second, deuxieme, sauvegard, redond, cluster, autrehote, autreserveur, replic

**Explication / Correction :** Un type 2 convient aux tests ; un type 1 convient à la production.

*Source : Introduction à la virtualisation*
---

## Partie 3 : Docker : les bases

*33 questions*

### Cas pratique : Le club qui a perdu ses membres
- Un club de sport utilise deux conteneurs : un site et une base.
- Jeudi, on installe une nouvelle version de la base. La liste des membres est vide.

### Cas pratique : Le journal en ligne qui garde ses articles
- Un journal utilise un site et une base, dans deux conteneurs.
- Lundi, la base est supprimée puis recréée : les articles sont toujours là.

### Q1 [Choix unique] (Niveau 1)
*Thème : Image et conteneurs*

**Question :** Vous lancez deux conteneurs avec la même image. Vous créez un fichier dans le premier.
Que voit le second ?

**Options :**
- [ ] 0: Le même fichier : ils partagent l’image
  - L’image est en lecture seule ; chacun écrit dans sa propre couche.
- [x] 1: Rien : chaque conteneur a ses propres fichiers
- [ ] 2: Une erreur : l’image est modifiée
  - L’image ne change jamais.
- [ ] 3: Le fichier, après un redémarrage
  - Redémarrer ne partage pas les fichiers.

**Réponse correcte :** option 1 : Rien : chaque conteneur a ses propres fichiers
**Explication / Correction :** L’image est un modèle commun ; chaque conteneur a sa vie et ses fichiers.

*Source : Docker, de la découverte à la maîtrise*
---

### Q2 [Choix unique] (Niveau 1)
*Thème : Image et conteneurs*

**Question :** Vous modifiez un fichier dans un conteneur. Vous lancez ensuite un nouveau conteneur avec la même image.
Que contient-il ?

**Options :**
- [ ] 0: Le fichier modifié
  - La modification est restée dans le premier conteneur.
- [ ] 1: Aucun fichier
  - Il contient ceux de l’image.
- [x] 2: Le fichier d’origine, celui de l’image
- [ ] 3: Les deux versions
  - L’image n’en contient qu’une.

**Réponse correcte :** option 2 : Le fichier d’origine, celui de l’image
**Explication / Correction :** Modifier un conteneur ne modifie pas l’image.

*Source : Docker, de la découverte à la maîtrise*
---

### Q3 [Choix unique] (Niveau 1)
*Thème : Image et conteneurs*

**Question :** Vous téléchargez une image avec docker pull.
Que se passe-t-il ensuite ?

**Options :**
- [ ] 0: Un conteneur démarre
  - Il faut docker run.
- [ ] 1: Un volume est créé
  - pull ne crée aucun volume.
- [ ] 2: Le site est en ligne
  - Rien ne fonctionne encore.
- [x] 3: Rien ne démarre : l’image est seulement disponible

**Réponse correcte :** option 3 : Rien ne démarre : l’image est seulement disponible
**Explication / Correction :** pull télécharge le modèle ; run crée et démarre un conteneur.

*Source : Docker, de la découverte à la maîtrise*
---

### Q4 [Vrai ou faux] (Niveau 1)
*Thème : Cycle de vie*

**Question :** Un étudiant tape docker rm -f app, puis relance un conteneur avec la même image. Il affirme : « Les fichiers créés dans l’ancien conteneur sont revenus. »
Vrai ou faux ?

**Réponse correcte :** Faux

**Explication / Correction :** rm supprime le conteneur et ses fichiers. Le nouveau repart de l’image.

*Source : Docker, de la découverte à la maîtrise*
---

### Q5 [Vrai ou faux] (Niveau 1)
*Thème : Cycle de vie*

**Question :** Un collègue affirme : « docker stop supprime le conteneur. »
Vrai ou faux ?

**Réponse correcte :** Faux

**Explication / Correction :** stop l’arrête seulement. On peut le relancer avec docker start.

*Source : Docker, de la découverte à la maîtrise*
---

### Q6 [Vrai ou faux] (Niveau 1)
*Thème : Cycle de vie*

**Question :** Un conteneur est arrêté, mais pas supprimé. On affirme : « docker ps -a le montre encore. »
Vrai ou faux ?

**Réponse correcte :** Vrai

**Explication / Correction :** docker ps montre les conteneurs en marche ; l’option -a ajoute ceux qui sont arrêtés.

*Source : Docker, de la découverte à la maîtrise*
---

### Q7 [Question directe] (Niveau 1)
*Thème : Ports*

**Contexte :** Le conteneur est lancé avec la commande docker run de la figure.

**Figure :** `dk1`

**Question :** Quel numéro de port le client écrit-il dans son navigateur ? (un nombre)

**Réponse correcte :** 9090
**Autres formes acceptées :** 9090

**Explication / Correction :** Dans 9090:80, le premier nombre est le port de la machine, le second celui du conteneur.

*Source : Docker, de la découverte à la maîtrise*
---

### Q8 [Question directe] (Niveau 1)
*Thème : Ports*

**Contexte :** Le conteneur est lancé avec la commande docker run de la figure.

**Figure :** `dk2`

**Question :** Sur quel port nginx écoute-t-il à l’intérieur du conteneur ? (un nombre)

**Réponse correcte :** 80
**Autres formes acceptées :** 80, port 80, le port 80

**Explication / Correction :** Machine à gauche, conteneur à droite : 8070 dehors, 80 dedans.

*Source : Docker, de la découverte à la maîtrise*
---

### Q9 [Question directe] (Niveau 1)
*Thème : Ports*

**Question :** On lance : docker run -d -p 3000:5000 api:1.0
Quel numéro de port le visiteur écrit-il dans son navigateur ? (un nombre)

**Réponse correcte :** 3000
**Autres formes acceptées :** 3000

**Explication / Correction :** -p MACHINE:CONTENEUR : le visiteur utilise toujours le premier nombre.

*Source : Docker, de la découverte à la maîtrise*
---

### Q10 [Choix unique] (Niveau 1)
*Thème : Lire docker compose ps*

**Contexte :** Un élève essaie d’ouvrir chaque service depuis son téléphone.

**Figure :** `ps1`

**Question :** Quel service peut-il ouvrir ?

**Options :**
- [ ] 0: menu : il est à l’état « Up »
  - Son port 3000 reste interne.
- [ ] 1: site et menu : les deux fonctionnent
  - Fonctionner ne suffit pas : il faut un port publié.
- [x] 2: site : son port 80 est publié sur 8090
- [ ] 3: base : elle contient les menus
  - Elle est arrêtée et son port n’est pas publié.

**Réponse correcte :** option 2 : site : son port 80 est publié sur 8090
**Explication / Correction :** Cherchez la flèche -> : seul site a un port publié sur la machine.

*Source : Docker, de la découverte à la maîtrise*
---

### Q11 [Choix unique] (Niveau 1)
*Thème : Lire docker compose ps*

**Contexte :** Un parent veut ouvrir le site de la cantine depuis chez lui.

**Figure :** `ps1`

**Question :** Quelle adresse doit-il écrire ?

**Options :**
- [ ] 0: http://serveur:80
  - 80 est le port dans le conteneur.
- [x] 1: http://serveur:8090
- [ ] 2: http://serveur:3000
  - C’est le port interne du service menu.
- [ ] 3: http://site
  - Ce nom n’existe que dans le réseau Docker.

**Réponse correcte :** option 1 : http://serveur:8090
**Explication / Correction :** 0.0.0.0:8090->80 : la machine écoute sur 8090.

*Source : Docker, de la découverte à la maîtrise*
---

### Q12 [Choix unique] (Niveau 1)
*Thème : Lire docker compose ps*

**Contexte :** Un visiteur essaie de se connecter à la base depuis un autre ordinateur.

**Figure :** `ps2`

**Question :** Pourquoi échoue-t-il ?

**Options :**
- [ ] 0: La base est arrêtée
  - Elle est « Up ».
- [ ] 1: MySQL n’utilise pas de port
  - Il utilise le port 3306.
- [x] 2: Le port 3306 n’est pas publié sur la machine
- [ ] 3: Le port 80 est déjà pris
  - Cela ne concerne pas la base.

**Réponse correcte :** option 2 : Le port 3306 n’est pas publié sur la machine
**Explication / Correction :** 3306/tcp sans flèche : le port est joignable seulement par les autres conteneurs. Pour une base, c’est une bonne chose.

*Source : Docker, de la découverte à la maîtrise*
---

### Q13 [Choix unique] (Niveau 1)
*Thème : Dockerfile*

**Contexte :** L’image est construite et lancée. Un développeur modifie ensuite menu.py sur son PC.

**Figure :** `dk1`

**Question :** Il redémarre le conteneur avec docker restart. Quelle version s’exécute ?

**Options :**
- [ ] 0: La nouvelle : restart relit le dossier app/
  - restart relance le même conteneur, sans rien copier.
- [x] 1: L’ancienne : la copie date du build
- [ ] 2: La nouvelle : FROM met le code à jour
  - FROM choisit seulement l’image de départ.
- [ ] 3: Aucune : l’image est bloquée
  - L’image fonctionne toujours, avec l’ancien code.

**Réponse correcte :** option 1 : L’ancienne : la copie date du build
**Explication / Correction :** Après un changement : docker build, puis un nouveau conteneur.

*Source : Docker, de la découverte à la maîtrise*
---

### Q14 [Choix unique] (Niveau 1)
*Thème : Dockerfile*

**Contexte :** L’image est construite et lancée. Une élève corrige ensuite accueil.html dans pages/.

**Figure :** `dk2`

**Question :** Que doit-elle faire pour que les visiteurs voient la nouvelle page ?

**Options :**
- [ ] 0: Recharger la page deux fois
  - Le conteneur contient toujours l’ancienne page.
- [ ] 1: Changer le port publié
  - Le port ne change pas le contenu.
- [x] 2: Reconstruire l’image, puis lancer un nouveau conteneur
- [ ] 3: Modifier la ligne EXPOSE
  - Elle documente seulement le port.

**Réponse correcte :** option 2 : Reconstruire l’image, puis lancer un nouveau conteneur
**Explication / Correction :** COPY s’exécute au moment du build : il faut donc refaire le build.

*Source : Docker, de la découverte à la maîtrise*
---

### Q15 [Choix unique] (Niveau 1)
*Thème : Dockerfile*

**Contexte :** Vous lisez le Dockerfile du site du club.

**Figure :** `dk2`

**Question :** À quoi sert la première ligne du Dockerfile ?

**Options :**
- [x] 0: À choisir l’image de départ
- [ ] 1: À démarrer le conteneur
  - C’est le rôle de docker run.
- [ ] 2: À publier le port 80
  - C’est le rôle de l’option -p.
- [ ] 3: À envoyer l’image au registre
  - C’est le rôle de docker push.

**Réponse correcte :** option 0 : À choisir l’image de départ
**Explication / Correction :** FROM donne la base : ici, nginx est déjà installé.

*Source : Docker, de la découverte à la maîtrise*
---

### Q16 [Choix unique] (Niveau 2)
*Thème : Diagnostic*

**Contexte :** La base de la cantine s’est arrêtée. Vous cherchez la cause.

**Figure :** `ps1`

**Question :** Quelle commande tapez-vous en premier ?

**Options :**
- [x] 0: docker compose logs base
- [ ] 1: docker compose up -d --build
  - On relance sans connaître la cause.
- [ ] 2: docker compose down -v
  - On supprimerait aussi les données.
- [ ] 3: docker pull mariadb:11
  - L’image est déjà là.

**Réponse correcte :** option 0 : docker compose logs base
**Explication / Correction :** Les journaux expliquent pourquoi le service s’est arrêté.

*Source : Docker, de la découverte à la maîtrise*
---

### Q17 [Choix unique] (Niveau 2)
*Thème : Diagnostic*

**Contexte :** La carte s’affiche, mais sans horaires. Vous cherchez la cause.

**Figure :** `ps2`

**Question :** Quelle commande tapez-vous en premier ?

**Options :**
- [ ] 0: docker compose restart carte
  - carte fonctionne.
- [ ] 1: docker compose logs base
  - La base fonctionne ; ce n’est pas elle qui est arrêtée.
- [ ] 2: docker compose down
  - On arrêterait aussi ce qui marche.
- [x] 3: docker compose logs horaires

**Réponse correcte :** option 3 : docker compose logs horaires
**Explication / Correction :** Repérez d’abord le service arrêté (Exited), puis lisez ses journaux.

*Source : Docker, de la découverte à la maîtrise*
---

### Q18 [Choix unique] (Niveau 2)
*Thème : Diagnostic*

**Question :** Vous lancez un conteneur nommé blog. docker ps ne le montre pas.
Quelle suite de commandes explique le problème ?

**Options :**
- [ ] 0: docker rm blog, puis docker run
  - On efface la preuve.
- [x] 1: docker ps -a, puis docker logs blog
- [ ] 2: docker pull, puis docker build
  - On refait l’image sans savoir pourquoi.
- [ ] 3: docker stop blog, puis docker start blog
  - On relance sans comprendre.

**Réponse correcte :** option 1 : docker ps -a, puis docker logs blog
**Explication / Correction :** ps -a montre qu’il s’est arrêté ; logs dit pourquoi.

*Source : Docker, de la découverte à la maîtrise*
---

### Q19 [Choix unique] (Niveau 2)
*Thème : Montage de dossier*

**Contexte :** Omar corrige article.html sur son PC et enregistre. Il ne tape aucune commande.

**Figure :** `mt1`

**Question :** Que voit un visiteur qui recharge la page ?

**Options :**
- [ ] 0: L’ancien article : il faut un build
  - Aucun fichier n’a été copié dans une image.
- [ ] 1: L’ancien article : il faut un restart
  - nginx lit le fichier à chaque visite.
- [x] 2: Le nouvel article : le dossier est monté dans le conteneur
- [ ] 3: Une page vide
  - Le fichier existe et il est lisible.

**Réponse correcte :** option 2 : Le nouvel article : le dossier est monté dans le conteneur
**Explication / Correction :** Avec -v, le PC et le conteneur voient le même dossier.

*Source : Docker, de la découverte à la maîtrise*
---

### Q20 [Choix unique] (Niveau 2)
*Thème : Montage de dossier*

**Contexte :** Omar supprime le conteneur avec docker rm -f.

**Figure :** `mt1`

**Question :** Que devient article.html sur le PC d’Omar ?

**Options :**
- [ ] 0: Il est supprimé avec le conteneur
  - Le dossier appartient au PC.
- [x] 1: Il reste : le fichier est sur le PC
- [ ] 2: Il est déplacé dans l’image
  - Rien n’est copié dans l’image.
- [ ] 3: Il est vidé
  - Supprimer le conteneur ne touche pas au dossier.

**Réponse correcte :** option 1 : Il reste : le fichier est sur le PC
**Explication / Correction :** Le conteneur est jetable ; le dossier monté reste.

*Source : Docker, de la découverte à la maîtrise*
---

### Q21 [Choix unique] (Niveau 2)
*Thème : Montage de dossier*

**Question :** Une image contient une copie du site (COPY). Un autre conteneur utilise le même site monté avec -v. On modifie le fichier sur le PC.
Lequel affiche la nouvelle version ?

**Options :**
- [ ] 0: Les deux
  - La copie de l’image date du build.
- [ ] 1: Seulement celui qui utilise COPY
  - C’est l’inverse.
- [ ] 2: Aucun
  - Le dossier monté suit le PC.
- [x] 3: Seulement celui qui utilise -v

**Réponse correcte :** option 3 : Seulement celui qui utilise -v
**Explication / Correction :** COPY : une photo prise au build. -v : une fenêtre ouverte sur le dossier.

*Source : Docker, de la découverte à la maîtrise*
---

### Q22 [Choix multiples] (Niveau 3)
*Thème : Conteneur ou VM*

**Question :** Une entreprise hésite entre des VM et des conteneurs Linux.
Quelles affirmations sont exactes ?
(plusieurs réponses)

**Options :**
- [x] 0: Une VM peut avoir un autre système que l’hôte
- [x] 1: Un conteneur prend en général moins de place qu’une VM
- [ ] 2: Un conteneur contient un noyau complet
  - Il utilise celui de l’hôte.
- [x] 3: Une faille du noyau de l’hôte menace tous ses conteneurs
- [ ] 4: Une VM démarre toujours plus vite
  - Elle doit démarrer tout un système.

**Réponse correcte :** Une VM peut avoir un autre système que l’hôte | Un conteneur prend en général moins de place qu’une VM | Une faille du noyau de l’hôte menace tous ses conteneurs
**Explication / Correction :** VM : un système complet et bien isolé. Conteneur : léger, avec un noyau partagé.

*Source : Docker, de la découverte à la maîtrise*
---

### Q23 [Choix multiples] (Niveau 3)
*Thème : Conteneur ou VM*

**Question :** On lance trois conteneurs et deux VM sur un même serveur Linux.
Quelles affirmations sont exactes ?
(plusieurs réponses)

**Options :**
- [x] 0: Les trois conteneurs utilisent le même noyau
- [x] 1: Chaque VM démarre son propre système
- [ ] 2: Chaque conteneur a besoin d’un hyperviseur
  - Il a besoin d’un moteur de conteneurs, comme Docker.
- [ ] 3: Les deux VM partagent le noyau du serveur
  - Chacune a le sien.
- [x] 4: Un conteneur démarre souvent en quelques secondes

**Réponse correcte :** Les trois conteneurs utilisent le même noyau | Chaque VM démarre son propre système | Un conteneur démarre souvent en quelques secondes
**Explication / Correction :** Le noyau fait la différence : partagé pour les conteneurs, propre à chaque VM.

*Source : Docker, de la découverte à la maîtrise*
---

### Q24 [Associer] (Niveau 3)
*Thème : Commandes Docker*

**Question :** Lisez chaque besoin, puis choisissez la commande Docker.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Lire les messages d’un conteneur en erreur → **docker logs**
- Créer et démarrer un conteneur → **docker run**
- Fabriquer une image avec un Dockerfile → **docker build**
- Envoyer une image vers un registre → **docker push**
- Arrêter et retirer les services d’un projet Compose → **docker compose down**

**Explication / Correction :** build fabrique, push envoie, run démarre, logs explique, compose down retire.

*Source : Docker, de la découverte à la maîtrise*
---

### Q25 [Associer] (Niveau 3)
*Thème : Commandes Docker*

**Question :** Lisez chaque besoin, puis choisissez la commande Docker.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Taper des commandes à l’intérieur d’un conteneur → **docker exec -it**
- Récupérer l’image nginx, sans l’exécuter → **docker pull**
- Retrouver un conteneur arrêté → **docker ps -a**
- Supprimer un conteneur arrêté → **docker rm**
- Lancer ensemble le site et sa base → **docker compose up -d**

**Explication / Correction :** exec entre, pull récupère, ps -a liste tout, rm supprime, compose up lance le projet.

*Source : Docker, de la découverte à la maîtrise*
---

### Q26 [Remettre dans l’ordre] (Niveau 3)
*Thème : Du code au serveur*

**Question :** Une nouvelle version d’un site est prête sur le PC. Le serveur fait encore tourner l’ancienne.
Remettez les étapes dans l’ordre pour que la coupure soit la plus courte possible.

**Ordre correct :** 1 → 2 → 3 → 4 → 5

1. Construire l’image 2.0 sur le PC
2. Envoyer l’image 2.0 vers le registre
3. Télécharger l’image 2.0 sur le serveur
4. Supprimer l’ancien conteneur
5. Démarrer le conteneur 2.0

**Explication / Correction :** On télécharge avant de supprimer : le site ne s’arrête que quelques secondes.

*Source : Docker, de la découverte à la maîtrise*
---

### Q27 [Remettre dans l’ordre] (Niveau 3)
*Thème : Du code au serveur*

**Question :** Un étudiant met une page en ligne avec Docker, sur son PC. Il vérifie l’état du conteneur avant d’ouvrir la page.
Remettez les étapes dans l’ordre.

**Ordre correct :** 1 → 2 → 3 → 4 → 5

1. Écrire le Dockerfile
2. Construire l’image (docker build)
3. Démarrer le conteneur (docker run -p)
4. Vérifier qu’il est « Up » (docker ps)
5. Ouvrir la page dans le navigateur

**Explication / Correction :** Fichier, image, conteneur, contrôle, visite.

*Source : Docker, de la découverte à la maîtrise*
---

### Q28 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Données perdues*

**Question :** Jeudi, les 120 membres ont disparu.
1. Quelle commande de la figure les a effacés ?
2. Que fallait-il ajouter à docker run pour les garder ?

**Questions :**
1. Quelle commande de la figure les a effacés ?
2. Que fallait-il ajouter à docker run pour les garder ?

**Réponse rédigée :** 1. docker rm -f bd-membres. 2. Un volume, avec l’option -v.

**Choix possibles (un seul par question) :**
- rmf, dockerrm, rmbd, suppress, supprim, commanderm
- volume, bindmount, montage, persist, optionv, v

**Explication / Correction :** Sans volume, les données vivent dans le conteneur et disparaissent avec lui.

*Source : Docker, de la découverte à la maîtrise*
---

### Q29 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Joindre un autre conteneur*

**Question :** Dans le conteneur « portail », on a écrit localhost comme adresse de la base. Le portail ne la trouve pas.
1. Où cherche-t-il la base avec localhost ?
2. Par quoi remplacez-vous localhost ?

**Questions :**
1. Où cherche-t-il la base avec localhost ?
2. Par quoi remplacez-vous localhost ?

**Réponse rédigée :** 1. Dans le conteneur « portail » lui-même. 2. Par bd-membres, le nom du conteneur de la base.

**Choix possibles (un seul par question) :**
- luimeme, ellememe, conteneurportail, dansleportail, leportail, memeconteneur, propreconteneur, sonconteneur, ceconteneur
- bdmembres

**Explication / Correction :** localhost veut toujours dire « moi-même » ; sur un réseau Docker, on utilise le nom de l’autre conteneur.

*Source : Docker, de la découverte à la maîtrise*
---

### Q30 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Expliquer Docker*

**Question :** Le président du club ne connaît pas Docker. Expliquez-lui :
1. ce qu’est une image ;
2. ce qu’est un conteneur ;
3. à quoi sert un volume ;
4. ce que fait -p 9000:80.

**Questions :**
1. ce qu’est une image ;
2. ce qu’est un conteneur ;
3. à quoi sert un volume ;
4. ce que fait -p 9000:80.

**Réponse rédigée :** 1. Un modèle en lecture seule. 2. Une instance de l’image, en marche. 3. Il garde les données quand le conteneur est supprimé. 4. Il relie le port 9000 du serveur au port 80 du conteneur.

**Choix possibles (un seul par question) :**
- modele, recette, moule, paquet, lectureseule
- instance, enmarche, encours, execut, lance, processus, isole
- garder, garde, conserv, persist, donnees, survi
- porthote, portdelhote, portduserveur, portdelamachine, 9000delhote, 9000duserveur, 9000delamachine, 9000surl, port9000, reli, redirig, publi

**Explication / Correction :** Image : la recette. Conteneur : le plat. Volume : le placard qui reste.

*Source : Docker, de la découverte à la maîtrise*
---

### Q31 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Données conservées*

**Question :** Lundi, docker rm -f bd-articles a supprimé la base, mais les articles sont toujours là.
1. Qu’est-ce qui les a gardés ?
2. Que se serait-il passé sans cette option ?

**Questions :**
1. Qu’est-ce qui les a gardés ?
2. Que se serait-il passé sans cette option ?

**Réponse rédigée :** 1. Le volume « donnees » (option -v). 2. Les articles auraient été perdus avec le conteneur.

**Choix possibles (un seul par question) :**
- volume, donnees, optionv, montage
- perd, effac, disparu, disparai, vide, supprim

**Explication / Correction :** Le conteneur est jetable, le volume est durable.

*Source : Docker, de la découverte à la maîtrise*
---

### Q32 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Joindre un autre conteneur*

**Question :** Le conteneur « journal » doit se connecter à la base.
1. Quel nom écrit-on comme adresse de la base ?
2. Pourquoi ce nom fonctionne-t-il ?

**Questions :**
1. Quel nom écrit-on comme adresse de la base ?
2. Pourquoi ce nom fonctionne-t-il ?

**Réponse rédigée :** 1. bd-articles. 2. Les deux conteneurs sont sur le même réseau Docker, « presse ».

**Choix possibles (un seul par question) :**
- bdarticles
- memereseau, reseaupresse, reseaudocker, resolution, dns, reseau

**Explication / Correction :** Sur un réseau créé avec docker network create, les conteneurs se trouvent par leur nom.

*Source : Docker, de la découverte à la maîtrise*
---

### Q33 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Expliquer Docker*

**Question :** Un nouveau technicien lit la figure. Répondez-lui :
1. atlas/journal:1.0 : est-ce une image ou un conteneur, et qu’est-ce que c’est ?
2. Qu’est-ce que « journal » (--name journal) ?
3. À quoi sert -v donnees:/var/lib/mysql ?
4. Quel port un lecteur ouvre-t-il, et vers quel port mène-t-il ?

**Questions :**
1. atlas/journal:1.0 : est-ce une image ou un conteneur, et qu’est-ce que c’est ?
2. Qu’est-ce que « journal » (--name journal) ?
3. À quoi sert -v donnees:/var/lib/mysql ?
4. Quel port un lecteur ouvre-t-il, et vers quel port mène-t-il ?

**Réponse rédigée :** 1. Une image : un modèle en lecture seule. 2. Un conteneur : une instance en marche. 3. À garder les données dans un volume. 4. Le port 8500 du serveur, qui mène au port 80 du conteneur.

**Choix possibles (un seul par question) :**
- image, modele
- conteneur, instance
- garder, garde, conserv, persist, survi, volume
- 8500

**Explication / Correction :** Savoir lire une commande docker run, c’est savoir expliquer toute l’installation.

*Source : Docker, de la découverte à la maîtrise*
---

## Partie 4 : AWS : responsabilité partagée, IAM, EC2 et VPC

*37 questions*

### Cas pratique : La librairie et la caisse arrêtée
- La librairie Noor utilise AWS pour son site et sa caisse.
- Samedi, la caisse s’arrête. Personne n’a attaqué le compte.

### Cas pratique : L’auberge et la base ouverte
- L’auberge Toubkal utilise AWS pour son site et ses réservations.
- Des inconnus ont lu la base de réservations. AWS n’a eu aucune panne.

### Q1 [Choix unique] (Niveau 1)
*Thème : IAM · Moindre privilège*

**Question :** Un comptable doit seulement consulter les factures AWS. On lui donne AdministratorAccess.
Quel principe n’est pas respecté ?

**Options :**
- [ ] 0: L’élasticité
  - Elle concerne la capacité.
- [x] 1: Le moindre privilège
- [ ] 2: La haute disponibilité
  - Elle concerne les pannes.
- [ ] 3: Le paiement à l’usage
  - Il concerne le coût.

**Réponse correcte :** option 1 : Le moindre privilège
**Explication / Correction :** On donne seulement les droits nécessaires : ici, lire les factures.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q2 [Choix unique] (Niveau 1)
*Thème : IAM · Moindre privilège*

**Question :** Une technicienne doit démarrer et arrêter des instances EC2, rien d’autre.
Quels droits lui donnez-vous ?

**Options :**
- [ ] 0: Tous les droits sur EC2
  - Elle pourrait aussi supprimer des instances.
- [ ] 1: Tous les droits du compte
  - C’est beaucoup trop.
- [x] 2: Démarrer, arrêter et voir les instances
- [ ] 3: Aucun droit
  - Elle ne pourrait pas travailler.

**Réponse correcte :** option 2 : Démarrer, arrêter et voir les instances
**Explication / Correction :** Le moindre privilège : tout ce qu’il faut, rien de plus.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q3 [Choix unique] (Niveau 1)
*Thème : IAM · Moindre privilège*

**Question :** Pourquoi ne donne-t-on pas tous les droits à tout le monde ?

**Options :**
- [ ] 0: Car AWS facture chaque droit
  - Les droits IAM sont gratuits.
- [ ] 1: Car un groupe est limité à un seul droit
  - Un groupe peut en avoir plusieurs.
- [ ] 2: Car cela ralentit les serveurs
  - Les droits ne changent pas la vitesse.
- [x] 3: Car une erreur ou un vol de compte ferait plus de dégâts

**Réponse correcte :** option 3 : Car une erreur ou un vol de compte ferait plus de dégâts
**Explication / Correction :** Moins un compte a de droits, moins une erreur ou un pirate peut détruire.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q4 [Vrai ou faux] (Niveau 1)
*Thème : IAM · Groupe*

**Question :** Un collègue affirme : « Un groupe IAM a son propre mot de passe. »
Vrai ou faux ?

**Réponse correcte :** Faux

**Explication / Correction :** Seuls les utilisateurs se connectent. Le groupe sert à donner des droits communs.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q5 [Vrai ou faux] (Niveau 1)
*Thème : IAM · Groupe*

**Question :** On attache une stratégie de lecture au groupe Support. On affirme : « Tous les membres du groupe reçoivent ce droit. »
Vrai ou faux ?

**Réponse correcte :** Vrai

**Explication / Correction :** C’est l’intérêt d’un groupe : on règle les droits une seule fois.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q6 [Vrai ou faux] (Niveau 1)
*Thème : IAM · Groupe*

**Question :** Un collègue affirme : « Un utilisateur IAM ne peut appartenir qu’à un seul groupe. »
Vrai ou faux ?

**Réponse correcte :** Faux

**Explication / Correction :** Il peut appartenir à plusieurs groupes ; leurs droits s’ajoutent.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q7 [Question directe] (Niveau 1)
*Thème : EC2 · Lancer une instance*

**Question :** Vous voulez lancer dix instances EC2 identiques, avec Ubuntu et nginx déjà installés.
Quel modèle préparez-vous ? (sigle de trois lettres)

**Réponse correcte :** AMI (Amazon Machine Image)
**Autres formes acceptées :** AMI, amazon machine image

**Explication / Correction :** L’AMI contient le système et les logiciels de départ.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q8 [Question directe] (Niveau 1)
*Thème : EC2 · Lancer une instance*

**Question :** Quel service AWS loue des serveurs virtuels ? (sigle)

**Réponse correcte :** EC2 (Elastic Compute Cloud)
**Autres formes acceptées :** EC2, elastic compute cloud

**Explication / Correction :** Une instance EC2 est une machine virtuelle louée à AWS.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q9 [Question directe] (Niveau 1)
*Thème : EC2 · Lancer une instance*

**Question :** Au lancement d’une instance EC2, vous choisissez « t3.micro » pour fixer le processeur et la mémoire.
Comment s’appelle ce choix ? (deux ou trois mots)

**Réponse correcte :** Le type d’instance
**Autres formes acceptées :** type d’instance, type instance, instance type

**Explication / Correction :** Type d’instance : la puissance. AMI : le système de départ.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q10 [Choix unique] (Niveau 2)
*Thème : IAM · Authentification et autorisation*

**Question :** Leila voit la liste des fichiers S3. Elle clique sur « Supprimer » et lit « accès refusé ».
Que s’est-il passé ?

**Options :**
- [ ] 0: Son mot de passe a expiré
  - Elle est connectée : elle voit la liste.
- [ ] 1: Le fichier n’existe plus
  - Il est dans la liste.
- [x] 2: Elle est authentifiée, mais pas autorisée à supprimer
- [ ] 3: AWS est en panne
  - La liste s’affiche.

**Réponse correcte :** option 2 : Elle est authentifiée, mais pas autorisée à supprimer
**Explication / Correction :** Deux contrôles : qui êtes-vous ? puis : avez-vous ce droit ?

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q11 [Choix unique] (Niveau 2)
*Thème : IAM · Authentification et autorisation*

**Question :** À la connexion, AWS demande un mot de passe, puis un code sur le téléphone.
Que vérifie-t-on ?

**Options :**
- [ ] 0: Les droits de la personne
  - C’est l’autorisation, vérifiée ensuite.
- [x] 1: L’identité de la personne
- [ ] 2: La vitesse du réseau
  - Aucun rapport.
- [ ] 3: Le type d’instance
  - Aucun rapport.

**Réponse correcte :** option 1 : L’identité de la personne
**Explication / Correction :** C’est l’authentification, renforcée par un second facteur (MFA).

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q12 [Choix unique] (Niveau 2)
*Thème : IAM · Authentification et autorisation*

**Question :** Un employé saisit un mauvais mot de passe. La console ne s’ouvre pas.
Quelle étape a échoué ?

**Options :**
- [x] 0: L’authentification
- [ ] 1: L’autorisation
  - On vérifie les droits seulement après la connexion.
- [ ] 2: La sauvegarde
  - Aucun rapport.
- [ ] 3: Le routage
  - La page de connexion s’affiche : le réseau marche.

**Réponse correcte :** option 0 : L’authentification
**Explication / Correction :** Sans identité reconnue, AWS ne regarde même pas les droits.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q13 [Choix unique] (Niveau 2)
*Thème : IAM · Rôle*

**Question :** Une clé d’accès AWS, écrite dans le code d’une application EC2, est publiée par erreur sur GitHub.
Quelle correction est la meilleure ?

**Options :**
- [ ] 0: Rendre le dépôt privé et garder la clé
  - Elle a déjà pu être copiée.
- [ ] 1: Mettre la clé dans une image
  - Elle resterait lisible.
- [ ] 2: Donner la clé seulement aux collègues
  - Elle reste valable et exposée.
- [x] 3: Désactiver la clé et attacher un rôle IAM à l’instance

**Réponse correcte :** option 3 : Désactiver la clé et attacher un rôle IAM à l’instance
**Explication / Correction :** La clé publiée est perdue : on la désactive, puis on supprime le besoin de clé.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q14 [Choix unique] (Niveau 2)
*Thème : IAM · Rôle*

**Question :** Pourquoi un rôle IAM est-il plus sûr qu’une clé écrite dans le code ?

**Options :**
- [x] 0: Il fournit des identifiants temporaires, sans rien écrire
- [ ] 1: Il donne toujours tous les droits
  - Il donne seulement les droits choisis.
- [ ] 2: Il cache le code source
  - Il ne touche pas au code.
- [ ] 3: Il évite de choisir des droits
  - On attache toujours une stratégie au rôle.

**Réponse correcte :** option 0 : Il fournit des identifiants temporaires, sans rien écrire
**Explication / Correction :** Rien n’est écrit, et les identifiants expirent seuls.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q15 [Choix unique] (Niveau 2)
*Thème : IAM · Rôle*

**Question :** Un programme sur EC2 doit écrire des rapports dans S3.
Que préparez-vous ?

**Options :**
- [ ] 0: Un utilisateur IAM partagé par tous
  - On ne saurait plus qui fait quoi.
- [x] 1: Un rôle IAM avec le droit d’écrire dans ce seul espace S3
- [ ] 2: Un espace S3 public
  - Tout Internet pourrait y accéder.
- [ ] 3: Le mot de passe du compte racine
  - Il ne doit jamais servir à un programme.

**Réponse correcte :** option 1 : Un rôle IAM avec le droit d’écrire dans ce seul espace S3
**Explication / Correction :** Rôle + moindre privilège : le bon droit, au bon endroit.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q16 [Choix unique] (Niveau 2)
*Thème : Responsabilité partagée*

**Question :** Un disque physique tombe en panne dans un data center AWS.
Qui le remplace ?

**Options :**
- [ ] 0: Le client : ses données sont dessus
  - Le client n’a pas accès au bâtiment.
- [x] 1: AWS : le matériel est sous sa responsabilité
- [ ] 2: Le client, avec un ticket
  - Il n’a rien à faire sur le matériel.
- [ ] 3: Personne : le cloud n’a pas de disque
  - Il en a beaucoup.

**Réponse correcte :** option 1 : AWS : le matériel est sous sa responsabilité
**Explication / Correction :** AWS s’occupe de la sécurité DU cloud : bâtiment, matériel, hyperviseur.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q17 [Choix unique] (Niveau 2)
*Thème : Responsabilité partagée*

**Question :** Un pirate entre dans un compte AWS dont le mot de passe était « 123456 », sans second facteur.
Qui est responsable ?

**Options :**
- [ ] 0: AWS : le compte est chez lui
  - Il fournit les outils ; le client les règle.
- [ ] 1: AWS : il devait bloquer le pirate
  - Le pirate avait le bon mot de passe.
- [x] 2: Le client : il choisit et protège ses accès
- [ ] 3: Personne : on ne peut rien faire
  - Un mot de passe fort et la MFA l’auraient évité.

**Réponse correcte :** option 2 : Le client : il choisit et protège ses accès
**Explication / Correction :** Le client s’occupe de la sécurité DANS le cloud : accès, données, réglages.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q18 [Choix unique] (Niveau 2)
*Thème : Responsabilité partagée*

**Question :** Un administrateur ouvre le port de sa base EC2 à tout Internet. Les données sont volées.
Qui est responsable ?

**Options :**
- [ ] 0: AWS : le réseau est à lui
  - Le client règle son propre pare-feu.
- [ ] 1: AWS : EC2 est un service géré
  - En IaaS, le client gère le système et les ports.
- [ ] 2: Le fournisseur d’accès Internet
  - Il transporte seulement les données.
- [x] 3: Le client : il a réglé le Security Group

**Réponse correcte :** option 3 : Le client : il a réglé le Security Group
**Explication / Correction :** Un mauvais réglage du client reste la faute du client.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q19 [Choix unique] (Niveau 2)
*Thème : VPC · Sous-réseau*

**Contexte :** Vous lisez les tables de routage de la figure.

**Figure :** `vp1`

**Question :** Comment sait-on que le sous-réseau B est privé ?

**Options :**
- [ ] 0: Il contient une base de données
  - Le contenu ne décide pas.
- [ ] 1: Il a une route « local »
  - Tous les sous-réseaux en ont une.
- [x] 2: Il n’a pas de route vers la passerelle Internet
- [ ] 3: Son adresse finit par 2.0
  - Le numéro ne décide pas.

**Réponse correcte :** option 2 : Il n’a pas de route vers la passerelle Internet
**Explication / Correction :** 0.0.0.0/0 mène à la NAT : il peut sortir, mais personne n’entre directement.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q20 [Choix unique] (Niveau 2)
*Thème : VPC · Sous-réseau*

**Contexte :** Le site de l’école a une adresse publique, mais aucun visiteur ne l’atteint.

**Figure :** `vp2`

**Question :** Quelle route faut-il ajouter au sous-réseau 1 ?

**Options :**
- [x] 0: 0.0.0.0/0 vers la passerelle Internet
- [ ] 1: 0.0.0.0/0 vers la passerelle NAT
  - Le site pourrait sortir, mais les visiteurs n’entreraient pas.
- [ ] 2: 10.2.0.0/16 vers la passerelle Internet
  - C’est l’adresse du VPC : elle reste « local ».
- [ ] 3: 10.2.2.0/24 vers local
  - La route « local » couvre déjà tout le VPC.

**Réponse correcte :** option 0 : 0.0.0.0/0 vers la passerelle Internet
**Explication / Correction :** Sans cette route, le sous-réseau n’est pas public.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q21 [Choix unique] (Niveau 2)
*Thème : VPC · Sous-réseau*

**Question :** Un étudiant renomme un sous-réseau « public ». Sa table de routage contient seulement la route « local ».
Est-il public ?

**Options :**
- [ ] 0: Oui : son nom l’indique
  - Le nom ne change rien.
- [x] 1: Non : il lui faut une route vers la passerelle Internet
- [ ] 2: Oui : la route « local » mène à Internet
  - Elle reste à l’intérieur du VPC.
- [ ] 3: Non : il lui faut une base de données
  - Aucun rapport.

**Réponse correcte :** option 1 : Non : il lui faut une route vers la passerelle Internet
**Explication / Correction :** Seule la table de routage décide.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q22 [Choix unique] (Niveau 3)
*Thème : EC2 · Security Group*

**Question :** Le Security Group d’un serveur web autorise seulement le port 80. L’administratrice essaie de se connecter en SSH : échec.
Que faut-il faire ?

**Options :**
- [ ] 0: Ajouter une adresse publique
  - Le site s’ouvre déjà : elle existe.
- [ ] 1: Redémarrer nginx
  - SSH ne dépend pas de nginx.
- [x] 2: Autoriser le port 22 depuis son adresse
- [ ] 3: Changer l’AMI
  - Le système n’est pas en cause.

**Réponse correcte :** option 2 : Autoriser le port 22 depuis son adresse
**Explication / Correction :** SSH utilise le port 22. On l’ouvre seulement à l’adresse de l’administratrice.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q23 [Choix unique] (Niveau 3)
*Thème : EC2 · Security Group*

**Question :** Un site EC2 doit être ouvert à tous en HTTPS.
Quelle règle entrante ajoutez-vous au Security Group ?

**Options :**
- [ ] 0: Port 22 depuis 0.0.0.0/0
  - C’est SSH, ouvert à tout Internet : dangereux.
- [ ] 1: Port 443 depuis votre adresse
  - Vous seul verriez le site.
- [ ] 2: Tous les ports depuis 0.0.0.0/0
  - Beaucoup trop ouvert.
- [x] 3: Port 443 depuis 0.0.0.0/0

**Réponse correcte :** option 3 : Port 443 depuis 0.0.0.0/0
**Explication / Correction :** HTTPS : port 443. 0.0.0.0/0 : toutes les adresses.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q24 [Choix unique] (Niveau 3)
*Thème : EC2 · Security Group*

**Question :** Une instance est dans un sous-réseau public, avec une adresse publique. nginx marche. Le navigateur tourne sans réponse.
Que vérifiez-vous en premier ?

**Options :**
- [x] 0: Les ports autorisés par le Security Group
- [ ] 1: La présence d’une passerelle NAT
  - Elle sert à sortir d’un sous-réseau privé.
- [ ] 2: Le nom du VPC
  - Il ne change rien.
- [ ] 3: Le groupe IAM du visiteur
  - Un visiteur n’a pas de compte IAM.

**Réponse correcte :** option 0 : Les ports autorisés par le Security Group
**Explication / Correction :** Être public ne suffit pas : le Security Group doit laisser entrer le port 80 ou 443.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q25 [Choix unique] (Niveau 3)
*Thème : IAM · Refus explicite*

**Contexte :** Omar est dans le groupe Archives. On l’ajoute à un groupe qui a tous les droits sur S3.

**Figure :** `po1`

**Question :** Omar peut-il supprimer un fichier ?

**Options :**
- [ ] 0: Oui : il a maintenant tous les droits sur S3
  - Un Deny explicite passe avant tous les Allow.
- [ ] 1: Oui : les droits des groupes s’ajoutent
  - Les Allow s’ajoutent, mais le Deny l’emporte.
- [x] 2: Non : le « Deny » de la figure l’emporte
- [ ] 3: Non : il doit quitter le groupe Archives d’abord
  - C’est l’effet du Deny qui compte, et il suffit à répondre.

**Réponse correcte :** option 2 : Non : le « Deny » de la figure l’emporte
**Explication / Correction :** Refus explicite > autorisation > refus par défaut.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q26 [Choix unique] (Niveau 3)
*Thème : IAM · Refus explicite*

**Contexte :** Leila appartient seulement au groupe Lecture.

**Figure :** `po2`

**Question :** Leila peut-elle arrêter une instance ?

**Options :**
- [ ] 0: Oui : aucune ligne ne l’interdit
  - Tout ce qui n’est pas autorisé est refusé.
- [x] 1: Non : aucune ligne ne l’autorise
- [ ] 2: Oui : Describe* donne tous les droits EC2
  - Describe permet seulement de voir.
- [ ] 3: Non : la figure contient un « Deny »
  - Elle n’en contient pas.

**Réponse correcte :** option 1 : Non : aucune ligne ne l’autorise
**Explication / Correction :** Sans autorisation, c’est non : c’est le refus par défaut.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q27 [Choix unique] (Niveau 3)
*Thème : IAM · Refus explicite*

**Contexte :** On ajoute Leila à un second groupe, qui autorise l’arrêt des instances.

**Figure :** `po2`

**Question :** Peut-elle maintenant arrêter une instance ?

**Options :**
- [ ] 0: Non : son premier groupe ne le permet pas
  - Il ne l’interdit pas non plus.
- [ ] 1: Non : on ne peut avoir qu’un seul groupe
  - On peut en avoir plusieurs.
- [ ] 2: Non : le premier groupe est prioritaire
  - Il n’y a pas d’ordre entre les groupes.
- [x] 3: Oui : les droits s’ajoutent et rien ne l’interdit

**Réponse correcte :** option 3 : Oui : les droits s’ajoutent et rien ne l’interdit
**Explication / Correction :** Pas de Deny : les autorisations des deux groupes s’additionnent.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q28 [Choix multiples] (Niveau 3)
*Thème : VPC · Public et privé*

**Question :** Un site a un serveur web en sous-réseau public et une base en sous-réseau privé.
Quelles affirmations sont exactes ?
(plusieurs réponses)

**Options :**
- [x] 0: Les visiteurs passent par le serveur web, jamais par la base
- [x] 1: Le serveur web joint la base avec son adresse privée
- [ ] 2: La base doit être publique pour répondre au serveur web
  - Ils sont dans le même VPC.
- [x] 3: Le Security Group de la base peut accepter seulement le serveur web
- [ ] 4: Une passerelle NAT permet aux visiteurs d’entrer
  - Elle permet seulement de sortir.

**Réponse correcte :** Les visiteurs passent par le serveur web, jamais par la base | Le serveur web joint la base avec son adresse privée | Le Security Group de la base peut accepter seulement le serveur web
**Explication / Correction :** Public pour ce que l’on visite, privé pour ce que l’on protège.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q29 [Choix multiples] (Niveau 3)
*Thème : VPC · Public et privé*

**Question :** Un serveur est placé dans un sous-réseau privé.
Quelles affirmations sont exactes ?
(plusieurs réponses)

**Options :**
- [x] 0: Il n’est pas joignable directement depuis Internet
- [x] 1: Il peut télécharger ses correctifs grâce à une passerelle NAT
- [ ] 2: Il ne peut parler à aucune autre machine
  - Il parle aux machines du VPC.
- [ ] 3: Il n’a plus besoin de Security Group
  - La protection reste nécessaire.
- [x] 4: Il garde une adresse privée du VPC

**Réponse correcte :** Il n’est pas joignable directement depuis Internet | Il peut télécharger ses correctifs grâce à une passerelle NAT | Il garde une adresse privée du VPC
**Explication / Correction :** Privé veut dire « pas d’entrée directe », pas « isolé de tout ».

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q30 [Associer] (Niveau 3)
*Thème : IAM, EC2, VPC*

**Question :** Lisez chaque besoin, puis choisissez l’élément AWS.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Donner un compte à une nouvelle employée → **Utilisateur IAM**
- Donner des droits temporaires à une instance → **Rôle IAM**
- Bloquer tous les ports sauf le 443 → **Security Group**
- Isoler ses machines dans un réseau à soi → **VPC**
- Choisir le système installé au départ → **AMI**

**Explication / Correction :** Personne : utilisateur. Machine : rôle. Ports : Security Group. Réseau : VPC. Système : AMI.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q31 [Associer] (Niveau 3)
*Thème : IAM, EC2, VPC*

**Question :** Lisez chaque besoin, puis choisissez l’élément AWS.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Régler les droits de toute une équipe en une fois → **Groupe IAM**
- Séparer le web et la base dans le même réseau → **Sous-réseaux**
- Ouvrir le VPC aux visiteurs → **Passerelle Internet**
- Laisser sortir un serveur privé → **Passerelle NAT**
- Faire tourner un serveur Ubuntu → **Instance EC2**

**Explication / Correction :** Passerelle Internet : entrée et sortie. Passerelle NAT : sortie seulement.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q32 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Droits trop larges*

**Question :** Le comptable devait seulement lire les factures. Il a arrêté la caisse par erreur.
1. De quel groupe vient ce droit ?
2. Quel principe aurait évité l’incident ?

**Questions :**
1. De quel groupe vient ce droit ?
2. Quel principe aurait évité l’incident ?

**Réponse rédigée :** 1. Du groupe Admins. 2. Le moindre privilège.

**Choix possibles (un seul par question) :**
- admin
- moindre, leastpriv, minimum, strictnecessaire, droitsnecessaires

**Explication / Correction :** Cherchez dans le tableau : la mission ne correspond pas au groupe.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q33 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Qui met à jour le système ?*

**Question :** Windows Server n’est plus à jour sur l’instance EC2 « site ».
1. Qui doit installer les correctifs ?
2. Citez une chose dont AWS s’occupe à la place de la librairie.

**Questions :**
1. Qui doit installer les correctifs ?
2. Citez une chose dont AWS s’occupe à la place de la librairie.

**Réponse rédigée :** 1. La librairie Noor, le client. 2. Le matériel et le data center (ou l’hyperviseur).

**Choix possibles (un seul par question) :**
- client, noor, librairie, societe, entreprise, nous, notre
- materiel, hardware, physique, infrastructure, hyperviseur, datacenter, batiment, disque, refroidiss, electric

**Explication / Correction :** En IaaS, le système invité est toujours au client.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q34 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Remettre en ordre*

**Question :** Vous conseillez la librairie Noor. Écrivez vos décisions.
1. Que faites-vous du comptable dans le groupe Admins ?
2. Quels droits lui donnez-vous ?
3. Où placez-vous la base de données des livres : sous-réseau public ou privé ?
4. Quel port ouvrez-vous aux visiteurs du site ?

**Questions :**
1. Que faites-vous du comptable dans le groupe Admins ?
2. Quels droits lui donnez-vous ?
3. Où placez-vous la base de données des livres : sous-réseau public ou privé ?
4. Quel port ouvrez-vous aux visiteurs du site ?

**Réponse rédigée :** 1. Je le retire du groupe Admins. 2. La lecture des factures seulement. 3. Dans un sous-réseau privé. 4. Le port 443 (HTTPS).

**Choix possibles (un seul par question) :**
- retir, enlev, sort, supprim, chang, deplac
- lecture, lire, consult, readonly, voir, facture
- prive
- 443, 80, https, http

**Explication / Correction :** Une décision par ligne, avec un verbe d’action.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q35 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Base exposée*

**Question :** Des inconnus ont lu la base de réservations.
1. Quel réglage de la figure l’a permis ?
2. Qui est responsable de ce réglage : AWS ou l’auberge ?

**Questions :**
1. Quel réglage de la figure l’a permis ?
2. Qui est responsable de ce réglage : AWS ou l’auberge ?

**Réponse rédigée :** 1. Le port 3306 est ouvert à tous (dans un sous-réseau public). 2. L’auberge, le client.

**Choix possibles (un seul par question) :**
- 3306, portouvert, ouvertatous, public, securitygroup
- auberge, client, toubkal

**Explication / Correction :** AWS fournit le Security Group ; le client choisit ce qu’il ouvre.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q36 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Droits trop larges*

**Question :** Le compte « accueil » sert seulement à voir les réservations.
1. Quelle erreur voyez-vous dans son groupe ?
2. Quel droit suffirait ?

**Questions :**
1. Quelle erreur voyez-vous dans son groupe ?
2. Quel droit suffirait ?

**Réponse rédigée :** 1. Il est dans le groupe Admins : il a trop de droits. 2. Un droit de lecture seule.

**Choix possibles (un seul par question) :**
- admin, tropdedroits, touslesdroits
- lecture, lire, consult, voir, readonly

**Explication / Correction :** C’est le moindre privilège : comparez toujours la mission et le groupe.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

### Q37 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Remettre en ordre*

**Question :** Vous conseillez l’auberge Toubkal. Écrivez vos décisions.
1. Dans quel type de sous-réseau placez-vous la base ?
2. Quelle machine a le droit de joindre le port 3306 ?
3. Que faites-vous pour Ubuntu, et qui le fait ?
4. Que faites-vous du compte « accueil » ?

**Questions :**
1. Dans quel type de sous-réseau placez-vous la base ?
2. Quelle machine a le droit de joindre le port 3306 ?
3. Que faites-vous pour Ubuntu, et qui le fait ?
4. Que faites-vous du compte « accueil » ?

**Réponse rédigée :** 1. Dans un sous-réseau privé. 2. Le serveur web seulement. 3. L’auberge installe les mises à jour. 4. Je le retire du groupe Admins et je lui donne la lecture seule.

**Choix possibles (un seul par question) :**
- prive
- serveurweb, web, site, application
- misajour, miseajour, misesajour, metajour, mettre, correctif, update
- retir, enlev, sort, supprim, chang, deplac, lecture, limit

**Explication / Correction :** Base privée, port limité, système à jour, droits réduits.

*Source : Sécurité d’AWS Cloud · IAM et VPC*
---

## Partie 5 : Étude de cas : virtualisation ou cloud ?

*12 questions*

### Cas pratique : La coopérative Argane entre son local et AWS
- La coopérative a un serveur Proxmox VE dans son local et un compte AWS.
- La présidente demande : « Lequel des deux est un cloud ? »

### Cas pratique : La clinique Al Amal et ses deux environnements
- La clinique a un serveur Proxmox VE dans son sous-sol et un compte AWS.
- Le directeur affirme : « Notre sous-sol est un cloud privé, nous y avons des VM. »

### Q1 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Conteneur ou VM*

**Question :** Une agence doit héberger un site PHP lancé en dix exemplaires, et un logiciel de dessin qui exige Windows 7.
1. Quelle technique choisissez-vous pour le site ?
2. Quelle technique choisissez-vous pour le logiciel de dessin ?
3. Qu’est-ce qui explique cette différence ?
4. Donnez une précaution d’exploitation.

**Questions :**
1. Quelle technique choisissez-vous pour le site ?
2. Quelle technique choisissez-vous pour le logiciel de dessin ?
3. Qu’est-ce qui explique cette différence ?
4. Donnez une précaution d’exploitation.

**Réponse rédigée :** 1. Des conteneurs Docker, légers et rapides. 2. Une machine virtuelle. 3. Les conteneurs partagent le noyau de l’hôte ; la VM a son propre système. 4. Des sauvegardes testées.

**Choix possibles (un seul par question) :**
- conteneur, docker
- machinevirtuelle, vm, hyperviseur
- noyau, osinvite, systemeinvite, systemecomplet, propresysteme, autresysteme
- sauvegard, surveill, miseajour, misesajour, limite, redond, secondhote, correctif, isole

**Explication / Correction :** Le noyau décide : même système, conteneur ; autre système, VM.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q2 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : Conteneur ou VM*

**Question :** Un collègue veut mettre un logiciel Windows ancien dans un conteneur, sur un hôte Linux.
1. Est-ce une bonne idée ?
2. Expliquez pourquoi, en parlant du noyau.
3. Quelle technique proposez-vous ?
4. Donnez un exemple d’application qui convient aux conteneurs.

**Questions :**
1. Est-ce une bonne idée ?
2. Expliquez pourquoi, en parlant du noyau.
3. Quelle technique proposez-vous ?
4. Donnez un exemple d’application qui convient aux conteneurs.

**Réponse rédigée :** 1. Non. 2. Un conteneur utilise le noyau de l’hôte, ici Linux. 3. Une machine virtuelle avec son propre Windows. 4. Un site web ou une API Python.

**Choix possibles (un seul par question) :**
- non, mauvaise, impossible, deconseil
- noyau, kernel
- machinevirtuelle, vm, hyperviseur
- web, site, api, python, php, nginx, java, node, microservice

**Explication / Correction :** Un conteneur n’apporte pas son noyau : c’est toute la différence avec une VM.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q3 [Repérer sur la figure] (Niveau 3)
*Thème : Reconnaître le cloud*

**Question :** Cliquez sur les 3 indices de la figure qui prouvent que le compte AWS est un vrai cloud.

**Indices à cocher :** f, g, i

- [ ] a : 4 VM sur le même serveur
- [ ] b : Nouveau serveur : devis, puis livraison
- [ ] c : Mémoire : 32 Go, pas plus
- [ ] d : Technicien présent le mardi
- [ ] e : Correctifs Ubuntu à installer
- [x] f : Serveur créé depuis le portail
- [x] g : On paie les heures de marche
- [x] i : Deux serveurs de plus pendant la récolte

**Explication / Correction :** Libre-service, service mesuré, élasticité. Installer les correctifs se fait aussi sur une VM locale : ce n’est pas une preuve.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q4 [Associer] (Niveau 3)
*Thème : AWS ou le client ?*

**Question :** Dans le compte AWS de la coopérative, qui doit faire chaque tâche ?
Le même choix peut servir plusieurs fois.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Refroidir la salle des serveurs → **AWS**
- Installer les correctifs d’Ubuntu → **Le client**
- Changer une barrette mémoire défectueuse → **AWS**
- Supprimer le compte d’un ancien employé → **Le client**
- Fermer un port inutile du Security Group → **Le client**
- Corriger une faille de l’hyperviseur → **AWS**

**Explication / Correction :** AWS : le cloud lui-même. Le client : ce qu’il met et règle dedans.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q5 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Des VM, donc un cloud ?*

**Question :** La présidente dit : « Notre local a quatre VM, c’est donc un cloud. »
Citez deux caractéristiques du cloud qui manquent au local.

**Questions :**

**Réponse rédigée :** Il manque le libre-service (il faut un devis et une livraison) et l’élasticité (32 Go, pas plus).

**Choix possibles (un seul par question) :**
- libreservice, selfservice, toutseul, soimeme, devis, livraison, attend, portail
- elastic, fixe, adapter, sadapte, augment, 32go, pasplus
- mesure, factur, alusage, heures
- mutualis
- accesreseau, reseauetendu

**Explication / Correction :** Appuyez-vous sur les indices de la figure : chacun correspond à une caractéristique.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q6 [Schéma à dessiner] (Niveau 4)
*Thème : Architecture hybride*

**Question :** La coopérative met sa boutique web dans AWS et garde sa base chez elle. Dessinez cette architecture :
1. Le serveur web EC2 est dans un sous-réseau public, dans le VPC.
2. Internet arrive sur la passerelle Internet, reliée au serveur web.
3. La VM base est sur l’hôte Proxmox VE ; seul le serveur web l’interroge.
4. La VM base est copiée chaque nuit vers Amazon S3.

**Consignes du schéma :**
1. Le serveur web EC2 est dans un sous-réseau public, dans le VPC.
2. Internet arrive sur la passerelle Internet, reliée au serveur web.
3. La VM base est sur l’hôte Proxmox VE ; seul le serveur web l’interroge.
4. La VM base est copiée chaque nuit vers Amazon S3.

**Entités :** ec2, igw, n1, net, pub, s3, vm2, vpc

- igw → HTTPS 443 → ec2
- ec2 → HTTPS 443 → vm2
- vm2 → VPN chiffré → s3
- s3 → Copie chaque nuit → ?

**Explication / Correction :** Cloud hybride : le web dans AWS, la base chez le client, une liaison chiffrée et une copie dans un autre lieu.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q7 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : VM locale ou instance EC2*

**Question :** Comparez une VM du local et une instance EC2.
1. Donnez un point commun.
2. Qui répare le serveur physique du local ?
3. L’achat de ce serveur est-il du CAPEX ou de l’OPEX ?
4. Dans quel cas EC2 est-il plus intéressant ?

**Questions :**
1. Donnez un point commun.
2. Qui répare le serveur physique du local ?
3. L’achat de ce serveur est-il du CAPEX ou de l’OPEX ?
4. Dans quel cas EC2 est-il plus intéressant ?

**Réponse rédigée :** 1. Ce sont deux machines virtuelles, avec leur propre système. 2. La coopérative. 3. Du CAPEX. 4. Quand le besoin varie, par exemple pendant la récolte.

**Choix possibles (un seul par question) :**
- hyperviseur, invite, virtuel, systemedexploitation, propresysteme, processeur, isole
- cooperative, elle, technicien, nous, client, ellememe
- capex
- pic, vari, tempor, rapid, elastic, augment, alademande, court, besoinchang, recolte

**Explication / Correction :** Même technique, mais une autre façon de la fournir et de la payer.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q8 [Repérer sur la figure] (Niveau 3)
*Thème : Reconnaître ce qui manque*

**Question :** Le sous-sol n’est pas un cloud. Cliquez sur les 3 indices du sous-sol qui le montrent.

**Indices à cocher :** b, c, d

- [ ] a : 6 VM isolées par l’hyperviseur
- [x] b : Formulaire, 5 jours d’attente
- [x] c : Capacité bloquée à 128 Go
- [x] d : Coût identique, utilisé ou non
- [ ] e : Portail ouvert jour et nuit
- [ ] f : Système Debian à mettre à jour
- [ ] g : Instances ajoutées puis retirées
- [ ] i : Relevé mensuel des heures

**Explication / Correction :** Pas de libre-service, pas d’élasticité, pas de paiement à l’usage. Les VM isolées prouvent la virtualisation, rien de plus.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q9 [Associer] (Niveau 3)
*Thème : AWS ou le client ?*

**Question :** Dans le compte AWS de la clinique, qui doit faire chaque tâche ?
Le même choix peut servir plusieurs fois.

**Consignes :** Lisez chaque situation, puis choisissez le modèle qui la décrit.

- Activer la MFA des utilisateurs → **Le client**
- Alimenter le bâtiment en électricité → **AWS**
- Mettre à jour Debian sur les instances → **Le client**
- Choisir qui peut lire les dossiers → **Le client**
- Remplacer un serveur physique → **AWS**
- Contrôler les entrées du data center → **AWS**

**Explication / Correction :** Question à se poser : est-ce du matériel et du bâtiment, ou un réglage et des données ?

*Source : Data center, virtualisation, Docker et AWS*
---

### Q10 [Mini-cas / réponse rédigée] (Niveau 3)
*Thème : Des VM, donc un cloud ?*

**Question :** Le directeur affirme que le sous-sol est un cloud privé.
1. A-t-il raison ?
2. Donnez une caractéristique du cloud qui manque.

**Questions :**
1. A-t-il raison ?
2. Donnez une caractéristique du cloud qui manque.

**Réponse rédigée :** 1. Non, c’est seulement de la virtualisation. 2. Il manque le libre-service : il faut un formulaire et 5 jours d’attente.

**Choix possibles (un seul par question) :**
- non, faux, tort, pasraison
- libreservice, selfservice, attend, formulaire, portail, elastic, fixe, bloque, mesure, alusage, factur

**Explication / Correction :** Un cloud privé existe, mais il doit offrir les mêmes caractéristiques qu’un cloud public.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q11 [Schéma à dessiner] (Niveau 4)
*Thème : Architecture hybride*

**Question :** La clinique met son site et sa nouvelle base dans AWS, et garde une ancienne application chez elle. Dessinez cette architecture :
1. Le serveur web EC2 est dans un sous-réseau public, la base RDS dans un sous-réseau privé.
2. Internet arrive sur la passerelle Internet, reliée au serveur web.
3. Seul le serveur web interroge la base RDS.
4. La VM de l’ancienne application est sur l’hôte Proxmox VE et communique avec le serveur web.
5. Elle est copiée vers une sauvegarde, sur le site distant.

**Consignes du schéma :**
1. Le serveur web EC2 est dans un sous-réseau public, la base RDS dans un sous-réseau privé.
2. Internet arrive sur la passerelle Internet, reliée au serveur web.
3. Seul le serveur web interroge la base RDS.
4. La VM de l’ancienne application est sur l’hôte Proxmox VE et communique avec le serveur web.
5. Elle est copiée vers une sauvegarde, sur le site distant.

**Entités :** bkp, dis, ec2, igw, n1, net, old, pri, pub, rds, vpc

- igw → HTTPS 443 → ec2
- ec2 → HTTPS 443 → rds
- rds → MySQL 3306 → old
- rds → VPN chiffré → bkp
- bkp → Copie chaque nuit → ?

**Explication / Correction :** Public pour le site, privé pour la base, liaison chiffrée vers la clinique et copie dans un autre bâtiment.

*Source : Data center, virtualisation, Docker et AWS*
---

### Q12 [Mini-cas / réponse rédigée] (Niveau 4)
*Thème : VM locale ou instance EC2*

**Question :** Comparez une VM du sous-sol et une instance EC2.
1. Dans les deux cas, qui met à jour le système invité ?
2. Qui remplace un disque en panne pour l’instance EC2 ?
3. Comment paie-t-on une instance EC2 ?
4. Donnez une raison de garder une partie des machines à la clinique.

**Questions :**
1. Dans les deux cas, qui met à jour le système invité ?
2. Qui remplace un disque en panne pour l’instance EC2 ?
3. Comment paie-t-on une instance EC2 ?
4. Donnez une raison de garder une partie des machines à la clinique.

**Réponse rédigée :** 1. La clinique, dans les deux cas. 2. AWS. 3. À l’usage, selon les heures. 4. Garder le contrôle de données sensibles, ou utiliser un serveur déjà acheté.

**Choix possibles (un seul par question) :**
- clinique, client, nous, ellememe, utilisateur
- aws, amazon, fournisseur
- alusage, alheure, heure, consomm, utilis
- donnees, sensible, confidenti, loi, reglement, controle, maitris, stable, constant, dejaachete, dejapaye, latence, internet, ancien

**Explication / Correction :** Le bon choix dépend du besoin : variable, le cloud ; stable ou sensible, le local peut suffire.

*Source : Data center, virtualisation, Docker et AWS*
---

