Diagrama Entidad-Relación de la base de datos para la aplicación iCard:

![icard-ER-Diagram](https://user-images.githubusercontent.com/33851978/235258136-4d44712e-faf8-450e-9585-3526425f0fa4.jpeg)

Las siguientes instrucciones están dadas para la herramienta de administración de bases de datos DBeaver, la cual tiene una versión gratuíta muy completa para muchos motores de bases de datos SQL, NoSQL y demás. (https://dbeaver.com/docs/wiki/)

1. Se crea una conexión a la base de datos existente, o se crea una base de datos en una conexión.
> En este caso, la base de datos es para SQLite, y se toma del repositorio https://github.com/xAgustin93/icard-django, es el archivo db.sqlite3: 
![image](https://user-images.githubusercontent.com/33851978/235259183-d083fcfe-e6c3-4b4d-a47f-84464a8e5012.png)
![image](https://user-images.githubusercontent.com/33851978/235259305-8b68f1ea-3152-48fa-a297-1ef0274eaccf.png)

2. Se abre la conexión que se acaba de crear, en este caso es directamente a la base de datos, db.sqlite3
3. Se selecciona con el botón derecho el ícono de las tablas >>> Ver Tablas.
4. Pestaña Diagrama ER. (Normalmente el diagrama generado es ininteligible, es recomendable reorganizar las tablas para visualizar mejor el diagrama.
5. Se puede exportar el archivo a una imagen, guardar el archivo del diagrama en sí, etc.