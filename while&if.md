
# MIENTRAS / WHILE



**Algoritmo** ValidarEdad 
    Definir edad como entero

    edad <- -1

    Mientras edad < 0 o edad > 120 Hacer
        Escribir "Ingresa tu edad (0-120)"
        Leer edad


        Si edad < 0 o edad > 120 Entonces
            Escribir "edad Inválida. Intenta nuevamente."
        FinSi
    FinMientras

    "Escribir "edad válida registrada: ", edad
**FinAlgoritmo**



# FOR

 **Algoritmo** ContradorUnoADiez
    Definir i como Entero

    Para i <- 1 Hasta 10 con paso 2 Hacer
        Escribir "Número: ". i
    FinPara
**FinAlgoritmo**


# TABLA DE MULTIPLICAR

**Algoritmo** tablademultiplicar
    Definir x, i como entero 


    Mientras x <= 0 Hacer
        Escribir "Escoja mayor a 0"
        Leer x

        si x < 0 Entonces
            Escribir "Valor inválido, Ingrese otro número"
        Sino
            Para i <- 1 hasta 10 Hacer
                Escribir x*i
            FinPara
        FinSI
    FinMientras


**FinAlgoritmo**
