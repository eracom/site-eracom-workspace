# Documentation mise en page

Informations pour le développement.

## Largeur du site

Selon la maquette originale 2025-26, la largeur maximum du site est définie à *1728px*. Cette valeur est définie de la façon suivante:  
Dans le **Gestionnaire de styles > Styles de thème > Eléments > Container** : **Largeur** est défini à 1728.

<img width="444" height="54" alt="image" src="https://github.com/user-attachments/assets/0cfb9be2-3d52-42ca-a30e-6b140cfa77a7" />

Etant donné que le **Container** fonctionne en Flexbox, cette largeur est une "largeur maximum" et pas une largeur fixe.

Dans les variables typo, on part du principe que l'écran le plus petit est **360px**, et le plus grand **1728px**.

## Principes importants

### 1. Padding sur les Sections

On donne aux éléments **Section** un réglage de "Padding" à gauche et à droite, avec la variable var(--space-L). Cela assure que le contenu ne touche pas le bord. Ce réglage est fait sur le modèle de l'élément Section, il n'est pas nécessaire de l'appliquer à la main partout.

<img width="550" height="114" alt="image" src="https://github.com/user-attachments/assets/c2ff2627-2588-409d-a33d-dc0472a65461" />

### 2. Largeur maximale des Container. 

Les **Container** n'ont pas de marge ou padding, mais leur largeur maximale est définie (voir ci-dessus).

## Pour les page éditées dans WordPress Blocks Editor

Ces pages utilisent un modèle généré par défaut, et n'ont pas le système Section > Container. Elles sont influencés par un code CSS personnalisé. Ce code se trouve sous : **Gestionnaire de styles > Styles de thème > Feuille de style**. Il cible les éléments #brx-content.wordpress qui identifient le contenu édité dans WordPress.

La difficulté: le contenu WordPress étant dans un seul élément Article, on ne peut pas atteindre exactement le même réglage qu'avec une combinaison Section > Container.
