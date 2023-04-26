# World Class

## Properties
### name
`name: string;`  

### logger
`logger: Logger;`  
- [Logger](./Logger)

### lastPlayers
`lastPlayers: string[];`  

### maxPlayers
`maxPlayers: number;`  

### scoreboards
`scoreboards: ScoreboardManager;`  
- [ScoreboardManager](./ScoreboardManager)

### connectedAt
`connectedAt: number;`  

### id
`id: string;`  

### localPlayer
`localPlayer: string | null;`  

### ping
`ping: number;`  

### ws
`ws: WebSocket.WebSocket;`  


## Methods
### runCommand()
`runCommand(command: string): Promise<any>`  

### sendMessage()
`sendMessage(message: string | any, target?: string): Promise<void>`  

### getPlayerList()
`getPlayerList(): Promise<PlayerList>`  
- [PlayerList](./PlayerList)

### getPlayers()
`getPlayers(): Promise<string[]>`  

### getLocalPlayer()
`getLocalPlayer(): Promise<string>`  

### getTags()
`getTags(player: string): Promise<string[]>`  

### hasTag()
`hasTag(player: string, tag: string): Promise<boolean>`  

### getPlayerDetail()
`getPlayerDetail(): Promise<PlayerDetail>`  
- [PlayerDetail](./PlayerDetail)

### sendPacket()
`sendPacket(packet: ServerPacket): void`  
- [ServerPacket](./ServerPacket)

### subscribeEvent()
`subscribeEvent(eventName: string): void`  

### unsubscribeEvent()
`unsubscribeEvent(eventName: string): void`  

### close()
`close(): void;`  
