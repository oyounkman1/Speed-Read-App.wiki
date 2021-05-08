| User Upload Document Diagram |
| --- |
| login(Username, Password) |
| SQLInsert=formatSQLInsert(UserName, Password) |
| runQuery(SQLInsert) |
| userInputData(data) |
| SQLInsert(userInputData) |
| Record = Database.runQuery(SQLInsert) |
| displayPage("ThankYou.html") |
![User Upload Document Diagram](https://i.imgur.com/dVfa4xg.png)