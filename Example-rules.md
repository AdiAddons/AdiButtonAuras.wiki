## Trinket flash: Pol's Blinded Eye

```lua
return Configure {
            "Pol's Blinded Eye",
            L["Flashes when Pol's Blinded Eye is off cooldown."],
            "item:113834",
            "player",
            "UNIT_AURA",
            function(_, model)
                if not GetPlayerBuff("player", 176876) then
                    model.highlight = "flash"
                end
            end,
        }
```