# Triagem de melhorias

Revisão geral do projeto feita em 09/12/2026, com 12 melhorias ordenadas da mais fácil para a mais
arriscada. A coluna **Padrão** indica quando o item mexe em algo que o `CLAUDE.md` define como padrão
do projeto; nesses casos a proposta é corrigir dentro do padrão, não substituí-lo.

Migração de versão do .NET ficou fora desta revisão (é outra tarefa).

## Resumo da triagem

| Situação | Itens |
|---|---|
| Aceitas (todas aplicadas) | 1, 2, 3 |
| Adiadas para depois da migração do .NET | 4, 5, 6 |
| Adiadas sem prazo | 7, 8, 9 |
| Recusadas | 10, 11, 12 |

## Aceitas

| # | Linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 1 | `src/Equinox.UI.Web/Views/Customer/Index.cshtml:118` | XSS armazenado: o modal de histórico monta o HTML concatenando nome e e-mail sem escapar. Um cliente chamado `<img src=x onerror=...>` passa na validação e executa script para qualquer visitante (o histórico é anônimo). | Montar as células com `$('<td>').text(...)` em vez de concatenar e usar `.html()`. **Aplicada em 09/12/2026.** | Baixo | Alto | — |
| 2 | `src/Equinox.Application/EventSourcedNormalizers/CustomerHistory.cs:11` | `HistoryData` é uma lista estática recriada a cada chamada (linha 15): duas requisições simultâneas misturam ou perdem o histórico uma da outra. | Usar uma lista local, passada para `CustomerHistoryDeserializer`. **Aplicada em 09/12/2026.** | Baixo | Alto | — |
| 3 | `src/Equinox.UI.Web/Data/ApplicationDbContext.cs:6` | Código morto: um segundo contexto do Identity, com migrations em `Data/Migrations`, que não é registrado nem migrado; também `AddProcessError`/`IsValidOperation` em `Controllers/BaseController.cs:22`, sem uso. Confunde sobre qual schema do Identity vale. | Apagar o contexto, as migrations dele e os dois métodos; rodar `dotnet test`. **Aplicada em 09/12/2026.** | Baixo | Médio | — |

## Adiadas para depois da migração do .NET

| # | Linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 4 | `src/Equinox.Domain/Commands/Validations/CustomerValidation.cs:11` | Textos visíveis ao usuário em inglês, contra a convenção do `CLAUDE.md`: validações, handler (`CustomerCommandHandler.cs:28,50,70`), `ViewBag.Sucesso` (`Controllers/CustomerController.cs:50`), ViewModel, views de Customer e `Error.cshtml`. | Traduzir tudo de uma vez. | Baixo | Médio | Convenção |
| 5 | `src/Equinox.UI.Web/Areas/Identity/Pages/Account/Login.cshtml.cs:84` | `lockoutOnFailure: false` deixa o login do site aberto a força bruta; a API já usa `true` (`AccountController.cs:61`). | Trocar para `true`. O usuário do seed tem `LockoutEnabled = false` e não é afetado. | Baixo | Médio | Identity |
| 6 | `.github/workflows/dotnet-core.yml:15` | `actions/checkout@v2` e `setup-dotnet@v1` usam versões do Node descontinuadas no GitHub: o CI dá avisos hoje e vai quebrar. | Subir para `checkout@v4` e `setup-dotnet@v4`, sem mudar `dotnet-version`. | Baixo | Médio | — |

## Adiadas sem prazo

| # | Linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 7 | `src/Equinox.Domain/Commands/CustomerCommandHandler.cs:43` | O Update não confere se o cliente existe: PUT com Id inexistente, ou edição de cliente apagado nesse meio tempo, gera `DbUpdateConcurrencyException` e erro 500. O `Equals` da linha 48 é redundante (`Entity` já compara Id). | Buscar com `GetById`, devolver o erro "Cliente não existe" e simplificar o `if`. | Baixo | Médio | CQRS (por dentro do handler) |
| 8 | `src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs:38` | `.Result` em `FindByEmailAsync`, `GetClaimsAsync` e `GetRolesAsync` (linhas 38, 61, 69): sync-over-async que prende threads sob carga. E-mail inexistente deixa `_user` nulo e gera NullReferenceException. | Tornar os métodos async (`WithEmailAsync`…) e falhar com mensagem clara quando o usuário não existir. Só o `AccountController` usa o builder. | Médio | Médio | Identity/JWT |
| 9 | `src/Equinox.Services.Api/Controllers/CustomerController.cs:55` | Histórico e listagem são `[AllowAnonymous]` na API e no site (`Controllers/CustomerController.cs:14,108`): qualquer pessoa vê o e-mail dos clientes e o de quem fez cada alteração (`Who`). | Exigir login no histórico, pelo menos; avaliar o mesmo para a listagem. | Médio | Alto | Claims (`[CustomAuthorize]`) |

## Recusadas

| # | Linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 10 | `src/Equinox.Services.Api/appsettings.Development.json:15` | `SecretKey` do JWT versionado, igual em Staging e Testing. Com o repositório público, qualquer pessoa assina um token com `Customers=Write,Remove`. | Tirar dos JSON, ler de user-secrets ou variável de ambiente e trocar a chave; explicar no README. | Médio | Alto | Identity/JWT |
| 11 | `src/Equinox.Application/Services/CustomerAppService.cs:10` | A camada Application depende de `Equinox.Infra.Data`, porque `IEventStoreRepository` está na Infra: dependência invertida entre camadas. | Mover a interface para `Equinox.Domain.Core` e ajustar namespaces e IoC; os testes de arquitetura validam. | Médio-alto | Médio | Arquitetura em camadas |
| 12 | `src/Equinox.Infra.Data/Context/EquinoxContext.cs:49` | O event store grava o evento em outro contexto e outra transação (`InMemoryBus.cs:18`, `EventStoreSQLRepository.cs:28`) antes do `SaveChangesAsync` principal: se o save falhar, o histórico mostra um evento que não aconteceu. `Task.WhenAll` (linha 79) roda os handlers em paralelo no mesmo escopo de DbContext. | No mínimo, publicar em sequência e gravar o event store depois do commit ou na mesma transação; solução completa: outbox. | Alto | Alto | Bus / event store |

## Fora da revisão

- Dockerfiles em `6.0` (`src/Equinox.UI.Web/Dockerfile`, `src/Equinox.Services.Api/Dockerfile`):
  a imagem não compila o projeto atual, mas atualizar faz parte da migração do .NET.
- Pontos que não entraram nos 12: CORS `AllowAnyOrigin` na API (`src/Equinox.Services.Api/Program.cs:18`),
  índice único em `Email` (pede migration nos dois bancos) e testes unitários dos handlers
  (projeto novo, possivelmente com pacotes NuGet que precisam de autorização).
- Observação: `Register.cshtml.cs:75` dá a claim `Customers=Write` a todo usuário que se cadastra no site.
