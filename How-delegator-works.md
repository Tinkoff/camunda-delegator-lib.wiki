# Setup

Before creating the engine, the `BpmnParseFactory` and `ExpressionManager` are configured in the [plugin](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/main/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/config/BpmnParserCamundaPlugin.kt).

Аfter the application is fully launched, all delegates are registered in the [registry](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/main/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/register/DelegateMethodHandlerRegister.kt).

# Execution

Delegate executing based on chain of interceptors. Interceptors used for resolving delegate arguments, process return value and exception processing.

Default interceptors:
1. [ResolveArgumentsInterceptor](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/1fa4e631053905d3d4b9a3443e5c78c7b541c02c/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/executors/interceptors/ResolveArgumentsInterceptor.kt) - this interceptor builds the delegate arguments.
2. [SingleResultExecutionWriter](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/1fa4e631053905d3d4b9a3443e5c78c7b541c02c/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/executors/interceptors/output/single/SingleResultExecutionWriter.kt) and [MultipleResultExecutionWriter](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/blob/1fa4e631053905d3d4b9a3443e5c78c7b541c02c/camunda-delegator/src/main/kotlin/ru/tinkoff/top/camunda/delegator/delegates/executors/interceptors/output/multiple/MultipleResultExecutionWriter.kt) this interceptor write result to delegate execution.

You can [write](https://github.com/TinkoffCreditSystems/camunda-delegator-lib/wiki/Extending-camunda-delegator#custom-delegate-interceptor)
custom delegate interceptors with your logic.
