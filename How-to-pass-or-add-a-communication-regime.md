### If you want to add another communication regime follow these steps:

1. Change the 'select_neighbor' method of every implemented NeighbourSelector by implementing the new regime for that realization.

2. Change the 'spread_influence' method of every implemented InfluenceOperater by implementing the new regime for that realization.

3. Change in the docstring of each NeighbourSelector, InfluenceOperator (also in the base classes), the Simulation and Experiment class for the 'regime' or 'communication_regime' parameter respectively