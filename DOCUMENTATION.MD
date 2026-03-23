# Documentation du Projet

Bonjour, voici ma documentation de projet. Malheuresement, je n'ai pas pus finir le CSS.

## Structure HTML
- **Titre** : "Lumur - Lumière Urbaine"

### Ressources externes
- **Polices** :
  - Google Fonts : Roboto
  - Google Fonts : Monoton

### Sections principales

#### 1. En-tête/Barre de navigation
- **Logo** : Image SVG
- **Menu de navigation** : Liens vers Programmation, Horaire, Artistes, Billets, Partenaires, Témoignages, Contact
- **Bouton CTA** : "Obtenez vos billets." (Obtenez vos billets)

#### 2. Section Hero
- **Titre** : "LUMIÈRE.URBAINE" avec effet de texte lumineux
- **Sous-titre** : "3 jours de musique et d'art immersif." (3 jours de musique et d'art immersif)
- **Boutons** :
  - Principal : "Acheter des billets" (Acheter des billets)
  - Secondaire : "En savoir plus" (En savoir plus)

#### 3. Section Programmation
- **Titre** : "PROGRAMMATION"
- **Cartes** : Trois cartes pour chaque jour (Vendredi, Samedi, Dimanche)
  - Chaque carte a un badge indiquant le jour
  - Zone de contenu avec titre du jour et sous-titre

#### 4. Section Horaire
- **Titre** : "HORAIRE"
- **Sous-titre** : "Consulter notre horaire des performances." (Consultez notre horaire des performances)
- **Cartes** : Trois cartes pour chaque jour avec :
  - Images d'icônes
  - Titre du jour et horaires des performances

#### 5. Section Artistes
- **Titre** : "Artistes"
- **Cartes** : Quatre cartes d'artistes avec :
  - Badge "En vedette" pour le premier artiste
  - Noms des artistes et genres
  - Artistes d'exemple : Bob, George, Mélo Super Nova, Marie la Kid Synthétique

#### 6. Section Billets
- **Titre** : "Billets"
- **Types de billets** :
  - Standard : 50$
  - VIP : 100$
  - Passeport 3 jours : 120$
- Icônes pour embellir la page.

#### 7. Section Partenaires
- **Titre** : "Partenaires"
- **Sous-titre** : "Nos précieux partenaire" (Nos précieux partenaires)
- Logos et noms des partenaires.

#### 8. Section Témoignages
- **Titre** : "Témoignages"
- **Sous-titre** : "Écouter ce que les gens disent!" (Écoutez ce que les gens disent !)
- Deux témoignages d'Anne et Marco

#### 9. Section Contact
- **Titre** : "Contact"
- **Sous-titre** : "Nous aimerons avoir de vos nouvelles!" (Nous aimerions avoir de vos nouvelles !)
- **Formulaire** avec champs :
  - Nom
  - Email
  - Message
- Boutons : Annuler, Envoyer

#### 10. Pied de page
- Bouton CTA : "Obetenez vos billets" (Obtenez vos billets)
- Liens : Politique de confidentialité, Conditions d'utilisation
- Copyright : "© 2023 Festival Lumière Urbaine"

## Styles CSS

### Variables CSS
```css
:root {
    /* Couleurs */
    --primary-color: #118AB2;      /* Bleu */
    --title-color: #073B4C;        /* Bleu foncé */
    --badge-color: #FFD166;        /* Jaune */
    --background-color: #F0F0F0;   /* Gris clair */
    --text-color: #333333;         /* Gris foncé */
    --text-color2: #FFF;           /* Blanc */

    /* Polices */
    --font-primary: 'Roboto', sans-serif;
    --font-secondary: 'Monoton', cursive;

    /* Tailles de police */
    --font-size-large: 2.5rem;
    --font-size-medium: 1.5rem;
    --font-size-small: 1rem;

    /* Espacement */
    --spacing-small: 0.5rem;
    --spacing-medium: 1rem;
    --spacing-large: 2rem;
    --spacing-xlarge: 3rem;
}
```

### Approche de mise en page
- **Flexbox** : Utilisé extensivement pour les mises en page responsives
### Composants de style

#### Barre de navigation
- Hauteur fixe : 5rem
- Arrière-plan sombre : `#073B4C`
- Mise en page flex avec logo, liens de navigation et bouton CTA

#### Section Hero
- Hauteur complète : 45.5625rem
- Image d'arrière-plan sans répétition
- Contenu centré avec effet de titre lumineux
- Deux boutons avec différents styles

#### Cartes
- Style cohérent pour les cartes de programmation, horaire et artistes
- Rayon de bordure, bordures subtiles et couleurs d'arrière-plan
- Éléments de badge pour la mise en évidence

#### Palette de couleurs
- **Bleu principal** (#118AB2) : Utilisé pour les boutons, accents et sections
- **Bleu foncé** (#073B4C) : Titres et arrière-plans sombres
- **Jaune** (#FFD166) : Badges et mises en évidence
- **Gris clair** (#F0F0F0) : Arrière-plans
- **Blanc** (#FFF) : Arrière-plans de contenu des cartes

#### Typographie
- **Titres** : Police Monoton pour les titres principaux
- **Texte du corps** : Police Roboto pour les paragraphes et sous-titres
- **Tailles** : Grande (2.5rem), Moyenne (1.5rem), Petite (1rem)