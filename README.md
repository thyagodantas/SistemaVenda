# SistemaVenda

Sales system with products, categories, customers, sales, login and a chart of products sold. ASP.NET Core MVC on .NET 8, Entity Framework Core and SQL Server. Study project.

*Sistema de vendas com produtos, categorias, clientes, vendas, login e gráfico de produtos vendidos. ASP.NET Core MVC em .NET 8, Entity Framework Core e SQL Server. Projeto de estudo.*

## Run / Como rodar

You need the .NET 8 SDK and a SQL Server with the tables already created: the project has no migrations. Set the connection in `appsettings.json` and run:

*Precisa do SDK do .NET 8 e de um SQL Server com as tabelas já criadas: o projeto não tem migrations. Ajuste a conexão em `appsettings.json` e rode:*

```bash
dotnet run
```

## Structure / Estrutura

| Path | |
| --- | --- |
| `Controllers`, `Views`, `Models` | MVC layers and screens / camadas MVC e telas |
| `Entidades` | Database entities / entidades do banco |
| `DAL` | Entity Framework context / contexto do Entity Framework |
