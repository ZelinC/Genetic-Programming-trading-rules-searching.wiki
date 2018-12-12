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


### Population of trading rules

### Evolution algorihtms

