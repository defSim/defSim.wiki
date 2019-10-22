Because of the modular structure of defSim it is relatively easy to exchange a standard implementation of a module (for example the 'Axelrod' implementation of the 'influence sim' module) for a user written version. To add your own module to the defSim package, follow the steps outlined below.

## How to pass your custom module implementation to Simulation and Experiment functions

1. Write your own implementation using inheritance from its abstract base class

All modules contain Abstract Base Classes that define what parameters are passed to the class, and what output is generated. The [documentation](https://marijnkeijzer.github.io/defSim/index.html) contains information on all abstract base classes and their parameters. For an influence function, the user written version will look like this:

```python
import defSim as ds
from defSim.influence_sim.influence_sim import InfluenceOperator
from defSim.dissimilarity_component.dissimilarity_calculator import DissimilarityCalculator

class MyInfluenceFunction(InfluenceOperator):
    @staticmethod
    def spread_influence(network: nx.Graph,
                         agent_i: int,
                         agents_j: [int] or int,
                         regime: str,
                         dissimilarity_measure: DissimilarityCalculator,
                         attributes: [str] = None,
                         **kwargs) -> bool:
        """
        A description of your function.
        """
        # your code
``` 

2. Call your implementation.

In the Simulation function:

```python
simrun = ds.Simulation(influence_function=MyInfluenceFunction)
simrun.run_simulation()
```

Or stand alone, for example, using the modules in a loop:

```python
MyInfluenceFunction.spread_influence(network,sender,[receiver],'one-to-one',DissimilarityCalculator)
``` 

## How to add a new implementation of one of the components to defSim

1. Create a new Python module in the respective subpackage and name it after the class you want to add (CamelCase)
2. Inside the module create a class (CamelCase) and let it inherit from the respective abstract base class.

Inheritance works by declaring the base class in brackets after the class name:

```python
import defSim as ds
from defSim.influence_sim.influence_sim import InfluenceOperator
from defSim.dissimilarity_component.dissimilarity_calculator import DissimilarityCalculator

class MyInfluenceFunction(InfluenceOperator):
    @staticmethod
    def spread_influence(network: nx.Graph,
                         agent_i: int,
                         agents_j: [int] or int,
                         regime: str,
                         dissimilarity_measure: DissimilarityCalculator,
                         attributes: [str] = None,
                         **kwargs) -> bool:
        """
        # A description of your function

        :param network: The network in which the agents exist.
        :param agent_i: The index of the focal agent that is either the source or the target of the influence
        :param agents_j: A list of indices of the agents who can be either the source or the targets of the influence.
            The list can have a single entry, implementing one-to-one communication.
        :param attributes: A list of the names of all the attributes that are subject to influence. If an agent has
            e.g. the attributes "Sex" and "Music taste", only supply ["Music taste"] as a parameter for this function.
            The influence function itself can still be a function of the "Sex" attribute.
        :param regime: Either "one-to-one", "one-to-many" or "many-to-one"
        :param dissimilarity_measure: An instance of
            a :class:`~defSim.dissimilarity_component.DissimilarityCalculator.DissimilarityCalculator`.
        :param kwargs: Additional parameters specific to the implementation of the InfluenceOperator. Possible
            parameters are the following:

        # Your parameters

        """
        # your code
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
# add here the import of your new module

    if realization == "axelrod":
        return Axelrod.spread_influence(network, agent_i, agents_j, regime,
                                        dissimilarity_measure, attributes, **kwargs)
# and here the call to the realization
     elif realization == "my_influence_function":
        return MyInfluenceFunction.spread_influence()
    else:
# don't forget to add your module here as well
        raise ValueError("Can only select from the options [..., 'your_new_module']")
```

4. Change the docstring in the following places by adding your option:
    1. The parameter 'realization' in the factory function.
    2. The parameter 'influence_function' of the Simulation.
    3. The parameter 'influence_function' of the Experiment.
