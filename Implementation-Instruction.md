#Implementation of the two-stage Genetic Programming searching system: 

### Step 1: open 'Double_Evolution_GP.R'

### Step 2: install essential R packages 
- TTR, plyr, zoo, xts, rlist, plotly, ggplot2, rstudioapi

### Step 3: configure Genetic Programming hyper-parameters in R dictionary **GP_hyperparam**, the keys are explained in the following.

* 'number of trials': 
defines the number of independent trading rules that the first phase will search

* 'number of population': 
defines number of trading rules in each population for evolution purpose

* 'number of evolution': defines iterations that a population will be evolved

* 'elite ratio': defines number of top trading rules are guarenteed to survive to the next generation

* 'mutation rate': defines probability of mutation happens during crossover


### Step 4: source the file
```
source('Double_Evolution_GP_backend.R')
source('Source_preparation.R')
```

### Step 5: :coffee: let GP runs
It is recommended to leave the computer for a night if we have a large searching space. 
Alternative, parallel computing on GP is available. Please click [here](https://github.com/ZelinC/Trading-rule-searching-Genetic-Programming-two-phase-searching-methodology/wiki/GP-parallel-computing) for information about using parallel computing to hardly cut down GP running time. 

### Step 6: collect and visualise the results

The log file contains the general trading performance information about candidate trading rules. One can use the log file to identify top rules from the saved candidate trading rules. 

For a selected trading rule, we can visualise its historical performance in the past training/validation/test periods.
```
selected_rule = top5_rules[[20]]
rule_visualisation(rule, dataframe, GP_hyperparam[['training period']], GP_hyperparam[['validation period']], GP_hyperparam[['test period']])
```
![alt text](https://github.com/ZelinC/Trading-rule-searching-Genetic-Programming-two-phase-searching-methodology/blob/master/sample_rule_performance.png)

You can also use function `rule_printer()` to check the hicharacal structure of trading rules
![alt text](https://github.com/ZelinC/Trading-rule-searching-Genetic-Programming-two-phase-searching-methodology/blob/master/rule_printer.PNG)