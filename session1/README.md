# Materials for Session 1

This session introduces the basic workflow for building, solving, and analyzing a WaterTAP flowsheet.
It starts with a single pump and then moves to a reverse osmosis (RO) unit model that is optimized for specific
energy consumption.

## Notebooks

* **`basic_flowsheet_build.ipynb`:** builds a flowsheet containing only a pump. It walks through the 7-step workflow: import packages, build the model, set operating conditions, scale, initialize, solve, and access results
* **`intro_to_reverse_osmosis.ipynb`:** builds an RO unit model with the NaCl property package, simulates it, and then optimizes it. This example extends the previous workflow with an optimization step that minimizes specific energy consumption at 50% water recovery.

## Learning Objectives

By the end of this session, you should be able to:

* Build a WaterTAP flowsheet with a `ConcreteModel`, a `FlowsheetBlock`, a property package, and a unit model
* Check degrees of freedom and fix the operating conditions needed to close the model
* Scale, initialize, and solve a model as well as confirm that the solver terminated optimally
* Read results with `value()`, `report()`, and `display()`
* Define an objective and constraints, then run an optimization with the same solver workflow

## Suggested Order

1. Work through `basic_flowsheet_build.ipynb` first, which introduces the core workflow for building a small flowsheet
2. Work through `intro_to_reverse_osmosis.ipynb`, which applies the same workflow to a more complex unit model and adds system optimization
3. Complete the "Try It Yourself" sections in each notebook
