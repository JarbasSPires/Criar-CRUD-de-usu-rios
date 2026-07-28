# Criar CRUD de usuários

Continuação da Web API **Exo.WebApi** (.NET 6, ASP.NET Core + Entity Framework Core + SQL Server). Nesta etapa foi implementado o CRUD completo da entidade `Usuario` — `Listar`, `Cadastrar`, `BuscaPorId`, `Atualizar`, `Deletar` (e um método `Login`, que será usado em uma próxima atividade) — junto do CRUD de `Projeto` já concluído anteriormente. Os testes continuam sendo feitos no **Insomnia** (ou Postman).

## Estrutura do projeto

```
Exo.WebApi/
├── Contexts/
│   └── ExoContext.cs           # DbContext: DbSet<Projeto> e DbSet<Usuario>
├── Models/
│   ├── Projeto.cs
│   └── Usuario.cs              # Id, Email, Senha
├── Repositories/
│   ├── ProjetoRepository.cs
│   └── UsuarioRepository.cs    # Listar, Cadastrar, BuscaPorId, Atualizar, Deletar, Login
├── Controllers/
│   ├── ProjetosController.cs
│   └── UsuariosController.cs   # GET, POST, GET/{id}, PUT, DELETE em /api/usuarios
├── Program.cs                  # Registra ProjetoRepository e UsuarioRepository
├── cria-db.sql                 # Script para criar o banco ExoApi no SSMS (tabelas Projetos e Usuarios)
└── insomnia_collection.json    # Coleção pronta para importar no Insomnia (pastas Projetos e Usuarios)
```

## 1. Banco de dados

Se ainda não tiver o banco `ExoApi` criado (de uma atividade anterior), abra o `cria-db.sql` no SSMS e clique em **Executar**. O script cria as tabelas `Projetos` e `Usuarios`, já populadas com alguns registros.

## 2. Configurar a string de conexão

Ajuste, se necessário, a string de conexão em `Contexts/ExoContext.cs` (`OnConfiguring`) de acordo com a sua instalação do SQL Server.

## 3. Rodar o projeto

```bash
cd Exo.WebApi
dotnet restore
dotnet build
dotnet run
```

Anote a URL exibida no terminal (ex.: `http://localhost:5038` ou `https://localhost:7154`).

## 4. Testar no Insomnia

Importe `insomnia_collection.json` no Insomnia (**Create > Import from File**). A coleção tem duas pastas — **Projetos** e **Usuarios** — cada uma com as 5 requisições do CRUD. Ajuste a variável de ambiente `base_url` para a URL do seu `dotnet run`.

### Roteiro de teste — Usuários (igual ao material da atividade)

1. **Listar Usuarios** (`GET /api/usuarios`) — confira os usuários criados pelo `cria-db.sql`.
2. **Cadastrar Usuario** (`POST /api/usuarios`) com o corpo:
   ```json
   { "email": "email_tres@sp.br", "senha": "1234" }
   ```
   Deve retornar `201 Created`. O `Id` não é enviado (autoincremento).
3. **Listar Usuarios** de novo (ou **Buscar Usuario por Id**, ex. `/api/usuarios/3`) para confirmar o cadastro.
4. **Atualizar Usuario** (`PUT /api/usuarios/3`, ajustando o id se necessário) com o corpo:
   ```json
   { "email": "email_quatro@sp.br", "senha": "4321" }
   ```
   Deve retornar `204 No Content`.
5. **Deletar Usuario** (`DELETE /api/usuarios/3`) — deve retornar `204 No Content`.
6. **Listar Usuarios** novamente para confirmar a remoção.

## Endpoints

| Recurso  | Verbo  | Rota                 | Status de sucesso              |
|----------|--------|----------------------|----------------------------------|
| Projetos | GET    | `/api/projetos`      | 200 |
| Projetos | GET    | `/api/projetos/{id}` | 200 (ou 404) |
| Projetos | POST   | `/api/projetos`      | 201 |
| Projetos | PUT    | `/api/projetos/{id}` | 204 |
| Projetos | DELETE | `/api/projetos/{id}` | 204 (ou 400) |
| Usuarios | GET    | `/api/usuarios`      | 200 |
| Usuarios | GET    | `/api/usuarios/{id}` | 200 (ou 404) |
| Usuarios | POST   | `/api/usuarios`      | 201 |
| Usuarios | PUT    | `/api/usuarios/{id}` | 204 |
| Usuarios | DELETE | `/api/usuarios/{id}` | 204 (ou 400) |

## Ajuste em relação ao material original

O PDF desta atividade define `Usuario.cs` no namespace `Exo.WebApi`, mas o `UsuariosController.cs` e o `UsuarioRepository.cs` fornecidos importam `using Exo.WebApi.Models;`. Para o projeto compilar (e manter a mesma convenção de `Projeto.cs`), `Usuario` foi colocado no namespace `Exo.WebApi.Models`.

## Observação sobre este ambiente

Assim como nas atividades anteriores, este código foi escrito e revisado manualmente — sem SQL Server e sem o .NET SDK disponíveis no ambiente onde foi gerado. Recomendo rodar `dotnet build`/`dotnet run` localmente, com o banco `ExoApi` criado, e seguir o roteiro acima no Insomnia antes da entrega.
