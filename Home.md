Welcome to the Plumber wiki!

Plumber is a framework for the Spigot API to reduce the amount of boilerplate it takes to create high qualtity Minecraft plugins. With all frameworks, it has a learning curve, but the simple DSL and Spring Boot-style annotatation based system makes it easy to pick up. It also encourages best practices - as long as you use what's provided, you'll find yourself writing cleaner, more organised code that does away with static abuse, string concatenation for config files, and messy, buggy event handlers.

At the moment, it's in its infancy, but the potential that comes with Plumber is limitless.

### Benefits of Plumber
* Lack of Boilerplate - No more `CommandExecutor`, `public static MyPlugin getPlugin()`, and messy Inventory slot checking. Plumber includes Aikar's powerful [ACF](https://github.com/aikar/commands) for annotation based command handling, and will soon hook in with [Fluency](https://github.com/knightzmc/spigotmenus/tree/dev), a beautifully simple Inventory API. If that's not enough, [Guice](https://github.com/google/guice/) brings powerful dependency injection, and Plumber's Configuration library makes working with YAML files effortless.
* Spigot Compatibility - The Spigot API still exists, don't worry. Any libraries for Spigot will work with Plumber, and if you need that hidden away API component that isn't Plumberified yet, nothing's stopping you from using it.
* Kotlin Support - Kotlin is a JVM-based language that does away with the long winded syntax of Java, and brings hundreds of useful features with it. Much of Plumber is written in Kotlin, and we highly recommend giving it a try!
* The Plumber DSL - Inspired by Guice's simple English-based Module configuration DSL, Plumber uses a functional, method chaining approach that results in incredibly readable code that looks something like this
```java
for (PPlayer player : server.players()) {
    if (player.lastMoved().moreThan(30).seconds().ago()) {
        player.kick("Kicked for AFK.");
    }
}
```
It's a thing of beauty.


### Get Started
We welcome and encourage Pull Requests and issues to be made. Even just using the framework at this stage would infinitely help Plumber's development. To get it, simply follow the dependency on [JitPack](https://jitpack.io/#knightzmc/plumber)

From here, it's a simple change from extending `JavaPlugin` to `PlumberPlugin` in your main class. Then just call `loadPlumber()` in your `onEnable()` method and you're good to go!

As the wiki is limited at the moment, we recommend looking at the [Demo Plumber Plugin](https://github.com/knightzmc/plumber/tree/master/src/main/java/me/bristermitten/demoplumberapp) and the [JavaDocs](https://knightzmc.github.io/plumber)