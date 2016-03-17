Una base de datos de Pireal es un archivo `.pdb` con la siguiente sintáxis:

    @nombre_relacion:nombre_campo1,nombre_campo2,...,nombre_campon
    campo1, campo2, campo3,...., campon

Es importante que en los nombres de campos no haya espacios después de la coma

Ejemplo completo:

    @alumnos:matricula,nombre,apellido,edad
    1033,Gabriel,Acosta,25
    0983,Rodrigo,Torres,19
    1149,Flavio,Sacaba,21

    @materia:matricula,nombre_materia
    1033,Base de Datos
    0983,Programación II
    1033,Programación II
    1149,Programación II
    1149,Base de Datos