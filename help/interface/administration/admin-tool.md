---
title: Affichage des utilisateurs et des détails utilisateur
description: En savoir plus sur l’outil d’administration dans CX Enterprise. Affichez une liste triable et filtrable de tous les utilisateurs et politiques de CX Enterprise.
index: true
feature: Admin Console
topic: Administration
role: Admin
level: Experienced
exl-id: 127eecdd-3862-48ba-8cf6-a8082d2b7bae
autotag-review: '2026-05-12T21:20:07.920Z'
TQID: 'https://experienceleague.adobe.com/UF7Yw3I7-TeV5zCGajQwMDyc57ousR8aRomOigntA68'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: f7bdf6be-dd3b-4d2d-ac52-0e62ed0d3102
    internal-label: Admin Console
feature_v2:
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: eb7e29b9-c5e9-4ed0-8e4b-6465dabb3cb1
    internal-label: Admin tools
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fd34ce3c983478c3efe2358b6fc90b30574936ce
workflow-type: tm+mt
source-wordcount: '945'
ht-degree: 11%
---
# Affichage des utilisateurs et des politiques de CX Enterprise {#view-cx-enterprise-users-and-policies}

L’[!UICONTROL outil d’administration] fournit une vue triable et filtrable des utilisateurs et des profils de produits dans votre organisation CX Enterprise. Utilisez-le pour passer en revue l’accès utilisateur, les rôles d’administration et l’activité de connexion, ou pour inspecter les utilisateurs, les groupes, les développeurs, les intégrations et les administrateurs associés à un profil de produit.

## Avant de commencer {#before-you-begin}

Vous devez disposer d’un accès administratif à CX Enterprise.

## Accès à l’outil d’administration {#access-the-admin-tool}

1. Connectez-vous à [Adobe Experience Cloud](https://experience.adobe.com/).

   ![Accès à l&#39;outil d&#39;administration](../assets/admin-tool.png)

1. Dans **[!UICONTROL Accès rapide]**, sélectionnez **[!UICONTROL Outil d&#39;administration]**.

   Vous pouvez également remplacer `home` par `admin` dans l’URL Experience Cloud.

La page [!UICONTROL Utilisateurs] s’ouvre.

## Affichage et filtrage des utilisateurs {#view-and-filter-users}

La page [!UICONTROL Utilisateurs] indique les utilisateurs qui ont accès à CX Enterprise dans votre organisation. Utilisez cette page pour consulter les droits d&#39;application et l&#39;activité de connexion récente.

![Page des utilisateurs de l’outil d’administration](../assets/admin-tool-users.png)

| Élément | Description |
| --- | --- |
| [!UICONTROL Nom] | Le prénom et le nom de l’utilisateur. Select du nom d’un utilisateur pour afficher des informations détaillées. |
| [!UICONTROL E-mail] | Adresse e-mail associée au compte de l’utilisateur. |
| [!UICONTROL Type d’ID] | Type d’identité du compte de l’utilisateur. Pour en savoir plus, voir [Types d&#39;identité dans Adobe Admin Console](https://helpx.adobe.com/fr/business/enterprise/identity-sso/set-up-identity/identity-types.html). |
| [!UICONTROL Solutions] | Applications CX Enterprise auxquelles l’utilisateur peut accéder. |
| [!UICONTROL Dernière connexion] | Date et heure les plus récentes auxquelles l’utilisateur s’est connecté à CX Enterprise. |

Pour personnaliser la liste des utilisateurs :

* Recherchez un utilisateur par nom ou adresse e-mail. Le texte de recherche correspond au texte saisi.
* Triez [!UICONTROL Nom], [!UICONTROL E-mail] ou [!UICONTROL Dernière connexion] par ordre croissant ou décroissant.
* Select **[!UICONTROL Filtrer par]** pour appliquer plusieurs filtres.

Lorsque vous appliquez plusieurs catégories de filtre, la vue les combine avec la logique ET. Plusieurs valeurs au sein de la même catégorie utilisent la logique OR.

| Élément | Description |
| --- | --- |
| [!UICONTROL Domaine D&#39;E-Mail] | Filtrez par une ou plusieurs chaînes de caractères dans l’adresse e-mail. Appuyez sur Entrée après chaque terme de recherche pour ajouter une autre valeur. |
| [!UICONTROL Type d’ID] | Filtrez par un ou plusieurs types d’identité. |
| [!UICONTROL Solution] | Filtrez par une ou plusieurs applications. |

## Affichage des informations sur les utilisateurs {#view-user-details}

1. Sur la page [!UICONTROL Utilisateurs], sélectionnez l’adresse e-mail de l’utilisateur.

   ![Afficher les détails de l&#39;utilisateur dans l&#39;outil d&#39;administration](../assets/admin-tool-user-details.png)

La vue détaillée affiche l’accès à l’application de l’utilisateur, les rôles administratifs et de produit, ainsi que les informations de connexion.

### À propos {#about-user}

La section **À propos** résume le compte utilisateur, notamment :

* Avatar de l’utilisateur et badge de l’administrateur système, le cas échéant
* Nom
* E-mail
* Nom d’utilisateur. Les comptes Federated ID peuvent utiliser un nom d’utilisateur différent de l’adresse e-mail.
* [Type d’identité](https://helpx.adobe.com/fr/business/enterprise/identity-sso/set-up-identity/identity-types.html)
* Pays
* Dernière connexion

### Résumé des solutions {#solutions-summary}

La section **Solutions** résume les applications CX Enterprise auxquelles l’utilisateur peut accéder, y compris un rôle d’administration de produit, le cas échéant.

### Accès aux produits {#product-access}

La **liste détaillée d&#39;accès aux produits** affiche tous les profils de produit affectés à l&#39;utilisateur.

| Élément | Description |
| --- | --- |
| [!UICONTROL Produit] | Le produit associé au profil de produit. |
| [!UICONTROL Instance] | L’instance, telle qu’un client ou une société de connexion, associée au produit et au profil de produit. |
| [!UICONTROL Profil de produit] | Nom unique du profil de produit. |
| [!UICONTROL Affecté par groupe] | Groupe d’utilisateurs qui associe l’utilisateur au profil de produit. Une valeur vide signifie que le profil de produit a été affecté directement. |
| [!UICONTROL Rôles de produit] | Rôle de l’utilisateur dans le profil de produit. Actuellement, ces informations s’appliquent uniquement aux profils de produits Adobe Target. |

## Affichage et filtrage des politiques {#view-and-filter-policies}

La page [!UICONTROL Politiques], également appelée page des profils de produit, affiche les profils de produit CX Enterprise de votre organisation. Utilisez cette page pour passer en revue les produits, les instances, les utilisateurs, les développeurs et les détails de profil.

![Page des politiques dans l&#39;outil d&#39;administration](../assets/admin-tool-policies.png)

| Élément | Description |
| --- | --- |
| [!UICONTROL Profil de produit] | Le nom du profil de produit. |
| [!UICONTROL Produit] | Le produit associé au profil de produit. |
| [!UICONTROL Instance] | Client ou société de connexion associé au profil de produit. Un tiret (-) indique que le produit n’utilise pas d’instances ou de clients uniques. |
| [!UICONTROL Nombre d&#39;utilisateurs] | Nombre d’utilisateurs uniques associés au profil de produit par le biais d’affectations directes ou de groupe. |
| [!UICONTROL Nombre de développeurs] | Nombre de développeurs et développeuses associés au profil de produit. |

Pour personnaliser la liste des politiques :

* Rechercher les profils de produits par nom.
* Triez [!UICONTROL Profil de produit], [!UICONTROL Produit], [!UICONTROL Instance], [!UICONTROL Nombre d’utilisateurs] ou [!UICONTROL Nombre de développeurs] par ordre croissant ou décroissant.
* Select **[!UICONTROL Filtrer par]** pour appliquer des filtres à une instance ou une solution.

| Élément | Description |
| --- | --- |
| [!UICONTROL Instance] | Filtrez par une ou plusieurs chaînes de caractères dans la colonne de l’instance. Appuyez sur Entrée après chaque terme de recherche pour ajouter une autre valeur. |
| [!UICONTROL Solution] | Filtrez par une ou plusieurs applications. |

## Afficher les détails de la politique {#view-policy-details}

1. Sur la page [!UICONTROL Politiques], sélectionnez le nom du profil de produit.

   ![Afficher les détails de la politique dans l&#39;outil d&#39;administration](../assets/admin-tool-policy-detail.png)

La vue détaillée présente les utilisateurs, les groupes, les développeurs, les intégrations, les administrateurs, les autorisations et les ressources associés au profil de produit.

Vous pouvez exporter les détails du profil de produit au format CSV :

* **Détails de l&#39;objet** : utilisateurs, groupes d&#39;utilisateurs, développeurs, intégrations et administrateurs
* **Autorisations et ressources** : autorisations et ressources incluses dans le profil de produit

### Résumé {#policy-summary}

La section **Résumé** affiche :

* Nom du profil de produit
* Nombre d’utilisateurs
* Nombre de développeurs
* Nombre d’intégrations
* Produits associés
* Instance

### Sujets {#detailed-subject-list}

La **liste d&#39;objets détaillée** affiche tous les utilisateurs, groupes d&#39;utilisateurs, développeurs, intégrations et administrateurs affectés au profil de produit.

| Tabulation | Description |
| --- | --- |
| [!UICONTROL Utilisateurs] | Utilisateurs inclus dans le profil de produit. La colonne [!UICONTROL Affecté par groupe] affiche les affectations basées sur des groupes. |
| [!UICONTROL Groupes D’Utilisateurs] | Groupes d’utilisateurs associés au profil de produit. |
| [!UICONTROL Développeurs et développeuses] | Développeurs associés au profil de produit. |
| [!UICONTROL Intégrations] | Intégrations associées au profil de produit. |
| [!UICONTROL Administrateurs et administratrices] | Administrateurs associés au profil de produit. |

### Autorisations et ressources {#permissions-and-resources}

Les **listes détaillées des autorisations et des ressources** affichent les autorisations et les ressources disponibles pour le profil de produit. Une coche (✔) indique qu&#39;un élément est inclus.

Les onglets et colonnes regroupent les articles en fonction des catégories de produits et de ressources qui s&#39;appliquent au profil de produit.

## Plus d’aide sur cette rubrique {#more-help}

* [Gestion des utilisateurs dans Adobe Admin Console](https://helpx.adobe.com/fr/business/enterprise/users/understand-user-management/user-management-overview.html)
