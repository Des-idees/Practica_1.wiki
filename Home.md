
print("")
print("------FUNCIONES------")
print("")

print("---Menu Operaciones Basicas---")
print("==============================")
print(" 1.-Sumar Valores       ")
print(" 2.-Restar Valores      ")
print(" 3.-Multiplicar Valores ")
print(" 4.-Dividir Valores     ")
print("")

Opc = int(input("Ingrese Opción (1-4): "))
print("")

Val1 = int(input("Ingrese Valor 1: "))
Val2 = int(input("Ingrese Valor 2: "))

def MostrarDatos():
    print("")
    print("---DATOS---")
    print("-----------")
    print(f"Operación   : {Operación}")
    print(f"Valor 1     : {Val1}")
    print(f"Valor 2     : {Val2}")
    print(f"Resultado   : {Resul}")
    print("-----------")

if (Opc == 1):
    Operación = ("Ud. Selecciono Sumar")
    Resul = (Val1 + Val2)
    MostrarDatos();

if (Opc == 2):
    Operación = ("Ud. Selecciono Restar")
    Resul = (Val1 - Val2)
    MostrarDatos();

if (Opc == 3):
    Operación = ("Ud. Selecciono Multiplicar")
    Resul = (Val1 * Val2)
    MostrarDatos();

if (Opc == 4):
    Operación = ("Ud. Selecciono Dividir")
    Resul = (Val1 / Val2)
    MostrarDatos();