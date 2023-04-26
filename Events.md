### Events Class

## Methods
### on()
`on<K extends keyof ServerEvents>(eventName: K, fn: (arg: ServerEvents[K]) => void): (arg: ServerEvents[K]) => void;`
- [ServerEvents](./ServerEvents)

### off()
`off<K extends keyof ServerEvents>(eventName: K, fn: (arg: ServerEvents[K]) => void): void;`
- [ServerEvents](./ServerEvents)

### emit()
`emit(eventName: string, ...args: any[]): any;`