# 📂![](https://cdn.discordapp.com/attachments/692851801233293442/1111052216946667550/HYPE_LOGO.gif) Todas as exports do inventário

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
```

#💫Alguns exemplos via comando de como utilizar:

### 🌴 Comando de exemplo para obter os veículos de quem está digitando o comando:

```lua
addCommandHandler('obterveiculos', function( player )
     local conce = exports['[HS]Dealership_System']
     local infos = conce:getVehiclesPlayer( player )
     if infos then
          for i = 1, #infos do
               local nome_veiculo = infos[ i ]['name']
               iprint( 'Estes são os seus veículos:' )
               iprint( nome_veiculo )
          end
     else
          iprint('Você não possui veículos.')
     end
end)
```


![BANNER DSICORD - HYPER - BY SANTZZ](https://github.com/HyperScripts/Concessionaria/assets/111307220/68dd4390-024a-423d-9c61-20bd0848dc1e)
