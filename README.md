# ECommerceWebApp

> An e-commerce web app - products, categories, cart and orders with login and roles - built with ASP.NET MVC 5 and Entity Framework 6.

![ASP.NET MVC](https://img.shields.io/badge/ASP.NET_MVC-5.2.7-512BD4)
![Entity Framework](https://img.shields.io/badge/Entity_Framework-6.1.3-512BD4)
![.NET Framework](https://img.shields.io/badge/.NET_Framework-4.7.2-512BD4)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

A full-stack e-commerce store built with ASP.NET MVC: browse products by category, add items to a cart, place orders, and manage products, categories and users from an admin side with login and roles (Admin / User) via ASP.NET Identity.

## Features

- Shop: product catalogue by category, product details, cart and orders (`ShopController`, `ProductController`, `ItemController`, `OrderController`)
- Catalogue management: products and categories (`ProductController`, `CategoryController`)
- Accounts and roles: registration, login and role management (`AccountController`, `RoleController`, `HomeController`) with ASP.NET Identity
- Models: Product, Category, Item, Order, OrderDetails, Customer, plus account/role view models

## Tech stack

| Layer | Technology |
|---|---|
| Web | ASP.NET MVC 5.2.7 (Razor 3.2.7), .NET Framework 4.7.2 |
| Data | Entity Framework 6.1.3, Code First, SQL Server (database `Shop2`) |
| Auth | ASP.NET Identity 2.2.3, OWIN 4.1.0 / Microsoft.Owin.Security 3.0.1 |
| Front-end | jQuery 3.4.1, Bootstrap 4.4.1, Newtonsoft.Json 11.0.1 |

## Getting started

```bash
git clone https://github.com/MuhammadGamalHamam/ECommerceWebApp.git
cd ECommerceWebApp
# Open ShopPage.sln in Visual Studio, update the ShopCS connection string
# in ShopPage/Web.config to your SQL Server, then run (IIS Express)
```

## Project structure

```
ShopPage.sln        # Solution file
ShopPage/           # The MVC project
  Controllers/      # Account, Category, Home, Item, Order, Product, Role, Shop (8)
  Models/           # AccountViewModels, Category, Customer, Item, Order, OrderDetails,
                    # Product, ProductViewModel, RoleModelView, UserModelView (12 files)
  ViewModel/        # ItemQuentety, ItemSelectedListViewModel, ItemViewModel2,
                    # Order_ShowAll_ViewModel (4 files)
  Views/            # Razor views
  App_Start/        # AuthConfig, BundleConfig, FilterConfig, RouteConfig
  Migrations/       # Code First migrations
  Scripts/          # Bootstrap, jQuery 3.4.1, jQuery Validation, Modernizr, Popper
  Web.config        # Connection string ShopCS
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
