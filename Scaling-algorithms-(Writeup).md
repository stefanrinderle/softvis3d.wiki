# Scaling:
Both Height and Footprint of a building are capped 450px; except for "linear". <br />
_In the following Formulas `n` represents the metric value for the currently examined class._



## Linear
The metric value is directly mapped to the building properties: <br />
`x = n`



## Linear (Scaled)
If the maximum metric value for the project does not exceed the display maximum (450) it behaves just like "Linear". The following applies:
```
factor = min(450 / MaxProjectValue, 1);
x = n*factor
```
_Notice: The factor of this formula is independent for height and footprint._



## Logarithmic
The logarithmic scaling method uses two different formulas, depending on the max value for the projects. <br />
_Notice: The choice (log base and exponent) of formula is independent for height and footprint._

### Small Scale Metrics (Maximum metric value is below 1400)
`x = (log(n) / log(3.5))^3.5` <br />
The max value is reached for `n=1310 --> x=450`

### Big Scale Metrics (Maximum metric value exceeds 1400)
`x = (log(n) / log(5))^3.89` <br />
The max value is reached for `n=2300 --> x=450`



## Exponential
The power for exponential scaling is derieved from the maximum metric value of the project: <br />
```
power = log(900) / log(MaxProjectValue)
x = (n^factor) * 0.5
```
