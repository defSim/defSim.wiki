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