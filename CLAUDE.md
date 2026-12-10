# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Comandos

Os projetos usam `net10.0`. Qualquer SDK 10 ou mais recente compila (o CI usa 10.0.x).

```bash
dotnet build                                                  # solution inteira (Equinox.sln)
dotnet test                                                   # único projeto de testes: arquitetura (NetArchTest)
dotnet test --filter "FullyQualifiedName~DomainTests"         # uma classe ou um teste específico
```

**Site** (SQLite; aplica migrations e seed sozinho em Development): inicie em segundo plano
e acompanhe a saída até aparecer `Now listening on` antes de usar.

```bash
dotnet watch --project src/Equinox.UI.Web --launch-profile "Self Hosted" --non-interactive
# https://localhost:61666  ·  login do seed: teste@teste.com
```

**API** (Swagger em https://localhost:5001/swagger):

```bash
dotnet run --project src/Equinox.Services.Api --launch-profile "Self Hosted"
```

A API usa SQL Server LocalDB (`(localdb)\mssqllocaldb`) e não aplica migrations nem seed.

## Convenções

- Textos da interface (views, mensagens de validação, respostas exibidas ao usuário) sempre em português.
- Toda alteração passa por Application → `IMediatorHandler` → CommandHandler; controllers não acessam repositórios.
- Permissões são claims (`Customers` = `Write,Remove`) via `[CustomAuthorize]`, nunca roles.
- Mapeamento ViewModel ↔ Command/entidade é manual em `Application/Extensions`; não há AutoMapper.
- `.editorconfig` trata `using` não usado, variável não usada e retorno ignorado como **erro**: descarte com `_ =`.
- Ao trocar a versão do .NET em textos, altere só o texto; `TargetFramework` e pacotes ficam como estão.
- Mensagens de commit em português, no imperativo ("Adiciona…", "Atualiza…").

## Antes de alterar

- Não adicione nem atualize pacotes NuGet sem autorização explícita.
- Não faça commits sem que seja pedido.
- Com o site rodando em segundo plano, não rode `dotnet build` nem `dotnet run` do site: o `dotnet watch`
  já compila, e um build concorrente trava arquivos (erro MSB3027).
- Não versione `src/Equinox.UI.Web/EquinoxProject.db*` (banco local gerado ao subir o site).
- Novos tipos precisam passar nos testes de arquitetura (classes `Base*` abstratas, interfaces com `I`,
  dependências entre camadas): rode `dotnet test` depois de mexer em camadas ou namespaces.

## Arquitetura

Consulte `docs/arquitetura.md` antes de criar um agregado, mexer em eventos/event store,
Identity/JWT, banco ou migrations, ou quando precisar do fluxo de uma requisição até o banco.
