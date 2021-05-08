| Register Use-Case| 
| --- |   
| Register(Email, Username, Password, VerifyPassword) | 
|SQLInsert=formatSQLInsert(Email, Username, Password, VerifyPassword)|
| Success=Database.runQuery(SQLInsert) |
| UserInterface.displayPage("ThankYou.html") |
![Register](https://i.imgur.com/ACqShWU.png)