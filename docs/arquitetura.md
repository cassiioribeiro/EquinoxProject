# Arquitetura do Equinox

Guia de uma página para quem está chegando no projeto. Cada afirmação sobre dependência ou ponto de entrada cita o arquivo que a comprova. Os caminhos são relativos à raiz do repositório.

## Projetos da solution

Todos os projetos estão em `Equinox.sln`, organizados em pastas de solution numeradas (1 - Presentation … 6 - Tests). Todos usam `net9.0` no `.csproj`.

- **Equinox.UI.Web** (Apresentação): site ASP.NET Core MVC com Razor Pages e páginas do Identity. Cadastro de clientes pelo navegador. `src/Equinox.UI.Web/Equinox.UI.Web.csproj`
- **Equinox.Services.Api** (Serviços): API REST com JWT e Swagger, expondo os mesmos casos de uso de cliente. `src/Equinox.Services.Api/Equinox.Services.Api.csproj`
- **Equinox.Application** (Aplicação): `CustomerAppService`, ViewModels e conversão de ViewModel para Command. `src/Equinox.Application/Equinox.Application.csproj`
- **Equinox.Domain** (Domínio): entidade `Customer`, Commands, CommandHandlers, validações (FluentValidation) e eventos de domínio. `src/Equinox.Domain/Equinox.Domain.csproj`
- **Equinox.Domain.Core** (Domínio, base): `StoredEvent` e `IEventStore`; traz o pacote NetDevPack. `src/Equinox.Domain.Core/Equinox.Domain.Core.csproj`
- **Equinox.Infra.Data** (Infra / Dados): EF Core (`EquinoxContext`, `EventStoreSqlContext`), repositórios, event store em SQL e migrations. `src/Equinox.Infra.Data/Equinox.Infra.Data.csproj`
- **Equinox.Infra.CrossCutting.Bus** (Infra / transversal): `InMemoryBus`, o mediador que envia Commands e publica Events. `src/Equinox.Infra.CrossCutting.Bus/Equinox.Infra.CrossCutting.Bus.csproj`
- **Equinox.Infra.CrossCutting.Identity** (Infra / transversal): ASP.NET Identity, JWT, login social, autorização por claim e `EquinoxIdentityContext`. `src/Equinox.Infra.CrossCutting.Identity/Equinox.Infra.CrossCutting.Identity.csproj`
- **Equinox.Infra.CrossCutting.IoC** (Infra / transversal): `NativeInjectorBootStrapper`, que registra todos os serviços no DI. `src/Equinox.Infra.CrossCutting.IoC/Equinox.Infra.CrossCutting.IoC.csproj`
- **Equinox.Tests.Architecture** (Testes): regras de arquitetura com NetArchTest e xUnit. `tests/Equinox.Tests.Architecture/Equinox.Tests.Architecture.csproj`

## Quem depende de quem

As setas seguem os `<ProjectReference>` de cada `.csproj` listado acima. O projeto de testes referencia todos os outros e foi omitido para não poluir o diagrama.

```mermaid
graph TD
    Web[Equinox.UI.Web] --> App[Equinox.Application]
    Web --> Identity[Equinox.Infra.CrossCutting.Identity]
    Web --> IoC[Equinox.Infra.CrossCutting.IoC]

    Api[Equinox.Services.Api] --> App
    Api --> Bus[Equinox.Infra.CrossCutting.Bus]
    Api --> Identity
    Api --> IoC

    IoC --> App
    IoC --> Domain[Equinox.Domain]
    IoC --> Data[Equinox.Infra.Data]

    App --> Domain
    App --> Data

    Data --> Domain
    Data --> Identity

    Identity --> Domain

    Domain --> Core[Equinox.Domain.Core]
    Domain --> Bus

    Bus --> Core
```

O que o diagrama revela e que contraria o "Onion/DDD" clássico:

- **Application depende de Infra.Data.** `CustomerAppService` usa `IEventStoreRepository`, que é definido em `Equinox.Infra.Data.Repository.EventSourcing` (`src/Equinox.Application/Services/CustomerAppService.cs:10`).
- **Infra.Data depende de Identity.** `SqlEventStore` usa `IAspNetUser` para gravar quem disparou cada evento (`src/Equinox.Infra.Data/EventSourcing/SqlEventStore.cs:2`, `:34`).
- **Domain referencia Bus e Domain.Core no `.csproj`**, mas nenhum `.cs` de `src/Equinox.Domain` tem `using` desses namespaces. O mesmo vale para Identity → Domain. São referências que, pelo código, parecem existir só para transitar pacotes (NetDevPack, por exemplo).

## Ponto de entrada

Os dois são aplicações ASP.NET Core com *top-level statements* em `Program.cs`. Nenhum `Program.cs` fixa porta: as portas vêm de `Properties/launchSettings.json` (perfil escolhido no `dotnet run` ou no Visual Studio).

| | Site (`Equinox.UI.Web`) | API (`Equinox.Services.Api`) |
|---|---|---|
| Entrada | `src/Equinox.UI.Web/Program.cs` | `src/Equinox.Services.Api/Program.cs` |
| Serviços | MVC → banco → Identity Web → DI (`Program.cs:7-10`) | Config → banco → Identity API + JWT → Swagger → DI (`Program.cs:8-12`) |
| Pipeline | HTTPS, arquivos estáticos, roteamento, autenticação, autorização (`:27-31`); rota MVC padrão `Home/Index` e Razor Pages (`:33-34`) | HTTPS, CORS liberado para qualquer origem (`:17-23`), autenticação, autorização; `MapControllers` e `MapIdentityApi<IdentityUser>` (`:27-28`); Swagger (`:30`) |
| Ao subir | `UseDbSeed()` (`:37`): em Development/Docker aplica as migrations dos 3 contextos e cria usuário e cliente de exemplo (`Configurations/DbMigrationHelpers.cs:30-36`) | Não aplica migrations nem seed |
| `dotnet run` (perfil "Self Hosted") | https://localhost:61666 e http://localhost:61093 | https://localhost:5001 e http://localhost:5000, abre em `/swagger` |
| IIS Express | http 10262, SSL 44314 | http 59223, SSL 44389 |
| Docker | `EXPOSE 80` e `443` | `EXPOSE 80` e `443` |

As portas estão em `src/Equinox.UI.Web/Properties/launchSettings.json` e `src/Equinox.Services.Api/Properties/launchSettings.json`. Os `EXPOSE` estão nos `Dockerfile` de cada projeto.

**Banco por ambiente:**
- **Site:** usa SQLite em Development (`Data Source=EquinoxProject.db`, em `src/Equinox.UI.Web/appsettings.Development.json`) e SQL Server nos outros ambientes (`src/Equinox.UI.Web/Configurations/DatabaseConfig.cs:12-28`).
- **API:** usa sempre SQL Server para os dados (`src/Equinox.Services.Api/Configurations/DatabaseConfig.cs:12-16`).

## Fluxo do site (cadastro de um cliente até o banco)

1. `POST /customer-management/register-new` chega em `CustomerController.Create`. O filtro global de antiforgery vale para todas as actions (`src/Equinox.UI.Web/Configurations/MvcConfig.cs:17-20`). Antes da action, `[CustomAuthorize("Customers","Write")]` exige usuário logado e com a claim `Customers` contendo `Write`; sem login a resposta é 401, sem a claim é 403 (`src/Equinox.UI.Web/Controllers/CustomerController.cs:41-43`; `src/Equinox.Infra.CrossCutting.Identity/Authorization/RequerimentClaimFilter.cs:16-27`).
2. O controller chama `ICustomerAppService.Register(viewModel)` (`CustomerController.cs:47`).
3. `CustomerAppService` converte o ViewModel em `RegisterNewCustomerCommand` e envia com `IMediatorHandler.SendCommand` (`src/Equinox.Application/Services/CustomerAppService.cs:34-38`).
4. `InMemoryBus.SendCommand` repassa ao `IMediator` do NetDevPack (`src/Equinox.Infra.CrossCutting.Bus/InMemoryBus.cs:23-26`). Esse mediador está registrado em `src/Equinox.Infra.CrossCutting.IoC/NativeInjectorBootStrapper.cs:26-27`.
5. `CustomerCommandHandler.Handle` (`src/Equinox.Domain/Commands/CustomerCommandHandler.cs:20-37`):
   - valida o comando (FluentValidation);
   - rejeita e-mail duplicado;
   - cria o `Customer`, anexa o evento `CustomerRegisteredEvent`;
   - chama `_customerRepository.Add` e depois `Commit(UnitOfWork)`.
6. `CustomerRepository.Add` faz `DbSet.Add` (`src/Equinox.Infra.Data/Repository/CustomerRepository.cs:40-43`). O `UnitOfWork` é o próprio `EquinoxContext` (`:23`).
7. `EquinoxContext.Commit` (`src/Equinox.Infra.Data/Context/EquinoxContext.cs:41-56`):
   - **primeiro** publica os eventos de domínio pelo `InMemoryBus.PublishEvent`. Isso grava cada evento na tabela `StoredEvent` via `SqlEventStore` → `EventStoreSqlRepository.Store`, que já faz `SaveChanges` no `EventStoreSqlContext` (`InMemoryBus.cs:15-21`; `src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs:25-29`). Em seguida o evento é entregue ao `CustomerEventHandler`, que hoje não faz nada (`src/Equinox.Domain/Events/CustomerEventHandler.cs:19-24`);
   - **depois** chama `SaveChangesAsync()` e grava o cliente na tabela `Customers`.
8. O `ValidationResult` volta ao controller. Os erros viram `ModelState` (`src/Equinox.UI.Web/Controllers/BaseController.cs:10-20`) e a view é renderizada de novo.

## Fluxo da API (de uma requisição até o banco, com autenticação)

1. **Obter token:**
   - `POST /account/new` cria o usuário e `POST /account/enter` faz login. Os dois devolvem um JWT (`src/Equinox.Services.Api/Controllers/AccountController.cs:27-77`).
   - O token é montado pelo `JwtBuilder` com `sub`, `email`, as claims do usuário e as roles. Ele é assinado com HMAC-SHA256 usando `AppSettings:SecretKey` e vale `Expiration` horas (`src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs:46-90`).
   - Os valores de `AppSettings` ficam em `src/Equinox.Services.Api/appsettings.Development.json`.
   - Além disso, `MapIdentityApi<IdentityUser>()` expõe os endpoints padrão do Identity (`/register`, `/login`, …). O Swagger esconde esses endpoints de propósito (`src/Equinox.Services.Api/Configurations/SwaggerConfig.cs:49-77`).
2. **Chamar a API:** o cliente envia `Authorization: Bearer <token>`. O esquema padrão de autenticação é JwtBearer, que valida emissor, audiência e chave (`src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs:79-104`).
3. **Autorização:**
   - `CustomerController` tem `[Authorize]` na classe. As consultas (`GET /customer`, `GET /customer/{id}`, `GET /customer/history/{id}`) são `[AllowAnonymous]`.
   - `POST` e `PUT /customer` exigem `Customers:Write`; `DELETE /customer?id=` exige `Customers:Remove` (`src/Equinox.Services.Api/Controllers/CustomerController.cs:10-60`).
   - Essas exigências usam o mesmo `RequerimentClaimFilter` do site.
4. **Até o banco:** a partir de `_customerAppService.Register/Update/Remove`, o caminho é **idêntico** aos passos 3–7 do site: os dois hosts registram os mesmos serviços pelo mesmo `NativeInjectorBootStrapper` (`src/Equinox.Services.Api/Configurations/DependencyInjectionConfig.cs:11`).
5. **Resposta:** `ApiController.CustomResponse` devolve `200 OK` ou `400` com `ValidationProblemDetails` contendo as mensagens de erro (`src/Equinox.Services.Api/Controllers/ApiController.cs:12-44`).

## Identity

- **Onde é configurado:** tudo fica em `src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs`.
  - **Site:** `AddWebIdentityConfiguration` (`:30-38`) registra `AddIdentity<IdentityUser, IdentityRole>` com a UI padrão (cookies), mais login social por Facebook e Google (`:114-131`). As chaves vêm de `Authentication:*` no `appsettings` do site.
  - **API:** `AddApiIdentityConfiguration` (`:20-28`) registra `AddIdentityApiEndpoints` com roles e JWT.
- **Onde ficam usuários e permissões:**
  - Ficam no `EquinoxIdentityContext : IdentityDbContext` (`src/Equinox.Infra.CrossCutting.Identity/Data/EquinoxIdentityContext.cs:10-13`), ou seja, nas tabelas padrão `AspNetUsers`, `AspNetUserClaims`, `AspNetRoles` etc.
  - As migrations estão em `src/Equinox.Infra.CrossCutting.Identity/Migrations/`.
  - O contexto usa a mesma connection string `DefaultConnection` dos dados: SQLite em Development e SQL Server nos outros ambientes (`AspNetIdentityConfig.cs:40-55`).
- **Permissões são claims, não roles:**
  - O formato é tipo `Customers` com valor separado por vírgula, por exemplo `Write,Remove` (`src/Equinox.Infra.CrossCutting.Identity/Authorization/CustomAuthorizationValidation.cs:8-14`).
  - Quem se registra pelo site ganha só `Customers:Write` (`src/Equinox.UI.Web/Areas/Identity/Pages/Account/Register.cshtml.cs:75`).
  - O seed cria `teste@teste.com` com `Customers: Write,Remove` (`src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs:49-70`).
- **Quem é o usuário atual:** `IAspNetUser`/`AspNetUser` lê o `HttpContext` (`src/Equinox.Infra.CrossCutting.Identity/User/AspNetUser.cs`). O event store usa esse serviço para registrar o autor de cada evento.

## O que eu ainda não sei

Pontos que não consegui confirmar só lendo o código (nada foi executado):

- **A API em Development provavelmente não sobe como está.** O Identity usa `UseSqlite` em Development (`AspNetIdentityConfig.cs:42-46`), mas a API lê `DefaultConnection` como uma string de SQL Server LocalDB (`src/Equinox.Services.Api/appsettings.Development.json`). Os dados da API usam sempre SQL Server. Não testei se isso falha ao subir ou só na primeira consulta.
- **Não sei se as migrations rodam em SQL Server.** As migrations existentes se chamam `*_SQLite` (`src/Equinox.Infra.Data/Migrations/`, `src/Equinox.Infra.CrossCutting.Identity/Migrations/`). Também não sei se o `sql/GenerateDataBase.sql` é o caminho previsto para Staging e Produção.
- **Não sei se a gravação é atômica.** O evento é salvo (com `SaveChanges` próprio) **antes** do cliente (`EquinoxContext.cs:49-53`). Se o `SaveChangesAsync` do cliente falhar, o `StoredEvent` provavelmente fica órfão. Não achei transação envolvendo os dois contextos.
- **Os testes de arquitetura podem estar desatualizados.** `DomainTests` afirma que o Domain não depende de `Equinox.Domain.Core` nem de `Equinox.Infra.CrossCutting.Bus` (`tests/Equinox.Tests.Architecture/DomainTests.cs:9-31`), mas o `.csproj` do Domain referencia os dois. Pelo código o teste deve passar, porque o NetArchTest olha tipos e não referências de projeto, mas não rodei os testes.
- **`ApplicationDbContext` parece código morto.** O site tem `src/Equinox.UI.Web/Data/ApplicationDbContext.cs` e migrations próprias, mas nenhum `AddDbContext<ApplicationDbContext>`. `Areas/Identity/IdentityHostingStartup.cs` está vazio.
- **Não sei qual .NET o projeto quer.** O `AGENTS.md` diz ".NET 10.0" no texto, mas instala `dotnet-sdk-9.0`. Os `.csproj` usam `net9.0` e os `Dockerfile` usam imagens `6.0`, que não conseguiriam compilar `net9.0`. Não confirmei qual é a intenção.
- **Não sei se o login social funciona.** As chaves de Facebook e Google estão como `SetYourDataHere`. Não sei se o site sobe ou se o botão quebra sem chaves reais.
- **Não sei a porta do Docker.** O perfil Docker usa `publishAllPorts`, então a porta no host é definida na hora. Não há `docker-compose` no repositório.
