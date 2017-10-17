# Tutorials page

It's possible to use plugin in two mode: when you have only key section and when you have pair `(key, value)`.
It first case you can use only `total` aggregate function. See two examples below.


you need pair of values: `(key, value)` where you aggregare by `key` field my `value` by `stat` function, where `stat= current|min|max|total`.

Then you need to choose to progress type: "max value or shared value". 


## Max value example: Phones Battery charge

suppose you have dataset:

```
time, deviceName, batteryCharge
12231, iPhone 6s, 23.12
12232, iPhone 6s, 22.54
12234, Nexus 5, 12.32
12236, Nexus 5, 11.32
12250, iPhone 6s, 21.01
```

Here you can make pairs `(deviceName, batteryCharge)` and show current battery charge, selecting max value equals to 100.


## TODO:
- nice table for dataset and link to real csv
- add screendshots: query editor, options and render results
- shared value case (Votes & Rating)