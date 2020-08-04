To render data in multibar mode you need:
 1. Add a query **in Table format**, e.g.:

![image](https://user-images.githubusercontent.com/47055832/89303975-90f95b00-d675-11ea-9e9f-09a33d4c0023.png)

 2. Go to **Visualization tab** and enable **Multibar mode**:

![image](https://user-images.githubusercontent.com/47055832/89299878-02cea600-d670-11ea-9a46-0d503488d1f7.png)

 - select **Key column** (Column with the title for each progressbar)
 - select **Skip column** (Column which should be skipped (if it's necessary), e.g. if query returns the **Time** column which you don't need)

**Caveats:**
- Colors for progressbar parts are not configurable yet: there are only green, yellow and red.
- Not possible to skip multiple columns, yet.