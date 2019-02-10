1. get the most recent code from branch DatabaseEER

2. Open your local MySQL, for example MAMP

3. Open a browser, paste http://localhost:8081/phpMyAdmin/index.php and hit enter

4. Create a new DB named "Cinderella". Click the new bottom, enter "Cinderella" as database name, and choose "utf8_general_ci" for Collation.

5. Click create bottom

6. Go back to the code we just download

7. Find JAVA class MySQLTableCreation under package com.cinderella.dao.mysql

8. Run it as JAVA Application

9. Should see the same log as below:
  "Connecting to jdbc:mysql://localhost:3306/cinderella?user=*****&password=******&autoReconnect=true&serverTimezone=UTC
   Import done successfully"

10. Done. See the new database in localhost:8081
