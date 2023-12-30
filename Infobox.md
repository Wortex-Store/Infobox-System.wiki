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

### wortex_solicitation

```lua

-- Apenas server-side

exports['wortex_solicitation']:createSolicitation (player, mensagem, resource, infos, title) -- elemento player, mensagem, nome do resource que acionou, tabela de infomações que serao retornadas, titulo da solicitação.

-- Exemplo de uso:

addCommandHandler('comprar', function (player)
    exports['wortex_solicitation']:createSolicitation (player, 'Você deseja prosseguir com a compra?', getResourceName(getThisResource()), {2000}, 'Deseja comprar?') 
end)

-- Recebimento:

addEvent('WS>Solicitation>'..getResourceName(getThisResource()), true)
addEventHandler('WS>Solicitation>'..getResourceName(getThisResource()), root, function (type, info)
    -- info ira retornar a tabela de argumentos enviado
    local valor = info[1]
    if type == 'accept' then -- executar ação caso o player tenha aceito

    elseif type == 'recuse' then -- executar ação caso o player tenha recusado

    elseif type == 'timer' then -- executar ação caso o tempo tenha se encerrado

    end
   -- o player que executou a ação, nesse evento é denominado por source.
end)

triggerEvent('WS>Solicitation>'..res, client, type, inf)

```
