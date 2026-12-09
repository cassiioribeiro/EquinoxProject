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
- **Não mudam:** NetDevPack, FluentValidation, Azure.Identity, Newtonsoft.Json, Swashbuckle.*,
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
