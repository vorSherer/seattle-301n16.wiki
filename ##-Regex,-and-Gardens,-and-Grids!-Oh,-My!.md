2020-01-10

Okay, levity aside.  Here's the rundown: 

### Grid
The Grid stuff was cool - being able to work with a **2D Layout** rather than _**Flexbox's 1D**_ is nice, and the Garden Tutorial was fun (although I came up with a workable alternate solution to #28 that I think only failed because it wasn't included in their test). 
The thing to remember when specifying your targets is that _**some options are defined in cells**_, while _**others are defined by gridlines**_ (inclusive of those along the container edges).  
Being able to mix and match units of measurement (pixels, emms, percentages and - the new one - fractionals could make blending elements defined in differing units much easier, but I wouldn't mix units just to do it. 
There are similar but separate commands that apply to the **Grid container** as opposed to the **items contained** (q.v.).
Using the syntax successfully beyond the most simple tasks will take quite a lot of getting used to, but with practice Grid becomes a powerful ally.

### Regex (or 'Regular Expressions')
This one had me stumped.  I vaguely follow how to use it, but I just don't get what I would use it for (yet).  It looks to be a powerful search tool, and everyone offering an opinion seems to rave about its many uses, including the repeatedly-mentioned _'web-scraping'_ potential (not familiar with that yet, but I sense it looming), but even the articles I read didn't explain the purpose nor rationale of Regex in terms this Noob can recognize. 

### And we're back to RWD
When it comes to **Responsive Web Design**, I can see where Grid can be a boon.  Regex, however....  Perhaps _**after**_ the lecture I'll get it.

**Final note:** Next time you're on level 28 of Grid Garden, try the following solution; I'd _**really**_ welcome an explanation as to how its wrong, if that's truly why it doesn't pass...

***
	grid-template: 1fr 50px / 1fr 415px;
***

(I still think its just that it wasn't included in the test solution.)
