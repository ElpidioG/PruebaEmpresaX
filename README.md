# EmpresaX · Client Manager (Android)

An Android app for managing clients and their addresses, built with Xamarin.Forms and C# (2023). You can add, edit and list clients, and give each client one or more addresses. Data is stored in SQL Server. The interface is in Spanish.

**Stack:** C# · Xamarin.Forms · XAML · SQL Server (Microsoft.Data.SqlClient)

## Features

- Client list on the main page
- Add and edit clients (first name, last name, phone)
- Add and edit addresses (street, number, city, state, country) linked to a client
- Page navigation with Xamarin.Forms `Navigation.PushAsync`

## Database

`emprx.sql` creates the `EmpresaX` database with two tables: `Cliente` and `Direccion`, where each address references its client through a foreign key.

## Run locally

Requires Visual Studio with the .NET Mobile (Xamarin) workload, an Android emulator, and SQL Server.

1. Run `emprx.sql` on your SQL Server instance.
2. Update the connection string in the page code-behind files (`AgregarClientePage.xaml.cs` and the others) to point at your server.
3. Open `PruebaEmpresaX.sln`, set `PruebaEmpresaX.Android` as the startup project and run it.

## Project structure

```
PruebaEmpresaX/            shared Xamarin.Forms project (pages, Cliente, Direccion)
PruebaEmpresaX.Android/    Android head project
emprx.sql                  database script
```

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
