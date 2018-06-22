# EN
## `IModule` — basic module.
### Location
[`mjaroslav.mcmods.mjutils.lib.module.IModule`](https://github.com/MJaroslav/MJUtils/blob/master/src/main/java/mjaroslav/mcmods/mjutils/lib/module/IModule.java)
### Contains
* `void preInit(FMLPreInitializationEvent);` from [[IInit|modules_iinit]]
* `void init(FMLInitializationEvent);` from [[IInit|modules_iinit]]
* `void postInit(FMLPostInitializationEvent);` from [[IInit|modules_iinit]]
* `String getModuleName();`
* `int getPriority();`
* `String[] modDependencies();`
* `boolean canLoad();`
### Using
Use this together with the [[ModModule|modules_modmodule]] annotation so that [[ModuleHandler|modules_modulehandler]] can find your module.

**Methods**

* `String getModuleName();` — module name, optional.
* `int getPriority();` — module priority in descending order.
* `String[] modDependencies();` — an array of modid that will be checked for load before the module is started. If it is not required, leave it blank or null.
* `boolean canLoad();` — place for additional conditions that are checked before starting the module. Set true if not required.

**Example**
```java
@ModModule(modid = "yourmodid")
public class ModuleThaum implements IModule {
    @Override
    public void preInit(FMLPreInitializationEvent event) {
       // Code
    }

    @Override
    public void init(FMLInitializationEvent event) {
       // Code
    }

    @Override
    public void postInit(FMLPostInitializationEvent event) {
        // Code
    }

    @Override
    public String getModuleName() {
        return "Thaumcraft integration";
    }

    @Override
    public int getPriority() {
        // This module will be loaded after all the modules that have a priority of up to 5.
        return 5;
    }

    @Override
    public String[] modDependencies() {
        // Do not forget to add "required-after:thaumcraft;" to your Mod annotation.
        return new String[]{"thaumcraft"};
    }

    @Override
    public boolean canLoad() {
        // Let this module can be turned off in the configuration.
        return YourConfig.THAUMCRAFT;
    }
}
```
Now proceed to [[ModuleHandler|modules_modulehandler]].
# RU
## `IModule` — базовый модуль.
### Место нахождения
[`mjaroslav.mcmods.mjutils.lib.module.IModule`](https://github.com/MJaroslav/MJUtils/blob/master/src/main/java/mjaroslav/mcmods/mjutils/lib/module/IModule.java)
### Содержит
* `void preInit(FMLPreInitializationEvent);` из [[IInit|modules_iinit#ru]]
* `void init(FMLInitializationEvent);` из [[IInit|modules_iinit#ru]]
* `void postInit(FMLPostInitializationEvent);` из [[IInit|modules_iinit#ru]]
* `String getModuleName();`
* `int getPriority();`
* `String[] modDependencies();`
* `boolean canLoad();`
### Использование
Используйте вместе с [[ModModule|modules_modmodule#ru]] чтобы [[ModuleHandler|modules_modulehandler#ru]] мог найти ваш модуль.

**Методы**

* `String getModuleName();` — название модуля, необязательно.
* `int getPriority();` — приоритет модуля в порядке убывания.
* `String[] modDependencies();` — массив modid, которые будут проверены на загруженность перед запуском модуля. Если не требуется, оставьте пустым или null.
* `boolean canLoad();` — место для дополнительных условий, что будут проверены перед запуском модуля. Если не трубуется, поставьте true.

**Пример**
```java
@ModModule(modid = "вашmodid")
public class ModuleThaum implements IModule {
    @Override
    public void preInit(FMLPreInitializationEvent event) {
       // Код
    }

    @Override
    public void init(FMLInitializationEvent event) {
       // Код
    }

    @Override
    public void postInit(FMLPostInitializationEvent event) {
        // Код
    }

    @Override
    public String getModuleName() {
        return "Thaumcraft интеграция";
    }

    @Override
    public int getPriority() {
        // Этот модуль будет загружен после всех модулей, чей приоритет до 5.
        return 5;
    }

    @Override
    public String[] modDependencies() {
        // Не забудьте добавить "required-after:thaumcraft;" в вашу Mod аннотацию.
        return new String[]{"thaumcraft"};
    }

    @Override
    public boolean canLoad() {
        // Пусть модуль будет загружатся, если он включен в конфигурации.
        return ВашаКонфигурация.THAUMCRAFT;
    }
}
```
Теперь переходите к [[ModuleHandler|modules_modulehandler#ru]].