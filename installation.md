# EN
## Add to project
To use the MJUtils library in your project, you must do the following:
1. Open your `build.gradle` file.
2. Find or create a body `repositories`.
3. Add the following repository:
```groovy
maven {
    name "jitpack"
    url "https://jitpack.io"
}
```
4. Find or create a body `dependencies`.
5. Add the following dependency: `compile 'com.github.MJaroslav:MJUtils:VERSION'`. Do not forget to specify the version, for example `1.5.0`.
6. Refresh project.
7. Add `required-after:mjutils` to `dependencies` field of `@Mod`.
# RU
## Добавление в проект
Чтобы использовать библиотеку MJUtils в своём проекте, выполните следующее:
1. Откройте ваш `build.gradle` файл.
2. Найдите или создайте тело `repositories`.
3. Добавьте следующий репозиторий:
```groovy
maven {
    name "jitpack"
    url "https://jitpack.io"
}
```
4. Найдите или создайте тело `dependencies`.
5. Добавьте следующую зависимость: `compile 'com.github.MJaroslav:MJUtils:VERSION'`. Не забудьте указать версию, например `1.5.0`.
6. Обновите проект.
7. Добавьте `required-after:mjutils` в поле `dependencies` вашей `@Mod` аннотации.