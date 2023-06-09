# 📂![](https://cdn.discordapp.com/attachments/692851801233293442/1111052216946667550/HYPE_LOGO.gif) Todas as exports do sistema de concessionária:

```lua
exports['[HS]Dealership_System']:getVehiclesPlayer( player )
exports['[HS]Dealership_System']:getVehicleConfig( vehicle, category )
exports['[HS]Dealership_System']:getInfosVehicle( player )
exports['[HS]Dealership_System']:getAllConce( )
exports['[HS]Dealership_System']:getVehicle( account, name )
exports['[HS]Dealership_System']:getPlateVehicle( plate )
exports['[HS]Dealership_System']:setStockVehicle( vehicle, stock )
exports['[HS]Dealership_System']:setVehicleVip( account, name, plate, category, model, day )
exports['[HS]Dealership_System']:setVehicleConce( player, infos, color, category )
exports['[HS]Dealership_System']:setSpawnStatus( player, vehicle, status, model )
exports['[HS]Dealership_System']:setAccountSpawnStatus( account, vehicle, status, model  )
exports['[HS]Dealership_System']:setVehicleInfos( player, name, vehicle )
exports['[HS]Dealership_System']:setUpdateVehicle( player, name, colum, info )
exports['[HS]Dealership_System']:takeStockVehicle( name, stock )
exports['[HS]Dealership_System']:takeVehicle( account, name )
exports['[HS]Dealership_System']:lock_vehicle( player )
exports['[HS]Dealership_System']:openDocument( player, vehicle )
getElementData(vehicle, 'HS:data') or false -- Elementdata do veículo da conce, neste data terá todas as informações do banco de dados referente ao veículo.
```

# 💫Alguns exemplos via comando de como utilizar:

### 🌴 Comando de exemplo para obter os veículos de quem está digitando o comando:

```lua
addCommandHandler('obterveiculos', function( player )
     local conce = exports['[HS]Dealership_System']
     local infos = conce:getVehiclesPlayer( player )
     if infos then
          iprint( 'Estes são os seus veículos:' )
          for i = 1, #infos do
               local nome_veiculo = infos[ i ]['name']
               iprint( nome_veiculo )
          end
     else
          iprint('Você não possui veículos.')
     end
end)
```

### 🌴 Comando de exemplo para obter as informações do veículo da config da concessionária:

```lua
addCommandHandler('veiculoconfig', function( player )
     local conce = exports['[HS]Dealership_System']
     local config = conce:getVehicleConfig( 'lancer', 'carros' )
     if config then
          iprint('Aqui algumas informações da config do veículo: ')
          iprint('Nome do veículo: ', config['name'])
          iprint('Descrição do veículo: ', config['desc'])
          iprint('Modelo do veículo: ', config['model'])
          iprint('Peso do porta malas do veículo: ', config['trunk'])
     else
          iprint('Este veículo não possui registro em nossa configuração do sistema.')
     end
end)
```

### 🌴 Comando de exemplo para alterar os valores de stock do veículo:

```lua
addCommandHandler('setarstock', function( player, _, name, stock )
     if tostring(name) and tonumber(stock) then
          local conce = exports['[HS]Dealership_System']
          conce:setStockVehicle( tostring(name), tonumber(stock) )
          iprint('Você setou o stock do veículo '..name..' para '..stock..' de stock.')
     end
end)
```

### 🌴 Comando de exemplo para setar veículo vip em quem digitou o comando:

```lua
addCommandHandler('setarveiculo', function( player, _, name, dias )
     if tostring( name ) and tonumber( dias ) then
          local conce = exports['[HS]Dealership_System']
          conce:setVehicleVip( getAccountName(getPlayerAccount( player )), tostring( name ), 'PLACA', 'carros', 490, tonumber( dias ))
          iprint('Você setou o veículo vip com sucesso e irá expirar em '..dias..' dias.')
     end
end)
```

### 🌴 Comando de exemplo para alterar o status do veículo pelo nome e modelo:

```lua
addCommandHandler('setstatusguardado', function( player )
     local conce = exports['[HS]Dealership_System']
     conce:setSpawnStatus( player, 'lancer', 'Guardado', 490 )
end)

addCommandHandler('setstatuspercatotal', function( player )
     local conce = exports['[HS]Dealership_System']
     conce:setSpawnStatus( player, 'lancer', 'Perca total', 490 )
end)

addCommandHandler('setstatusapreendida', function( player )
     local conce = exports['[HS]Dealership_System']
     conce:setSpawnStatus( player, 'lancer', 'Apreendida', 490 )
end)
```

### 🌴 Comando de exemplo para utilizar a lockpick:

```lua
addCommandHandler('lockpick', function( player )
     local lockpick = exports['[HS]System_lockpick']
     if not lockpick:getUsageLockpick( player ) then
          lockpick:uselockpick( player, 3, 5, 1000 )-- elemento, chances, timer, format.
          iprint('lockpick utilizada com sucesso.')
     else
          iprint('Aguarde um tempo para utilizar novamente.')
     end
end)
```
