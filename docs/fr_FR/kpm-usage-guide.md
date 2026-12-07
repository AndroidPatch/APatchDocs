# Guide d'utilisation de KernelPatch Module

[[toc]]

---

APatch dépend de KernelPatch, héritant de toutes ses fonctionnalités tout en étoffant ses capacités. Par conséquent, APatch supporte également les KernelPatch Modules (KPM). Une introduction sur l'utilisation des KPMs se trouve ci-dessous.

## Qu'est-ce qu'un KPM ?

Un KernelPatch Modules (KPM) est un type de module qui permet d'exécuter du code dans l'espace noyau, comparable à Loadable Kernel Modules (LKM). Ils peuvent effectuer certaines opérations que les AndroidPatch Module (APM) ne peuvent pas faire (ex. protection des images de partitions).

## Comment utiliser les KPM?

Il existe 3 moyens d'utiliser un KPM: Intégrer, Charger, et Installer.

__Note de traduction__
__Il semblerait que la documentation ne soit pas à jour, car mon appareil présente cette fonctionnalité sous la version d'APatch 11282.__

::: tip À PROPOS "D'INSTALLER"
À l'heure actuelle, APatch n'a pas implémenté la fonction "Installer" pour les KPMs, and vous pouvez seulement utiliser des KPMs via "Intégrer" or "Charger". Les développeurs de KernelPatch et d'APatch sont en train de travailler rapidement pour implémenter la fonction "Installer". Soyez patients.
:::

### Intégrer

`Intégrer` est une fonctionnalité qui intègre les KPMs directement dans le `noyau`. Les KPMs installés avec cette méthode seront fusionnés avec le `noyau` dans la `boot.img`, et sera chargé à la phase du démarrage `pre-kernel-init`.

L'intégration de KPMs peut être effectuée après le premier patch de la `boot.img` et après l'installation d'APatch.

#### Intégrer des KPMs lors du premier patch {#embed-kpms-at-first-patching}

1. [Patch](/install#how-to-patch) votre `boot.img` en suivant le guide du [Patch automatique](/install#automatically-patching) Après avoir complété l'étape 4, **NE POURSUIVEZ PAS**  jusqu'à la prochaine étape tout de suite.

2. Appuyez sur le bouton "Intégrer un KPM" and sélectionnez le KPM que vous souhaitez intégrer (Les fichiers kpm ont l'extension `.kpm`).

3. Vérifiez que le KPM est bien celui que vous souhaitez intégrer.

4. Complétez les étapes restantes du guide "Patch Automatique", et vous avez terminé.

#### Intégrer des KPMs après l'installation d'APatch

Après avoir installé APatch, le moyen d'intégrer des KPMs est similaire à l'installation d'APMs. Vous pouvez appuyez sur le bouton dans le coin inférieur droit and choisir "Intégrer un KPM". Les étapes restantes cna be referred to dans [Intégrer des KPM pour le premier patch](/kpm-usage-guide#embed-kpms-at-first-patching).

### Charger

`Charger` est une fonction permettant au noyau de charger des KPMs directement. Les KPMs installés de cette façon seront chargés immédiatement. Cependant, tous les KPMs seront perdus au prochain redémarrage.

La manière de charger des KPMs est semblable à l'installation d'APMs, la seule différence étant que vous n'aurez pas besoin de redémarrer votre appareil après le chargement de KPMs.

### Installer

__Note de traduction__
__Il semblerait que la documentation ne soit pas à jour, car mon appareil présente cette fonctionnalité sous la version d'APatch 11282.__

::: tip ATTENTION
KernelPatch et APatch n'ont pas encore implémenté la fonction "Installer" pour les KPMs. Toutes les descriptions ci-dessous sont spéculatives et décrivent le comportement attendu d'une option "Installer" pour KPMs.
:::

`Installer` est une fonction qui vous permettra d'installer des KPMs de façon similaire à des fichiers de module APM, dans des dossiers tels que `/data/adb/kpmodules` ou tout autre dossier similaire. Les KPMs installés de cette manière peuvent être chargés lors d'évenements spéciaux.
