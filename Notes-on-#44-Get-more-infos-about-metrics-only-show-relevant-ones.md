# Summary

### Analysis metric api and database

We can filter for "numbered" metrics and know if the direction of the values. But we do not get one important information: Which metrics are available for a current project.

# Analysis metric api and database

The SonarQube metric api gives us the the following:

http://localhost:9000/api/metrics/types

`"INT", "FLOAT", "PERCENT", "BOOL", "STRING", "MILLISEC", "DATA", "LEVEL", "DISTRIB", "RATING", "WORK_DUR"`

http://localhost:9000/api/metrics/domains:

`"Size","Documentation","Complexity","Coverage","Duplications","Issues","Maintainability","Releasability","General","Management","Reliability","Security","SCM"`

## Each metric has the following properties as an example

      "id":"11",
      "key":"accessors",
      "type":"INT",
      "name":"Accessors",
      "description":"Accessors",
      "domain":"Size",
      "direction":-1,
      "qualitative":false,
      "hidden":true,
      "custom":false

## The database contains the following additional information

```
user_managed (could be custom from the api)
enabled (available from the api or not)
worst_value
best_value
optimized_best_value
decimal scale

```
Analysis of the database contents:

In the most cases, worst_value is not set. Both, worst_value and best_value, are only set for types PERCENT (which is clear) and RATING.
There are only 3 RATING metrics: sqale_rating, reliability_rating and security_rating.
All 3 have the same best and worst values: 
1 as best and 5 for worst

Best_value is set on a lot of metrics:
```
FLOAT 1
INT 45
PERCENT 27
RATING 3
STRING 1
WORK_DUR 7
```

But grouped with the direction, we get:
`SELECT best_value, direction, COUNT(*) FROM metrics where best_value is not null group by best_value, direction`
```
0.00000000000000000000 -1 59
1.00000000000000000000 -1 4
100.00000000000000000000 1 21
```

## First result after database analysis

So, as a result, we could say that the additional columns in the database do not really give us more details about the metric. From my point of view, we should concentate on the following metric parameters:

type:
Use: "INT", "FLOAT", "PERCENT", "MILLISEC", "RATING", "WORK_DUR"
Do not use: "BOOL", "STRING", "DATA", "LEVEL"

Still TODO: Check values for types: DISTRIB

This still gives us about 136 metrics which is way too much for a selection box.

