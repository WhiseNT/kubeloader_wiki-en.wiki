# Event Integration

KubeLoader provides several new event integrations to enhance the KubeJS development experience.

## BlockEntityEvents

Neither KubeJS itself nor Forge provides BlockEntity events. While you could manually write LevelEvent handlers to achieve this, it's not convenient or straightforward.

KubeLoader adds five sub-events for block entities: `added`, `removed`, `tick`, `unloaded`, and `loaded`.

### Added Event

The `BlockEntityEvents.added` event triggers when a block entity is added to the world, typically when a block with a block entity is placed.

**Event cannot be cancelled.**

```javascript
BlockEntityEvents.added('chest', event => {
    const pos = event.pos
    const level = event.level
    const block = event.block
    const blockEntity = event.blockEntity
})
```
### Remove Event
The `BlockEntityEvents.removed` event is triggered when a block entity is removed from the world. Typically, this occurs when a block containing a block entity is broken.

- **Only effective in `server_scripts`**
- **Event cannot be canceled**

```javascript
BlockEntityEvents.removed('chest', event => {
    const pos = event.pos
    const level = event.level
    const block = event.block
    const blockEntity = event.blockEntity
})
```
### Tick Event
The `BlockEntityEvents.tick` event triggers every tick after a block entity has been added to the world.

- **Only effective in `server_scripts`**
- **Event cannot be canceled**

```javascript
BlockEntityEvents.tick('chest', event => {
    const pos = event.pos
    const level = event.level
    const block = event.block
    const blockEntity = event.blockEntity
})
```
### Load Event
The `BlockEntityEvents.loaded` event is triggered when a block entity is loaded with a chunk.

- **Only effective in `server_scripts`**
- **Event cannot be canceled**

```javascript
BlockEntityEvents.loaded('chest', event => {
    const pos = event.pos
    const level = event.level
    const block = event.block
    const blockEntity = event.blockEntity
})
```

### Unload Event
The `BlockEntityEvents.unloaded` event is triggered when a block entity is unloaded with a chunk.

- **Only effective in `server_scripts`**
- **Event cannot be canceled**

```javascript
BlockEntityEvents.unloaded('chest', event => {
    const pos = event.pos
    const level = event.level
    const block = event.block
    const blockEntity = event.blockEntity
})
```
## Item Entity Events (ItemEntityEvents)

Most entity-related events in KubeJS and Forge are targeted at LivingEntity, while ItemEntity, a special type of entity, lacks specific event support.

KubeLoader adds four sub-events—`hurt`, `removed`, `spawned`, and `tick`—to enable scripting for item entities.

### Item Entity Hurt Event

The `ItemEntityEvents.hurt` event is triggered when an item entity takes damage (e.g., when thrown into lava or fire).

- Only effective in `server_scripts`
- Event can be canceled
- Damage amount can be set

```javascript
ItemEntityEvents.hurt('chest', event => {
    const itemEntity = event.itemEntity
    const level = event.level
    const source = event.damageSource
    const pos = event.pos
    event.amount = 0
    event.cancel()
})
```

### Item Entity Spawn Event

The `ItemEntityEvents.spawned` event is triggered when an item entity is spawned.

- Only effective in `server_scripts`
- Event can be canceled

```javascript
ItemEntityEvents.spawned('chest', event => {
    const itemEntity = event.itemEntity
    const level = event.level
    const pos = event.pos
    event.cancel()
})
```

### Item Entity Remove Event

The `ItemEntityEvents.removed` event is triggered when an item entity is removed.

- Only effective in `server_scripts`
- Event cannot be canceled

```javascript
ItemEntityEvents.removed('chest', event => {
    const itemEntity = event.itemEntity
    const level = event.level
    const pos = event.pos
})
```

### Item Entity Tick Event

The `ItemEntityEvents.tick` event triggers every tick while the item entity exists.

- Effective in both `client_scripts` and `server_scripts`
- Event cannot be canceled

```javascript
ItemEntityEvents.tick('chest', event => {
    const itemEntity = event.itemEntity
    const level = event.level
    const pos = event.pos
})
```

## Other Utility Events (KubeLoaderEvents)

In addition to the two event groups above, `KubeLoaderEvents` includes several practical utility events.

### Item Durability Damage Event

- Only effective in `server_scripts`
- Event can be canceled

```javascript
KubeLoaderEvents.itemHurt("diamond_sword", event => {
    const item = event.item
    const entity = event.entity
    const damage = event.damage
    event.cancel()
})
```

### Trident Use Event

- Only effective in `server_scripts`
- Event can be canceled

```javascript
KubeLoaderEvents.tridentReleased(event => {
    let item = event.item
    let entity = event.entity
    let level = event.level
    let duration = event.duration
    let riptideLevel = event.riptideLevel
    event.cancel()
})
```