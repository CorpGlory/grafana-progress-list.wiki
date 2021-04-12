# Installation

Installing instruction is [here](https://github.com/CorpGlory/grafana-progress-list/wiki/Installation)

# Tutorials

Plugin supporting two modes: 
1. when you have only 'key' section 
2. when you have pair `(key, value)`.
In the first case, you can use only `total` aggregate function. 
To debug responses from datasources, you could use https://grafana.com/docs/grafana/latest/panels/visualizations/table/ , which looks like this project somehow :)

## Violations Rating

### Dataset

Let's make a subset based on https://catalog.data.gov/dataset/traffic-violations-56dda. Here we are interested in timestamp and violation type: 

| date  | violationType |
| ------------- | ------------- |
| 2017-06-10T13:49:30.570Z | Warning |
| 2017-06-10T13:49:31.766Z | Citation |
| ... | ... |

### Query 

<img src="https://github.com/CorpGlory/grafana-progress-list/blob/master/docs/tut_violations_query.png">

There is only one field to select: `violationType`.

### Options

<img src="https://github.com/CorpGlory/grafana-progress-list/blob/master/docs/tut_violations_options.png">

In this case we have data in format `(time, violationType)` . There is no associated value to the timestamp. 

**Mapping**

* `Stat` = `current` - only `total` aggregation function is available for such case (keys without values)
* `Progress type` = `shared` means that progress of each item would be equal to `myTotal / allTotal`

**Sorting**

* `Type` = `decreasing` as to show biggest value to the top

**Value Labels**

* `Type` = `absolute` to show absolute value on the right of progress item

**Coloring**

* `Type` = `key mapping` to determine how each key should look like



### Result

<img src="https://github.com/CorpGlory/grafana-progress-list/blob/master/docs/tut_violations_result.png">

## Phones Battery charge example

### Dataset

Suppose you have dataset if format:

| date  | name | charge |
| ------------- | ------------- | ------------- |
| 2017-06-10T13:49:30.570Z | HTC U11 | 48.77417982668406 |
| 2017-06-10T13:49:31.766Z | iPhone 7 | 67.97330090041439 |
| 2017-06-10T13:49:33.344Z | Honor 9 | 77.34158163607665 |
| 2017-06-10T13:49:35.023Z | OnePlus 5 | 12.135238055164521 |
| 2017-06-10T13:49:36.949Z | Honor 9 | 77.36015413279071 |
| 2017-06-10T13:49:38.743Z | Samsung Galaxy S8 | 20.12525352504455 |
| 2017-06-10T13:49:40.517Z | iPhone 7 | 67.91366914595524 |
| 2017-06-10T13:49:42.192Z | Honor 9 | 77.3848857242402 |
| 2017-06-10T13:49:43.704Z | Samsung Galaxy S8 | 20.05863769968002 |
| ... | ... | ... |

Here you can make pairs `(name, charge)` and show current battery charge, selecting max value equals to 100.
The data is auto-generated. 

If you visualise this data with standard Grafana Graph panel, you would get something like this
<img src="https://github.com/CorpGlory/grafana-progress-list/blob/master/docs/tut_bat_graph.png">

### Query

Now you can create a new Progress List Panel with query like this

<img src="https://github.com/CorpGlory/grafana-progress-list/blob/master/docs/tut_bat_query.png">

Pay attention to fields section where `name` and `charge` are selected.

### Options

<img src="https://github.com/CorpGlory/grafana-progress-list/blob/master/docs/tut_bat_options.png">

Where 

**Mapping**

* `Stat` = `current` - to show current charge of each phone
* `Progress Type` = `max value` and `Max Value` = `100` - each value is percentage to maximum value: `100`

**Value Labels**
* `Type` = `percentage` - we are showing how many percent the value is from `Max Value`. 
* `Postfix` = ` %` - percentage sign in the end

**Coloring**
* `Type` = `thresholds` - to show red when charge is low , etc..
* `Thresholds` and `colours` is the standard way to make colour thresholds. 

**Tooltip**

* all series - tooltip will show current values of all series and highlight a serie that is under cursor
![image](https://user-images.githubusercontent.com/5675912/69138739-42e4fd00-0ad0-11ea-9cf2-a39f64624c8f.png)
* single - tooltip will show only value of a serie that is under cursor
![image](https://user-images.githubusercontent.com/5675912/69138783-5b551780-0ad0-11ea-8c12-abce9e5ef933.png)


### Result 

<img src="https://github.com/CorpGlory/grafana-progress-list/blob/master/docs/tut_bat_result.png">

## Roles count example

### Dataset

Suppose you have dataset in table format:

![image](https://user-images.githubusercontent.com/39257464/112060005-ad4af900-8b6d-11eb-97e1-b80322b24ab0.png)

### Query

Now you can create a new Progress List Panel with query like this

![image](https://user-images.githubusercontent.com/39257464/112060336-1af72500-8b6e-11eb-84cb-17d26fe3da6d.png)

### Options

You will get something like this with default options

![image](https://user-images.githubusercontent.com/39257464/112061999-5bf03900-8b70-11eb-9ef9-199d3efebced.png)

Now you can customize your Progress List panel using options

**Columns**

![image](https://user-images.githubusercontent.com/39257464/112063045-da010f80-8b71-11eb-8a1a-77efd4f0c25c.png)

* `Key column` - select the key column for mapping values
* `Skip columns` - to remove columns from mapping

![image](https://user-images.githubusercontent.com/39257464/112063166-087eea80-8b72-11eb-9292-06f0c81f049b.png)

**Tooltip**

![image](https://user-images.githubusercontent.com/39257464/114361276-9e5cd280-9b7e-11eb-8665-24591568c37a.png)

* all series - tooltip will show current values of all series and highlight a serie that is under cursor
![image](https://user-images.githubusercontent.com/39257464/112063301-3c5a1000-8b72-11eb-93b4-949f6e440f8b.png)
* single - tooltip will show only value of a serie that is under cursor
![image](https://user-images.githubusercontent.com/39257464/112063348-54ca2a80-8b72-11eb-81b7-aa0c224de95c.png)

**Appearance**

![image](https://user-images.githubusercontent.com/39257464/112063803-05d0c500-8b73-11eb-8dbc-05841306a6f4.png)

* `Sorting` - sort progress bars in ascending or descending order
* `Limit` - limit the number of displayed progress bars to prevent panel freezing (50 by default)

![image](https://user-images.githubusercontent.com/39257464/112064161-98716400-8b73-11eb-98cc-f2f9681d8478.png)

**Value Labels**

![image](https://user-images.githubusercontent.com/39257464/114361709-1f1bce80-9b7f-11eb-8ecf-89c535358fd3.png)

* `Type` - `absolute` or `percentage` values formats. We are showing how many percent the value is from maximum in `percetange` type.
* `Prefix` - symbols before value label
* `Postfix` - symbols after value label (` %` - sign is default for `percetange` value type)
* `Size` - Value label font-size in pixels (14px by default)
* `Decimals` - to set decimal precision
* `Null Value` - override `null` values in data

![image](https://user-images.githubusercontent.com/39257464/114361842-51c5c700-9b7f-11eb-8267-6f62d798d927.png)

**Key Labels**

* `Title Type` - `Separate title line` or `inline` formats to display bar and labels (`Separate` by default)
* `Size` - Label font-size in pixels (14px by default)

![image](https://user-images.githubusercontent.com/39257464/112065421-a7591600-8b75-11eb-8ef5-679f30b2e73f.png)

* `Title Type` - `Separate title line` or `inline` formats to display bar and labels (`Separate` by default)
* `Size` - Label font-size in pixels (14px by default)
* `Alias` - a way to rewrite label. Use `$__key` variable to access the original title. You can use HTML here.

![image](https://user-images.githubusercontent.com/39257464/112065488-c22b8a80-8b75-11eb-97b0-36154651a815.png)

**Coloring**

![image](https://user-images.githubusercontent.com/39257464/114367091-c2bbad80-9b84-11eb-82cb-da6942ca213a.png)

* `Opacity` - set bars opacity (0.5 by default)
* `Type` = `pallete` to set bars colors by build-in Grafana pallete
* `Type` = `thresholds` to define two threshold values. <25 = Red, 25:60 = Orange, >60 = Green

![image](https://user-images.githubusercontent.com/39257464/114370302-ff3cd880-9b87-11eb-9e7a-b749180d13f2.png)
![image](https://user-images.githubusercontent.com/39257464/114371008-c0f3e900-9b88-11eb-8206-2aa05d1bfef3.png)

* `Type` = `key mapping` to determine how each key should look like

![image](https://user-images.githubusercontent.com/39257464/114370664-65c1f680-9b88-11eb-82af-28577106feae.png)
![image](https://user-images.githubusercontent.com/39257464/114370788-8722e280-9b88-11eb-9469-48e9811008a7.png)
