The cool concept repository is an unordered list of projects I would love to work on given enough time and resources.
Most of the projects are in the intersection between medicine, computer science and data science


# Literature:
Studying the works of all others gone before you is of paramount importance. It primarily saves time and inspires new ideas. 

Problem: labour intense, enourmous amounts of information available, lots of repetition, overview is hard.

Applications: meta-analysis, selecting 20% most relevant papers, overview of the subject


##  Overview, cluster analysis: 
Network / directed graph representation of literature per subject (I.E. clinical trials pancreatic cancer). 
paper = node

references = edges


list of starting papers (list of known important articles on the subject OR first few in google scolar of desired query)

**Recursive method: refExpand**

- download article pdf (via uni proxy/ open access)
- convert to txt
- parse references
- add to n*n link matrix H. 
rows:paper linking to other
collum: papper linked from other
Element H_ij_= 1/nrLinks paper i
--> refExpand(pares references)
Till termination criteria: I.E. abscence of relevant query terms

- print 2D or 3D network map, collor code based on nr links, cluster simmilar papers
 




-Natural language Processing								
	Quid							
	standford online cource							
	toe passen op meta analyses							
	toe passen op data mining in elpado							
		retrospectief onderzoek						






						
Machine learning, AI , neural networks, Clustering, baysian statistics								
	classificatie op basis van alle beschikbare infor				inter AI systems 	
	personalised medicine						neural network classifying immages	
	metingen in ZH vergelijken met persoonlijke basecase							
	welke patienten lijken op mij?							
								
redundancy: computer science and engeneering					error detecting code			
	DNA engeneren 					parity bits		
	stabiliseren van een stukje DNA							
								
		back-up (multiple nucli) majority vote						
								
Open science								
	open database, in realtime bij gewerkt op de website zonder delay							
	continiously updating meta onderzoek				zelf als onderzoeker je eigen studie in de meta analyse zetten			
								
predictie modellen en validatie er van 				parameter optimalisation				
								
microscopische robot chirurgie								
	voor heen alleen opereren op schaal vd human hand, 							
	laser potential to knock out individual cells							
	meerdere chirurgen tegelijk in het zelfde gebied via de robot(s) een patient opereren							
