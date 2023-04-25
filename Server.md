# Server Class

## Properties

## Methods
### constructor()
`new Server(option: ServerOption): Server`
- [ServerOption](./ServerOption)

### getWorlds()
`getWorlds(id: string) : World[]`
- [World](./World)

### runCommand()
`runCommand(commandString: string): Promise<any[]>`

### sendMessage()
`sendMessage(message: string, target: string): Promise<void[]>`