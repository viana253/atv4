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

