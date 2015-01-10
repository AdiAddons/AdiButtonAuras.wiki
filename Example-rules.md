

### Trinket flash: Pol's Blinded Eye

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

### Show flash on "Charge" when Rage is above 5

This rule works. It's useless but it works.

```lua
return ShowPower {
    100, -- Charge
    "RAGE",
    5,
    "flash",
}
```

### Show flash on "Templar's Verdict" at 3 more holy powers

```lua
return ShowPower {
    85256, -- Templar's Verdict
    "HOLY_POWER",
    3,
    "flash",
}
```
