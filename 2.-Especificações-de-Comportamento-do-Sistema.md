# 2. Especificações de Comportamento do Sistema

Aqui você encontra uma descrição do comportamento esperado de cada funcionalidade do Orbis.


## 2.1 Autenticação e Gerenciamento de Usuário

A autenticação objetiva garantir que apenas usuários legítimos tenham acesso aos recursos do sistema, conseguindo distinguir quem é quem e confirmar se o usuário é realmente quem afirma ser. Ela utiliza o padrão **JWT (JSON Web Token)**, tornando a aplicação **stateless** e permitindo que cada requisição carregue sua própria prova de identidade. O JWT é gerado, assinado e validado usando uma chave secreta configurada em variáveis de ambiente, garantindo:
- **Assinatura**: apenas o servidor pode emitir tokens válidos.  
- **Validade Temporal**: tokens expiram após tempo configurável.  
- **Autocontenção**: contém informações mínimas (username, roles) para autorização sem consultas extras ao banco.

O sistema Orbis permite o cadastramento de usuários, bem como a listagem, consulta, atualização e exclusão de usuários.

### 2.1.1. Classes envolvidas

A classe **`AuthController`** é responsável por fazer a autenticação Spring e por definir os endpoints `sign-in` (POST /api/auth/sing-in) e `sign-up` (POST /api/auth/sing-up).

A classe **`SecurityConfig`** configura os filtros do Spring Security, inclusive o JWT, e define quais rotas (endpoints) são públicas e quais exigem autenticação. As rotas `/api/auth/**`, `/oauth2/**`, `/login/**` são públicas e liberadas para registro, login e OAuth2. OPTIONS é liberada em todas as rotas (preflight CORS) e o GET /events é permitido publicamente. Todas as outras rotas exigem autenticação via JWT.

A classe **`JwtTokenProvider`** é responsável por gerar o token, validá-lo e extrair o nome de usuário do token.

A classe **`JwtAuthenticationFilter`** estende `OncePerRequestFilter`, assegurando uma única execução por requisição. Ela auxilia o Spring Security na extração das credenciais presentes no header e a validar o token em cada requisição. Resumidamente, essa classe extrai o header `Authorization` e chama `validateToken(...)`. Em caso de sucesso, chama `getUsernameFromToken(...)`, usa o `username` para obter `UserDetails` via `CustomUserDetailsService`, constrói um `Authentication` e popula o `SecurityContext`.

A classe **`CustomUserDetailsService`** implementa a interface Spring `UserDetailsService`. É responsável por buscar o `user` no banco através do e-mail e construir um objeto `UserDeatils` com senha criptografada e lista de GrantedAuthority a partir das roles.

A classe **`User`** é uma entidade de domínio que representa o usuário, gerando a tabela users com os campos `id`, `email`, `password`, `name` e `role`. Ela também possui dois relacionamentos ManyToMany, um com a tabela de organizadores e outro com a de participantes.

O ENUM **`Role`** define os perfis de acesso (`ROLE_USER`, `ROLE_ORGANIZER`, `ROLE_ADMIN`), sendo utilizado para validar se o usuário pode ou não acessar determinados endpoints.

A interface **`UserRepository`** adiciona os métodos `Optional<User> findByEmail(String email)`, `boolean existsByEmail(String email)` e `User findByEmail(String email)`.

A classe **`UserService`** é a responsável pela lógica de negócio dos usuários, ou seja, criar (`createUser`, excluir (`deleteUser`), alterar (`updateUser`), buscar (`getUserByEmail`, `getUserById`), listar (`getAllUsers`). Bem como por fazer validações de duplicidade e mapeamento para DTOs.

A classe **`UserController`** estabelece os endpoints REST para o gerenciamento dos usuários (ex.: `GET /api/users/{id}`, `PUT /api/users/{id}`, `DELETE /api/users/{id}`), valida payloads com DTOs e converte exceções em respostas HTTP apropriadas.


### 2.1.2. Endpoints de autenticação (CADASTRO E LOGIN)

1.  Sign-Up (Cadastro)

- **URL**: `POST /api/auth/sign-up`  
- **Request Body** (`SignUpRequest`):
  ```json
  {
    "email": "user@example.com",
    "password": "P@ssw0rd!",
    "name": "Nome do Usuário"
  }
  ```
- **Response**:
  - **201 Created**  
    ```json
    {
      "id": 1,
      "name": "Nome do Usuário",
      "role": "USER",
      "token": "Bearer eyJhbGciOiJIUzUxMiJ9..."
    }
    ```
  - **Location** header: `/api/users/{id}`
- **Validações**:
  - `@Valid` no DTO (`SignUpRequest`), usando `@NotBlank`, `@Email`, `@Size`.  
  - Exceção `UserValidationException` para regras de negócio (email duplicado, senha fraca).  
- **Erros**:
  - **400 Bad Request**: falha de validação ou `UserValidationException`.  
  - **500 Internal Server Error**: falha inesperada.

2.  Sign-In (Login)

- **URL**: `POST /api/auth/sign-in`  
- **Request Body** (`SignInRequest`):
  ```json
  {
    "email": "user@example.com",
    "password": "P@ssw0rd!"
  }
  ```
- **Response**:
  - **200 OK**  
    ```json
    {
      "token": "Bearer eyJhbGciOiJIUzUxMiJ9...",
      "id": "1",
      "name": "Nome do Usuário",
      "role": "USER"
    }
    ```
- **Erros**:
  - **401 Unauthorized**: credenciais inválidas.  
  - **500 Internal Server Error**: falha inesperada.  
- **Fluxo Interno**:
  1. `authenticationManager.authenticate(...)`.  
  2. `JwtTokenProvider.generateToken(...)`.  
  3. `userService.getUserByEmail(...)` para montar resposta.


### 2.1.3. Regras de negócio da autenticação

| Regra                                   | Descrição                                                                                                                                        | Arquivo / Localização                                                                                                             |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| **Email deve ser único**                | Ao criar (sign-up), verifica se já existe usuário com o mesmo email e, em caso afirmativo, lança `UserValidationException`.                       | `backend/src/main/java/br/com/orbis/Orbis/service/UserService.java`<br/>(usa `UserRepository.existsByEmail(...)`)                  |
| **Formato de email válido**             | O email enviado no cadastro e no login deve obedecer ao padrão definido pela anotação `@Email`.                                                  | Entidade `User` anotada com `@Email` em<br/>`backend/src/main/java/br/com/orbis/Orbis/model/User.java`                             |
| **Senha atende critérios de complexidade** | A senha deve obedecer regex configurada em `application.yml` (`security.password.pattern`) e tamanho mínimo via `@Size`.                            | Propriedade `security.password.pattern` em<br/>`src/main/resources/application.yml`<br/>e anotações `@Size`/`@Pattern` na entidade |
| **Criptografia de senhas**              | Senhas nunca são armazenadas em texto claro; são criptografadas com `BCryptPasswordEncoder`.                                                      | Bean `PasswordEncoder` em<br/>`backend/src/main/java/br/com/orbis/Orbis/security/SecurityConfig.java`                              |
| **Autenticação via Spring Security**    | As credenciais (email+senha) são validadas pelo `AuthenticationManager`, que usa o `CustomUserDetailsService`.                                     | `authenticationManager.authenticate(...)` em<br/>`AuthController.signIn(...)`<br/>e<br/>`CustomUserDetailsService.loadUserByUsername(...)` |
| **Geração de JWT assinado (HS512)**     | Após autenticar, gera um token contendo `sub`=email e expiração; assina com segredo decodificado de Base64.                                       | `JwtTokenProvider.generateToken(...)` em<br/>`backend/src/main/java/br/com/orbis/Orbis/security/JwtTokenProvider.java`             |
| **Validação de JWT em todas requisições** | Cada endpoint protegido executa `JwtAuthenticationFilter`, que valida assinatura, expiração e formato do token.                                    | `JwtAuthenticationFilter#doFilterInternal(...)` em<br/>`backend/src/main/java/br/com/orbis/Orbis/security/JwtAuthenticationFilter.java` |
| **Tempo de expiração configurável**     | O tempo de vida do token é ajustado pela propriedade `jwt.expiration-time` (ms).                                                                  | Chave `jwt.expiration-time` em<br/>`src/main/resources/application.properties` ou `application.yml`                               |
| **Rotas públicas vs. protegidas**       | - `/api/auth/**`, `/oauth2/**`, `/login/**` e `OPTIONS /**` são liberados sem token.<br/>- `GET /events` é público.<br/>- Todo o restante exige JWT. | Definido em `securityFilterChain(HttpSecurity)` em<br/>`backend/src/main/java/br/com/orbis/Orbis/security/SecurityConfig.java`   |
| **Estateless (sem sessão)**            | A aplicação não deve criar sessão HTTP; todo estado de autenticação é carregado via token em cada requisição.                                    | `sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)` em<br/>`SecurityConfig`                             |
| **Tratamento uniforme de erros**        | - 400 Bad Request para falhas de validação de DTO<br/>- 401 Unauthorized para credenciais inválidas<br/>- 500 Internal Server Error para imprevistos | Capturas de `BadCredentialsException`, `UserValidationException` e `Exception` genérica em<br/>`AuthController`                 |
| **População do contexto de segurança**  | Após validar o token, o `JwtAuthenticationFilter` cria um `Authentication` e o registra no `SecurityContextHolder`.                               | Dentro de `doFilterInternal(...)` em<br/>`JwtAuthenticationFilter`                                                                  |
| **Carregamento de usuário para autorização** | Para qualquer token válido, recarrega o usuário (e suas roles) via `CustomUserDetailsService` para montar as authorities.                         | `CustomUserDetailsService.loadUserByUsername(String)` em<br/>`backend/src/main/java/br/com/orbis/Orbis/service/CustomUserDetailsService.java` |


### 2.1.4. Fluxo resumido da autenticação

1. Login chama AuthController.login() → autentica credenciais.
2. Gera JWT e retorna ao cliente.
3. Cliente armazena token (localStorage, mobile secure storage).
4. Em cada chamada subsequente a um endpoint protegido, inclui header Authorization: Bearer <token>.
5. JwtAuthenticationFilter intercepta, valida token e popula o contexto de segurança.
6. Controllers acessam SecurityContextHolder.getContext().getAuthentication() para saber quem é o usuário e suas roles.


### 2.1.5. Fluxo de processamento da autenticação

1. **Cadastro**: `AuthController.signUp()` → `UserService.createUser()` → `AuthenticationManager` → gera e retorna JWT.  
2. **Login**: `AuthController.signIn()` → autenticação via Spring Security → token gerado.  
3. **Uso de Token**: cliente envia header  
   ```
   Authorization: Bearer <token>
   ```  
4. **Validação**: `JwtAuthenticationFilter` intercepta, valida e popula `SecurityContextHolder`.  
5. **Autorização**: controllers consultam `SecurityContextHolder.getAuthentication().getAuthorities()` para permitir ou negar acesso.


### 2.1.6. Endpoints de gerenciamento de usuário

| Operação           | URL                    | Método | Request Body         | Response       | Códigos HTTP         |
|--------------------|------------------------|--------|----------------------|----------------|----------------------|
| Listar usuários    | `GET /api/users`       | GET    | —                    | `List<UserDTO>`| 200 OK               |
| Obter usuário      | `GET /api/users/{id}`  | GET    | —                    | `UserDTO`      | 200 OK / 404         |
| Criar usuário      | `POST /api/users`      | POST   | `CreateUserRequest`  | `UserResponse` | 201 Created / 400    |
| Atualizar usuário  | `PUT /api/users/{id}`  | PUT    | `UpdateUserRequest`  | `UserResponse` | 200 OK / 400 / 404   |
| Excluir usuário    | `DELETE /api/users/{id}`| DELETE | —                    | —              | 204 No Content / 404 |


---

## 2.2 Gerenciamento de Eventos

O sistema Orbis permite ao usuário criar, listar, consultar, atualizar e excluir eventos.

### 2.2.1. Classes envolvidas no gerenciamento de eventos

A classe `Event` é uma entidade de domínio que representa o ingresso no sistema. É ela quem gera a tabela de eventos com seus atributos e relacionamentos (`@ManyToOne` com `User organizer`, `@ManyToMany` com `List<User> participants`, `@ManyToMany` com `List<Category>` e `@ManyToMany` com `List<Tag>`).

A classe `EventController` é quem define todos os endpoints REST para as operações relacionadas aos eventos, como o CRUD (criar, ler, atualizar e excluir eventos), adicionar um participante, pesquisar um evento por organizador, etc. Ela também valida, com o auxílio da classe `EventDTO`, os corpos das requisições HTTP (payloads), extrai partes multipart ou JSON puro, registra logs e traduz exceções (I/O, argumentos inválidos) em `ResponseEntity`.

A classe `EventService` é quem lida com a lógica de negócio dos eventos. Ela é responsável por converter `EventDTO` na entidade `Event` e também por validar que apenas usuários com o role **ORGANIZER** possam criar, atualizar ou excluir eventos. Ela também executa a validação de regras como máximo de ingressos ou se um evento já existe, lançando as exceções pertinentes se for o caso. 

Cabe destacar que essa classe `EventService` e a interface `EventRepository` são responsáveis por fornecer a persistência e o resgate de informações relacionadas aos eventos no repositório. 

A classe `EventDTO` é quem representa/mapeia o payload de criação/atualização de eventos, com validações JSR-303 (`@NotBlank`, `@Future`, `@Positive`) sobre campos como `title`, `description`, `date`, `location`, `organizerId`, `maxTickets` e `baseTicketPrice`, garantindo que dados inválidos não alcancem o serviço.

A classe `Category` é uma entidade de domínio que mapeia a tabela CATEGORIES, armazenando um id e o nome da categoria, utilizando o unique = true para que não existam duas categorias com o mesmo nome. Essa entidade é utilizada para classificarmos os eventos em categorias diferentes (relação ManyToMany com Event).

A classe `Tag` é uma entidade de domínio que mapeia a tabela TAGS, armazenando um id e o nome da tag, utilizando o unique = true para que não existam duas tags com o mesmo nome. Essa entidade é utilizada para que possamos filtrar os eventos por tags diferentes (relação ManyToMany com Event).

As interfaces `CategoryRepository` e `TagRepository` estendem `JpaRepository` e adicionam o método `findByName(String name)`. Isso facilita no serviço de criação/atualização de eventos sem duplicações de registros, pois se mantém uma lista controlada de termos.


### 2.2.2. Endpoints

- `POST /events` (criação, suporta multipart/form-data e JSON);  
- `GET /events` (listagem);  
- `GET /events/{eventId}` (detalhes);  
- `PUT /events/{eventId}` (atualização, aceita imagem);  
- `DELETE /events/{eventId}` (exclusão);  
- `GET /events/organizer/{organizerId}` (filtrar por organizador);  
- `GET /events/search` (buscar por categoria/tag);  
- `POST /events/{eventId}/participants` (adicionar participante).  


### 2.2.3. Regras de Negócio

| Regra                                                        | Descrição                                                                                                                                             | Localização / Implementação                                                                                                                  |
|--------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Somente ORGANIZER pode criar eventos**                     | Apenas usuários cujo `User.role == Role.ORGANIZER` podem criar novos eventos.                                                                          | Checagem em `EventService.createEvent(...)` — lança `IllegalArgumentException` se não for organizer.                                          |
| **Somente ORGANIZER pode atualizar eventos**                 | Apenas o organizador original de um evento pode atualizá-lo.                                                                                          | `EventService.updateEvent(eventId, dto, image, organizerId)` verifica se `organizerId` bate com o do evento; lança `IllegalArgumentException`. |
| **Somente ORGANIZER pode excluir eventos**                   | Apenas o organizador original de um evento pode excluí-lo.                                                                                            | `EventService.deleteEvent(eventId, organizerId)` valida ownership antes de chamar `repository.deleteById()`.                                   |
| **Evento deve existir para operações de leitura/alteração**  | Toda chamada a `GET /events/{id}`, `PUT /events/{id}` ou `DELETE /events/{id}` lança 404 se não houver evento com aquele ID.                         | `service.getEventById(id).orElseThrow(...)` no controller retorna `ResponseEntity.notFound()`.                                                |
| **`organizerId` obrigatório em payload de criação/atualização** | Ao criar ou atualizar via JSON, o DTO deve conter `organizerId`; ausência desse campo → 400 Bad Request.                                               | No controller, `eventToCreate.getOrganizerId()` ou `eventToUpdate.getOrganizerId()` usado para buscar `User`; null → `IllegalArgumentException`. |
| **Título, descrição e local obrigatórios**                   | Os campos `title`, `description` e `location` não podem ser nulos ou em branco.                                                                       | Anotações `@NotBlank` em `EventDTO` (DTO de criação/atualização).                                                                             |
| **Data do evento deve ser futura**                           | O campo `date` deve referir-se a uma data posterior ao momento da requisição.                                                                          | Anotação `@Future` em `EventDTO.date`.                                                                                                        |
| **Limite de ingressos**                                      | Cada evento define `maxTickets`; ao adicionar participante, se `participants.size() ≥ maxTickets`, retorna 400 com mensagem.                           | Verificação em `EventController.addParticipant(...)` antes de chamar `service.addParticipant()`.                                              |
| **Usuário existente para `organizerId` e `participant`**     | Tanto `organizerId` quanto `User` passado em `addParticipant` devem corresponder a usuários presentes no sistema; caso contrário, 400 Bad Request.      | `userService.getUserById(...)` retorna `Optional.empty()` → `IllegalArgumentException`.                                                       |
| **Suporte a multipart ou JSON puro**                         | O endpoint `POST /events` e `PUT /events/{id}` aceita payload em `multipart/form-data` (com campo `event` e `image`) ou `application/json` (somente DTO). | `@PostMapping(consumes = {"multipart/form-data","application/json"})` e combinação de `@RequestPart` + `@RequestBody` no controlador.         |
| **Tratamento de erros de imagem**                            | Qualquer `IOException` ao salvar/ler a imagem resulta em HTTP 500 “Erro ao processar imagem do evento”.                                               | `catch (IOException e)` em `createEvent` e `updateEvent` retorna `ResponseEntity.status(500)`.                                                |
| **Listagem e pesquisa sem restrições**                       | GET `/events`, `/events/organizer/{organizerId}` e `/events/search` retornam todos os eventos ou filtrados sem necessidade de autenticação.           | Métodos `listEvents()`, `listEventsByOrganizer(...)` e `searchEvents(...)` no controller; não há checagem de roles.                            |


### 2.2.4. Resumo do fluxo de criação de um evento

1. Cliente → envia JSON ou multipart/form-data (`EventDTO` + opcional `image`).
2. EventController → recebe o DTO e, se for o caso, a imagem; valida com @Valid; escolhe o payload correto; e invoca `EventService`.
3. EventService → Valida se há role de organizador; converte DTO em Event; salva a imagem, se for o caso; aplica regras de negócio (limite de ingressos, existência de evento) e chama eventRepository.save(eventEntity) para persistir os dados;
4. EventRepository → executa o INSERT no banco e retorna a entidade persistida (com ID gerado).
5. EventController → retorna status HTTP 200 (OK) com o JSON do evento criado.


---

## 2.3. Gerenciamento de Ingressos

O sistema Orbis também permite a venda e o gerenciamento dos ingressos.

### 2.3.1. Classes envolvidas no gerenciamento de ingressos

A classe `Ticket` é a entidade de domínio que representa o ingresso, sendo a que faz o mapeamento dele para a tabela SQL TICKETS, armazenando, id, tipo de ingresso e preço, bem como as relações dessa tabela com evento (ManyToOne) e usuário (ManytoOne).

A classe `TicketType` é um ENUM que define diferentes tipos de ingresso (FULL, HALF, VIP, STUDENT, FREE) e encapsula a lógica de cálculo do preço com base numa taxa multiplicadora de acordo com o tipo do ingresso.

A classe `TicketController` é a responsável por definir o endpoint REST para a venda dos ingressos. Utiliza a classe ResponseEntity do Spring para encapsular o que será retornado ao cliente HTTP, se houve sucesso, falha ou erro na compra do ingresso.

A classe `TicketService` é a responsável pela lógica da venda de ingressos. Ela carrega um `Event` e um `User`, verifica se há ingressos disponíveis e cria e persiste novas instâncias de `Ticket`.

A interface `TicketRepository` auxilia a classe `TicketService` na persistência de dados no repositório e adiciona um método para saber quantos ingressos já foram vendidos para um evento específico.


### 2.3.2. Endpoints

- POST /events/{eventId}/tickets (venda de ingressos)


### 2.3.3. Fluxo resumido da venda de ingressos
1. Cliente → faz POST em /events/{eventId}/tickets?userId={userId}&type={type}.
2. TicketController.sellTicket(...) → chama ticketService.processTicketSale(...).
3. TicketService → busca Event e User no banco; conta ingressos já vendidos via ticketRepository.countByEventId(eventId); se ainda há vaga, instancia new Ticket(type, event, user); calcula preço (type.calculatePrice(event.getBaseTicketPrice())); e persiste com ticketRepository.save(...).
4. TicketController → retorna 200 OK com mensagem de sucesso (ou erro com status apropriado).


### 2.3.4. Regras de negócio

| Regra                                                    | Descrição                                                                                                                                             | Localização / Implementação                                                                                              |
|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| **Evento deve existir**                                  | Antes de vender, `TicketService` busca o `Event` por `eventId`; se não encontrado, lança `IllegalStateException("Event not found")`.                  | `TicketService.processTicketSale(...)` em `backend/src/main/java/br/com/orbis/Orbis/service/TicketService.java`          |
| **Usuário deve existir**                                 | Antes de vender, `TicketService` busca o `User` por `userId`; se não encontrado, lança `IllegalStateException("User not found")`.                    | `TicketService.processTicketSale(...)` em `TicketService.java`                                                           |
| **Ingressos disponíveis**                                | Conta ingressos vendidos com `ticketRepository.countByEventId(eventId)`; só permite venda se for `< event.getMaxTickets()`, caso contrário lança `IllegalStateException("No tickets available")`. | `TicketService.processTicketSale(...)` usando `TicketRepository.countByEventId(...)` in `backend/src/main/java/br/com/orbis/Orbis/repository/TicketRepository.java` |
| **Tipo de ingresso válido**                              | O parâmetro `type` é convertido para o enum `TicketType`; valores inválidos resultam em 400 Bad Request automático pelo Spring.                       | `@RequestParam TicketType type` no `TicketController.sellTicket` em `backend/src/main/java/br/com/orbis/Orbis/controller/TicketController.java` |
| **Cálculo de preço pelo tipo de ingresso**               | O preço final é calculado chamando `type.calculatePrice(event.getBaseTicketPrice())`, aplicando a taxa multiplicadora do enum.                        | `TicketService.processTicketSale(...)` em `TicketService.java`                                                           |
| **Persistência de cada venda**                           | Cada venda cria uma instância de `Ticket` com `event`, `user`, `type` e `price`, e persiste via `ticketRepository.save(...)`.                        | `ticketRepository.save(...)` em `TicketService.java`                                                                     |
| **Tratamento de exceções de negócio**                    | `IllegalStateException` lançado pelo serviço é capturado no controller e mapeado para **400 Bad Request** com mensagem de erro clara.                 | `catch (IllegalStateException e)` em `TicketController.sellTicket(...)` em `TicketController.java`                       |
| **Tratamento de erros inesperados**                      | Qualquer outra exceção é capturada e retorna **500 Internal Server Error** com mensagem genérica de falha inesperada.                                  | `catch (Exception e)` em `TicketController.sellTicket(...)`                                                              |
