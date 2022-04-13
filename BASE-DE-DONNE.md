# La base de donne  en detail 




## ACCORDER UN ACCES A LA BASE DE DONNE 


A faire à la base de mon client mysql 
```Mysql

GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'root_password';
FLUSH PRIVILEGES;
```