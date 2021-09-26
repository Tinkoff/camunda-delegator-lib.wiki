The following page describes how to extend camunda-delegator.

# Custom arguments resolvers
Arguments resolvers are already created for all assessors from `DelegateExecution`.

If you need custom resolvers create a class that implements the interface
[DelegateArgumentResolver](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/1fa4e631053905d3d4b9a3443e5c78c7b541c02c/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/resolvers/DelegateArgumentResolver.kt)
```kotlin
@Component
class CustomResolver : DelegateArgumentResolver {
    override fun resolveArgument(
        delegateExecution: DelegateExecution, 
        methodParameter: MethodParameter
    ): Any? {
        return 100
    }

    override fun supportsParameter(methodParameter: MethodParameter): Boolean {
        return Int::class.java.isAssignableFrom(methodParameter.parameterType)
    }
}
```
_We recommend creating a marker annotation for each argument type_.


***


# Custom delegate interceptor

Create a class that implements the interface
[DelegateInterceptor](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/main/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/executors/interceptors/DelegateInterceptor.kt)

```kotlin
@Component
class CustomInterceptor : DelegateInterceptor() {

    companion object : KLogging()

    override fun execute(
        execution: DelegateExecution,
        delegateInfo: DelegateInformation,
        delegateArguments: Array<Any?>?
    ): Any? {
        try {
            return nextExecutor.execute(execution, delegateInfo, delegateArguments)
        } catch (ex: RuntimeException) {
            logger.error { "delegate failed" }
            throw ex
        }
    }
}
```

_The order of the interceptors is important_

***

# Custom delegate invocation

If you need modify delegate invoking, create a
[MethodHandlerDelegateFactory](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/1fa4e631053905d3d4b9a3443e5c78c7b541c02c/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/factory/MethodHandlerDelegateFactory.kt)
that provide your implementation of `MethodHandlerDelegate`.

Default implementation:
```kotlin
open class MethodHandlerDelegateImpl(
    override val delegateInformation: DelegateInformation,
    private val delegateExecutor: DelegateExecutor
) : MethodHandlerDelegate {

    companion object : KLogging()

    override fun execute(execution: DelegateExecution) {
        try {
            with(delegateInformation.metaInformation) {
                MDC.put(DELEGATE_NAME, delegateName)
                MDC.put(DELEGATE_VERSION, delegateVersion)
            }
            MDC.put(DELEGATE_ACTIVITY_ID, execution.currentActivityId)
            MDC.put(DELEGATE_ACTIVITY_NAME, execution.currentActivityName)

            delegateExecutor.execute(execution, delegateInformation, null)
        } catch (ex: Exception) {
            logger.error("Delegate execution is failed", ex)
            throw DelegateException(
                delegateName = delegateInformation.metaInformation.delegateFullName,
                delegateActivityId = execution.currentActivityId,
                delegateActivityName = execution.currentActivityName,
                cause = ex
            )
        } finally {
            MDC.remove(DELEGATE_NAME)
            MDC.remove(DELEGATE_VERSION)
            MDC.remove(DELEGATE_ACTIVITY_ID)
            MDC.remove(DELEGATE_ACTIVITY_NAME)
        }
    }
}
```
