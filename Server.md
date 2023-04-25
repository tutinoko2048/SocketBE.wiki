# Server Class

## Properties
### events
`events: Events;`
- [Events](./Events)

### startTime
`startTime: number;`

### logger
`logger: Logger;`
- [Logger](./Logger)

### ip
`ip: string;`

## Methods
### constructor()
`new Server(option: ServerOption): Server`
- [ServerOption](./ServerOption)

### getWorlds()
`getWorld() : World[]`
- [World](./World)

### getWorld()
`getWorld(worldId: string): World | undefined`
- [World](./World)

### runCommand()
`runCommand(command: string): Promise<any[]>`

### sendMessage()
`sendMessage(message: string, target: string): Promise<void[]>`