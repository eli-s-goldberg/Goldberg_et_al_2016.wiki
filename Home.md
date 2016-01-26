# Welcome!

This file does some interesting things. It imports the developed database, converts it to dimensionless parameters, and
then trains a decision tree based on those features. Here it is important to remember that we're not evaluating the
generic performance of the decision tree to predict the data outcome. We're using the decision tree as a method to
quantitatively investigate and breakdown the data... to see if we can disentangle the relationship between physicochem-
ical parameters and the retention behavior of nanomaterials.

Note that, becuase there are elements of stochasticity in the decision tree growing process, it can be difficult to
obtain the optimal decision tree (n.b. for most cases, there is never an optimal decision tree). Here, we cannot
guarentee optimality, but we can iteratively investigate the results of the decision tree and pick the best one.
Here we employ 5000 decision tree runs and report the index of the best one. This index value should be used to declare
the location of the output hierarchical JSON file (flareXX.json), which is output to the
figures/decisionTreeVisualization/flare_reports folder. Once the index has been located, modify the appropriate variable
in the index.html file contained within teh decisionTreeVisualization folder and run it. This should present the tree
in all it's glory:)

The database can be visualized here. 
<script src="http://bl.ocks.org/PandaStabber/raw/70c6a71355380caa94a7/"></script>

