# LHPet — Sistema de Controle Interno (ASP.NET Core MVC)

Aplicação web em .NET (arquitetura **MVC**) para a clínica veterinária LH-Pet, desenvolvida
sem banco de dados nesta primeira etapa — os dados de Clientes e Fornecedores são
instanciados diretamente no `HomeController` e exibidos na `View` via `ViewBag`.

## Estrutura (camadas MVC)

```
LHPet/
├── Models/
│   ├── Cliente.cs        # Model — Id, Nome, Cpf, Email, Paciente
│   ├── Fornecedor.cs      # Model — Id, Nome, Cnpj, Email
│   └── ErrorViewModel.cs  # Model padrão do template (tela de erro)
├── Controllers/
│   └── HomeController.cs  # Controller — cria as instâncias e envia via ViewBag
├── Views/
│   ├── Home/
│   │   ├── Index.cshtml   # View — tabelas de Clientes e Fornecedores (template da equipe front-end)
│   │   └── Privacy.cshtml
│   ├── Shared/
│   │   ├── _Layout.cshtml
│   │   └── Error.cshtml
│   ├── _ViewImports.cshtml
│   └── _ViewStart.cshtml
├── wwwroot/                # CSS/JS estáticos (Bootstrap carregado via CDN)
├── Program.cs
└── LHPet.csproj
```

## Como o MVC funciona aqui

1. **Model** (`Cliente.cs`, `Fornecedor.cs`): definem os atributos e o construtor de cada entidade.
2. **Controller** (`HomeController.cs`): no método `Index()`, instancia 5 clientes e 5 fornecedores,
   monta duas `List<T>` e as envia para a View por meio de `ViewBag.listaClientes` e `ViewBag.listaFornecedores`.
3. **View** (`Index.cshtml`): usa `@foreach` para percorrer cada lista recebida do Controller e
   monta as linhas das tabelas de Clientes e Fornecedores (template Bootstrap fornecido pela
   equipe de front-end da atividade).

## Como executar

Pré-requisito: [.NET SDK 6.0](https://dotnet.microsoft.com/download) instalado (`dotnet --version`).

```bash
cd LHPet
dotnet build
dotnet run
```

Copie o link exibido no terminal (algo como `https://localhost:7072`) e cole no navegador.
Você deve ver duas tabelas: **Lista de clientes** e **Lista de fornecedores**, já populadas.

> Já deixei `<UseAppHost>false</UseAppHost>` configurado no `.csproj` — isso evita o erro de
> "política de Controle de Aplicativo" que pode bloquear a geração do `.exe` em máquinas
> corporativas (como aconteceu na atividade anterior).

## Próximos passos (fora do escopo desta etapa)

- Persistência em banco de dados (Entity Framework Core), substituindo as listas fixas do Controller.
- CRUD completo de Clientes e Fornecedores (criar, editar, excluir).
- Validações de campos (CPF, CNPJ, e-mail) nos Models.
