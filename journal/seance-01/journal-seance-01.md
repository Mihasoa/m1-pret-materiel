# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | 002575|
| **Nom et prénom** | RANDRIAMIARANA Haingotiana Mihasoa Briane|
| **Date** | 23/12/2026|
| **Durée réelle** | |
| **Dépôt public** | https://github.com/Mihasoa/m1-pret-materiel.git|
| **Chemin de ce journal** | journal/seance-01/journal-seance-01.md |
| **Dernier commit** | |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☒ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☒ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☒ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☒ | ☐ | ☐ |
| Tests responsive | ☐ | ☒ | ☐ | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 23:40| 1 | Squelette liste.html complété (8 trous), 4 équipements saisis, validateur chatgpt| 7e trou <main></main> au lieu de <div></div> et aussi pour envoyé le id vers la page de details| IA|
| 11:04| 2 |Squelette formulaire.html complété | | |
|14:00 | 3 | Bootsrap de liste.html| j'ai rien su sur le bootstrap| j'ai tout demandé à chat|
| 16:10| 4 | faire des captures d'ecrans| | |
| 19:30| 5 | page detail.html| bootstrap toujours en galere| demandé à IA|
| | 6 | | | |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : 
-adapte l'affichage par rapport au taille d'écran utiliser
-sépare l'entête du contenu 

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : id c'est surtout pour le repère de css pour se repérer dans la page HTML mais name c'est pour appeler la valeur 

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse :La classe navbar-expand-lg signifie que :
- à partir de 992 px, la navigation s'affiche en version dépliée ;
- en dessous de 992 px, elle se replie.

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** :partie 1 , niveau 1 
- **Essai seul avant le prompt** (durée, résultat) : 15min,nav il manquait : class="navbar navbar-expand-lg" , j'ai pas mis de id dans le href des equipements, j'ai mis div au lieu de main entre le header et le footer 
- **Prompt envoyé** : voici mon tp je ne devrais pas utiliser l'ia pour les reponses donnes moi juste les documents où je puisse apprendre sur le html comme ça j'apprends en meme temps sans te demander les reponses
- **Réponse retenue** (résumé) : le main sert à mettre délimiter le contenu principal,navbar-expand sert à délimiter le seuil
- **Réponse rejetée ou modifiée**, avec la raison :aucune
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) :https://www.w3schools.com/html/html5_semantic_elements.asp,https://developer.mozilla.org/fr/docs/Learn_web_development/Getting_started/Web_standards
test dans navigateur chrome + inspecter et utilisation du mode responsive , 
- **Apprentissage** (une phrase, avec vos mots) :navbar est trés utile pour une page responsive 

### Échange n° 2
Aucun échange
14min
- **Partie / niveau** :
- **Essai seul avant le prompt** :
- **Prompt envoyé** :
- **Réponse retenue** :
- **Réponse rejetée ou modifiée** :
- **Vérification effectuée** :
- **Apprentissage** :

*(Dupliquez le bloc autant de fois que nécessaire.)*

### Échange n° 3

- **Partie / niveau** :Partie3 niveau2 
- **Essai seul avant le prompt** : j'ai meme pas essayé sans un prompt
- **Prompt envoyé** : comment je fais ceci (en sitant les etapes du cahier de charge)  je ne connais rien à bootstrap
- **Réponse retenue** : il m'a donné lignes par lignes avec les explications
- **Réponse rejetée ou modifiée** : null
- **Vérification effectuée** : inspecter du navigateur
- **Apprentissage** : 

### Échange n° 4
Aucun echange 10min
- **Partie / niveau** :Partie3 niveau2 
- **Essai seul avant le prompt** : j'ai meme pas essayé sans un prompt
- **Prompt envoyé** : comment je fais ceci (en sitant les etapes du cahier de charge)  je ne connais rien à bootstrap
- **Réponse retenue** : il m'a donné lignes par lignes avec les explications
- **Réponse rejetée ou modifiée** : null
- **Vérification effectuée** : inspecter du navigateur
- **Apprentissage** : 


### Échange n° 5

- **Partie / niveau** :Partie5 niveau2 
- **Essai seul avant le prompt** : 20 min ça a bien marché mais sans bootrap du coup absence de style
- **Prompt envoyé** : appliques du bootstrap donnes moi où devrais je les mettre 
- **Réponse retenue** : il m'a donné lignes par lignes avec les explications
- **Réponse rejetée ou modifiée** : null
- **Vérification effectuée** : 
- **Apprentissage** : 
---

## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| | | | |

---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :
- **Démarche suivie** :
- **Résultat** (captures dans `journal/seance-01/captures/`) :
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
|---|---|---|
| Nombre de classes sur la page liste | | |
| Lisibilité du HTML | | |
| Rapidité pour obtenir un premier résultat | | |
| Liberté de personnalisation | | |

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> 

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> 

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> 

**4. Différence entre `container` et `container-fluid`**

> 

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> 

**6. Intérêt et coût d'un framework CSS**

> 

---

## 7. Bilan

- **Une notion maintenant claire** :
- **Une notion encore floue** :
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :
- **Part du travail assistée par l'IA** (estimation en %) :
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

---

## 8. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur
- [ ] Numéro ETU renseigné en tête de journal
- [ ] Journal placé dans `journal/seance-01/` du dépôt public
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [ ] Sources placées dans `seance-01/`, commits poussés
- [ ] Tag `seance-01` créé et poussé
