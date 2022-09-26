# 📂 Todas as exports do sistema de música

```lua
exports['[HS]System_music']:givePlayerPremium( elemento ) -- elemento player
exports['[HS]System_music']:giveAccountPremium( account ) -- account do player
exports['[HS]System_music']:getPlayerPremium( elemento ) -- elemento do player
exports['[HS]System_music']:getAccPremium( elemento ) -- account do player
exports['[HS]System_music']:takePlayerPremium( elemento ) -- elemento player
exports['[HS]System_music']:takeAccountPremium( elemento ) -- account do player
exports['[HS]System_music']:create_jbl( elemento ) -- elemento player
exports['[HS]System_music']:destroy_jbl( elemento ) -- elemento player
```

# ❓Exemplos via comando de como utilizar:

### ⚒ Comando de setar premium no player

```lua
addCommandHandler('givepremium', function( player )
    if not exports['[HS]System_music']:getPlayerPremium( player ) then
        exports['[HS]System_music']:givePlayerPremium( player )
        iprint('premium setado com sucesso.')
    else
        iprint('Você já possui premium.')
    end
end)
```

### ⚒ Comando de setar vip no account do player

```lua
addCommandHandler('giveaccpremium', function( player )
    if not getAccPremium( getAccounName(getPlayerAccount(player)) ) then
        giveAccountPremium( getAccounName(getPlayerAccount(player)) )
        iprint('premium setado com sucesso.')
    else
        iprint('Você já possui premium.')
    end
end)
```

### ⚒ Comando de remover premium do player

```lua
addCommandHandler('takepremium', function( player )
    if getPlayerPremium( player ) then
        takePlayerPremium( player )
        iprint('premium removido com sucesso.')
    else
        iprint('Você não possui premium.')
    end
end)
```

### ⚒ Comando de remover premium do account do player

```lua
addCommandHandler('takeaccpremium', function( player )
    if getAccPremium( getAccounName(getPlayerAccount(player)) ) then
        takeAccountPremium( getAccounName(getPlayerAccount(player)) )
        iprint('premium removido com sucesso.')
    else
        iprint('Você não possui premium.')
    end
end)
```

### ⚒ Comando para criar a jbl no player

```lua
addCommandHandler('createjbl', function( player )
    exports['[HS]System_music']:create_jbl( player )
    iprint('jbl criada com sucesso')
end)
```

### ⚒ Comando para destruir a jbl do player

```lua
addCommandHandler('destroyjbl', function( player )
    exports['[HS]System_music']:destroy_jbl( player )
    iprint('jbl destruida com sucesso')
end)
```
