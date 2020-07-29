# Bitácora

Se hace un rápido repaso de lo visto en la clase anterior y se continúa con las demás operaciones básicas en una base de datos. Se termina este tema

# Apuntes de clase


SELECT <attribute list> (las tuplas que se quieren)

FROM <table list> (de cuál tabla los quiere)

WHERE <condition> (específicamente lo que coincida con los valores dichos acá)


SELECT EMPLEADO.Nombre, EMPLEADO.Apellido, HIJO.Nombre, HIJO.Apellido
FROM EMPLEADO,HIJO
WHERE EMPLEADO.IDEmpleado = HIJO.IDEmpleado AND EMPLEADO.IDEmpleado = 20

___________

INSERT INTO EMPLEADO
('Edad','Nombre','FechaNac','Dirección')
VALUES
('20','Diego Noguera','XX/XX/XXXX','srd')
('30','Diego Noguera','XX/XX/XXXX','Dirección')
('40','Diego Noguera','XX/XX/XXXX','Dirección')

DELETE FROM EMPLEADO
WHERE Edad >= 30



UPDATE EMPLEADO
SET Nombre = 'Pedro'
    Edad =25
WHERE IDEmpleado IN 35 (otra opción es (35,8,...) cuando hay demasiados OR)