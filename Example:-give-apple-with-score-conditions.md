"apple"とチャットしたプレイヤーが10以上のスコアを持っていたらりんごを与える例  
```js
server.events.on('playerChat', async (event) => {
  const { sender, message, world } = event;
  if (sender === '外部') return;
  
  if (message === 'apple') {
    const score = await world.scoreboards.getScore(sender, 'objective');
    if (score >= 10) await world.runCommand(`give "${sender}" apple`);
  }
});
```