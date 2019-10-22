Because of the modular structure of defSim it is relatively easy to exchange a standard implementation of a module (for example the 'Axelrod' implementation of the 'influence sim' module) for a user written version. To add your own module to the defSim package, follow the steps outlined below.

### If you want to add a new implementation of one of the components you have to follow these steps:

1. Create a new Python module in the respective subpackage and name it after the class you want to add (CamelCase)
2. Inside the module create a class (CamelCase) and let it inherit from the respective abstract base class.

Inheritance works by declaring the base class in brackets after the class name:

```python
class Axelrod(InfluenceOperator):

   def spread_influence(network: nx.Graph, 
                         agent_i: int, 
                         agents_j: List[int] or int,
                         regime: str, 
                         dissimilarity_measure: DissimilarityCalculator, 
                         attributes: List[str] = None, 
                         **kwargs) -> bool:
       # this is what you need to implement
    
```

3. Add the new module to the respective factory. You can find the factory function in the base module of the subpackage:

```python
def spread_influence(network: nx.Graph,
                     realization: str,
                     agent_i: int,
                     agents_j: List[int] or int,
                     regime: str,
                     dissimilarity_measure: DissimilarityCalculator,
                     attributes: List[str] = None,
                     **kwargs) -> bool:
   
    from .Axelrod import Axelrod
    from .BoundedConfidence import BoundedConfidence
# add here the import of your new module

    if realization == "axelrod":
        return Axelrod.spread_influence(network, agent_i, agents_j, regime,
                                        dissimilarity_measure, attributes, **kwargs)
    elif realization == "bounded_confidence":
        return BoundedConfidence.spread_influence(network,
                                                  agent_i,
                                                  agents_j,
                                                  regime,
                                                  dissimilarity_measure,
                                                  attributes,
                                                  **kwargs)
     # fill this with your module
     elif realization == "your_new_module":
        return YourModel.spread_influence()
    else:
        # dont forget to add your module here as well
        raise ValueError("Can only select from the options ['axelrod', 'bounded_confidence', 'your_new_module']")
    
```

4. Change the docstring in the following places by adding your option:
    1. The parameter 'realization' in the factory function.
    2. The parameter 'influence_function' of the Simulation.
    3. The parameter 'influence_function' of the Experiment.

### If you want to add another output measure follow these steps:
1. Add another function to the module 'OutputMeasures.py'
2. Add the output measure to the 'CreateOutputTable' method in the Simulation class.
3. Change the docstring of the 'CreateOutputTable' method.

### If you want to add another stop condition to the Simulation class follow these steps:
1. Add another private method (indicated by a leading underscore) to the Simulation class:
```Python
    def _run_until_your_condition(self):
         # inside the function you can access the parameter dictionary, so you can also define specific parameters for your condition. 
         try:
            threshold = self.parameter_dict["threshold"] # this could be your parameter
        except KeyError:
            threshold = 0.0  # this is the default value
```
2. Add your function to the 'run_simulation()' method:
```python
        if self.stop_condition == "pragmatic_convergence":
            self._run_until_pragmatic_convergence()
        elif self.stop_condition == "strict_convergence":
            self._run_until_strict_convergence()

        elif self.stop_condition == "max_iteration":
            self._run_until_max_iteration()
        # add your function here
        elif self.stop_condition == "your_stop_condition":
            self._run_until_your_condition()
        else:
            # don't forget to add it here as well
            raise ValueError("Can only select from the options ['pragmatic_convergence', 'strict_convergence', 'max_iteration', 'your_stop_condition']")

```
3. Change the docstring of the 'stop_condition' parameter of the Simulation class and the Experiment class
### If you want to add another communication regime follow these steps:
1. Change the 'select_neighbor' method of every implemented NeighbourSelector by implementing the new regime for that realization.
2. Change the 'spread_influence' method of every implemented InfluenceOperater by implementeing the new regime for that realization.
3. Change in the docstring of each NeighbourSelector, InfluenceOperator (also in the base classes), the Simulation and Experiment class for the 'regime' or 'communication_regime' parameter respectively
