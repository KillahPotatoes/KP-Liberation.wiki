## Civilian Reputation
**Server Exec**

The number can be positive or negative to add/substract the given value from the current value.
```sqf
[10] call F_cr_changeCR;
```

## Intel points
**Server Exec**

To set the intel points to a direct value (e.g. 100) use:
```sqf
resources_intel = 100;
```

To add or substract a given value (e.g. 10) use:
```sqf
resources_intel = resources_intel + 10;
// or for substraction
resources_intel = resources_intel - 10;
```

## Liberate a sector
**Server Exec**

Provided parameter has to be the marker name string and not the marker text.
```sqf
["military_12"] spawn sector_liberated_remote_call;
```

## Reset logistics
**Server Exec**

This will reset all logistic convois:
```sqf
KP_liberation_logistics = [];
```

## Resource spawning
**Local Exec**

### Supplies
```sqf
[] call KPLIB_fnc_createCrate;
```

### Ammo
```sqf
[KP_liberation_ammo_crate] call KPLIB_fnc_createCrate;
```

### Fuel
```sqf
[KP_liberation_fuel_crate] call KPLIB_fnc_createCrate;
```