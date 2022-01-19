## Version 3.1.0

Différences vis-à-vis de la version précédente :

- tout le monde peut migrer ses données du plugin vers le coeur
- Les champs supplémentaires ne sont toujours pas repris dans le coeur.

Vous pouvez avoir ces données et leurs modifications dans l'onglet "Eléments associés depuis le plugin".
Cet onglet ne comprend désormais que la modification des champs supplémentaires ; pour la modification des éléments associés, passer par l'onglet "Eléments" du coeur.


## Nouveauté version 3.0.0 (GLPI 9.5.0 ou 9.5.1)

Depuis la version 3.0.0, l'objet Applicatif est compris dans le coeur de GLPI, sous le menu Gestion.

Toutefois, cette reprise comporte plusieurs différences :
- en version 9.5.0 et 9.5.1, le champ "associable à un ticket" n'est pas présent
- les champs supplémentaires ne sont pas repris

Migration du plugin en version 3.0.0 (GLPI 9.5.0 ou 9.5.1) :

-> si vous utilisez le champ **associable à un ticket**, la migration n'est pas possible, il faut attendre la version 9.5.2 de GLPI et la version 3.1.0 du plugin

-> si vous n'utilisez pas ce champ, la migration de vos données est effectuée automatiquement dans les tables du coeur.

Toutefois, et afin que tous les ID soient bien repris, **il faut que les tables du coeur** :
- glpi_appliances
- glpi_ appliances_items
- glpi_appliancetypes
- glpi_appliancerelations
- glpi_applianceenvironments

**soient vides**

Vos préférences ainsi que les contrats, tickets, recherches sauvegardées, problèmes, documents, historique, notes et informations financières liés aux différents applicatifs sont également repris.

Les anciennes tables du plugin migrées sont renommées en backup_plugin_appliances....
Merci de les conserver quelques versions.

Concernant les champs supplémentaires, le plugin ajoute un onglet Champs dans l'applicatif. Cet onglet fonctionne comme dans les précédentes versions.

Concernant la modification des composants à relier et des champs supplémentaires (ajout, suppression, modification), celle-ci peut s'effectuer dans l'onglet "Eléments associés depuis le plugin".
Il n'est plus possible de modifier les champs supplémentaires depuis l'objet.

Si vous n'utilisez ni les champs supplémentaires, ni le champ "associable à un ticket", vous pouvez, après la migration (qui transferera vos données) supprimer le plugin





# Présentation du plugin appliances

Old name : applicatifs

Ce plugin permet de créer et de recenser les applicatifs de votre parc et de relier à des matériels.

On peut aussi lier des documents et des tickets.

# Installation

Après la décompression de l'archive dans la dossier plugin de glpi connectez vous sur GLPI en tant qu'administrateur :

Menu : Configuration / Plugins / Applicatifs / Installation

Cette opération permet de créer les tables utilisées par l'extension.

# Gestion des droits

**0.72 :**

Menu : Administration / Profils / Onglet Applicatifs

**0.71 :**

Menu : Configuration / Plugins / Applicatifs / Gestion des droits par profil

Cette étape vous permet de définir les profils utilisateurs qui pourront utiliser l'extension.

# Particularités

Ce plugin peut être utilisé conjointement avec le plugin archires.
