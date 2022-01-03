# Define the delegate

Delegate is a method with an annotaion `@DelegateExecute` in class marked with an annotation `@CamundaDelegate`.

Example:
```kotlin
@CamundaDelegate
class SimpleDelegate {

    @DelegateExecute
    fun doNothing() {}
}
```

This delegate can be accessed by name `simpleDelegate_doNothing`. 

By delault the name consists of 2 parts: the name of the class and the name of the method separated by `_`. Each part can be overrideв via a parameter in the annotation.

Example:
```kotlin
@CamundaDelegate("nonSimpleDelegate")
class SimpleDelegate {

    @DelegateExecute
    fun doNothing() {}
}
```
Delegate name is `nonSimpleDelegate_doNothing`.

If necessary, you can add aliases for the delegate using the annotation `DelegateAliases`.

> **Each delegate name must be unique**

# Delegate inputs
Each required method parameter must be resolved by [DelegateArgumentResolver](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/1fa4e631053905d3d4b9a3443e5c78c7b541c02c/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/resolvers/DelegateArgumentResolver.kt).

Common resolvers:
* [ContextVariableResolver](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/main/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/resolvers/ContextVariableResolver.kt) - resolvers for context variable. Add annotation `@Variable` to parameter to use it
* [DelegateExecutionResolver](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/main/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/resolvers/DelegateExecutionResolver.kt) - resolvers for delegate context. Add annotation `@DelegateExecutionAnn` to parameter to use it

Example:
```kotlin
@CamundaDelegate
class SimpleDelegate {

    @DelegateExecute
    fun doNothing(
      @Variable("local") localVariable: String,
      @Variable("optional") optionalVariable: String?,
      @Variable("global", isLocal = false) globalVariable: String,
      @DelegateExecutionAnn execution: DelegateExecution
    ) {}
}
```

> In Kotlin method argumets with `?` is optional. In Java optional parameter should be marked with any `@Nullable` annotation

You can write custom [resolvers](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/wiki/Extending-camunda-delegator#custom-arguments-resolvers)

# Delegate outputs
Return value from delegate method can be processed by `DelegateInterceptor`(by default return value is ignored).

Common interceptors:
* [SingleResultExecutionWriter](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/1fa4e631053905d3d4b9a3443e5c78c7b541c02c/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/executors/interceptors/output/single/SingleResultExecutionWriter.kt) - this interceptor write single variable to delegate execustion. To use it mark method an annotaion `@SingleResultVariable` and set variable name
* [MultipleResultExecutionWriter](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/1fa4e631053905d3d4b9a3443e5c78c7b541c02c/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/executors/interceptors/output/multiple/MultipleResultExecutionWriter.kt) - this interceptor write multiple variables to delegate execustion. To use it mark method an annotaion `@MultipleResults` and all field from return class marked an annotation `@ResultVariable` will be recorded into delegate execution

Example:
```kotlin
@CamundaDelegate
class SimpleDelegate {

    @DelegateExecute
    @SingleResultVariable("result")
    fun doNothing(
    ): String {
      return "string";
    }
}
```


You can [write](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/wiki/Extending-camunda-delegator#custom-delegate-interceptor)
custom delegate interceptors with your logic.