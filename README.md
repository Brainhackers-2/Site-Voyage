# Projet AirTravel  
Site web vitrine – HTML / CSS / JavaScript

## 1. Présentation du projet
Le projet **AirTravel** est un site web vitrine statique destiné à la présentation d’une agence de voyage.  
Il permet de mettre en avant des destinations populaires, de présenter l’agence et de proposer un formulaire de contact.

Le site a été réalisé à l’aide des technologies front-end de base :
- HTML5
- CSS3
- JavaScript (niveau introductif)

---

## 2. Vidéo de référence
La réalisation du projet s’appuie sur la vidéo pédagogique suivante :

Lien :  https://www.youtube.com/watch?v=Nftk_pCOMnQ&list=PLuMW20nBgcbr6NyyY_d-76ujdG2-22WHU

Cette vidéo explique la conception complète d’un site vitrine de voyage, depuis la structure HTML jusqu’au design responsive et aux interactions simples en JavaScript.
---

## 3. Difficultés rencontrées

Les difficultés rencontrées au cours de ce projet ont été à la fois méthodologiques et techniques.

### 3.1 Suivi du tutoriel vidéo

La principale difficulté a concerné le suivi du tutoriel vidéo. Le rythme très rapide, combiné à l’absence d’explications orales, a rendu la compréhension complexe. L’auteur écrit le code de manière continue avant de revenir modifier certaines parties déjà écrites, ce qui empêche d’identifier immédiatement le rôle de chaque section et l’impact des modifications sur le rendu final. Il a donc été nécessaire de mettre fréquemment la vidéo en pause, de revenir en arrière et de comparer ligne par ligne le code, afin de corriger des erreurs de syntaxe ou des lignes manquantes visibles lors de l’exécution.

### 3.2 Structuration du HTML

La structuration du HTML a constitué un défi important. L’utilisation correcte des balises sémantiques telles que "section"et des identifiants "id" pour assurer la navigation interne demandait une organisation rigoureuse du contenu. La liaison entre le menu et les différentes parties de la page devait être cohérente afin de garantir à la fois la lisibilité du code et la clarté de l’affichage.

### 3.3 Mise en forme avec CSS

La mise en forme avec CSS a posé plusieurs difficultés, notamment l’utilisation combinée de "Flexbox" et de "Grid" pour organiser la mise en page. Le positionnement fixe du header (position: fixed) a provoqué des problèmes de décalage lors du défilement. Le responsive design, mis en œuvre à l’aide des media" queries", a nécessité plusieurs ajustements pour obtenir un affichage correct sur différents écrans. La compréhension des transitions et animations CSS (effets hover, menu animé) était également indispensable pour améliorer l’expérience utilisateur sans complexifier le code.

### 3.4 Interactivité en JavaScript

L’interactivité en JavaScript s’est principalement concentrée sur le menu responsive. La difficulté résidait dans l’utilisation de "classList.toggle()"" pour gérer dynamiquement les classes CSS, ainsi que dans la compréhension de l’interaction entre JavaScript et CSS afin de produire des effets visuels simples et fonctionnels.

### 3.5 Intégration des médias et ressources externes

L’intégration des médias a également présenté des contraintes. L’insertion d’une vidéo HTML via la balise <video>, l’intégration de Google Maps à l’aide d’un <iframe>, ainsi que la gestion correcte des chemins relatifs des images et fichiers multimédias ont nécessité plusieurs essais pour obtenir un affichage fonctionnel et responsive.
Par ailleurs, l’intégration des polices Google Fonts a été compliquée par l’évolution de la plateforme. L’interface actuelle diffère de celle utilisée dans le tutoriel, ce qui a obligé à récupérer manuellement l’URL de la police et à l’intégrer dans le fichier CSS à l’aide de la règle @import.

### 3.6 Apports du projet

Malgré ces difficultés, ce projet a permis de renforcer la capacité à analyser un code existant, à corriger des erreurs et à mieux comprendre l’interaction entre HTML, CSS et JavaScript dans la réalisation d’un site web responsive et fonctionnel.
---

## 4. Fonctionnement du site

### 4.1 Type de site
Le site est un **site statique**, sans base de données ni serveur backend.  
Il est destiné uniquement à la présentation visuelle et informative.

### 4.2 Description des sections
- **Accueil** : présentation générale et formulaire de recherche fictif.
- **À propos** : description de l’agence avec une vidéo illustrative.
- **Destinations** : affichage de destinations populaires avec effets de survol.
- **Contact** : formulaire de contact et carte géographique intégrée.

### 4.3 Navigation et responsive design
- Navigation interne via des liens ancrés.
- Menu responsive adapté aux écrans mobiles grâce au CSS et au JavaScript.
- Affichage dynamique du menu hamburger sur petits écrans.
---

## 5. Limites du projet
- Les formulaires ne sont pas fonctionnels (aucun traitement des données).
- Contenu textuel majoritairement fictif.
---

## 6. Conclusion
Ce projet a permis de consolider les bases du développement web front-end, notamment :
- la structuration d’une page HTML,
- la mise en forme avec CSS moderne,
- la création d’un site responsive,
- l’ajout d’interactions simples avec JavaScript.

Il constitue une base pédagogique solide, mais nécessite des améliorations techniques pour une utilisation professionnelle réelle.
