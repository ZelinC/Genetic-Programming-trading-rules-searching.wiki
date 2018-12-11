Here explains the mechanism of Genetic Programming.

### Tree-structured trading rules and its reading methodology
The Genetic Programming randomly combines technical trading rules together into a tree-structured complex trading indicator.
One trading rule has two tree-structured indicators, one for long and one for short. The following figures demonstrate a matchup of long and short trading indicators in a randomly generated trading rule by the GP. 

<img src="https://github.com/ZelinC/Genetic-Programming-trading-rules-searching/blob/master/trading_rule.png" width="600" height="400">

The long indicator is read as following: if the Price (P) is larger (>) than 5-days Exponential Moving Average (ema-5) and the Price (P) is larger(>) than 30 days Simple Moving Average (SMA-30), the long indicator generates buy signal. 
The short indicator is read as following: if RSI is larger than 80, the True node is not contributing in signal generation as under and function, True is always true, we only need to focus the right-hand side of the tree. 

Here the functions are represented by a circled node in the tree and its associated parameters if applicable are represented in diamonds. My GP has include a wide range of selected technical trading rules from `TTR` package and some widely used mathematical operators in tree-structure creation for connectivity of functions. The following table summarises the functions that are implemented in this program, and the type of functions that reveal possible connections. 

| R function name | # input functions | input function types | param range | output type | comments |
| -------------   | -------------     | -------------        | ------------- | ------------- | ------------- |
| AND             | 2                 | Boolean              | ------------- | ------------- | ------------- |
| OR              | 2                 | Boolean              | ------------- |
| XOR             | 2                 | Boolean              | ------------- |
| T               | -                 | -------------        | ------------- |
| F               | -                 | -------------        | ------------- |
| >               | 2                 | Float                | ------------- |
| <               | 2                 | Float                | ------------- |
| MAX             | 1                 | Float                | ------------- |
| MIN             | 1                 | Float                | ------------- |
| SMA             | 1                 | Float                | ------------- |
| EMA             | 1                 | Float                | ------------- |
| LAG             | 1                 | Float                | ------------- |
| MACD            | 1                 | Float                | ------------- |
| RSI             | 1                 | Float                | ------------- |
| STO             | 1                 | Float                | ------------- |
| Close price     | -                 | -------------        | ------------- |
| Daily high price| -                 | -------------        | ------------- |
| Daily low price | -                 | -------------        | ------------- |


### Population of trading rules

### Evolution algorihtms

