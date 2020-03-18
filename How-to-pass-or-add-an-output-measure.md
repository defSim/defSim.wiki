### If you want to add another output measure follow these steps:

1. Implement a class that inherits from OutputTableCreator. The empty base class looks like [this](https://github.com/marijnkeijzer/defSim/blob/d1333488d2a658e1d68fea69fac4931701d59d72/defSim/tools/CreateOutputTable.py#L6-L26).

This class needs to implement a method called create_output. The inputs for this method should be the network object passed from the simulation and any keyword arguments. The create_output method should return the contents intended for the cell in the output table which is auto-generated after each run (see the [create_output_table](https://github.com/marijnkeijzer/defSim/blob/d1333488d2a658e1d68fea69fac4931701d59d72/defSim/tools/CreateOutputTable.py#L28-L117) function).

If you want the output table to show a descriptive column label for your cell, also set a value for the 'label' class variable.

2. To let the output be generated at the end of each run, set the output_realizations parameter on your Simulation or Experiment. 

The output_realizations should be a list (even if you only have one output!) of either strings or subclasses of the OutputTableCreator base class. For example, if you want the default output which is also generated if you don't specify any output realizations, you could use:
````python 
output_realizations = ["Basic"]
````
To use a custom output measure, put the class you created in step 1 in this list. For example, if you also want to include the standard output: 
````python 
output_realizations = ["Basic", OurCustomOutput]
````
The create_output method of your custom class will be called automatically at the end of a run, and the returned output will be included in the output table (see [here](https://github.com/marijnkeijzer/defSim/blob/d1333488d2a658e1d68fea69fac4931701d59d72/defSim/tools/CreateOutputTable.py#L99-L106)). 

**Important:** Include the class itself in output_realizations. It is not necessary to create an instance of the class.

For an example, see [this test script](https://github.com/marijnkeijzer/defSim/blob/d1333488d2a658e1d68fea69fac4931701d59d72/defSim/tests/experiment_tests/testOutputCustomization.py).