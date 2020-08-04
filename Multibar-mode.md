To render data in multibar mode:
- add query **in Table format**, e.g.:

![image](https://user-images.githubusercontent.com/47055832/89303975-90f95b00-d675-11ea-9e9f-09a33d4c0023.png)

- go to Visualization tab and enable Multibar mode:

![image](https://user-images.githubusercontent.com/47055832/89299878-02cea600-d670-11ea-9a46-0d503488d1f7.png)

- select Key column (column which will be a title for each progressbar)

- select column which should be skipped (if it's necessary), e.g. if query returns Time column which you don't need

Caveats:
- colors for the progressbar parts are not configurable yet, there are only green, yellow and red
- it's not possible to skip multiple columns yet