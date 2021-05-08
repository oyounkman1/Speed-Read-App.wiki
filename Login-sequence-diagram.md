| Login Use-Case sequence |
| --- |
| login(Username, Password) |
| SQLInsert=formatSQLInsert(UserName, Password) |
| runQuery(SQLInsert) |
| Record = Database.runQuery(SQLInsert) |
| displayPage("ThankYou.html") |
![Login ](https://i.imgur.com/6vS7jXz.png)