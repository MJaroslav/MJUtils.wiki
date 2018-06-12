# EN
## `IInit` — basis of modules.
### Location
`mjaroslav.mcmods.mjutils.lib.module.IInit`
### Contains
* `preInit(FMLPreInitializationEvent);`
* `init(FMLInitializationEvent);`
* `postInit(FMLPostInitializationEvent);`
### Using
It is the basis of the modules, so it is almost not used outside of them.
However, you can use it in your classes to then call in the main:

**Class with IInit**
```java
public class InitExample implements IInit {
    @Override
    public void preInit(FMLPreInitializationEvent event) {
        System.out.println("Hi! I'm pre init of example module!");
    }

    @Override
    public void init(FMLInitializationEvent event) {
        System.out.println("Hi! I'm init of example module!");
    }

    @Override
    public void postInit(FMLPostInitializationEvent event) {
        System.out.println("Hi! I'm post init of example module!");
    }
}
```

**Main class**
```java
    // The object of our class.
    private static InitExample example = new InitExample();

    @EventHandler
    public void preInit(FMLPreInitializationEvent event) {
        example.preInit(event);
    }

    @EventHandler
    public void init(FMLInitializationEvent event) {
        example.init(event);
    }

    @EventHandler
    public void postInit(FMLPostInitializationEvent event) {
        example.postInit(event);
    }
```
However, there is a small problem. If you use fields in your class that are initialized by the class, they can return a `NullPointerException`. For example such fields can be `ItemStack`. To prevent this, initialize these fields or the class object itself in `preInit`.

**Fixed main class**
```java
    // The object of our class.
    private static InitExample example;

    @EventHandler
    public void preInit(FMLPreInitializationEvent event) {
        example = new InitExample();
        example.preInit(event);
    }
```
# RU
## `IInit` — база модулей.
### Место нахождения
`mjaroslav.mcmods.mjutils.lib.module.IInit`
### Содержит
* `preInit(FMLPreInitializationEvent);`
* `init(FMLInitializationEvent);`
* `postInit(FMLPostInitializationEvent);`
### Использование
Это основа модулей, поэтому это почти не используется в других местах.
Однако, вы можете использовать это в своём классе, чтобы потом вызвать в главном:

**Класс с IInit**
```java
public class InitExample implements IInit {
    @Override
    public void preInit(FMLPreInitializationEvent event) {
        System.out.println("Привет! Я pre init модуля-примера!");
    }

    @Override
    public void init(FMLInitializationEvent event) {
        System.out.println("Привет! Я init модуля-примера!");
    }

    @Override
    public void postInit(FMLPostInitializationEvent event) {
        System.out.println("Привет! Я post init модуля-примера!");
    }
}
```

**Главный класс**
```java
    // Объект нашего класса.
    private static InitExample example = new InitExample();

    @EventHandler
    public void preInit(FMLPreInitializationEvent event) {
        example.preInit(event);
    }

    @EventHandler
    public void init(FMLInitializationEvent event) {
        example.init(event);
    }

    @EventHandler
    public void postInit(FMLPostInitializationEvent event) {
        example.postInit(event);
    }
```
Однако, есть небольшая проблема. Если вы используете в этом классе поля, что инициализируются самим классом, то они могут вернуть `NullPointerException`. Например, такими полями могут быть ItemStack'и. Чтобы исправить это, инициализируйте такие поля или сразу класс в preInit.

**Исправленный главный класс**
```java
    // Объект нашего класса.
    private static InitExample example;

    @EventHandler
    public void preInit(FMLPreInitializationEvent event) {
        example = new InitExample();
        example.preInit(event);
    }
```