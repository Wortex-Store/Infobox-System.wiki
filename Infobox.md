# Sistema de infobox

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de infobox!**

### wortex_infobox

```lua
exports['wortex_infobox']:addNotification(player, 'Wortex Store!', 'success') -- player, mensagem, tipo (Server-Side)
exports['wortex_infobox']:addNotification('Wortex Store!', 'success') -- mensagem, tipo (Client-Side)
```

### wortex_progressbar

```lua
exports['wortex_progressbar']:createProgress(player, 'Bebendo comida', 10) -- player, tipo de interação, tempo em segundos (Server-Side)
exports['wortex_progressbar']:createProgress('Bebendo comida', 10) -- tipo de interação, tempo em segundos (Client-Side)
```