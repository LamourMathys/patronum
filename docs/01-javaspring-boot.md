# Java et Spring Boot

### 1. Qu'est-ce que Spring Boot apporte par rapport à Java seul ? Qu'est-ce que l'injection de dépendances ?

* **Spring Boot :** En Java pur, il faut configurer manuellement un serveur web (Tomcat), gérer les connexions JDBC et configurer de nombreux beans. Spring Boot automatise tout cela via l'approche *starter* et l'auto-configuration (configuration par défaut intelligente).

* **Injection de dépendances (DI) :** C'est un principe de conception où un objet ne crée plus lui-même ses dépendances, mais se les fait "injecter" (généralement par le conteneur Spring via le constructeur). Cela favorise le découplage et facilite les tests unitaires.

```java
@Service
public class UserService {
    private final UserRepository userRepository;

    // Injection par constructeur (recommandée)
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

### 2. Qu'est-ce qu'une architecture en couches controller / service / repository ? Quel est le rôle de chaque couche ?

C'est un design pattern pour structurer l'application et séparer les responsabilités :

* **Controller :** Reçoit les requêtes HTTP (REST), valide les entrées et renvoie la réponse HTTP.

* **Service :** Contient la logique métier, les règles de gestion et l'orchestration.

* **Repository :** Fait le lien direct avec la base de données (requêtes SQL/JPA).

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
}
```

### 3. Qu'est-ce qu'une entité JPA ? Qu'est-ce qu'un DTO, et pourquoi ne pas renvoyer directement une entité au front ?

* **Entité JPA :** Une classe Java annotée `@Entity` qui correspond directement à une table en base de données.

* **DTO (Data Transfer Object) :** Un objet simple (POJO) utilisé uniquement pour transporter des données vers le front ou les recevoir, sans logique métier.

* **Pourquoi pas l'entité au front ?** Risque de fuite de données sensibles (ex: mot de passe haché), couplage fort entre le modèle de données et l'API, et problèmes de boucles infinies avec les relations (ex: User -> Orders -> User...).

```java
// Le DTO pour le front
public record UserResponseDto(Long id, String username) {}
```

### 4. Comment Spring Data JPA communique-t-il avec PostgreSQL ? Où se configure la connexion, et où ne doit-on pas écrire le mot de passe de la base ?

Spring Data JPA utilise Hibernate sous le capot pour traduire le code Java en requêtes SQL adaptées à PostgreSQL.

* **Configuration :** Dans le fichier `src/main/resources/application.properties` (ou `.yml`).

* **Sécurité du mot de passe :** On ne l'écrit **jamais en clair dans le code source** (Git). On utilise des variables d'environnement (`${DB_PASSWORD}`) ou un gestionnaire de secrets.

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/mydb
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}
```

### 5. Comment stocker un mot de passe utilisateur de façon sécurisée ? Qu'est-ce que le hachage, et qu'est-ce que BCrypt ?

* **Hachage :** Transformation irréversible d'un mot de passe en une chaîne de caractères de longueur fixe (empreinte). On ne stocke jamais le mot de passe en clair.

* **BCrypt :** Un algorithme de hachage robuste conçu spécifiquement pour les mots de passe. Il est volontairement lent (pour contrer les attaques par force brute) et intègre un sel (*salt*) automatique pour empêcher les attaques par tables arc-en-ciel.

```java
BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
String hashedPassword = encoder.encode("monSuperMotDePasse");
boolean matches = encoder.matches("monSuperMotDePasse", hashedPassword); // true
```

### 6. À quoi sert Spring Security ? Qu'est-ce qu'une authentification par session ou par token (JWT) ?

* **Spring Security :** Framework de sécurité pour gérer l'authentification (qui êtes-vous ?) et l'autorisation (qu'avez-vous le droit de faire ?).

* **Session :** Le serveur stocke l'état de connexion en mémoire et envoie un cookie de session (`JSESSIONID`) au navigateur.

* **Token (JWT) :** Le serveur génère un jeton chiffré contenant les droits de l'utilisateur et le renvoie au client. Le client le renvoie à chaque requête (dans le header `Authorization`). C'est une approche sans état (*stateless*).

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    return http
        .csrf(csrf -> csrf.disable())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .anyRequest().authenticated()
        ).build();
}
```

### 7. Qu'est-ce qu'une injection SQL, et comment JPA permet-il de s'en protéger ?

* **Injection SQL :** Vulnérabilité où un attaquant injecte du code SQL malveillant via les champs de saisie pour manipuler ou corrompre la base de données.

* **Protection par JPA :** JPA utilise par défaut des **requêtes préparées (Prepared Statements)** avec des paramètres liés (`?1`, `:param`). Les données saisies par l'utilisateur sont strictement traitées comme des valeurs et non comme du code exécutable.

```java
// Spring Data génère automatiquement une requête préparée sécurisée
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
}
```

### 8. Comment écrit-on un test unitaire et un test d'intégration avec JUnit et Spring Boot ?

* **Test unitaire :** Teste une classe de manière isolée, sans lancer Spring (souvent avec des mocks).

* **Test d'intégration :** Teste plusieurs composants ensemble (ex: Controller + Service + Base de données H2 en mémoire) en chargeant tout ou partie du contexte Spring.

```java
@SpringBootTest // Test d'intégration chargeant le contexte Spring
class UserServiceIntegrationTest {
    @Autowired
    private UserService userService;

    @Test
    void testServiceNotNull() {
        assertNotNull(userService);
    }
}
```