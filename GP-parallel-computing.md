In my research, I used small population size (30) for trading rules searching which takes the advantage of parallel computing over 10,000 populations. Then combine the searched 10,000 rules (the best one from each population) again in a big population with size 10,000 for the second round search. People can also try to run GP in only one stage with 300,000 population size, and the searching area is larger than the former. However, this methodology suffers from the computational burden. It will possibly take a couple of hours for 300,000 trading rules to do only one iteration (evolution).

This post demonstrates how to use my program to leverage parallel computing in R that conducts the former type of two-stage search. 

#### Step 1
Depends on your computer configuration, first open multiple R sessions, each opens one `first_phase_GP_setup.R` file. 
My computer has 6 cores, I usually open five R sessions at the same time. 

#### Step 2
For each open session, change hyperparameter `GP_hyperparam` `rule file name` and `fitness file name` into names that follows numerical order. For example: 'rules_1st_1.rds', 'rules_1st_2.rds', 'rules_1st_3.rds'.

#### Step 3
Define a global searching goal, as how many trials of trading rules that we want to find in the first phase search. For example if we want 10,000 rules in the first phase. We then distribute the task to each R session, which is 2,000 per each. Change the hyperparameter `GP_hyperparam['number of trials']` to 2,000 for each session. 

#### Step 4
Source each session at the same time, and let the computer runs for a while. At the end, the program will return searched trading rules and their associated fitness into the source file located folder. 

#### Step 5
We open `second_phase_GP_setup.R`, and first gather the parallel searched trading rules into a big trading rule file. 

#### Step 6
Run the second phase searching. 

