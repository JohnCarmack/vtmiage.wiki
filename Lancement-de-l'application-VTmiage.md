# Installation du projet
Il faudra en pré-requis avoir une base MySQL au nom de "vtmiage", et en identifiant : "root" et mot de passe : "root", ces informations sont modifiables dans le fichier app.js à la partie : 
```console

 
sequelize = new Sequelize('vtmiage', 'root', 'root', {
  dialect: "mysql", // or 'sqlite', 'postgres', 'mariadb'
  port:    3306, // or 5432 (for postgres)
});
```

Ensuite, il suffit de cloner ce dépôt sur votre machine locale, dans une console il suffit de se rendre dans le répértoire courant et taper :
```console
node app.js
``` 
Apparaitra alors 
```console
Express server listening on port 3000
Executing (default): SELECT 1+1 AS result
Connection has been established successfully.
``` 
Cela veut dire que tout se déroule sans erreurs, n'ayez craintes, la base de données et ses tables sont automatiquement créées.

