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

# Detailed analyses about metrics one by one

| id | use? | comment | key | type | name | description | domain | direction | 
|-----|-----|-----|------------------------------------------|----------|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|------------| 
| 10 | | | accessors | INT | Accessors | Accessors | Size | -1 | 
| 145 | | | new_technical_debt | WORK_DUR | Added Technical Debt | Added technical debt | Maintainability | -1 | 
| 237 | | | afferent_coupling_average | FLOAT | Afferent Coupling (Average) | Shows the Afferent Coupling for a package. This is a count of the number of other packages that depend on the classes within this package. It is an indicator of the package's responsibility. | Complexity | -1 | 
| 238 | | | afferent_coupling_total | INT | Afferent Coupling (Total) | Shows the Afferent Coupling for a package. This is a count of the number of other packages that depend on the classes within this package. It is an indicator of the package's responsibility. | Complexity | -1 | 
| 96 | | | blocker_violations | INT | Blocker Issues | Blocker issues | Issues | -1 | 
| 45 | | | conditions_to_cover | INT | Branches to Cover | Branches to cover | Coverage | 0 | 
| 64 | | | new_it_conditions_to_cover | INT | Branches to Cover by IT on New Code | Branches to cover by Integration Tests on New Code | Coverage | 0 | 
| 46 | | | new_conditions_to_cover | INT | Branches to Cover on New Code | Branches to cover on New Code | Coverage | 0 | 
| 220 | | | bugs | INT | Bugs | Bugs | Reliability | -1 | 
| 151 | | | burned_budget | FLOAT | Burned budget | Management | 0 | FALSE | 
| 152 | | | business_value | FLOAT | Business value | Management | 1 | TRUE | 
| 26 | | | class_complexity_distribution | DISTRIB | Class Distribution / Complexity | Classes distribution /complexity | Complexity | 0 | 
| 5 | | | classes | INT | Classes | Classes | Size | -1 | 
| 218 | | | code_smells | INT | Code Smells | Code Smells | Maintainability | -1 | 
| 14 | | | comment_lines | INT | Comment Lines | Number of comment lines | Documentation | 1 | 
| 19 | | | commented_out_code_lines | INT | Commented-Out LOC | Commented lines of code | Documentation | -1 | 
| 15 | | | comment_lines_density | PERCENT | Comments (%) | Comments balanced by ncloc + comment lines | Documentation | 1 | 
| 147 | | | comment_lines_data | DATA | comment_lines_data | Documentation | 0 | FALSE | 
| 20 | | | complexity | INT | Complexity | Cyclomatic complexity | Complexity | -1 | 
| 23 | | | class_complexity | FLOAT | Complexity / Class | Complexity average by class | Complexity | -1 | 
| 21 | | | file_complexity | FLOAT | Complexity / File | Complexity average by file | Complexity | -1 | 
| 25 | | | function_complexity | FLOAT | Complexity / Function | Complexity average by function | Complexity | -1 | 
| 22 | | | complexity_in_classes | INT | Complexity in Classes | Cyclomatic complexity in classes | Complexity | -1 | 
| 24 | | | complexity_in_functions | INT | Complexity in Functions | Cyclomatic complexity in functions | Complexity | -1 | 
| 49 | | | branch_coverage | PERCENT | Condition Coverage | Condition coverage | Coverage | 1 | 
| 68 | | | new_it_branch_coverage | PERCENT | Condition Coverage by IT on New Code | Integration tests condition coverage of new/changed code | Coverage | 1 | 
| 50 | | | new_branch_coverage | PERCENT | Condition Coverage on New Code | Condition coverage of new/changed code | Coverage | 1 | 
| 52 | | | conditions_by_line | DATA | Conditions by Line | Conditions by line | Coverage | 0 | 
| 110 | | | confirmed_issues | INT | Confirmed Issues | Confirmed issues | Issues | -1 | 
| 36 | | | coverage | PERCENT | Coverage | Coverage by unit tests | Coverage | 1 | 
| 55 | | | new_it_coverage | PERCENT | Coverage by IT on New Code | Integration tests coverage of new/changed code | Coverage | 1 | 
| 44 | | | coverage_line_hits_data | DATA | Coverage Hits by Line | Coverage hits by line | Coverage | 0 | 
| 37 | | | new_coverage | PERCENT | Coverage on New Code | Coverage of new/changed code | Coverage | 1 | 
| 53 | | | covered_conditions_by_line | DATA | Covered Conditions by Line | Covered conditions by line | Coverage | 0 | 
| 97 | | | critical_violations | INT | Critical Issues | Critical issues | Issues | -1 | 
| 233 | | | last_commit_date | MILLISEC | Date of Last Commit | SCM | 0 | FALSE | 
| 7 | | | directories | INT | Directories | Directories | Size | -1 | 
| 89 | | | duplicated_blocks | INT | Duplicated Blocks | Duplicated blocks | Duplications | -1 | 
| 241 | | | new_duplicated_blocks | INT | Duplicated Blocks on New Code | Duplicated blocks on new code | Duplications | -1 | 
| 90 | | | duplicated_files | INT | Duplicated Files | Duplicated files | Duplications | -1 | 
| 88 | | | duplicated_lines | INT | Duplicated Lines | Duplicated lines | Duplications | -1 | 
| 91 | | | duplicated_lines_density | PERCENT | Duplicated Lines (%) | Duplicated lines balanced by statements | Duplications | -1 | 
| 240 | | | new_duplicated_lines | INT | Duplicated Lines on New Code | Duplicated Lines on New Code | Duplications | -1 | 
| 242 | | | new_duplicated_lines_density | PERCENT | Duplicated Lines on New Code (%) | Duplicated lines on new code balanced by statements | Duplications | -1 | 
| 92 | | | duplications_data | DATA | Duplication Details | Duplications details | Duplications | 0 | 
| 235 | | | efferent_coupling_average | FLOAT | Efferent Coupling (Average) | Shows the Efferent Coupling for a package. This is a count of the number of other packages that the classes in a package depend upon | and is an indicator of the package's independence. | Complexity | 
| 236 | | | efferent_coupling_total | INT | Efferent Coupling (Total) | Shows the Efferent Coupling for a package. This is a count of the number of other packages that the classes in a package depend upon | and is an indicator of the package's independence. | Complexity | 
| 225 | | | effort_to_reach_maintainability_rating_a | WORK_DUR | Effort to Reach Maintainability Rating A | Effort to reach maintainability rating A | Maintainability | -1 | 
| 232 | | | executable_lines_data | DATA | executable_lines_data | Coverage | 0 | FALSE | 
| 107 | | | false_positive_issues | INT | False Positive Issues | False positive issues | Issues | -1 | 
| 28 | | | file_complexity_distribution | DISTRIB | File Distribution / Complexity | Files distribution /complexity | Complexity | 0 | 
| 6 | | | files | INT | Files | Number of files | Size | -1 | 
| 27 | | | function_complexity_distribution | DISTRIB | Function Distribution / Complexity | Functions distribution /complexity | Complexity | 0 | 
| 9 | | | functions | INT | Functions | Functions | Size | -1 | 
| 2 | | | generated_lines | INT | Generated Lines | Number of generated lines | Size | -1 | 
| 4 | | | generated_ncloc | INT | Generated Lines of Code | Generated non Commenting Lines of Code | Size | -1 | 
| 100 | | | info_violations | INT | Info Issues | Info issues | Issues | -1 | 
| 95 | | | violations | INT | Issues | Issues | Issues | -1 | 
| 63 | | | it_conditions_to_cover | INT | IT Branches to Cover | Integration Tests conditions to cover | Coverage | 1 | 
| 67 | | | it_branch_coverage | PERCENT | IT Condition Coverage | Condition coverage by integration tests | Coverage | 1 | 
| 69 | | | it_conditions_by_line | DATA | IT Conditions by Line | IT conditions by line | Coverage | 0 | 
| 54 | | | it_coverage | PERCENT | IT Coverage | Integration tests coverage | Coverage | 1 | 
| 62 | | | it_coverage_line_hits_data | DATA | IT Coverage Hits by Line | Coverage hits by line by integration tests | Coverage | 0 | 
| 70 | | | it_covered_conditions_by_line | DATA | IT Covered Conditions by Line | IT covered conditions by line | Coverage | 0 | 
| 60 | | | it_line_coverage | PERCENT | IT Line Coverage | Line coverage by integration tests | Coverage | 1 | 
| 56 | | | it_lines_to_cover | INT | IT Lines to Cover | Lines to cover by Integration Tests | Coverage | 1 | 
| 65 | | | it_uncovered_conditions | INT | IT Uncovered Conditions | Uncovered conditions by integration tests | Coverage | -1 | 
| 58 | | | it_uncovered_lines | INT | IT Uncovered Lines | Uncovered lines by integration tests | Coverage | -1 | 
| 42 | | | line_coverage | PERCENT | Line Coverage | Line coverage | Coverage | 1 | 
| 61 | | | new_it_line_coverage | PERCENT | Line Coverage by IT on New Code | Integration tests line coverage of added/changed code | Coverage | 1 | 
| 43 | | | new_line_coverage | PERCENT | Line Coverage on New Code | Line coverage of added/changed code | Coverage | 1 | 
| 1 | | | lines | INT | Lines | Lines | Size | -1 | 
| 3 | | | ncloc | INT | Lines of Code | Non commenting lines of code | Size | -1 | 
| 154 | | | ncloc_language_distribution | DATA | Lines of Code Per Language | Non Commenting Lines of Code Distributed By Language | Size | -1 | 
| 239 | | | new_lines | INT | Lines on New Code | Non commenting lines on new code | Size | -1 | 
| 38 | | | lines_to_cover | INT | Lines to Cover | Lines to cover | Coverage | 1 | 
| 57 | | | new_it_lines_to_cover | INT | Lines to Cover by IT on New Code | Lines to cover on new code by integration tests | Coverage | -1 | 
| 39 | | | new_lines_to_cover | INT | Lines to Cover on New Code | Lines to cover on new code | Coverage | -1 | 
| 158 | | | sqale_rating | RATING | Maintainability Rating | A-to-E rating based on the technical debt ratio | Maintainability | -1 | 
| 98 | | | major_violations | INT | Major Issues | Major issues | Issues | -1 | 
| 99 | | | minor_violations | INT | Minor Issues | Minor issues | Issues | -1 | 
| 146 | | | ncloc_data | DATA | ncloc_data | Size | 0 | FALSE | 
| 102 | | | new_blocker_violations | INT | New Blocker Issues | New Blocker issues | Issues | -1 | 
| 221 | | | new_bugs | INT | New Bugs | New Bugs | Reliability | -1 | 
| 219 | | | new_code_smells | INT | New Code Smells | New Code Smells | Maintainability | -1 | 
| 103 | | | new_critical_violations | INT | New Critical Issues | New Critical issues | Issues | -1 | 
| 106 | | | new_info_violations | INT | New Info Issues | New Info issues | Issues | -1 | 
| 101 | | | new_violations | INT | New Issues | New issues | Issues | -1 | 
| 104 | | | new_major_violations | INT | New Major Issues | New Major issues | Issues | -1 | 
| 105 | | | new_minor_violations | INT | New Minor Issues | New Minor issues | Issues | -1 | 
| 223 | | | new_vulnerabilities | INT | New Vulnerabilities | New Vulnerabilities | Security | -1 | 
| 108 | | | open_issues | INT | Open Issues | Open issues | Issues | -1 | 
| 80 | | | overall_conditions_to_cover | INT | Overall Branches to Cover | Branches to cover by all tests | Coverage | 1 | 
| 81 | | | new_overall_conditions_to_cover | INT | Overall Branches to Cover on New Code | New branches to cover by all tests | Coverage | 0 | 
| 84 | | | overall_branch_coverage | PERCENT | Overall Condition Coverage | Condition coverage by all tests | Coverage | 1 | 
| 85 | | | new_overall_branch_coverage | PERCENT | Overall Condition Coverage on New Code | Condition coverage of new/changed code by all tests | Coverage | 1 | 
| 86 | | | overall_conditions_by_line | DATA | Overall Conditions by Line | Overall conditions by all tests and by line | Coverage | 0 | 
| 71 | | | overall_coverage | PERCENT | Overall Coverage | Overall test coverage | Coverage | 1 | 
| 79 | | | overall_coverage_line_hits_data | DATA | Overall Coverage Hits by Line | Coverage hits by all tests and by line | Coverage | 0 | 
| 72 | | | new_overall_coverage | PERCENT | Overall Coverage on New Code | Overall coverage of new/changed code | Coverage | 1 | 
