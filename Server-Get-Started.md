# Fulton Server Get Started

> See [Introduction](https://github.com/swarmnyc/fulton/tree/master/fulton-server) to know about Fulton Server.

The goal of this get started is to show you how to create a simple web server by Fulton server with Fulton cli.

## Tutorial 1 : Install Fulton CLI

``` bash
$ npm install -g fulton-cli 
```

## Tutorial 2 : Create a project

Using the cli to create the project is better best way to start Fulton is use it cli. It scaffolds the necessary files and folders for you.

In this get start, we use top-dog for the example.

``` bash
$ fulton new top-dog
```

This command will create project for you, the file structure is like

``` text
root
├── src
|   ├── entities
|   |   └── example-entities.ts
|   ├── routers
|   |   └── example-routers.ts
|   ├── services
|   |   └── example-services.ts
|   ├── top-dog-app.ts
|   └── main.ts
├── package.json
└── typescript.json
```

- main.ts is the app launcher
- tog-dog-app.ts is the app of Fulton server

There are some conventions for folders:
- entities for entity classes
- routers for router classes
- services for service classes
- repositories for repository classes

It is not necessary to put files in these folders, but if you do, it might make the project more friendly for other developers who know Fulton.

> see [fulton-cli](https://github.com/swarmnyc/fulton/tree/master/fulton-cli) to know complete usage.

### Test it

you can start the app to see that cli create the project correctly or not.

``` bash
$ npm run start
# console log
# info: TopDogApp is running http server on port 3000

$ curl http://localhost:3000
# response
# TopDogApp works
```

## Tutorial 3 : Initialize TopDogApp
The TopDogApp extends from FultonApp and FultonApp the main class in fulton-server. It has a required function `onInit` that have to be implemented. `options` variable includes almost all of the configurable settings that you can easily change the features.


This is the generated file by CLI

``` typescript
import { FultonApp } from "fulton-server"

export class TopDogApp extends FultonApp {
    protected onInit(options: FultonAppOptions): void | Promise<void> {
    }
}
```

> See [Options](./service-options.html) for more information.

There are some examples to use options.

### Tutorial 3 - 1 : Enabled Swagger Api Doc
Because fulton-server doesn't install swagger related package by default, if the project doesn't install `swagger-ui-express` package, it has to be installed before enable the options. 

```
$ npm install swagger-ui-express
```

``` typescript
export class TopDogApp extends FultonApp {
    protected onInit(options: FultonAppOptions): void {
        options.docs.enabled = true;
    }
}
```

### Test it
```
$ npm start
```

then open browser to visit http://localhost:3000/docs or http://localhost:3000/docs.json


### Tutorial 3 - 2 : Enabled CORS

``` typescript
export class TopDogApp extends FultonApp {
    protected onInit(options: FultonAppOptions): void {
        options.cors.enabled = true;
        options.cors.options.origin = "the domain" // default is *
    }
}
```

## Tutorial 4 : Use Dependency Injection
Fulton integrates [inversify](http://inversify.io/) for it dependency injection container. Also Fulton uses Angular style for registration.

### Tutorial 4 - 1 : Create injectable classes

``` typescript
import {injectable, inject} from "fulton-server"

@injectable() // the class has to have @injectable decorator for injection
class MyServiceA {
}


@injectable()
class MyServiceB extends MyServiceA {
}
```

### Tutorial 4 - 2 : Register injectable items

The convention of register on fulton is registering items on `onInit`. There are two options for registration, `options.services` is for services and `options.providers` is for others.

The registration parameter supports 
1. Class
``` typescript
options.services = [MyServiceA] // register MyServiceA as itself
```

2. provider object
``` typescript
options.services = [
    // register MyServiceB as MyServiceA
    { provide: MyServiceA, useClass: MyServiceB}, 
    // register MyServiceA as constant value.
    { provide: MyServiceA, useValue: new MyServiceA()}, 
]

options.providers = [
    // the provide can be string or symbol 
    { provide: "key", useValue: "your key" }, 

    // the value can be stub for testing. 
    { provide: MyServiceB, useValue: { } }
];
``` 

you can also use inversify container for binding directly, for example,
``` typescript
this.container.bind(MyServiceA).toSelf();
// equivalent to options.services = [MyServiceA]
```

### Tutorial 4 - 3 : inject
Fulton supports all the injection of inversify. There are two examples for constructor injection and property injection

``` typescript
@injectable()
class MyServiceC {
    // if the injectable is class on constructor, @inject is optional
    constructor(serviceA: MyServiceA) {
    }
}

@injectable()
class MyServiceD {

    @inject() // inversify supports property injection with @inject.
    serviceB: MyServiceB

    // if the injectable is distinguishable likes class, @inject is optional
    constructor(@inject("key") key: string) {
    }
}
```

you can also use inversify container directly to get the object, for example,
``` typescript
let myServiceA = this.container.get(MyServiceA);
```

> See [DI](./service-features-di) for more information.

## Tutorial 5 : Create Routers
Fulton provider two types of routers. The first one is regular Router which is wrap Router of express in order to support the decorators of typescript. The second one is EntityRouter which provides default CRUD features for RESTFul and jsonapi.

### Tutorial 5 - 1 : Create a Router
You can use fulton-cli to create a router
``` bash
$ fulton generate router store
```

It will create a file on ./routers/store-router.ts. the content is as the following
``` typescript
import { Router, router } from "fulton-server";

@router("/shop")
export class ShopRouter extends Router {
}
```

### Tutorial 5 - 2 : add actions of the router
use @httpGet, @httpPost, @httpPut, @httpPatch and @httpDelete to decorate the functions to create router actions. 

``` typescript
import { Router, router, httpGet, httpPost, authorized } from "fulton-server";
import { TopDogService } from "../services/top-dog-service"

@router("/shop")
export class ShopRouter extends Router {
    constructor(private topDogService: TopDogService) {
    }

    @httpGet()
    list(req, res){
        res.send(this.topDogService.getAllShops());
    }
    
    @httpGet("/:id")
    item(req, res){
        res.send(this.topDogService.getShop(res.params.id));
    }

    @httpPost("/:id/comment", authorized()) // the second parameter and after can be middlewares
    addComment(req, res){
        this.topDogService.addComment(req.user.id, req.params.id, req.body);

        res.sendStatus(201);
    }
}
```

### Tutorial 5 - 3 : Create an EntityRouter
If you want to create a router that supports CURD for a database table or collection, you can use EntityRouter.

It has 5 actions, 
- list for @httpGet("/")
- detail for @httpGet("/:id")
- create for @httpPost("/")
- update for @httpPatch("/:id")
- delete for @httpDelete("/:id")

Use fulton-cli to create entity-router, there TopDog is an entity.(explain it in next section).
``` bash
$ fulton generate entity-router TopDog 
```

It will create a file on ./routers/top-dog-router.ts. the content is as the following
``` typescript
import { EntityRouter, entityRouter } from "fulton-server";
import { TopDog } from "../entities/top-dog";

@entityRouter("/top-dog", TopDog) 
export class TopDogRouter extends EntityRouter<TopDog> {
}
```

### Tutorial 5 - 4 : Register the routers
Then we have to register these routers to let FultonApp knows what routers to use.

``` typescript
export class TogDogApp extends FultonApp {
    protected onInit(options: FultonAppOptions) {
        options.routers = [ShopRouter, TopDogRouter]; // register routers
    }
}
```

> See [Router](./service-features-router) for more information.

## Tutorial 6 : Database operations
Fulton uses [typeorm](http://typeorm.io) for its database orm package.

### Tutorial 6 - 1 : Create an entity
An entity is a map the schema or data structure of a database table.

use fulton-cli to create an entity
``` bash
$ fulton generate entity Shop
```

``` typescript
import { entity, objectIdColumn, column } from "fulton-server";

@entity("shops") // table or collection name
export class Shop {
    @objectIdColumn()
    id?: string;
    @column()
    name: string;
    @column()
    location: string[];
    @column()
    rate: number;
}
```

### Tutorial 6 - 2 : Create a Repository
Fulton uses typeorm the repositories of typeorm, but creating your own repositories is useful for dependency injection. 

use fulton-cli to create a repository
``` bash
$ fulton generate repository Store
```

``` typescript
import { repository } from "fulton-server";
import { MongoRepository } from "typeorm";
import { Shop } from "../entities/shop";

@repository(Shop)
export class ShopRepository extends MongoRepository<Shop> {
}
```

#### Get Repositories
Yor can call `getRepository` and `getMongoRepository` to get repository, for example,
``` typescript
import { getRepository, getMongoRepository } from "typeorm";
import { Shop } from "./entities/shop";

let shopRepository = getRepository(Shop)
```

#### Warning
getRepository and getMongoRepository functions need a database connection and connecting to databases is after `FultonApp.onInit`. You cannot call these functions inside of `FultonApp.onInit`, but it is safe to call these functions inside services or routers. If you really want to call it inside of `FultonApp.onInit`, you can add listener on event `didInitDatabases`, for example,

``` typescript
export class TogDogApp extends FultonApp {
    shopRepository:MongoRepository<Shop>;

    protected onInit(options: FultonAppOptions) {
        this.events.once("didInitDatabases", (app) => {
            this.shopRepository = getMongoRepository(Shop)
        });
    }
}
```

### Tutorial 6 - 3 : Create an EntityService
Fulton provides a default EntityService which has ability of operating database by QueryParams (explain it in next section), but you can create your EntityServices extended from it to provide custom operations. Also it is useful for dependency injection.

You also can use fulton-cli to create a entity-service
``` bash
$ fulton generate entity-service Shop
$ fulton generate mongo-entity-service Shop
```

There are two way to implement a custom EntityService and MongoEntityService.

#### The first way : use a typeorm repository 
``` typescript
import { MongoEntityService, injectable } from "fulton-server";
import { Shop } from "../entities/shop";

@injectable()
export class ShopEntityService extends MongoEntityService<Shop> {
    constructor() {
        super(Shop) // give a type of Entity, so EntityService can get the repository by the type.
    }
}
```

#### The second way : use a customized repository 
``` typescript
import { MongoEntityService, injectable } from "fulton-server";
import { Shop } from "../entities/shop";
import { ShopRepository } from "../repositories/shop-repository";

@injectable()
export class ShopEntityService extends MongoEntityService<Shop> {
    constructor(private shopRepository: ShopRepository) {
        super(shopRepository) // give the instance of ShopRepository.
    }
}
```

#### get other typeorm repositories
Yor can call `getRepository` and `getMongoRepository` to get repository as Tutorial 6-2, or call the function `getRepository` provided by EntityService to get a repository. For example,

``` typescript
import { MongoEntityService, injectable } from "fulton-server";
import { MongoRepository } from "typeorm";
import { Shop } from "../entities/shop";
import { TopDog } from "../entities/top-dog";
import { ShopRepository } from "../repositories/shop-repository";

@injectable()
export class ShopEntityService extends MongoEntityService<Shop> {
    topDogRepository: MongoRepository<TopDog>
    constructor(private shopRepository: ShopRepository) {
        super(shopRepository); // shopRepository uses customized Repository

        // topDogRepository uses origin Repository
        this.topDogRepository = this.getRepository(TopDog);
    }
}
```

### Tutorial 6 - 4 : let routers use the EntityService
If you want to use customized EntityService on EntityRouter, you have to pass the instance to `super()`. For example,

``` typescript
import { EntityRouter, entityRouter } from "fulton-server";
import { Shop } from "../entities/shop";

@entityRouter("/shop", Shop) 
export class ShopRouter extends EntityRouter<Shop> {
    constructor(private shopEntityService: ShopEntityService){
        super(shopEntityService)
    }
}
```

### Tutorial 6 - 5 : Initialize Database, Entities and others.
All of entities and the customized Repositories and EntityServices have to be register on `FultonApp.onInit` in order to activate them for dependency injection.

``` typescript
export class TogDogApp extends FultonApp {
    protected onInit(options: FultonAppOptions) {
        options.repositories = [ShopRepository];
        options.services = [ShopEntityService];
        options.entities = [Shop, TopDog];

        options.databases.set("default", {
            type: "mongodb",
            url: "mongodb://localhost:27017/top-dog"
        });
    }
}
```
### test it

``` bash
$ npm start
$ curl http://localhost:3000/shop
```

The the example [source](https://github.com/swarmnyc/fulton-server-example)

This all of basic usages of Fulton Server, hope it is useful for you to use Fulton.