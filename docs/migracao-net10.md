# Plano: migrar o Equinox do .NET 9 para o .NET 10

## Contexto
Hoje os 10 projetos usam `net9.0`, com pacotes Microsoft na 9.0.3. O objetivo é passar para `net10.0`
fazendo **só a migração**: nenhuma biblioteca é trocada e nada é melhorado ou refatorado.
O SDK 10.0.404 já está instalado na máquina, e não existe `global.json`.

Fontes (documentação oficial da Microsoft):
- https://learn.microsoft.com/aspnet/core/migration/90-to-100
- https://learn.microsoft.com/aspnet/core/breaking-changes/10/overview
- https://learn.microsoft.com/dotnet/core/compatibility/10.0
- https://learn.microsoft.com/ef/core/what-is-new/ef-core-10.0/breaking-changes

**Licenças:** consultei o nuspec de cada pacote que muda de versão (Microsoft.AspNetCore.*,
Microsoft.EntityFrameworkCore.*, System.Formats.Asn1, System.Security.Cryptography.*,
Microsoft.VisualStudio.Web.CodeGeneration.Design). Todos continuam **MIT** na 10.x, como na 9.x.
Nenhum pacote de terceiros muda de versão.

## Etapa 0: preparação
1. Commitar o que está pendente na `feature/home-cards`, sem tocar no conteúdo: HomeController, ErrorViewModel,
   Error500.cshtml, CLAUDE.md, `.claude/rules/dominio.md` (sem segredos) e a exclusão do AGENTS.md.
   Mensagem em português, no presente, de até 72 caracteres. Antes de commitar, confiro o diff.
2. `git switch -c net10` a partir da `feature/home-cards`.
3. Salvar este plano em `docs/migracao-net10.md` e commitar ("Adiciona plano de migração para o .NET 10").

## Etapa 1: Target framework
- Trocar `<TargetFramework>net9.0</TargetFramework>` por `net10.0` nos 10 `.csproj` (`src/*` e
  `tests/Equinox.Tests.Architecture`). Não muda mais nada nesses arquivos.

## Etapa 2: Pacotes que acompanham o framework (só a versão)
- `9.0.3` → `10.0.16` em todos os `Microsoft.AspNetCore.*`, `Microsoft.EntityFrameworkCore.*`,
  `System.Formats.Asn1`, `System.Security.Cryptography.Pkcs` e `System.Security.Cryptography.Xml`.
  Arquivos: Infra.CrossCutting.Identity, Infra.Data, Services.Api e UI.Web.
- `Microsoft.VisualStudio.Web.CodeGeneration.Design` `9.0.0` → `10.0.3` (UI.Web).
- `Azure.Identity` `1.13.2` → `1.17.1` (Infra.Data e Infra.CrossCutting.Identity). Isso não estava no plano:
  foi autorizado durante a execução por causa do erro NU1605 (veja Resultado). A licença continua MIT.
- **Não mudam:** NetDevPack, FluentValidation, Newtonsoft.Json, Swashbuckle.*,
  Containers.Tools.Targets, `System.ComponentModel*`/`System.Security.Claims` antigos, e os pacotes de teste
  (xunit, Test.Sdk, coverlet, NetArchTest).

## Etapa 3: Infraestrutura de build
- `.github/workflows/dotnet-core.yml`: `dotnet-version: 9.0.x` → `10.0.x`. As versões das actions não mudam.
- `src/Equinox.Services.Api/Dockerfile` e `src/Equinox.UI.Web/Dockerfile`: `aspnet:6.0`/`sdk:6.0` → `10.0`.
  Só as tags mudam. As imagens 10.0 usam Ubuntu como base.
- `CLAUDE.md`, seção Comandos: o texto "Os projetos usam `net9.0`… SDK 9… CI usa 9.0.x" passa a citar o 10.

## Etapa 4: Build e análise dos avisos
`dotnet build` com o site parado. O que a doc prevê para este código:
| Mudança do .NET 10 | Efeito no Equinox | Ação |
|---|---|---|
| NU1510 (referência direta a pacote que o framework já traz) | Aviso em System.Formats.Asn1, Cryptography.*, System.ComponentModel* etc. | Fica como está: remover seria mudança além da migração. Registro no doc |
| NuGetAudit passa a auditar pacotes transitivos | Pode gerar avisos NU190x | Só registro; atualizar pacote exige sua autorização |
| Razor runtime compilation obsoleta (ASPDEPR003) | O código não chama a API: é ativada por `ASPNETCORE_HOSTINGSTARTUPASSEMBLIES` no launchSettings | Nada a fazer. O pacote 10.0.16 existe. Fica anotado como dívida futura |
| WebHostBuilder/IWebHost obsoletos | O código só usa a interface `IWebHostBuilder` (IdentityHostingStartup), que não ficou obsoleta | Nada |
| Login por cookie deixa de redirecionar em endpoints de API | Na API (`[ApiController]`, com JWT como esquema padrão), requisição sem autenticação passa a receber 401/403 em vez de redirect | Testar. Não mudo código, a não ser que quebre algo |
| Diagnóstico de exceção suprimido quando `TryHandleAsync` retorna true | `UseExceptionHandler("/error/500")` não usa IExceptionHandler | Nada |
| EF 10: coleções parametrizadas, nomes de parâmetros, Application Name, tipo json | Usa `UseSqlServer` em nível 150, sem colunas JSON nem `ExecuteUpdate` | Nada. Validar o model abaixo |
| Microsoft.Data.Sqlite: DateTimeOffset/DateTime passam a ser tratados como UTC | `LockoutEnd` do Identity é DateTimeOffset em coluna TEXT com offset | Testar o lockout. Sem mudança de código |
Se aparecer erro de compilação ou um aviso que vire erro pelo `.editorconfig`, corrijo só o mínimo
e registro no doc.

## Etapa 5: Commit
- Atualizar `docs/migracao-net10.md` com o resultado (avisos encontrados e testes feitos).
- Commit "Migra a solution para o .NET 10" na `net10`. Sem push.

## Verificação
1. `dotnet build` (solution) sem erros. Comparo os avisos com os do build atual em net9.
2. `dotnet test`: os testes de arquitetura passam.
3. Site: `dotnet watch --project src/Equinox.UI.Web --launch-profile "Self Hosted" --non-interactive` em segundo plano.
   - O startup aplica as migrations sem `PendingModelChangesWarning`, o que confirma que o EF 10 não pede migration nova.
   - Teste manual em https://localhost:61666 com o usuário de seed: login, CRUD de cliente, histórico e páginas de erro.
4. API: `dotnet run --project src/Equinox.Services.Api --launch-profile "Self Hosted"`. O Swagger abre;
   um endpoint protegido sem token devolve 401; login e endpoint com token funcionam. Para isso o LocalDB precisa existir.
5. Docker (opcional, se o Docker estiver disponível): `docker build` das duas imagens.

## Arquivos que vão mudar
10 `.csproj`, 2 Dockerfiles, `.github/workflows/dotnet-core.yml`, `CLAUDE.md`, `docs/migracao-net10.md` (novo).

## Resultado da execução (09/12/2026)

### Ajustes além do plano (mínimos, necessários para compilar ou rodar)
- **NU1605 (erro):** o `Microsoft.EntityFrameworkCore.SqlServer` 10.0.16 traz o `Microsoft.Data.SqlClient` 6.1.8,
  que exige `Azure.Identity` >= 1.17.1. A referência direta à 1.13.2 virava downgrade, e o build falhava
  em 4 projetos. Com o EF 10.0.0 o problema continuaria (>= 1.14.2). Solução: `Azure.Identity` 1.17.1, autorizada.
- **launchSettings da API:** o SDK 10 recusa `"dotnetRunMessages": "true"` (string) e descarta o perfil
  "Self Hosted" com o erro *"The JSON value could not be converted to System.Boolean"*. Sem o perfil, a API sobe
  sem `ASPNETCORE_ENVIRONMENT=Development`, não carrega `AppSettings` e cai com NullReferenceException em
  `AspNetIdentityConfig.AddJwtSupport`. Confirmei que o SDK 9.0.306 aceitava o valor. Troquei para `true` (booleano).

### Avisos do build
- **Antes (net9):** 26 avisos de vulnerabilidade, NU1902/NU1903, em `System.Security.Cryptography.Xml`/`Pkcs` 9.0.3.
  Eles somem com a 10.0.16.
- **Depois (net10), 0 erros:**
  - NU1510 em `System.ComponentModel`, `System.Security.Claims` (Domain) e `System.Formats.Asn1` (Infra.Data):
    o framework já traz esses pacotes. Mantidos, porque removê-los não faz parte da migração.
  - NU1901 (baixa) em `NuGet.Packaging`/`NuGet.Protocol` 6.12.1. Vêm de forma transitiva do
    `Microsoft.VisualStudio.Web.CodeGeneration.Design` 10.0.3 (a versão mais recente). Só registro.

### Testes
- `dotnet build`: ok. `dotnet test`: 7/7 testes de arquitetura passam.
- **Site** (`dotnet watch`, SQLite):
  - Sobe e aplica as migrations sem `PendingModelChangesWarning`, ou seja, o EF 10 não pede migration nova.
  - Home, login, lista de clientes, /error/500 e /error/404 respondem 200; rota inexistente responde 404.
  - Página protegida sem login → 302 para o login: o redirect do MVC continua.
  - Login com senha errada → "Invalid login attempt", sem exceção.
  - Login real não testado: a senha do usuário de seed não está no código.
- **API:**
  - Sobe com o perfil "Self Hosted" e o Swagger UI responde 200.
  - POST/DELETE em /customer sem token ou com token inválido → 401 com `WWW-Authenticate: Bearer`.
  - O GET /customer responde 500 porque o banco `Equinox` não existe no LocalDB desta máquina (a API não aplica
    migrations). A conexão com o SQL Server pelo SqlClient 6.1.8 funciona. Isso não vem da migração.
- **Docker:** não testado, porque o Docker Desktop não estava rodando.

### Dívida anotada (fora do escopo)
- Razor runtime compilation (obsoleta no .NET 10) segue ativa via `ASPNETCORE_HOSTINGSTARTUPASSEMBLIES`.
- A API sobe sem `AppSettings` com NullReferenceException em vez de uma mensagem clara.
