## Events
Events used in `<Server>.events`

### ServerOpen  
`void`

### ServerClose  
`void`

### WorldAdd  
```ts
{ world: World }
```  

### WorldRemove  
```ts
{ world: World }
```  

### PacketReceive  
```ts
{ packet: any, world: World }
```  

### PlayerJoin  
```ts
{ players: string[], world: World }
```  

### PlayerLeave  
```ts
{ players: string[], world: World }
```  

### PlayerChat  
```ts
{
  type: 'chat' | 'say' | 'me' | 'tell',
  message: string,
  sender: string,
  receiver: string,
  world: World
}
```

### PlayerTitle  
```ts
{
  type: 'title',
  message: string,
  sender: string,
  receiver: string,
  world: World
}
```
### Tick  
`void`  

### Error  
`Error`  
