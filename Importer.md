Welcome to the IFRS17CalculationEnginePython wiki!
```mermaid
flowchart LR
    _DefineFormatAocConfiguration
    _DefineFormatDataNode --> UploadDataNodesToWorkspaceAsync --> GetArgsFromMainAsync
    _DefineFormatDataNodeState --> UploadDataNodeStateToWorkspaceAsync --> GetArgsFromMainAsync
    _DefineFormatDataNodeParameter --> UploadDataNodeParameterToWorkspaceAsync --> GetArgsFromMainAsync
    _DefineFormatOpening --> GetArgsFromMainAsync
    _DefineFormatOpening --> ParseSimpleValueToWorkspaceAsync
    _DefineFormatOpening --> ImportStorage
    _DefineFormatOpening --> DataNodeFactoryAsync
    _DefineFormatCashflow --> GetArgsFromMainAsync
    _DefineFormatCashflow --> DataNodeFactoryAsync
    _DefineFormatCashflow --> ParseCashflowsToWorkspaceAsync
    _DefineFormatCashflow --> ImportStorage
    _DefineFormatActual --> GetArgsFromMainAsync
    _DefineFormatActual --> DataNodeFactoryAsync
    _DefineFormatActual --> ImportStorage
    _DefineFormatSimpleValue --> GetArgsFromMainAsync
    _DefineFormatSimpleValue --> DataNodeFactoryAsync
    _DefineFormatSimpleValue --> ParseSimpleValueToWorkspaceAsync

```