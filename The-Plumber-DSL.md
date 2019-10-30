# The Plumber DSL
_DSL, Domain Specific Language. A programming language specific to a domain (in this case Spigot). It may be an implementation of an existing language (Plumber's is), or a separate language in itself._

**Plumber uses a Java based DSL (domain specific language) that looks very similar to plain English**

This makes code more readable, easier to write, and lowers the learning curve for new developers. However, it comes with a few drawbacks:
1. Code is less flexible and depends more on how much of the DSL has been implemented
2. Implementing the DSL is a hefty task that requires a thorough understanding of the inner workings, making open source contributions harder

To try and combat this, we've put together a guide on the best practices for adding to the DSL, and detailed descriptions on each part.

## Basic Concepts
Firstly, let's specify what we mean by the DSL. This refers to the interfaces in Plumber that are intented to be chained to create simple, close to English code.  An example can be found in [TestCommand](https://github.com/knightzmc/plumber/blob/master/src/main/java/me/bristermitten/demoplumberapp/TestCommand.java#L28)
```java
target.blockEvent(PlayerMoveEvent.class)
	.until()
	.playerLogout()
	.keyChange(frozen).toValue(false)
	.or()
	.undoAfter(30).seconds()
	.withMessageOnComplete(RED + "You have been freed!")
	.setKeyOnComplete(frozen, false);
```
 
The DSL has what's known as an **Entry Point**. This is usually a method, and should be named the main action that is being ran.
For example `PPlayer#blockEvent` describes the main action - the blocking of an event for a player.

From here, you should return an interface for further configuration. These are known as the **primary configuration interface**, as it then branches off to more fine tuning. A primary configuration interface should define the most general piece of configuration that can be done. A common example is `TaskLengthConfiguration`, which defines how long as task should be executed for. This may then finish the expression in the case of `forever()`, or may lead into further configuration through `until()` or `undoAfter()`. A primary configuration interface often has type parameters to return different configuration interfaces. For example, in `PPlayer#blockEvent`, a `TaskLengthConfiguration<PlayerActionBuilder>` is returned. In this case, `PlayerActionBuilder` would be the **secondary configuration interface**, and so on, increasing in specificness each time. This could potentially go on forever, but it's advised to try and keep chaining below 6 levels, otherwise code will become messy and hard to maintain.

A **configuration interface** can also go back to its parent, although this is not required. This is achieved by implementing `ActionBuilder`, which provides the `or()` method used. Implementation wise, the easiest way is to extend `ActionBuilderImpl`, and then add the extra functionality you need. 
<!---
TODO
A clear definition of the usage and purpose of `ActionBuilder` needs writing
-->

## Useful existing interfaces
There are a few main interfaces for the DSL. Many can be found in `me.bristermitten.plumber.dsl`, but not all.
* `ActionBuilder`, usually a **secondary configuration interface** . Often used for defining conditions for a callback to an original action. However, it's very general and can't be given a proper definition other than that it defines `or()` and implements `Runnable`
* `KeyChangeChooser`, usually a **final configuration interface**. Simple interface that wraps the watching of a `DataKey` for changes and that will run a callback when the value changes to a specified value
* `PlayerActionBuilder`, usually a **secondary configuration interface**. Subclass of `ActionBuilder` that provides different actions that a Player could do. The default implementation provides a callback for the parent to run an action if any actions happen.
* `TaskLengthConfiguration`, usually a **primary configuration interface**. Provides different options for how long to perform a task for, with deeper configuration options available.
* `TimeUnitPicker`, usually a **final configuration interface**. Simple callback method to pick a time unit. The amount should be obtained in the previous method (eg `runTaskFor(30).seconds()`)
