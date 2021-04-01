## Examples of commands (in the GUI Interface)
`create database test`<br>
`show databases`<br>
`use test`<br>

`create table person(firstname,lastname)`<br>
`show tables`<br>
`alter table person add column tel`<br>
`alter table person modify column tel telephone`<br>
`show columns from person`<br>
`alter table person drop column telephone`<br>

`insert into person value(frank,lucas)`<br>
`insert into person value(martin,scorsese)`<br>
`insert into person value(ridley,scott)`<br>
`update tab1 set firstname='george' where lastname='lucas'`<br>
`delete from person where lastname='scott'`<br>

`select * from person where lastname='lucas'`<br>
`drop table person`<br>
`drop database test`<br>
