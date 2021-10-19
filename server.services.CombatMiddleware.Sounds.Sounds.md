# Class: Sounds

[server/services/CombatMiddleware/Sounds](../wiki/server.services.CombatMiddleware.Sounds).Sounds

Attaches to the hit, blocked, and swing middlewares and plays a sound on these events.

## Implements

- `OnInit`

## Table of contents

### Constructors

- [constructor](../wiki/server.services.CombatMiddleware.Sounds.Sounds#constructor)

### Methods

- [PlaySound](../wiki/server.services.CombatMiddleware.Sounds.Sounds#playsound)
- [onInit](../wiki/server.services.CombatMiddleware.Sounds.Sounds#oninit)

## Constructors

### constructor

• **new Sounds**()

## Methods

### PlaySound

▸ **PlaySound**(`part`, `soundType`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `part` | `BasePart` |
| `soundType` | ``"Hit"`` \| ``"Swing"`` \| ``"Blocked"`` |

#### Returns

`void`

#### Defined in

[src/server/services/CombatMiddleware/Sounds.ts:30](https://github.com/hatmatty/AET/blob/5485073/src/server/services/CombatMiddleware/Sounds.ts#L30)

___

### onInit

▸ **onInit**(): `void`

#### Returns

`void`

#### Implementation of

OnInit.onInit

#### Defined in

[src/server/services/CombatMiddleware/Sounds.ts:12](https://github.com/hatmatty/AET/blob/5485073/src/server/services/CombatMiddleware/Sounds.ts#L12)
