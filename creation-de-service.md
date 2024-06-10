### Étape 1 : Définir la Portée et la Couche du Service

Dans Angular, un service peut avoir deux types de portée : locale ou globale. De plus, un service peut appartenir à l'une des trois couches suivantes : domaine, application ou infrastructure. Il est essentiel de définir ces aspects pour s'assurer que le service adhère aux principes SOLID, en particulier le Principe de Responsabilité Unique (SRP), qui stipule qu'un module doit avoir une et une seule responsabilité.

#### Portée du Service

- **Portée Locale** :
  - **Définition** : Un service à portée locale est conçu pour être utilisé uniquement dans un contexte spécifique, comme dans un autre service ou un composant particulier. Il ne doit pas faire appel à d'autres services ni avoir une hiérarchie de dépendances ascendantes.
  - **Utilisation** : Ce type de service est indépendant des autres services et se concentre sur une fonctionnalité spécifique et autonome.
  - **Exemple** :
    ```typescript
    @Injectable()
    export class LocalService {
      constructor(private dependency: SomeDependency) {}

      performAction() {
        // Logique spécifique au service local
      }
    }
    ```
    Ici, `LocalService` utilise `SomeDependency`, mais n'a pas connaissance des autres services de l'application.

- **Portée Globale** :
  - **Définition** : Un service à portée globale est conçu pour gérer des données ou une logique qui doivent être partagées à travers toute l'application.
  - **Utilisation** : Ce service peut interagir avec d'autres services globaux et peut gérer la logique qui affecte plusieurs parties de l'application.
  - **Communication avec d'Autres Services** : Contrairement aux services locaux, les services globaux peuvent connaître et appeler d'autres services globaux pour coordonner des actions ou partager des données. Cependant, chaque service global doit avoir une seule responsabilité spécifique, se concentrant sur l'orchestration d'une seule action ou tâche, afin de maintenir la cohésion et de respecter les principes SOLID. Ils peuvent avoir des dépendances ascendantes, mais ne peuvent être une dépendance descendante que d'un autre service à portée globale.
  - **Exemple** :
    ```typescript
    @Injectable({
      providedIn: 'root'
    })
    export class GlobalService {
      constructor(private otherService: OtherGlobalService) {}

      fetchData() {
        this.otherService.getData().subscribe(data => {
          // Logique pour gérer les données globales
        });
      }
    }
    ```
    Dans cet exemple, `GlobalService` utilise `OtherGlobalService` pour obtenir des données, indiquant qu'il a une connaissance globale des autres services.

#### Couche du Service

Il est crucial de déterminer si le service appartient à la couche de domaine, à la couche d'application ou à la couche d'infrastructure :

- **Couche de Domaine** :
  - **Définition** : Les services de la couche de domaine encapsulent la logique métier essentielle. Ils gèrent les règles métier et les validations spécifiques au domaine de l'application.
  - **Stockage** : Ils doivent être stockés dans le dossier `/src/app/core/services/domain/nom-du-service`.
  - **Portée** : Ces services sont présumés être à portée globale par défaut.
  
- **Couche d'Application** :
  - **Définition** : Les services de la couche d'application orchestrent la logique d'application spécifique et les flux de travail ou les interactions avec l'utilisateur (UI/UX). Ils coordonnent les échanges entre les différentes parties de l'application, mais ne contiennent pas de logique métier.
  - **Stockage** : Ils doivent être stockés dans `/src/app/core/services/application/nombre-du-service/`.
  - **Portée** : Ces services peuvent être à portée locale ou globale selon le cas.
  
- **Couche d'Infrastructure** :
  - **Définition** : Les services de la couche d'infrastructure gèrent les détails techniques comme les accès aux données stockées dans le navigateur, la communication réseau, l'appel à l'API, etc. Ils fournissent des fonctionnalités techniques de bas niveau qui soutiennent les autres couches.
  - **Stockage** : Ils doivent également être stockés dans `/src/app/core/services/infrastructure/nombre-du-service/`.
  - **Portée** : Ces services doivent être à portée locale.

#### Recommandations

- **SRP et SOLID** : Un service doit se concentrer sur une seule tâche et bien la faire.
- **Service Local** : Un service local doit se consacrer à sa fonctionnalité spécifique sans se soucier de l'état global ou des autres services.
- **Service Global** : Un service global peut gérer des états partagés et coordonner des actions entre différentes parties de l'application, mais ne doit pas être surchargé de responsabilités locales.
- **Organisation** : Définir clairement la couche à laquelle appartient votre service dès le début aidera à maintenir votre code organisé, modulaire et facile à maintenir.

### Étape 2 : Définir les Types de Données Utilisés par le Service

Lors de la création d'un service, il est crucial de définir les types de données que le service manipulera. Ces types aident à assurer que les données sont manipulées de manière cohérente et sécurisée.

Dans notre projet, toutes les interfaces liées aux règles métier (couche de domaine) sont stockées dans le dossier `/src/app/core/services/domain/commonTypes`.

En revanche, les structures de données utilisées dans un service à portée locale et n'ayant pas de relation avec la couche de domaine, mais plutôt avec le fonctionnement interne de l'application (couche d'application ou d'infrastructure), sont stockées directement dans le dossier du service associé.

Dans le cas où les types de données sont réutilisés dans plusieurs services au sein de la couche d'application, ils doivent être stockés dans le dossier `/src/app/core/services/application/commonTypes`.

Les types définis dans la couche d'infrastructure sont forcément locaux, ils font donc partie du service et doivent être stockés dans son dossier.

Aucun type ou interface ne doit être utilisé dans deux couches différentes. Chaque couche doit avoir une indépendance forte et ses propres définitions de types.

#### Définition des Types en TypeScript

1. **Types de Base** :
   - Utilisez des types primitifs comme `string`, `number`, `boolean`, etc.
   - Exemple :
     ```typescript
     let nom: string;
     let âge: number;
     let estActif: boolean;
     ```

2. **Interfaces** :
   - Les interfaces sont utilisées pour définir la structure d'un objet et sont utiles pour définir les objets de la couche de domaine. Elles peuvent hériter d'autres classes et vous pouvez redéclarer une même interface que TypeScript fusionnera automatiquement.
   - Exemple :
     ```typescript
     interface Utilisateur {
       id: number;
       nom: string;
       email: string;
     }
     ```

3. **Types** :
   - Les types sont similaires aux interfaces mais font référence à des types de données abstraits et ne doivent pas être utilisés pour définir des objets dans la couche de domaine, mais dans la couche d'infrastructure. Ils sont plus flexibles et permettent d'utiliser des déclarations d'union pour définir des types complexes.
   - Exemple :
     ```typescript
     type État = 'actif' | 'inactif';
     type Produit = {
       id: number;
       nom: string;
       prix: number;
     };
     ```

#### Organisation des Types dans Angular

1. **Types Liés à la Couche de Domaine** :
   - Stockez ces types dans le dossier `core`.
   - Exemple :
     ```typescript
     // src/app/core/models/utilisateur.model.ts
     export interface Utilisateur {
       id: number;
       nom: string;
       email: string;
     }
     ```

2. **Types pour le Fonctionnement Interne de l'Application (couche d'infrastructure)** :
   - Stockez ces types dans le dossier du service spécifique.
   - Exemple :
     ```typescript
     // src/app/core/services/local-service/local-data.type.ts
     export type LocalData = {
       id: string;
       value: any;
     };
     ```

#### Utilisation des Types dans Angular

1. **Définition des Types dans les Services** :
   - Déclarez les types que votre service va manipuler.
   - Exemple :
     ```typescript
     @Injectable({
       providedIn: 'root'
     })
     export class UtilisateurService {
       private utilisateurs: Utilisateur[] = [];
     }
     ```

2. **Méthodes du Service** :
   - Utilisez les types définis pour spécifier les types de données que les méthodes du service vont retourner ou recevoir.
   - Exemple :
     ```typescript
     @Injectable({
       providedIn: 'root'
     })
     export class UtilisateurService {
       private utilisateurs: Utilisateur[] = [];

       getUtilisateurs(): Utilisateur[] {
         return this.utilisateurs;
       }

       ajouterUtilisateur(utilisateur: Utilisateur): void {
         this.utilisateurs.push(utilisateur);
       }
     }
     ```

3. **Gestion des Données Asynchrones** :
   - Utilisez `Observable` ou `Promise` pour gérer les données asynchrones, en spécifiant le type de données attendu.
   - Exemple :
     ```typescript
     import { Observable, of } from 'rxjs';

     @Injectable({
       providedIn: 'root'
     })
     export class UtilisateurService {
       private utilisateurs: Utilisateur[] = [];

       getUtilisateurs(): Observable<Utilisateur[]> {
         return of(this.utilisateurs);
       }
     }
     ```



#### Bonnes Pratiques

- **Cohérence** : Définissez et réutilisez autant que possible les mêmes types lorsqu'ils se réfèrent aux mêmes objets ou prototypes.
- **Documentation** : Documentez vos types et leurs utilisations pour que les autres développeurs comprennent clairement les attentes du service.
- **Modularité** : Gardez vos définitions de types dans des fichiers séparés si elles sont partagées entre plusieurs services ou composants.
- **Utilisation de Classes** : Si vous devez effectuer des vérifications sur l'intégrité des données ou des opérations de cohérence, envisagez d'utiliser une classe au lieu d'un type de données abstrait.
- **Interfaces pour les Retours de Méthodes** : N'utilisez pas un type de données abstrait pour définir le retour d'une méthode dans un service; dans ce cas, utilisez une interface. Cependant, pour définir les paramètres d'une fonction ou d'une méthode, vous pouvez utiliser un type de données abstrait.

Définir clairement les types de données que va manipuler votre service aide à prévenir les erreurs et améliore la maintenabilité et la lisibilité du code.

### Étape 3 : Créer le Service

1. **Emplacement du Service** :
   Les services doivent être créés dans le dossier `src/app/core/services`.

2. **Générer le Service** :
   Utilisez Angular CLI pour générer le service. Ouvrez votre terminal et exécutez :
     ```sh
     ng generate service core/services/couche-du-service/YourServiceName
     ```
   Cela crée deux fichiers :
   - `your-service-name.service.ts`
   - `your-service-name.service.spec.ts`.

### Étape 4 : Configurer et Préparer le Composant pour Être Utilisé

1. **Utiliser le Décorateur Injectable** :
   `@Injectable({ providedIn: 'root' })` : Ce décorateur fait du service un singleton et le rend disponible dans toute l'application grâce à l'injection de dépendances.
   
   - Exemple :
     ```typescript
     import { Injectable } from '@angular/core';

     @Injectable({
       providedIn: 'root'
     })
     export class YourServiceName {
       constructor() { }
     }
     ```

### Étape 5 : Utiliser le Service dans un Autre Service ou Composant

1. **Injecter le Service dans les Composants** :
   Pour utiliser le service dans un composant, Angular propose deux méthodes : l'injection traditionnelle via le constructeur et l'utilisation de la fonction `inject()`, disponible à partir d'Angular 14, qui permet une injection plus directe et flexible.

**Méthode 1 : Injection via le Constructeur** :
   C'est la méthode traditionnelle et la plus courante pour injecter des services dans Angular.

   - Exemple :
     ```typescript
     import { Component, OnInit } from '@angular/core';
     import { YourServiceName } from 'src/app/core/services/your-service-name.service';

     @Component({
       selector: 'app-your-component',
       templateUrl: './your-component.component.html',
       styleUrls: ['./your-component.component.css']
     })
     export class YourComponent implements OnInit {
       constructor(
       private yourService: YourServiceName // <- ici se fait l'injection
       ) { } 
     }
     ```

   Dans cet exemple, le service `YourServiceName` est injecté dans le constructeur du composant. Angular se charge de fournir une instance du service lors de la création du composant.

**Méthode 2 : Utiliser la Fonction `inject()`** :
   La fonction `inject()` permet d'injecter des dépendances directement dans des fonctions et méthodes sans passer par le constructeur, ce qui peut simplifier la gestion des dépendances, notamment dans des scénarios d'héritage et de réutilisabilité du code.

   - Exemple :
     ```typescript
     import { Component, OnInit, inject } from '@angular/core';
     import { YourServiceName } from 'src/app/core/services/your-service-name.service';

     @Component({
       selector: 'app-your-component',
       templateUrl: './your-component.component.html',
       styleUrls: ['./your-component.component.css']
     })
     export class YourComponent implements OnInit {
       private yourService = inject(YourServiceName); // <- ici se fait l'injection
     }
     ```

   Dans ce cas, `inject(YourServiceName)` est utilisé pour obtenir une instance du service directement dans le composant, éliminant le besoin de déclarer le service dans le constructeur.

### Avantages de l'Utilisation de `inject()`

- **Réutilisabilité** : Facilite le partage de code entre composants sans avoir à injecter les mêmes dépendances à plusieurs reprises.
- **Inférence de Types** : Le type de la dépendance injectée est déduit automatiquement.
- **Simplification dans l'Héritage** : Permet de gérer plus facilement les dépendances dans les classes qui étendent d'autres classes.

### Considérations

- **Disponibilité** : `inject()` n'est disponible que dans les contextes d'injection de dépendances, il ne peut donc pas être utilisé dans les modèles ou DTOs.

Mettre en œuvre l'injection de dépendances correctement améliore la modularité et la maintenabilité de l'application, en s'assurant que chaque composant et service reçoit les instances nécessaires de manière efficace et organisée.

### Conclusion

Cette procédure détaille comment créer un service dans Angular, comment gérer l'état global en utilisant des signaux, et comment communiquer ce service avec d'autres services dans votre application. Les services dans Angular permettent de gérer la logique métier et l'état de manière centralisée et réutilisable, ce qui facilite la maintenance et la scalabilité de votre application.