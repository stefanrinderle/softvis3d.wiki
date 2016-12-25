# Profile proposals

## Code quality

**Footprint metric:** Duplicated Lines <br />
**Height metric:** Complexity <br />
**Color metric:** Open issues <br />

**Main statement:** Classes with high complexity and a lot of issues introduce / show technical depth <br />
What to look for (good): Green thin buildings <br />
What to look for (bad): Red or bulky buildings

## Coverage analysis

**Footprint metric:** Complexity <br />
**Height metric:** Complexity / Lines of code (TBD) <br />
**Color metric:** Code coverage <br />

**Main statement:** Complex classes without an appropriate test coverage are hard to change / extend. <br />
What to look for (good): Small / green buildings <br />
What to look for (bad): Big red buildings

# Detailed analysis on possible metrics for footprint, height and scaling

See [Screenshots](asserts/SoftVis3dSceenshots.pdf) for the info you need to read the text below.

## SCALING

### Linear vs. Linear (scaled)

* As far as i understand, scaled does set a max building height and scales the values in a linear manner from the min(0) to the calculated max.? But i cannot see the real difference in the visualizations. Maybe the implementation has an issue? I can see differences, but they are minimal.

* Makes not really a difference
* Gefahr bei linear das die Gebäude zu hoch werden
* —> Linear (scaled)

### Linear (scaled) vs. Exponential

* There is a difference especially on project with good qualities (low duplication, issue, complexity, …). 
** In scaled, all the buildings are very small which leads to the assumption that everything is ok with the project (what it really is)
** In exponential, even classes with a relatively good quality (but slightly higher than the rest) look like a risk.

Advantage of exponential: You can spot „higher“ risk classes better. You really see a difference.
Advantage of linear: If you have a good code quality, it looks like you have a good one.
Disadvantage of linear: Its hard to spot the tiny difference between the classes (but its tiny, so…)
Disadvantage of exponential: Even on good quality projects, it looks like there is a quality issue.

### Linear (scaled) vs. Logarithmic

* Surprisingly, not really a big difference. Most of the visualizations look the same.
* But the assumption is that for really high „Ausreißer“, the logarithmic scale should be the best.

## Bottom line:
* I would go for logarithmic as the default scaling theme.
—> Get a overview of the quality of the project (small buildings are good, big are bad) —> logarithmic
—> Spot more differences between the objects because most of them are nearly the same —> switch to exponential

* In my opinion, linear (scaled) and exponential are enough. The other two (linear and linear scaled) could be removed because they do not really show a difference.

## METRICS

General:
Basically, i am looking for the „best“ common metric combination for building footprint and height. These metrics should be as common as possible and show the basic structure of the project. The color metric can then be used in addition to show quality issues from a green to red range for e.g. issues, code coverage, …

### Lines of code:
* Leads to a lot of big flat buildings in either scale. 
* Does not lead to a good overview because these buildings take a lot of place into account. 
* Metapher is not good. LOC leads to long scrolling and therefore it should be used as height only.
—> use for height

### Duplicated lines of code:
* Within the 4 projects i use for this analysis - code duplication does not seem to be a common code quality issue. On smaller project like SoftVis3D and the PB webservice there is almost no duplication. Bigger projects like the PB backend or guava have some - but not at a critical scale i would assume.
* If it is used, it should be used as building height and not as footprint to keep the metaphor of more lines —> height (see LOC)
—> use for height but only on project which have a specific issue here. —> Not a profile option or special profile

### Complexity:
* Seems to be a good thing for the building footprint. Especially because there is no real alternative. The only thing would be to use LOC for both footprint and height - but then complexity is better it think.
* Advantage is that the complexity of a class will not be reduced within days - so it should be quite stable over the time. At least more than any other metric i can think of for the footprint.

### Open issues / issues
* Could be used as building height but then we would have to change the calculation. On bigger projects, the height is just not enough to really show difference. The best example is the PB backend project, Even though there are a lot of open issues (70k) this does not really show up in the visualization.
* —> if used as building height it should be in a exponential scale. Otherwise all buildings are pretty flat.

## Bottom line:
* After thinking about this a while i would go with Complexity, LOC as default profile for footprint and height.
* Additional profile for issues? I’m not sure. Open issues can be visualized with the color - which is much better than as building height.
* Additional profile for duplication? I’m not sure. From my point of view this is a specific problem and not a general one. Can be used via the custom stuff.

—> Only one profile and be able to show different additional quality metrics via the color of the buildings. Change of color metric should be easy within the visualization UI and without going to the menu.

Which scale for Complexity and LOC?
* Logarithmic or linear




