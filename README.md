# Last Resort

This is a vibecoded tool for exploring the historical data offered by the [utility consumer advocate](https://ucahelps.alberta.ca) in Alberta, to help me think through some questions while selecting an electricity retailer, such as:
* How does the Rate of Last Resort ("RoLR") compare to fixed and variable rate plans offered by retailers?
* What's the spread of rates offered by variable rate plans, and how stable are they over time?
* How large are the price swings experienced on a variable rate plan?

You can play with it at [last-resort.surge.sh](https://last-resort.surge.sh) (though it won't have up-to-date data).

![](screenshot.png)

#### Run it locally with your own data

The `export.csv` included in the repo has variable rate pricing data ranging back ~15 years, and was manually cleaned-up (I used Numbers), which is why it's only a few hundred kb. You can get [a new export from the UCA](https://ucahelps.alberta.ca/your-utilities/rates/historic-rates/), but it'll be about 10mb and very noisy, be forewarned.

Serve `index.html` locally, it'll fetch `export.csv` from the same folder.

#### Usage notes
* I'm using "Wholesale Power" as a baseline for comparison (the `(+0%/+5%/+10%)` min/avg/max scoring), though I've since learned that that is also just the name of another retailer, not the true "pool" wholesale price.
* Hover over the color square for a retailer to light up just that line in the graph.
* There are horizontal rules at 10¢, 12¢, and 14¢, since that covers the range of fixed rate plans at time of writing.
  * Note that the RoLR is pegged at 12¢ until the end of 2026.

#### Meta notes
Some things I've learned while building and using this tool.

* The data offered by the UCA is noisy and incomplete. Lots of gaps. Hard to make good use of without lots of cleanup.
* It doesn't really matter which variable rate plan you pick — most of them will be the pool price plus 0.5¢ to 2¢ per kWh.
* Most retailers charge between $8 and $20 in site/admin fees, and that's not included in the data set.
* Most retailers (something like [~40](https://www.utilitynet.net/community-partners.html) out of the ~60 I'm aware of) are [licensing](https://www.utilitynet.net/about.html) their website, contracts, CRM, and other stuff from UTILITYnet, a Calgary company that is both a retailer (panning for gold) and this middleware vendor (selling shovels). You can tell one of these retailers because all their websites look the same.
* A few retailers do something similar backed by Sponsor energy.
* Most fixed rate plans can be cancelled with 10 days notice, so if you're sufficiently motivated you can probably keep your eye on the pool price and switch back and forth between a fixed rate and variable rate to min-max your savings. But… it's almost certainly not worth it.
* Conventional wisdom suggests variable rate is cheaper in the long run, but you need to have enough financial stability to weather occasional surges in your utility bill. This data explorer seems to support this, showing that the most extreme price spike is about 7x higher than the bottom.