# Weapon Middleware
Location: [server/components/Weapon](../wiki/server.components.Weapon)

## Hit Middleware

`Middleware`<[[`Weapon`](../wiki/server.components.Weapon.Weapon), `Instance`, `Map`<`Instance`, `boolean`\>]\> 

- [`Weapon`](../wiki/server.components.Weapon.Weapon) - the weapon that did the hit
- `Instance` - the part that was hit
- `Map`<`Instance`, `boolean`\> - 


## Swing Middleware

`Middleware`<[[`Weapon`](../wiki/server.components.Weapon.Weapon)]\>

- [`Weapon`](../wiki/server.components.Weapon.Weapon) - the weapon that was swung


## Draw Middleware

`Middleware`<[[`Weapon`](../wiki/server.components.Weapon.Weapon)]\>

- [`Weapon`](../wiki/server.components.Weapon.Weapon) - the weapon is being drawn


## Damage Middleware

`Middleware`<[[`Weapon`](../wiki/server.components.Weapon.Weapon), `Player`]\>

- [`Weapon`](../wiki/server.components.Weapon.Weapon) - the weapon that will damage the player
- `Player` - the Player that will be damaged