# Angular et Tailwind

### 1. Qu'est-ce qu'un composant Angular ? Comment sont séparés le template, le style et la logique ?

Un composant est la brique de base d'une interface Angular. Il encapsule l'affichage, le style et le comportement d'une portion de page.

* **Template (`.html`) :** La structure HTML.

* **Style (`.css`/`.scss`) :** Les règles CSS (encapsulées par défaut au composant).

* **Logique (`.ts`) :** La classe TypeScript gérant l'état et les interactions utilisateur.

```typescript
@Component({
  selector: 'app-hello',
  template: `<h1>Bonjour {{ name }}</h1>`,
  styles: [`h1 { color: blue; }`]
})
export class HelloComponent {
  name = 'Angular';
}
```

### 2. Qu'est-ce qu'un service Angular, et pourquoi y placer les appels HTTP plutôt que dans les composants ?

* **Service :** Une classe injectable (`@Injectable`) qui contient la logique métier transversale ou les appels aux APIs.

* **Pourquoi pas dans le composant ?** Pour respecter le principe de responsabilité unique : le composant gère l'affichage, le service gère les données. Cela rend le code réutilisable, plus propre et plus facile à tester.

```typescript
@Injectable({ providedIn: 'root' })
export class ApiService {
  constructor(private http: HttpClient) {}
  getData() {
    return this.http.get('/api/data');
  }
}
```

### 3. Comment fonctionne le routing Angular ? Comment créer une route dynamique du type /articles/:slug ?

Le router Angular permet de naviguer entre différentes vues (composants) sans recharger la page. On utilise le paramètre `:slug` dans le chemin pour capturer une valeur variable.

```typescript
// app.routes.ts
export const routes: Routes = [
  { path: 'articles/:slug', component: ArticleDetailComponent }
];
```

### 4. Comment Tailwind s'intègre-t-il à Angular ? Comment éviter de répéter les mêmes longues listes de classes ?

Tailwind est un framework CSS utilitaire qui s'intègre via les directives de configuration de style. Pour éviter de répéter de longues listes de classes, on peut utiliser des composants Angular réutilisables ou la directive `@apply` dans les fichiers CSS.

```html
<!-- Utilisation directe des classes utilitaires -->
<button class="px-4 py-2 bg-blue-500 text-white rounded font-bold hover:bg-blue-600">
  Valider
</button>
```

### 5. Où stocker un token d'authentification côté navigateur, et quels sont les risques de chaque option ?

* **`localStorage` / `sessionStorage` :** Facile d'accès en JavaScript, mais vulnérable aux attaques de type **XSS** (si un script malveillant tiers s'exécute, il peut voler le token).

* **Cookies HttpOnly :** Inaccessibles en JavaScript (donc protégés contre les XSS), mais nécessitent de configurer des protections contre les attaques CSRF. C'est l'option recommandée pour la sécurité.