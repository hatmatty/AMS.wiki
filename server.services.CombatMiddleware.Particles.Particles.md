# Class: Particles

[server/services/CombatMiddleware/Particles](../wiki/server.services.CombatMiddleware.Particles).Particles

Attaches to the Hit and Blocked middleware and emits sparks on the blocked middleware and gore on the hit middleware if a player has been hit.

## Implements

- `OnInit`

## Table of contents

### Constructors

- [constructor](../wiki/server.services.CombatMiddleware.Particles.Particles#constructor)

### Methods

- [EmitGore](../wiki/server.services.CombatMiddleware.Particles.Particles#emitgore)
- [EmitSparks](../wiki/server.services.CombatMiddleware.Particles.Particles#emitsparks)
- [onInit](../wiki/server.services.CombatMiddleware.Particles.Particles#oninit)

## Constructors

### constructor

• **new Particles**()

## Methods

### EmitGore

▸ **EmitGore**(`part`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `part` | `BasePart` |

#### Returns

`void`

#### Defined in

[src/server/services/CombatMiddleware/Particles.ts:27](https://github.com/hatmatty/AET/blob/5485073/src/server/services/CombatMiddleware/Particles.ts#L27)

___

### EmitSparks

▸ **EmitSparks**(`part`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `part` | `BasePart` |

#### Returns

`void`

#### Defined in

[src/server/services/CombatMiddleware/Particles.ts:51](https://github.com/hatmatty/AET/blob/5485073/src/server/services/CombatMiddleware/Particles.ts#L51)

___

### onInit

▸ **onInit**(): `void`

#### Returns

`void`

#### Implementation of

OnInit.onInit

#### Defined in

[src/server/services/CombatMiddleware/Particles.ts:12](https://github.com/hatmatty/AET/blob/5485073/src/server/services/CombatMiddleware/Particles.ts#L12)
