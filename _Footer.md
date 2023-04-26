# 📂 Todas as exports do inventário

```lua
exports['[HS]Concessionaria']:getVehiclesPlayer(player) -- elemento player.
exports['[HS]Concessionaria']:getPlateVehicle(plate, account) -- Placa Veículo, conta do player.
exports['[HS]Concessionaria']:GetVeiculoPrice(nome) -- Nome Veículo.
exports['[HS]Concessionaria']:getVehiclePlayer(account) -- conta do player.
exports['[HS]Concessionaria']:setPlateVehicle(player, account, nome, model) -- elemento player, conta do player, Nome Veículo, ID do veículo.
exports['[HS]Concessionaria']:setStatusVehicle(player, account, nome, model, status, tipo, seguro) -- elemento player, conta do player, Nome Veículo, ID do veículo, status do veículo, Tipo("Seguro", "Recuperar"), Seguro("Sim", "Não", "Perca Total").
exports['[HS]Concessionaria']:getVehicleName(nome, account) -- conta do player, Nome Veículo.
exports['[HS]Concessionaria']:setVehicleID(player, id, search) -- elemento player, ID do player, Nome do Veículo.
exports['[HS]Concessionaria']:setVehicleAcc(player, account, search) -- elemento player, conta do player, Nome do Veículo.
exports['[HS]Concessionaria']:resetVehicleID(player, alvo) -- elemento player, elemento do alvo.
exports['[HS]Concessionaria']:resetVehicleAcc(player, account) -- elemento player, conta do player.
exports['[HS]Concessionaria']:takeVehicleID(player, alvo, nome) -- elemento player, elemento do alvo, Nome do veículo.
exports['[HS]Concessionaria']:takeVehicleAcc(player, account, nome) -- elemento player, conta do player, Nome do veículo.
exports['[HS]Concessionaria']:use_lockpick(player, segundos, numero) -- elemento player, segundos da lockpick(padrão:1.7), numero random.
exports['[HS]Concessionaria']:HSTrancarVeiculos(player) -- elemento player.
exports['[HS]Concessionaria']:verifyDocument(player, alvo) -- elemento player, elemento do alvo.
exports['[HS]Concessionaria']:isConceOnScreen() -- Verífica se a garagem está aberta.
```