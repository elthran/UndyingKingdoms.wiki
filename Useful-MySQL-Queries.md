Get all building purchases made per player

`select county_id, sum(house), sum(field), sum(pasture), sum(mill), sum(mine), sum(quarry), sum(bank), sum(lab), sum(fort), sum(stables), sum(tavern), sum(lair) from transaction group by county_id; `