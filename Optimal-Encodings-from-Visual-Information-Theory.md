From [Visual Information Theory](http://colah.github.io/posts/2015-09-Visual-Information/)

------------------------------------------------------------------------------------------------
## Optimal Encodings

You can think of this like having a limited budget to spend on getting short codewords. We pay for one codeword by sacrificing a fraction of possible codewords.

The cost of buying a codeword of length 0 is 1, all possible codewords – if you want to have a codeword of length 0, you can’t have any other codeword. The cost of a codeword of length 1, like “0”, is 1/2 because half of possible codewords start with “0”. The cost of a codeword of length 2, like “01”, is 1/4 because a quarter of all possible codewords start with “01”. In general, the cost of codewords decreases exponentially with the length of the codeword.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/code-lengthcontrib.png)

These two values are related by the length of the codeword. The amount we pay decides the length of the codeword. The length of the codeword controls how much it adds to the average message length. We can picture the two of these together, like so.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/code-costonly.png)

Short codewords reduce the average message length but are expensive, while long codewords increase the average message length but are cheap.
![](http://colah.github.io/posts/2015-09-Visual-Information/img/code-cost-longshort.png)


What’s the best way to use our limited budget? How much should we spend on the codeword for each event?

Just like one wants to invest more in tools that one uses regularly, we want to spend more on frequently used codewords. There’s one particularly natural way to do this: distribute our budget in proportion to how common an event is. So, if one event happens 50% of the time, we spend 50% of our budget buying a short codeword for it. But if an event only happens 1% of the time, we only spend 1% of our budget, because we don’t care very much if the codeword is long.

See the visual proof at [Visual Information Theory](http://colah.github.io/posts/2015-09-Visual-Information/)
