# TP 01 — Réponses

## Questions rapides et expériences des exercices

### 5.1 — Retirer `Header` du tableau `imports`

`ng serve` / `ng build` affiche :

```
✘ [ERROR] NG8001: 'app-header' is not a known element:
1. If 'app-header' is an Angular component, then verify that it is included in the '@Component.imports' of this component.
2. If 'app-header' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@Component.schemas' of this component to suppress this message.
```

Un composant standalone ne connaît que les composants, directives et pipes listés dans son
tableau `imports`. Sans l'import, le compilateur ne sait pas à quoi correspond la balise
`<app-header>`.

### 5.2 — Pourquoi `selectedUser().name` et non `selectedUser.name` ?

`selectedUser` n'est pas l'objet utilisateur mais un **signal** qui le contient. Un signal est une
fonction : on lit sa valeur en l'appelant, `selectedUser()`. `selectedUser.name` chercherait une
propriété `name` sur la fonction signal elle-même (`undefined`). L'appel enregistre aussi la
dépendance : le template sait qu'il doit se mettre à jour quand le signal change.

### 5.3 — Supprimer `[user]="user"` dans `app.html`

```
✘ [ERROR] NG8008: Required input 'user' from component User must be specified.
```

C'est une bonne chose : avec `input.required()`, l'oubli est détecté **à la compilation**, au lieu
de produire à l'exécution une erreur du type « Cannot read properties of undefined (reading
'avatar') ». Le type de `user()` est aussi `UserData` (et non `UserData | undefined`), donc pas
besoin de tester `undefined` partout.

### 5.5 — Pourquoi `selectedUserTasks` se met-il à jour après `removeTask()` ?

`selectedUserTasks` est un `computed` qui appelle `tasksService.getUserTasks(...)`, laquelle lit le
signal `tasks()` du service. Pendant son calcul, le `computed` enregistre automatiquement **tous**
les signaux lus, y compris `tasks` (même s'il est privé et dans un autre objet). Quand
`removeTask()` fait `tasks.update(...)`, le signal prévient ses dépendants : le `computed` est marqué
« à recalculer » et le template qui le lit est rafraîchi. Le composant `Tasks` n'a rien à faire.

### 5.7 — Retirer `FormsModule` des imports de `NewTask`

```
✘ [ERROR] NG8002: Can't bind to 'ngModel' since it isn't a known property of 'input'.
```

(la même erreur apparaît pour le `textarea` et le second `input`). `ngModel` est une directive
fournie par `FormsModule` ; sans cet import, Angular croit que `[(ngModel)]` vise une propriété DOM
`ngModel`, qui n'existe pas. `(ngSubmit)` dépend aussi de la directive `NgForm` de `FormsModule`.

---

## Questions de compréhension (section 6)

### 1. Chemin d'affichage, de `index.html` au template de `App`

1. Le navigateur charge `src/index.html`, qui contient la balise `<app-root></app-root>` et les
   scripts produits par le build.
2. Le point d'entrée `src/main.ts` appelle **`bootstrapApplication(App, appConfig)`**.
3. `appConfig` (`src/app/app.config.ts`) fournit les providers globaux (gestion d'erreurs, locale…).
4. Angular crée le composant racine `App` (`src/app/app.ts`), cherche dans le DOM l'élément qui
   correspond à son `selector: 'app-root'` et y rend son template `src/app/app.html` (avec
   les styles `app.css`).
5. Le template rend à son tour les composants enfants (`<app-header>`, `<app-user>`, …) déclarés
   dans `imports`.

### 2. `{{ user().name }}` vs `[alt]="user().name"`

- `{{ … }}` (interpolation) insère la valeur comme **texte** dans le contenu d'un élément (ou dans
  un attribut écrit `alt="{{ … }}"`) ; le résultat est toujours converti en chaîne.
- `[alt]="…"` (property binding) affecte la valeur à une **propriété DOM** (ou à un input de
  composant) et conserve son type (booléen, objet, nombre…).

Ils sont interchangeables quand la cible est une propriété de type **chaîne** :
`alt="{{ user().name }}"` équivaut à `[alt]="user().name"`. Ils ne le sont pas pour une valeur non
textuelle : `[user]="user"` passe un objet, `[disabled]="false"` un booléen, alors que
l'interpolation produirait la chaîne `"[object Object]"` ou `"false"`.

### 3. Pourquoi stocker l'état dans des signals ?

Angular 22 est **zoneless** et utilise **OnPush** par défaut : il n'y a plus de Zone.js qui
déclenche la détection de changements après chaque événement. Angular ne rafraîchit une vue que
lorsqu'on le lui signale ; un signal lu dans un template le fait automatiquement et précisément
(seules les vues qui en dépendent sont mises à jour).

Si `TasksService` stockait un simple tableau modifié par `push()` :

- aucune notification ne serait émise, donc la vue ne se mettrait pas à jour (la nouvelle tâche
  n'apparaîtrait pas, ou seulement au hasard d'un autre rafraîchissement) ;
- un `computed` qui en dépend ne serait jamais recalculé ;
- même avec un signal, `push()` mute le tableau en place : la référence ne change pas, donc le
  signal considère la valeur inchangée. Il faut produire un **nouveau** tableau.

### 4. `set()` vs `update()` ; pourquoi `update()` dans `addTask()` ?

- `set(v)` remplace la valeur par `v`, sans regarder l'ancienne.
- `update(fn)` calcule la nouvelle valeur à partir de l'ancienne : `fn(ancienne) → nouvelle`.

Dans `addTask()`, la nouvelle liste dépend de l'ancienne (`[task, ...tasks]`). `update()` exprime
exactement cela, en une seule opération atomique, sans lire le signal puis le réécrire
(`this.tasks.set([task, ...this.tasks()])`), forme plus longue et plus fragile.

### 5. Pourquoi `selectedUser` est-il un `computed` ?

`selectedUser` est entièrement **dérivé** de `selectedUserId` (et de la liste des utilisateurs).
Avec un second signal mis à jour à la main, il faudrait penser à modifier les deux à chaque
changement : risque d'oubli et d'état incohérent (id d'un utilisateur, objet d'un autre). Le
`computed` garantit une seule source de vérité, se recalcule automatiquement, est mis en cache
(recalculé seulement si `selectedUserId` change) et est en lecture seule.

### 6. Rôle de `track task.id` dans `@for`

`track` donne à Angular une **clé d'identité** pour chaque élément. Quand la liste change, Angular
compare les clés pour savoir quels éléments ont été ajoutés, supprimés ou déplacés, et ne recrée que
les nœuds DOM nécessaires (les autres sont réutilisés, avec leur état : focus, saisie, animations).

Avec une clé non unique, Angular ne peut plus distinguer les éléments : il affiche un avertissement
de clés dupliquées (NG0955) dans la console en mode développement et risque de réutiliser le mauvais nœud DOM (une tâche
affichée avec l'état d'une autre, mauvaise ligne supprimée), ou de recréer tout le DOM.

### 7. Sens unique des données (inputs ↓ / outputs ↑)

- L'état vit à **un seul endroit** (`App` possède `selectedUserId`) : on sait où regarder pour
  comprendre ou corriger un comportement.
- Le flux est prévisible : les données descendent, les événements remontent ; un enfant ne peut pas
  modifier l'état du parent par surprise.
- `User` est **réutilisable et testable** isolément : il reçoit un utilisateur et émet un id, sans
  rien savoir de `App`. On peut changer ce que fait le parent d'une sélection sans toucher l'enfant.

### 8. Intérêt d'avoir déplacé l'état des tâches dans un service

- L'état est **partagé** entre plusieurs composants (`Tasks` lit, `Task` supprime, `NewTask`
  ajoute) sans chaîne d'inputs/outputs à travers chaque niveau.
- Le service est un **singleton** fourni à la racine : l'état survit à la destruction de `Tasks`
  (quand on change d'utilisateur, `@if` détruit et recrée le composant ; un état local serait perdu).
- La logique métier (ajout, suppression, persistance `localStorage`) est centralisée en un seul
  endroit, les composants ne gèrent que l'affichage. C'est aussi plus facile à tester.

### 9. Pourquoi `--type=service` ?

Avec les conventions d'Angular 22, `ng g s tasks/tasks` produirait `tasks/tasks.ts` et une classe
`Tasks`, exactement le même fichier et le même nom de classe que le composant `Tasks` généré par
`ng g c tasks`. `--type=service` ajoute le suffixe : on obtient `tasks.service.ts` et
`TasksService`, sans conflit.
