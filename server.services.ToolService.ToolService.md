# Class: ToolService

[server/services/ToolService](../wiki/server.services.ToolService).ToolService

Manages the state of a player's tools and contains utility functions for interfacing with tools.

## Implements

- `OnInit`

## Table of contents

### Constructors

- [constructor](../wiki/server.services.ToolService.ToolService#constructor)

### Properties

- [store](../wiki/server.services.ToolService.ToolService#store)

### Methods

- [InitModelInterface](../wiki/server.services.ToolService.ToolService#initmodelinterface)
- [InitStore](../wiki/server.services.ToolService.ToolService#initstore)
- [InitTool](../wiki/server.services.ToolService.ToolService#inittool)
- [TryAddModelToTool](../wiki/server.services.ToolService.ToolService#tryaddmodeltotool)
- [addTool](../wiki/server.services.ToolService.ToolService#addtool)
- [onInit](../wiki/server.services.ToolService.ToolService#oninit)

## Constructors

### constructor

• **new ToolService**()

## Properties

### store

• **store**: `Store`<[`State`](../wiki/server.services.ToolService.State), `Actions`\>

#### Defined in

[src/server/services/ToolService.ts:118](https://github.com/hatmatty/AET/blob/5485073/src/server/services/ToolService.ts#L118)

## Methods

### InitModelInterface

▸ `Private` **InitModelInterface**(): `void`

Begins the tool-model interface to allow empty models to create AET tools.

#### Returns

`void`

#### Defined in

[src/server/services/ToolService.ts:128](https://github.com/hatmatty/AET/blob/5485073/src/server/services/ToolService.ts#L128)

___

### InitStore

▸ `Private` **InitStore**(): `void`

Initalizes the tool store by connecting to various events to ensure the tool store is always up to date.

#### Returns

`void`

#### Defined in

[src/server/services/ToolService.ts:163](https://github.com/hatmatty/AET/blob/5485073/src/server/services/ToolService.ts#L163)

___

### InitTool

▸ **InitTool**(`tool`): `void`

Tracks a tool so that it's information if properly displayed in the tool store.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tool` | [`ITool`](../wiki/server.components.Tool#itool) | The tool to be tracked in the tool store |

#### Returns

`void`

#### Defined in

[src/server/services/ToolService.ts:187](https://github.com/hatmatty/AET/blob/5485073/src/server/services/ToolService.ts#L187)

___

### TryAddModelToTool

▸ `Private` **TryAddModelToTool**(`instance`, `parent`): `void`

Makes an empty model with a tool's name into a tool if compatible and then tracks when the model is destroyed which destroys the tool.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `instance` | `Instance` | an instance which if a model will be made into a tool |
| `parent` | `Player` | - |

#### Returns

`void`

#### Defined in

[src/server/services/ToolService.ts:149](https://github.com/hatmatty/AET/blob/5485073/src/server/services/ToolService.ts#L149)

___

### addTool

▸ **addTool**(`toolName`, `parent`): `Model`

Creates a new tool which has the model of the toolName provided and parents the tool to the parent provided.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `toolName` | ``"Shield"`` \| ``"Kopis"`` \| ``"Sparta"`` \| ``"Athens"`` | name of a tool model |
| `parent` | `Instance` \| `Player` | a player or part to parent the tool to |

#### Returns

`Model`

#### Defined in

[src/server/services/ToolService.ts:219](https://github.com/hatmatty/AET/blob/5485073/src/server/services/ToolService.ts#L219)

___

### onInit

▸ **onInit**(): `void`

#### Returns

`void`

#### Implementation of

OnInit.onInit

#### Defined in

[src/server/services/ToolService.ts:120](https://github.com/hatmatty/AET/blob/5485073/src/server/services/ToolService.ts#L120)
