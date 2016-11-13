# Notes on #43 - Create default profiles with descriptions and metric settings

## Profile proposals

### Code quality

Footprint metric: Complexity <br />
Height metric: Lines of code <br />
Color metric: Open issues <br />

Main statement: Classes with high complexity and a lot of issues introduce / show technical depth 

What to look for (good): Small green buildings <br />
What to look for (bad): Red skyscraper buildings

**Anmerkung**: Die Metriken `Complexity` + `Lines of Code` habe ich in meiner Masterarbeit schon untersucht: Sie geben zusammen keine _sinnvolle_ Kombination ab.
> Die SonarQubes Complexity beruht auf der McCabe-Metrik (auch zyklomatische Komplexität) aus dem Jahr 1976. Die Berechnung des Komplexitätswertes aus Quellcode wurde bei der ersten Veröffentlichung von McCabe nur vage definiert. Heute gibt es zur Berechnung der zyklomatischen Komplexität deshalb viele grundverschiedene Ansätze, die jedoch alle das gleiche Verhalten bezüglich der Länge des untersuchten Codes aufweisen: Mit der Größe eines Codemoduls steigt auch seine Komplexität. Bei der Abbildung der Metrik Complexity handelt es sich um eine monoton steigende Funktion mit der Definitionsmenge (Domäne) Lines of Code. Deshalb weicht die Proportion zwischen Grundfläche und Höhe eines Gebäudes nur dann deutlich wahrnehmbar von denen eines Kubus ab, wenn der untersuchte Code ein besonders extremes Verhalten bezüglich verschachteltem Code aufweist, das allen Grundkonzepten der Informatik widerspricht.


### Coverage analysis

Footprint metric: Complexity <br />
Height metric: Complexity / Lines of code (TBD) <br />
Color metric: Code coverage <br />

Main statement: Complex classes without an appropriate test coverage are hard to change / extend.

What to look for (good): Small / green buildings <br />
What to look for (bad): Big red buildings


