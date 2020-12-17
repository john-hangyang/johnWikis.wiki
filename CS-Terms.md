# CS Terms
This term wiki is to help me to refresh the knowledges in the IT industry and Computer Science.

# <div id="ORM">ORM (Object-Relational Mapping)</div>
This is a technique that lets you query and manipulate data from a database using an object-oriented paradigm. When talking about ORM, most people are referring to a library that implements the Object-Relational Mapping technique.
An ORM library is a completely ordinary library written in your language of choice that encapsulates the code needed to manipulate the data, so you don't use SQL anymore; you interact directly with an object in the same language you are using.
Pseudo Code
    food_list = new List();
    sql = "SELECT food FROM market WHERE client = "abc";
    data = query(sql);
    while (row = data.next()){...}
With an ORM library, it would look like this:
    food_list = FoodTable.query(client="abc");
## Pros and Cons
* Use ORM saves a lot of time because:
    * DRY: you write your data model in only one place, and it's easier to update, maintain, and reuse the code
    * A lot of stuff is done automatically, from database handling to [i18n](https://en.wikipedia.org/wiki/Internationalization_and_localization)
    * It forces you to write MVC code, which, in the end, makes your code a little cleaner
    * You don't have to write poorly-formed SQL
    * Sanitizing; using prepared statements or transactions are as easy as calling a method
* Use an ORM library is more flexible because:
    * It fits in your natural way of coding
    * It abstracts the DB system, so you can change it whenever you want
    * The model is weakly bound to the rest of the application, so you can change it or use it anywhere else
    * It lets you use OOP goodness like data inheritance without a headache
* But ORM could:
    * You have to learn it, it's not a lightweight tool;
    * You have to set it up
    * Performance is ok for usual queries, but a SQL master will always do better with his own SQL for big project
    * It abstracts the DB. It could be a trap for new learners to write very greedy statements, like a heavy hit in a for loop.
Do not try to write your own ORM, unless you are trying to learn something. Use these existing frameworks:
* Java: Hibernate
* PHP: Propel or Doctrine = Symfony
* Python: Django or SQLAlchemy
* C#: NHibernate or Entity Framework
