## 5.\*.\* to 6.0.0
If your camunda version is >= 7.14.0:
1. Replace custom delegator camunda configuration `SpringProcessEngineBpmnParseConfiguration` to default `SpringProcessEngineConfiguration` or any else
2. Replace `BpmnParserCamundaPlugin` to `DelegatorBpmnParserCamundaPlugin`

`SpringProcessEngineBpmnParseConfiguration` and `BpmnParserCamundaPlugin` is deprecated.

If your camunda version is < 7.14.0:
1. Manually disable new plugin `DelegatorBpmnParserCamundaPlugin` using property `delegator.plugins.bpmn-parser.enabled=false`
2. Manyally create old plugin `BpmnParserCamundaPlugin` with old configuration `SpringProcessEngineBpmnParseConfiguration`

**Support for older camunda versions is in maintenance mode. It will be removed in future versions.**