# Sistema de Registro de Notas

estudiantes = {}

def agregar_estudiante():
    nombre = input("Nombre del estudiante: ")
    nota = float(input("Nota: "))
    estudiantes[nombre] = nota
    print("Estudiante registrado correctamente.\n")

def mostrar_estudiantes():
    print("\n--- Lista de estudiantes ---")
    for nombre, nota in estudiantes.items():
        print(f"{nombre}: {nota}")
    print()

def menu():
    while True:
        print("1. Agregar estudiante")
        print("2. Mostrar estudiantes")
        print("3. Salir")

        opcion = input("Elige una opción: ")

        if opcion == "1":
            agregar_estudiante()
        elif opcion == "2":
            mostrar_estudiantes()
        elif opcion == "3":
            break
        else:
            print("Opción inválida\n")

menu()
