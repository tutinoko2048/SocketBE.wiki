# ServerEvents Interface

## Properties
### [Events.PlayerJoin]
`[Events.PlayerJoin]: { players: string[], world: World }`  
Fires when player(s) has joined the world
- [World](./World)

### [Events.PlayerLeave]
`[Events.PlayerLeave]: { players: string[], world: World }`  
Fires when player(s) has left the world
- [World](./World)

### [Events.ServerOpen]
`[Events.ServerOpen]: void;`  
Fires when the server is ready

### [Events.ServerClose]
`[Events.ServerClose]: void;`  
Fires when the server is closed

### [Events.WorldAdd]
`[Events.WorldAdd]: { world: World }`  
Fires when new world has connected
- [World](./World)

### [Events.WorldRemove]
`[Events.WorldRemove]: { world: World }`  
Fires when the world has disconnected
- [World](./World)

### [Events.PacketReceive]
`[Events.PacketReceive]: { packet: any, world: World }`  
Fires when every packet has received
- [World](./World)

### [Events.Error]
`[Events.Error]: Error;`  
Fires when something error has occured

### [Events.PlayerChat]
```
[Events.PlayerChat]: {
  type: 'chat' | 'say' | 'me' | 'tell',
  message: string,
  sender: string,
  receiver: string,
  world: World
}
```  
Fires when the player has sent/received? a chat message
- [World](./World)

### [Events.PlayerTitle]
```
[Events.PlayerTitle]: {
  type: 'title',
  message: string,
  sender: string,
  receiver: string,
  world: World
}
```  
Fires when the player has sent/received? a title
- [World](./World)

### [Events.Tick]
`[Events.Tick]: void;`  
Fires every 500ms (20 times per second)