## Idea

- A fun little tool that will allow people to enter in a beer they like, and find other beers that match those characteristics (so they are likely to also enjoy)
- Help people find new brewers/beer flavours they may not know about
- Use similarity/distance approach to scoring beer similarities based on a feature vector that describes various characteristics (do analysis in R, maybe use Shiny or another tool to make an interactive chart)
- This may be a whole big thing in itself, but brewing beer uses a lot of resources, namely water and chemicals. It would be cool to try to find out the “water footprint” of the microbreweries. This doesn’t really relate to project, but is something I’m curious about.

## To Do

- Come up with Attributes/Values
- stouts, cream ales and porters are very different in terms of colour and taste to ales and lagers. I will try to think of markers for them. I guess a stout would be creamy/velvety, low carbonation, dark for now. Often stouts/porters are coffee or chocolate falvoured. [fun fact, the only difference between st ambroise cream and pale ale is cream all has nitrogen added, but the beers taste completely different]
- We could look at type of beer, ie IPA, ESB, blonde, etc. but this might also take the fun out of the idea. If people generally go for IPAs, it might be better to not classify by type and try to recommend some different styles.

## Attributes brainstorming

| **Attribute**   |      **Value**      |
|----------|:-------------:|
| Colour |  Dark, light, yellow, amber, brown, cloudy, clear… [unfiltered vs filtered] |
| Taste |    light/crisp, bitter, fruity, sweet, hoppy, citron, sour, malty (sweet, caramel), smoke…
fruit+sweet is very different than fruity+sour, so I think we should be careful about this.    |
| Body | right-aligned |

