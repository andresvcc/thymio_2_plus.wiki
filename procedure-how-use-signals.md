### Étape 1 : Créer des Signals pour les Entités de Données

Un signal est une nouvelle fonctionnalité dans Angular qui permet de gérer des états réactifs de manière plus efficace. Un signal peut être considéré comme une sorte de "variable" réactive qui met à jour automatiquement les composants qui y sont abonnés lorsque sa valeur change.

La gestion de l'état global de l'application est une tâche qui appartient à la couche d'infrastructure. Les Signals ont une importance majeure dans cette couche.

**Exemple : Définition de Signal pour une liste d'utilisateurs**
```typescript
import { signal } from '@angular/core';

export interface Address {
  street: string;
  city: string;
  zipCode: string;
}

export interface User {
  id: number;
  name: string;
  email: string;
  addresses: Address[];
}

export const users = signal<User[]>([]);
```

### Étape 2 : Développer un Service pour Gérer les Données (CRUD)

Comme dans l'exemple il s'agit d'une liste d'utilisateurs, on pourrait à tort penser qu'il s'agit d'un service dans la couche de domaine. Cependant, étant donné que nous exécutons uniquement des actions CRUD sur les données sans appliquer de règles métier, nous pouvons être sûrs qu'il s'agit d'un service dans la couche d'infrastructure. Cette couche est responsable des actions de bas niveau telles que le stockage, la modification ou la suppression des données, ou encore l'envoi de requêtes à l'API concernant ces données.

**Exemple : Service pour gérer les utilisateurs**
```typescript
import { Injectable, inject } from '@angular/core';
import { users } from './users.signal';
import { API } from './api.service'; // Assuming there is an API service

@Injectable({
  providedIn: 'root'
})
export class UserService {
  private api = inject(API);

  addUser(user: User): void {
    users.update(currentUsers => [...currentUsers, user]);
  }

  getAllUsers(): User[] {
    return users();
  }

  updateUserList(): void {
    this.api.fetchUsers().then(newUsersList => {
      users.set(newUsersList);
    });
  }

  deleteUser(userId: number): void {
    users.update(currentUsers => currentUsers.filter(user => user.id !== userId));
  }
}
```

### Étape 3 : Injecter le Service dans les Composants

#### Utiliser le Service dans les Composants
Les composants sont les blocs de construction de l'interface utilisateur dans Angular. En injectant le service dans un composant, celui-ci peut accéder aux méthodes du service pour gérer les données des utilisateurs.

**Exemple : Composant pour afficher et gérer les utilisateurs**
```typescript
import { Component, OnInit } from '@angular/core';
import { UserService } from './user.service';
import { User, Address } from './users.signal';

@Component({
  selector: 'app-user-list',
  templateUrl: './user-list.component.html',
  styleUrls: ['./user-list.component.css']
})
export class UserListComponent implements OnInit {
  users: User[] = [];
  newName = '';
  newEmail = '';
  newAddress: Address = { street: '', city: '', zipCode: '' };

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.users = this.userService.getAllUsers();
  }

  addUser(): void {
    const newUser: User = {
      id: Date.now(),
      name: this.newName,
      email: this.newEmail,
      addresses: [this.newAddress]
    };
    this.userService.addUser(newUser);
    this.newName = '';
    this.newEmail = '';
    this.newAddress = { street: '', city: '', zipCode: '' };
  }

  deleteUser(userId: number): void {
    this.userService.deleteUser(userId);
  }
}
```

### Étape 4 : Mettre à Jour la Vue du Composant

#### Lier les Signals dans les Templates
Dans les templates des composants, vous pouvez lier les signals pour afficher les données et gérer les interactions des utilisateurs. Angular utilise des directives comme `*ngFor` pour itérer sur des listes et `[(ngModel)]` pour la liaison bidirectionnelle des données.

**Exemple : Template pour afficher la liste des utilisateurs**
```html
<ul>
  <li *ngFor="let user of users">
    {{ user.name }} - {{ user.email }} - {{ user.addresses[0]?.city }}
    <button (click)="deleteUser(user.id)">Supprimer</button>
  </li>
</ul>

<input type="text" [(ngModel)]="newName" placeholder="Nom">
<input type="email" [(ngModel)]="newEmail" placeholder="Email">
<input type="text" [(ngModel)]="newAddress.street" placeholder="Rue">
<input type="text" [(ngModel)]="newAddress.city" placeholder="Ville">
<input type="text" [(ngModel)]="newAddress.zipCode" placeholder="Code Postal">
<button (click)="addUser()">Ajouter Utilisateur</button>
```

### Conclusion
Utiliser des signals dans Angular permet de gérer l'état de votre application de manière plus réactive et efficace. En centralisant la logique des opérations CRUD dans un service et en injectant ce service dans les composants, vous pouvez assurer une meilleure organisation et réutilisabilité du code. Les signals mettent à jour automatiquement les composants qui y sont abonnés, simplifiant ainsi la gestion de l'état et améliorant la performance de votre application.