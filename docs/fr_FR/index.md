---
# https://vitepress.dev/reference/default-theme-home-page
layout: home

hero:
  name: "APatch"
  text: "Nouvelle méthode de rooting pour le noyau"
  tagline: Solution de rooting universelle pour les noyaux 3.18 à 6.12
  image:
    src: /logo.png
    alt: APatch
  actions:
    - theme: brand
      text: Commencer
      link: /fr_FR/what-is-apatch
    - theme: alt
      text: Voir sur GitHub
      link: https://github.com/bmax121/APatch
    - theme: alt
      text: Contribuer à la documentation
      link: https://github.com/AndroidPatch/APatchDocs
<<<<<<< HEAD

features:
=======
::: warning Info
  Si vous avez un retour à faire sur la traduction française, veuillez me contacter sur [Github](https://github.com/Oxyde38/APatchDocs)
:::
>>>>>>> b6ade0e09d710c6b62c48c2d34b0c43df3b995ea
  - title: Basée sur le noyau
    details: APatch s'exécute dans l'espace noyau et permet une meilleure dissimulation que les méthodes basées dans l'espace utilisateur.
  - title: Contrôle d'accès des droits root
    details: Seulement les applications autorisées auront la permission de voir ou d'utiliser su, toutes les autres applications ne seront pas affectées.
  - title: APModule
    details: Modules semblable à Magisk pris en charge
  - title: KPModule
    details: Un support pour modules qui vous permettra d'injecter du code dans le noyau (kernel) (Fournit les fonctions du noyau inline-hook et syscall-table-hook).
---
