About local database for this app. I use PostgreSQL (because assignment require :v)

It revolves around 3 main subjects: football players, clubs and coaches.

### ERD

![](https://github.com/betty2310/FOMATEM/blob/main/assets/erd.png?raw=true)


![](https://github.com/betty2310/FOMATEM/blob/main/assets/tables.png?raw=true)

### Get data

I use [synth](https://github.com/shuttle-hq/synth) to get data for my database. It auto generate data based on structure of mine. 
The hardest problem is Foreign key of each tables. I use simply number (`interger`) random, it should match.

Specifically:
+ Footballer: 112000 rows
+ Club: 4000 rows
+ Coach: 5000 rows
+ ....

### Football rating
