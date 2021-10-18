# Shield Middleware

Location: [server/components/Shield](../wiki/server.components.Shield)

## Blocked

`Middleware`<[[`Weapon`](../wiki/server.components.Weapon.Weapon), [`Shield`](../wiki/server.components.Shield.Shield)]\> 

- [`Weapon`](../wiki/server.components.Weapon.Weapon) - the weapon that is being blocked (currently in the "released" state)
- [`Shield`](../wiki/server.components.Shield.Shield) - the shield that is blocking the weapon

This Middleware is called before the shield blocks the weapon by ending it's Release action.