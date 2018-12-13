
### Step 1: download and open user interface
* Download function [here](https://github.com/ZelinC/Genetic-Programming-trading-rules-searching/blob/master/Zelin-Chen-Genetic-Programming-trading-rules-searching.zip), click View Raw to download. Files introduction is available in [README](https://github.com/ZelinC/Genetic-Programming-trading-rules-searching#program-folder-genetic-programming-trading-rules-searching).
* Open R, and then open `first_phase_GP_setup.R`.

### Step 2: install essential R packages 
* Use `install.packages()` to install following packages `TTR`, `plyr`, `zoo`, `xts`, `rlist`, `plotly`, `ggplot2`, `rstudioapi`. Skip the installation if those packages are already installed in the system. 
* After the installation, run `library()` to call those packages into use, e.g. `library('TTR')`. 

### Step 3: configure Genetic Programming hyper-parameters 
Hyperparameters are saved in an R dictionary `GP_hyperparam`, the keys of the dictionary are explained in the following. On the user interface `first_phase_GP_setup.R`, one can simply adjust those input values.

* `data file name`:
defines the financial data file name that the program will load. The raw csv data should have seven columns

| date | time | open price | daily high | daily low | close price | volume |
| -    | -    | -          | -          | -         | -           | -      | 


* `number of trials`: 
defines the number of independent trading rules that the first phase will search.

* `number of population`: 
defines the number of trading rules in each population for evolution purpose.

* `number of evolution`: defines iterations that a population will be evolved.

* `elite ratio`: defines the number of top trading rules are guaranteed to survive to the next generation.

* `mutation rate`: defines the probability of mutation happens during the crossover.

* `principal size`: defines the size of principal we assume that a trader has when he/she enter the market at the beginning. 

* `transaction cost`: defines the transaction fee for each transaction, we can increase it to prevent high-frequency trading activity. 

* `tree max depth`: defines the hierarchical complexity of a trading rule.

* `fitness type`: defines the type of fitness that we evaluate trading rule performance. Available options are 
`returns` for total return, `correctness` for average next trading day market movement prediction correctness, `sharpe` for Sharpe ratio, i.e. take return volatility into account.

* `training period`: the period that we will search for profitable trading rules. 

* `validation period`: the period that we filter trading rules for based on its 'out-of-sample' performance. It should not be too short to let the rule to be tested under various market structure. Short validation period can rules biased towards those performed well in a limited market structure. 

* `test period`: rules pass the validation period filter can be tested for its performance under test period. The idea is to check whether GP searched rules are profitable if they get selected through their training and validation period performance and implemented in the real world scenario. 

* `rule file name`: defines the name of the file that we save the searched rules.

* `fitness file name`: defines the name of the file that we save the fitness of the search rules above. 

* `seed`: random seed.


### Step 4: source the file
```
source('Double_Evolution_GP_backend.R')
source('Source_preparation.R')
```

### Step 5: :coffee: first-phase GP search
```
double_evolution_GP_1st_phase(dataframe, GP_hyperparam)
```
It is recommended to leave the computer for a night if we have a large searching space. 
Alternatively, parallel computing on GP is available. Please click [here](https://github.com/ZelinC/Trading-rule-searching-Genetic-Programming-two-phase-searching-methodology/wiki/GP-parallel-computing) for information about using parallel computing to hardly cut down GP running time. 

### Step 6: :coffee: second-phase GP search
After finishing Step 5, you can already jump to Step 7 for results checking and trading rule performance visualisation. But Step 6 can indeed help you to find even better trading rules just using the rules that you found in Step 5, and it spends much less time compared to Step 5. (It took me about 1.5 hours to iterate 10,000 rules with 20 years horizon on data, while the 10,000 rules generated from Step 5 took me more than a day.) 

We first open `second_phase_GP_setup.R`. If 
```
double_evolution_GP_2nd_phase(dataframe, GP_hyperparam, train_rules = train_rule, train_fit = train_fit)
```
Since the size and purpose of the second-phase search is different from the first one. We need to re-define some hyperparameters to tailor for the evoluation of a super large population. 

### Step 7: collect and visualise the results

The log file contains the general trading performance information about candidate trading rules. One can use the log file to identify top rules from the saved candidate trading rules. 

For a selected trading rule, we can visualise its historical performance in the past training/validation/test periods. The sample I used below for plotting can be downloaded [here](https://github.com/ZelinC/Trading-rule-searching-Genetic-Programming-two-phase-searching-methodology/blob/master/train2_rules.RData). 
```
selected_rule = top5_rules[[40]]
rule_visualisation(rule, dataframe, GP_hyperparam[['training period']], GP_hyperparam[['validation period']], GP_hyperpar## ## am[['test period']])
```
![alt text](https://github.com/ZelinC/Trading-rule-searching-Genetic-Programming-two-phase-searching-methodology/blob/master/sample_rule_performance.png)

You can also use function `rule_printer(rule = selected_rule, full=TRUE)` to check the hierarchical structure of trading rules:

![alt text](https://github.com/ZelinC/Trading-rule-searching-Genetic-Programming-two-phase-searching-methodology/blob/master/rule_printer.PNG)

It is hard to explain the buy rule using words, but as long as we under the hierarchical structure, it will be easy to understand how a rule works. We take the sell rule for an explanation given its simple structure. 

The sell rule says that we make an XOR gate on the indicator generated from `MACD.fn` and `smaller.fn`. `MACD.fn` works the same as how we look at MACD for a short indicator, as the signal line cross below the MACD line. `smaller.fn` compares the Exponential Moving Average of period high price in the past 25 periods, and the Simple Moving Average of the period close price in the past 126 periods. Click click [here](https://github.com/ZelinC/Trading-rule-searching-Genetic-Programming-two-phase-searching-methodology/wiki/GP-mechanism-and-building-blocks) for more information about the construction of trading rules.


### Candidate trading rule selection for actual implementation
After running step 1 to 7, you should have generated a large group of candidate trading rules. So the next issue is which rule should we pick for real-world trading implementation. Click [here](https://github.com/ZelinC/Trading-rule-searching-Genetic-Programming-two-phase-searching-methodology/wiki/Trading-rule-selection-for-real-world-implementation) for recommendations and discussion. 