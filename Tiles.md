# Tiles

# What tiles can merge in each other

X         |arctic|beach|desert  |dunes|grassland|hills    |mangrove|mountains|rainforest|savannah|swamp |water   |woods
----------|------|-----|--------|-----|---------|---------|--------|---------|----------|--------|------|--------|-----
arctic    |  X   |  x  |   x    |  x  |tundra   |    x    |    x   |tundra   |     x    |tundra  |tundra|    x   |tundra
beach     |  x   |  x  |   x    |  x  |    x    |Dunes    |    x   |    x    |     x    |    x   |   x  |    x   |x
desert    |  x   |  x  |   x    |  x  |    x    |    x    |    x   |    x    |     x    |    x   |   x  |beach   |x
dunes     |  x   |  x  |   x    |  x  |    x    |    x    |    X   |    x    |     x    |    x   |   x  |beach   |x
grassland |tundra|  x  |savannah|  x  |hills    |    x    |swamp   |    x    |     x    |    x   |   x  |swamp   |x
hills     |  x   |dunes|   x    |  x  |    x    |mountains|    x   |    x    |     x    |    x   |   x  |    x   |x
mangrove  |  x   |  x  |   x    |  x  |swamp    |    x    |    x   |    x    |     x    |    x   |   x  |    x   |  x
mountains |tundra|  x  |   x    |  x  |    x    |    x    |    x   |    x    |     x    |    x   |   x  |arctic  |x
rainforest|  x   |  x  |   x    |  x  |    x    |    x    |    x   |    x    |     x    |    x   |   x  |mangrove|x
savannah  |tundra|  x  |   x    |  x  |savannah |    x    |    x   |    x    |     x    |    x   |   x  |    x   |x
swamp     |tundra|  x  |   x    |  x  |    x    |    x    |    x   |    x    |     x    |    x   |   x  |    x   |x
water     |  x   |  x  |beach   |  x  |swamp    |    x    |    x   |arctic   |mangrove  |    x   |   x  |    x   |mangrove
woods     |tundra|  x  |   x    |beach|    x    |    x    |    x   |    x    |     x    |    x   |   x  |mangrove|rainforest