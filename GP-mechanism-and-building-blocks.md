Here explains the mechanism of Genetic Programming.

### Tree-structured trading rules and its reading methodology
The Genetic Programming randomly combines technical trading rules together into a tree-structured complex trading indicator.
One trading rule has two tree-structured indicators, one for long and one for short. The following figures demonstrate a matchup of long and short trading indicators in a randomly generated trading rule by the GP. 

<img src="https://github.com/ZelinC/Genetic-Programming-trading-rules-searching/blob/master/trading_rule.png" width="600" height="400">

The long indicator is read as following: if the Price (P) is larger (>) than 5-days Exponential Moving Average (ema-5) and the Price (P) is larger(>) than 30 days Simple Moving Average (SMA-30), the long indicator generates buy signal. 
The short indicator is read as following: if RSI is larger than 80, the True node is not contributing in signal generation as under and function, True is always true, we only need to focus the right-hand side of the tree. 

Here the functions are represented by a circled node in the tree and its associated parameters if applicable are represented in diamonds. My GP has include a wide range of selected technical trading rules from `TTR` package and some widely used mathematical operators in tree-structure creation for connectivity of functions. The following table summarises the functions that are implemented in this program, and the type of functions that reveal possible connections. 

| R function name | # input functions | input function types | param range         | output type | comments |
| -------------   | -------------     | -------------        | -------------       | ----------- | ------------- |
| `and.fn`        | 2                 | Boolean              |  -                  | Boolean     | -              |
| `or.fn`         | 2                 | Boolean              |  -                  | Boolean     | -              |
| `xor.fn`        | 2                 | Boolean              |  -                  | Boolean     | -              |
| `True.fn`       | -                 | -                    |  -                  | Boolean     | -              |
| `False.fn`      | -                 | -                    |  -                  | Boolean     | -              |
| `larger.fn`     | 2                 | Float                |  -                  | Boolean     | -              |
| `smaller.fn`    | 2                 | Float                |  -                  | Boolean     | -              |
| `runMax`        | 1                 | Float                | n = (1, 150)        | Float       | max of a series in n periods |
| `runMin`        | 1                 | Float                | n = (1, 150)        | Float       | min of a series in n periods |
| `SMA`           | 1                 | Float                | n = (1, 150)        | Float       | simple moving average in n periods |
| `EMA`           | 1                 | Float                | n = (1, 150)        | Float       | exponential moving average in n periods |
| `LAG`           | 1                 | Float                | n = (1, 150)        | Float       | n period lag |
| `MACD.fn`       | 1                 | Float                | (26,12,9)           | Boolean     | long indicator: return True if MACD>signal, return false otherwise <br> short indicator: return True if MACD<signal, return false otherwise |
| `RSI.fn`         | 1                 | Float               | l=(20,40)<br>h=(60,80) | Boolean     | long indicator: return True if RSI<l, return False otherwise <br> short indicator: return True if RSI>h, return false otherwise |
| `stoch.fn`      | 1                 | Float                | l=20<br>h=80 | Boolean     | long indicator: return True if STO>signal, return False otherwise <br> short indicator: return True if STO<signal, return false otherwise |
| `BBands.fn`     | 1                 | Float                | - | Boolean     | long indicator: return True if close price < Bolinger bands channel lower bound, return False otherwise <br> short indicator: return True if price > Bolinger bands channel, return false otherwise |
| `KST.fn`       | 1                 | Float                 | - | Boolean     | long indicator: return True if KST>signal, return false otherwise <br> short indicator: return True if KST<signal, return false otherwise  |
| `Donchian-`<br>`Channel.fn`| 1                 | Float            | - | Boolean     | long indicator: return True if close price > channel upper bound, return false otherwise <br> short indicator: return True if close price < channel lower bound, return false otherwise  |
| Daily Close price| -                | -                    |                     | Float       |  daily close price series of the chosen exchange rate |
| Daily high price| -                 | -                    |                     | Float       | daily high price series of the chosen exchange rate |
| Daily low price | -                 | -                    |                     | Float       | daily low price series of the chosen exchange rate |

After read through long and short indicator at each point in time, we end up with two indicators (long and short) which altogther they determines the investment decision in the market. The following rules show how we combine long and short indicators into a single investment decision given the complexity that long and short may conflict in some time. 

Before we head to the indicator combiner, we first need to transform the True and False generated from long indicators into 1 and 0, which reflects go long in the market or no indication. For short indicators, they are transformed into 1 and 0, which reflects go short in the market or no indication. 

Now, we start from market period t = 0, with market investment decision d<sub>t</sub> = 0. At period t=0, we receive indicators l<sub>t</sub> and s<sub>t</sub>, as trasnformed indicators for long and short respectively. Our investment decision d<sub>t=1</sub> is based on d<sub>t=0</sub>, l<sub>t=0</sub> and s<sub>t=0</sub>. The transformation is the following. 

<a href="https://www.codecogs.com/eqnedit.php?latex=d_{t&plus;1}&space;=&space;\begin{cases}&space;d_{t},&space;&&space;\text{for&space;}&space;l_t&space;=&space;s_t&space;\\&space;1,&space;&&space;\text{for&space;}&space;l_t&space;=&space;1&space;\text{&space;and&space;}&space;s_t&space;=&space;0&space;\\&space;-1,&space;&&space;\text{for&space;}&space;l_t&space;=&space;0&space;\text{&space;and&space;}&space;s_t&space;=&space;1&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?d_{t&plus;1}&space;=&space;\begin{cases}&space;d_{t},&space;&&space;\text{for&space;}&space;l_t&space;=&space;s_t&space;\\&space;1,&space;&&space;\text{for&space;}&space;l_t&space;=&space;1&space;\text{&space;and&space;}&space;s_t&space;=&space;0&space;\\&space;-1,&space;&&space;\text{for&space;}&space;l_t&space;=&space;0&space;\text{&space;and&space;}&space;s_t&space;=&space;1&space;\end{cases}" title="d_{t+1} = \begin{cases} d_{t}, & \text{for } l_t = s_t \\ 1, & \text{for } l_t = 1 \text{ and } s_t = 0 \\ -1, & \text{for } l_t = 0 \text{ and } s_t = 1 \end{cases}" /></a> 

1 indicates we stay long in the market, -1 indicates stay short in the market and 0 indicates leave out the market which only happens in the first few periods before the first market entry.  

### Trading rule fitness
Trading rules' investment decision series d<sub>t</sub> helps us to evaluate its return performance in the market. They are important information about how we will evolve trading rules through evolution algorithms. 
There are multiple way to evaluate a trading rule's performance in the market. We use hyper-parameter `fitness type` to change settings. 

| Fitness | notes | `fitness type=` |
| -       | -     | - |
| cumulative returns |  Measure how much money a trading rule can generate |  `'return'` |
| Sharpe ratio | Measure the return of a trading rule taking volatility into account | `'sharpe'` |
| market movement <br> prediction | Measure how good a trading rule is predicting the next day market movement | `'correctness'` |

Each fitness type will lead to completely different type of solutions, as trading rules will evolve based on users' preference on the fitness. For example, the best trading rule found under `'return'` fitness may not have a high Sharpe ratio or accuratew next day market movement prediction. It all depends on you which fitness you prefer. 

### Population of trading rules
Genetic Program first randomly generate a group of trading rules, then evolve this group using evolution algorithms into a group of better trading rules. The group in GP language is called the population. 

It has no clear conclusion in the existing literature on optimal population size. You are welcome to play around with the hyper-parameters. In my research, I used small population size (30) for trading rules searching which takes the advantage of parallel computing over 10,000 populations. Then combine the searched 10,000 rules (the best one from each population) again in a big population with size 10,000 for the second round search. People can also try to run GP in only one stage with 300,000 population size, and the searching area is larger than the former. However, this methodology suffers from the computational burden. It will possibly take a couple of hours for 300,000 trading rules to do one iteration (evolution).

### Evolution algorithms
The following algorithms help we evolve one population into its next generation (a new population with the same size) such that the new population potentially includes trading rules that are better than the previous population. However, it is not guaranteed in practice. The following three functions in order are the main functions that empower the evolution algorithm. 


#### Elitism
This function guarantee that top-performing trading rules are guaranteed to appear/survive in the next generation, as we don't want to lose them! In my code, we can use the hyper-parameter `elite ratio` to adjust the elite size. After top rules have been copied to the new population, we proceed to the next two evolution functions as the recent seats in the new popultion will be fulfilled by trading rules generated from crossover and muation. 

#### Crossover
When evolving a population under crossover, we repeatedly and randomly pick up two trading rules for recombination from the current population. The recombined trading rules are then saved into the new population. This process is repeated until the the new population has the same size as the old population. Trading rules are selected based on a probability such that a rule with better performance are more likely to be selected (probability we use is called the Roulette Wheel selection probability so each trading rules' fitness is divided by the total sum of fitness in the population). 

Crossover of two trading rules is operated in the following way. The figure below shows the crossover of long indicators from two trading rules. This process will also happen to the short indicators. Then the new long and short indicators together represent the new trading rule which will be saved in the new population. 

This program supports only crossover at the top level. We first select the top node with equal probability from rule 1 and 2. Then we randomly take the left or right leaf below the top node in rule 1, and then randomly select the other leaf in rule 2. Finally we combine the top node and two leaves into a new indicator. The following figure shows the process.

<img src="https://github.com/ZelinC/Genetic-Programming-trading-rules-searching/blob/master/train1_crossover.png" width="700" height="350">

#### Mutation
Mutation happens during the crossover as a method to introduce new information into the population, and it works well in breaking the some local optima trap (although it usually leads a better local optima). 

During crossover, each selected leaf has a probability to be replaced by a newly generated part. The probability can be adjusted via hyper-parameter `mutation rate`. The following figure shows that when construct the long indicator for the new trading rule, the leaves in the rule 2 did not appear in the final contruction has it has been replaced by a new part. 

<img src="https://github.com/ZelinC/Genetic-Programming-trading-rules-searching/blob/master/train1_mutation.png" width="700" height="350">
