# ejemplo-evaluacion.-base.de.datos

alter session set "_ORACLE_SCRIPT"=true;

-- USER SQL
CREATE USER "CLASE" IDENTIFIED BY "clase"  
DEFAULT TABLESPACE "USERS"
TEMPORARY TABLESPACE "TEMP";

-- QUOTAS
ALTER USER "CLASE" QUOTA UNLIMITED ON "USERS";

-- ROLES
GRANT "CONNECT" TO "CLASE" ;
GRANT "RESOURCE" TO "CLASE" ;
ALTER USER "CLASE" DEFAULT ROLE "CONNECT","RESOURCE";



CREATE TABLE AUTOR (cod_autor number PRIMARY KEY, nombre_autor varchar2 (50) not null, 
fecha_nacimiento date, nacionalidad varchar2 (30));


CREATE TABLE LIBRO (cod_libro number primary key, titulo varchar2 (70) not null, 
id_autor number, año number, nom_editorial varchar2(40), precio number, copias int,  
FOREIGN KEY (id_autor) REFERENCES autor(cod_autor));

create table socio(numero int primary key, nombre varchar2(30), apellido varchar2(30), direccion varchar2(50), fecha_nacimiento date, genero varchar2(15), telefono varchar2(10));

create table empleado(num_emp int primary key, nombre varchar2(40), apellido varchar2(40), salario int,cod_jefe int); 

create table prestamo (codigo int primary key, numero int,  fecha date, num_emp int, foreign key(numero) references socio(numero),
foreign key(num_emp) references empleado(num_emp));

create table detalle_prestamo(codigo int, cod_libro number, foreign key(codigo) references prestamo(codigo),foreign key(cod_libro) references libro(cod_libro)); 




insert into autor values(10,'alejandro dumas','10/10/1802','francesa');
insert into autor values(12,'ruben dario','02/12/1867','nicaraguense');
insert into autor values(11,'mark twain','11/06/1835','estadounidense');
insert into autor values(13,'victor hugo','04/10/1802','francesa');
insert into autor values(14,'Miguel de Cervantes','08/03/1878','Española');


insert into libro values(102,'los tres mosqueteros',10,2003,'altazor',15700, 15);
insert into libro values(101,'el conde de montecristo',10,2004,'antares',12500, 10);
insert into libro values(103,'las aventuras de tom sawyer',11,2002,'contrapunto',17800,20);
insert into libro values (104,'caballo de troya 1', null, 2000, 'antares', 20000,20);

insert into socio values(111122, 'Mario', 'Gómez', 'los alerces 456', '01/10/1985', 'masculino', '226554545');
insert into socio values(111133, 'Tatiana', 'Campos', 'filadefia 5545', '10/05/1990', 'femenino', '223446787');
insert into socio values(111144, 'Sergio', 'Vera', 'constantino 445', '01/12/1998', 'masculino', '226665550');
insert into socio values(111155, 'Pamela', 'Toro', 'calle tres 999', '10/01/1987', 'femenino', '226723456');

insert into empleado values(5555545,'Guillermo', 'Peña', 450000, 5555550);
insert into empleado values(5555550,'Luis', 'López',655000, null);
insert into empleado values(5555555,'Ana', 'Morales',390000 ,5555550);
insert into empleado values(5555560,'Maria','Valdes',410000 ,5555555);
insert into empleado values(5555565,'Teresa','Valdivia',405000,5555555);

insert into prestamo values(10000, 111122, '28/03/2016',5555545);
insert into prestamo values(10001, 111122, '25/03/2016',5555545);
insert into prestamo values(10002, 111144, '28/03/2016',5555560);
insert into prestamo values(10003, 111133, '26/03/2016',5555565);
insert into prestamo values(10004, 111133, '28/03/2016',null);
insert into prestamo values(10005, 111144, '28/03/2016',5555555);


insert into detalle_prestamo values(10000, 102);
insert into detalle_prestamo values(10000, 101); 
insert into detalle_prestamo values(10001, 103);
insert into detalle_prestamo values(10002, 101); 
insert into detalle_prestamo values(10002, 103);
insert into detalle_prestamo values(10003, 101);



 PL/SQL
---------------------------------
PROCEDIMIENTOS ALMACENADOS
--------------------------

Ejemplo 1(Salida 1 fila y con parámetro)
Procedimiento almacenado que muestra la cantidad de libros escritos por un determinado autor 
 
create or replace procedure pr_cantidad_libros(p_nombre_autor varchar2)
is
v_cuenta int;
begin 
select count(cod_libro) into v_cuenta
from libro inner join autor on id_autor= cod_autor
where nombre_autor=p_nombre_autor;
dbms_output.put_line('Autor: '|| p_nombre_autor);
dbms_output.put_line('Cantidad de libros: '|| v_cuenta);

end;

--llamada al procedimiento
exec pr_cantidad_libros('alejandro dumas');



Ejemplo 2(Salida 1 fila y con parámetro)
Procedimiento almacenado que muestra la cantidad de socios por genero que han realizado prestamos

create or replace procedure pr_cantidad_socios(p_genero varchar2)
is
v_cuenta int;
begin
select count(numero) into v_cuenta
from socio 
where numero in(select numero from prestamo) and genero = p_genero;
dbms_output.put_line('Genero: '|| p_genero);
dbms_output.put_line('Cantidad de prestamos: '|| v_cuenta);
end;

--llamada al procedimiento
exec pr_cantidad_socios('femenino');
exec pr_cantidad_socios('masculino');
select * from socio;


Ejemplo 3(Actualización y salida 1 fila con parámetro)
Procedimiento almacenado que actualiza los precios de los libros sumando un valor determinado a los libros con un determinado número de copias , luego muestra el promedio de los precios actualizados

create or replace procedure pr_actualizacion (p_copias int, p_valor int)
is
v_prom int;
begin
update libro 
set precio= precio + p_valor
where copias = p_copias;
select trunc(avg(precio)) into v_prom
from libro
where copias = p_copias;
--ahora la salida
dbms_output.put_line('Promedio Precios Actualizados: '|| v_prom);
end;

--llamada al procedimiento
exec pr_actualizacion(2500, 20);
--miramos la tabla
select * from libro;



Ejemplo4 (salida 1 fila sin parámetro)
Procedimiento almacenado que muestra el promedio de las edades de los socios que han realizado prestamos 

create or replace procedure pr_prom_edades
is
v_prom int;
begin
select trunc(avg((sysdate - fecha_nacimiento)/365)) into v_prom
from socio
where numero in (select numero from prestamo);
dbms_output.put_line('Prestamo edades socios con prestamos: '|| v_prom);
end;

--llamada al procedimiento +esta no tiene parameros
exec pr_prom_edades;


Ejemplo5 (mostrar información sin parámetro)
Procedimiento almacenado que muestra la cantidad de socios con prestamos, 
la cantidad de empleados con prestamos y la cantidad de libros prestados

+no tiene parametro pero tiene tres variables
create or replace procedure pr_info 
is
v_cant_socios int;
v_cant_empleados int;
v_cant_libros int;
begin
select count(*) int v_cant_socios
from socio natural inner join prestamo;
select count(*) int v_cant_empleados
from empleado natural inner join prestamo;
select count(*) int v_cant_libros
from libro natural inner join detalle_prestamo;
dbms_output.put_line('Informacion prestamos: ');
dbms_output.put_line('-----------------------');
dbms_output.put_line('Cantidad de socios con prestamos: '|| v_cant_socios);
dbms_output.put_line('Cantidad de empleados con prestamos: '|| v_cant_empleados);
dbms_output.put_line('Cantidad de libros con prestamos: '|| v_cant_libros);
end;
