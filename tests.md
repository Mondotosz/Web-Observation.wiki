# Documentation de tests

## Canvas de test

|                 |              |
| --------------- | ------------ |
| **Report name** | [name]       |
| **Date**        | [dd/mm/yyyy] |

### Tester

| Name | Email | Github profile link |
| ---- | ----- | ------------------- |

### Materiel/Software de test

| name   | type     | version | description                                   |
| :----- | :------- | :------ | :-------------------------------------------- |
| php    | software | 7.x.x   | Interpréteur php pour faire tourner le server |
| npm    | software | 7.5.4   | Dependency manager                            |
| chrome | software | 85.x.x  | Navigateur pour tester le site                |

### Tests

| title                                     | description                                             | date       | result | result description     |
| ----------------------------------------- | ------------------------------------------------------- | ---------- | :----: | ---------------------- |
| [View] create post input validation       | Is the validation working correctly?                    | xx/xx/2021 |   ✅   |                        |
| [Controller] create post input validation | Is the validation working correctly on the server side? | xx/xx/2021 |   ❌   | Xss injection possible |

<br>

---

## Fonctionnalités à tester

-   Vues
    -   Apparence (erreurs visuels / sens compréhensibilité des controls)
    -   Charge de travail
    -   Bon fonctionnement des contrôles
    -   Retour utilisateur
-   Controller
    -   Traitement et assainissement des données
    -   Sécurité (blockage des actions selon droits)
-   Model
    -   Format des données
    -   Risques de corruption
