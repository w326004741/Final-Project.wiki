## Overall Architecture:

1. **C#**

2. A total of 10 pages: **MainPage, FunctionPage, NotePage, UpdatePage, Monday-Friday Page, row_Course**.

3. **SQLite Database**

## Partial architecture：

1. The MainPage are included: **Sign Up** and **Sign In**.
![MainPage](https://github.com/w326004741/Final-Project/blob/master/User%20Guide-MainPage.png?raw=true)

2. The FunctionPage are included: **Watch Timetable, Make Notes, Update Information and Home.**
![FunctionPage](https://github.com/w326004741/Final-Project/blob/master/User%20Guide-FunctionPage.png?raw=true)

## Solution:

1. Connect to the SQLite database and create tables in the database：**UserInfo.db3, Note.db3**.

2. Insert the required stored data in the tables： **UserInfo.db3**: Id, UserName, Password, Major.  **Note.db3**: Id, Details, Time.  

3. The output types are **Int** and **String**.

4. Connect the database table to the desired function page.
