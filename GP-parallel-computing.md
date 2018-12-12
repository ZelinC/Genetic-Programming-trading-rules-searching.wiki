In my research, I used small population size (30) for trading rules searching which takes the advantage of parallel computing over 10,000 populations. Then combine the searched 10,000 rules (the best one from each population) again in a big population with size 10,000 for the second round search. People can also try to run GP in only one stage with 300,000 population size, and the searching area is larger than the former. However, this methodology suffers from the computational burden. It will possibly take a couple of hours for 300,000 trading rules to do only one iteration (evolution).

Here in this post, I would like to demonstrate how to use my program to leverage parallel computing in R that conducts the former type of two-stage search. 

Depends on your computer configuration, first open multiple R sessions. My computer has 6 cores, I usually open 5 R sessions for parallel computing. 

