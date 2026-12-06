Database migrations for [MongoDB](https://www.mongodb.com/). Write migrations in C# with the official
[MongoDB C# driver](https://github.com/mongodb/mongo-csharp-driver) or in [JavaScript](JavaScript-Migrations)
with no .NET SDK at all, declare what your collections should look like, and apply both from the command line, your
build server or your application.

> [!NOTE]
> These pages are published from the [`wiki/`](https://github.com/kevbite/Kevsoft.MigrateMongo.Tool/tree/main/wiki)
> folder on `main`. To fix or improve them, open a pull request there; edits made in the wiki itself are overwritten.

## New here?

1. [Installation](Installation): install the `migrate-mongo` tool.
2. [Getting Started](Getting-Started) (C#) or
   [Getting Started with JavaScript](Getting-Started-JavaScript): from nothing to an applied,
   inspected and rolled-back migration against a local MongoDB.
3. [Project Setup](Project-Setup): `init`, the `dotnet new` templates and using an existing project.

## I want to...

| Write migrations | Keep collections in line | Deploy and connect |
|---|---|---|
| [Write a migration](Writing-Migrations) | [Declare collections](Managing-Collections) | [Use per-environment config and secrets](Environments-and-Secrets) |
| [Use transactions](Transactions) | [Manage indexes](Indexes) | [Run in CI](Running-in-CI) |
| [Record what a migration did](Recording-Results) | [Manage Atlas Search indexes](Search-Indexes) | [Build once, deploy many with bundles](Bundles) |
| [Inject services into migrations](Dependency-Injection) | [Set collection options](Collection-Options) | [Run in Docker](Docker) |
| [Customise the `create` template](Custom-Templates) | [Add a `$jsonSchema` validator](Validators) | [Run from my application](Running-from-Your-Application) |
| [Adopt an existing database](Adopting-an-Existing-Database) | [Declare views](Views) | [Tunnel through an SSH bastion](SSH-Tunnels) |
| [Fix a failed run](Troubleshooting) | [Clean up undeclared collections](Undeclared-Collections) | [Use AWS IAM authentication](AWS-IAM-Authentication) |
| [Write migrations in JavaScript](JavaScript-Migrations) | | |
| [Mix C# and JavaScript](Mixed-CSharp-and-JavaScript-Projects) | | |

## Look something up

- [Configuration](Configuration): every `migrate-mongo.yaml` setting.
- [Commands](Commands): every command and option.
- [Exit Codes](Exit-Codes), [Build Errors](Build-Errors),
  [What Gets Stored](What-Gets-Stored) and [Packages](Packages).
- [JavaScript API](JavaScript-API): everything a JavaScript migration or definition can use.

## Understand how it works

- [How It Works](How-It-Works): the tool, your migrations project and why versions don't clash.
- [Migrations vs Collection Definitions](Migrations-vs-Collection-Definitions): which to use when.
- [Safety](Safety): locking, checksums, transactions and cancellation.
- [The JavaScript Runtime](JavaScript-Runtime): where JavaScript runs and how it differs from Node.

## Requirements

- For C# migrations, a [.NET SDK](https://dotnet.microsoft.com/download), 10 or later, to build your migrations
  project, and `MongoDB.Driver` 3.9 or later in it. JavaScript migrations, the tool and a
  [bundle](Bundles) don't need .NET.
- MongoDB 5.0 or later. Transactions need a replica set or sharded cluster.
