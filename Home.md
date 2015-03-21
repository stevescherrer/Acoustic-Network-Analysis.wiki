**Meeting notes 3/20**
**Things we want to analyze**


Analysis # 0 
        PCA yeah Steve knows something. 
	In the paper, returned best KPA approx for GUP CUP
	So, we should do this if its easy

**Analysis # 1 Finding temporally enduring paths**
So we have an adjacentcy matrix for each month for each fish
	Edges represent movement between nodes for a particiular fish
	find the evc for each edge durring that month
	find the average evc for each edge across the the entire experiment
	count how many months the edge was equal to or greater than the average
	A high number of months above average represents a temporally enduring edge
	A low number of months means the fish was just active that month

**Analysis # 2 How important is each node (core node computation)**
	Find graph over entire experiment
	2 approaches 
	Approach #1 remove sequentially
		Do all the imortant nodes get you to the same place
		How many ways are there to get to other places	
	IS THIS VALUABLE???

**Analysis # 3**
	Kernel based something or other
	Steve thinks this is dumb
	Greg thinks this is the control variable

**Analysis # 4**
	Evaluating the importance of a path:
	F = the total flow between two points
	k = # pathways between 2 points
	F/k = importance of a path

**Analsis #5**
	For each edge, is this edge important to the species or just an individual
	Over entire experiment, find usage of each edge for each indivudal
	2 approaches
	#1, binary matrix, sum the number of times an edge is used as a species (perhaps normalzie by number of individuals)
	#2, which edge is most important (has the highest weight)
	Which of these is the same.

**Analysis #6**
	Find groupings for all nodes, (expect oahu, penguin banks, seamount)
	Find groupings for just oahu (east side, west side???)
	