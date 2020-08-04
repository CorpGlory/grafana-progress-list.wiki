To render data in multibar mode you need:
 1. Add a query **in Table format**, e.g.:

![image](https://user-images.githubusercontent.com/66464000/89312307-2dc4f400-d688-11ea-8ca3-3f83a79b32c7.png)

 2. Go to **Visualization tab** and enable **Multibar mode**:

![image](https://user-images.githubusercontent.com/47055832/89299878-02cea600-d670-11ea-9a46-0d503488d1f7.png)

 - select **Key column** (Column with the title for each progressbar)
 - select **Skip column** (Column which should be skipped (if it's necessary), e.g. if query returns the **Time** column which you don't need)

**Caveats:**
- Colors for progressbar parts are not configurable yet: there are only green, yellow and red.
- Not possible to skip multiple columns, yet.

Example:
![image](https://user-images.githubusercontent.com/47055832/89299829-f0546c80-d66f-11ea-8f81-a47044d31920.png)