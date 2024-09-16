Documented on 16-09-2024<br>

PS C:\Users\u> docker ps<br>

CONTAINER ID   IMAGE<br>                       COMMAND<br>                    CREATED<br>        STATUS<br>       PORTS<br>                     NAMES<br>
92caed877f57<br>   postgres:13.16-alpine3.20<br>   "docker-entrypoint.s…"<br>   47 hours ago<br>   Up 2 hours<br>   0.0.0.0:15432->5432/tcp<br>   tiju-postgres<br>

PS C:\Users\u> docker exec -it tiju-postgres bash<br>
92caed877f57:/# psql -U postgres<br>
psql (13.16)<br>
Type "help" for help.<br>

postgres=# select * from users;<br>
 id <br>| username<br> | password<br> |   role<br>
----+----------+----------+-----------<br>
  1<br> | varghese<br>| Tiju@25! <br>| SuperUser<br>
  2<br> | manoj <br>  | 12345   <br> | SuperUser<br>
  3<br>| test <br>    | 12345   <br> | TestUser<br>
(3 rows)

postgres=#