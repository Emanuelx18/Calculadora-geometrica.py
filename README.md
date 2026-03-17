# Calculadora-geometrica.py
print("""
    =====================================
        BIENVENIDO A LA CALCULADORA
             GEOMETRICA
    =====================================

    FIGURAS 2D
    1. Triangulo
    2. Rectangulo
    3. Hexagono
    4. Rombo

    FIGURAS 3D
    5. Cilindro
    6. Esfera
    7. Cono
    8. Piramide

    9. Triangulo Rectangulo
    10. Salir
    """)

    opcion = int(input("Ingrese la figura que desea calcular: "))

    # ---------------- TRIANGULO ----------------
    if opcion == 1:

        print("""
        TRIANGULO
        1. Area
        2. Perimetro
        """)

        opt = int(input("Seleccione una opcion: "))

        if opt == 1:
            base = float(input("Ingrese la base: "))
            altura = float(input("Ingrese la altura: "))
            area = (base * altura) / 2
            print("El area del triangulo es:", area)

        elif opt == 2:
            lado1 = float(input("Ingrese lado 1: "))
            lado2 = float(input("Ingrese lado 2: "))
            lado3 = float(input("Ingrese lado 3: "))
            perimetro = lado1 + lado2 + lado3
            print("El perimetro del triangulo es:", perimetro)

        else:
            print("Opcion incorrecta")

    # ---------------- RECTANGULO ----------------
    elif opcion == 2:

        print("""
        RECTANGULO
        1. Area
        2. Perimetro
        """)

        opt = int(input("Seleccione una opcion: "))

        if opt == 1:
            base = float(input("Ingrese la base: "))
            altura = float(input("Ingrese la altura: "))
            area = base * altura
            print("El area del rectangulo es:", area)

        elif opt == 2:
            base = float(input("Ingrese la base: "))
            altura = float(input("Ingrese la altura: "))
            perimetro = 2 * (base + altura)
            print("El perimetro del rectangulo es:", perimetro)

        else:
            print("Opcion incorrecta")

    # ---------------- HEXAGONO ----------------
    elif opcion == 3:

        print("""
        HEXAGONO
        1. Area
        2. Perimetro
        """)

        opt = int(input("Seleccione una opcion: "))

        if opt == 1:
            lado = float(input("Ingrese el lado: "))
            apotema = float(input("Ingrese la apotema: "))
            perimetro = lado * 6
            area = (perimetro * apotema) / 2
            print("El area del hexagono es:", area)

        elif opt == 2:
            lado = float(input("Ingrese el lado: "))
            perimetro = lado * 6
            print("El perimetro del hexagono es:", perimetro)

        else:
            print("Opcion incorrecta")

    # ---------------- ROMBO ----------------
    elif opcion == 4:

        print("""
        ROMBO
        1. Area
        2. Perimetro
        """)

        opt = int(input("Seleccione una opcion: "))

        if opt == 1:
            D = float(input("Ingrese diagonal mayor: "))
            d = float(input("Ingrese diagonal menor: "))
            area = (D * d) / 2
            print("El area del rombo es:", area)

        elif opt == 2:
            lado = float(input("Ingrese el lado: "))
            perimetro = lado * 4
            print("El perimetro del rombo es:", perimetro)

        else:
            print("Opcion incorrecta")

    # ---------------- CILINDRO ----------------
    elif opcion == 5:

        print("""
        CILINDRO
        1. Volumen
        """)

        opt = int(input("Seleccione una opcion: "))

        if opt == 1:
            radio = float(input("Ingrese el radio: "))
            altura = float(input("Ingrese la altura: "))
            pi = 3.1416
            volumen = pi * radio * radio * altura
            print("El volumen del cilindro es:", volumen)

        else:
            print("Opcion incorrecta")

    # ---------------- ESFERA ----------------
    elif opcion == 6:

        print("""
        ESFERA
        1. Volumen
        """)

        opt = int(input("Seleccione una opcion: "))

        if opt == 1:
            radio = float(input("Ingrese el radio: "))
            pi = 3.1416
            volumen = (4 * pi * radio**3) / 3
            print("El volumen de la esfera es:", volumen)

        else:
            print("Opcion incorrecta")

    # ---------------- CONO ----------------
    elif opcion == 7:

        print("""
        CONO
        1. Volumen
        """)

        opt = int(input("Seleccione una opcion: "))

        if opt == 1:
            radio = float(input("Ingrese el radio: "))
            altura = float(input("Ingrese la altura: "))
            pi = 3.1416
            volumen = (pi * radio * radio * altura) / 3
            print("El volumen del cono es:", volumen)

        else:
            print("Opcion incorrecta")

    # ---------------- PIRAMIDE ----------------
    elif opcion == 8:

        print("""
        PIRAMIDE
        1. Volumen
        """)

        opt = int(input("Seleccione una opcion: "))

        if opt == 1:
            base = float(input("Ingrese el area de la base: "))
            altura = float(input("Ingrese la altura: "))
            volumen = (base * altura) / 3
            print("El volumen de la piramide es:", volumen)

        else:
            print("Opcion incorrecta")

    # ---------------- TRIANGULO RECTANGULO ----------------
    elif opcion == 9:

        print("""
        TRIANGULO RECTANGULO
        1. Calcular Hipotenusa
        """)

        opt = int(input("Seleccione una opcion: "))

        if opt == 1:
            a = float(input("Ingrese el cateto A: "))
            b = float(input("Ingrese el cateto B: "))
            hipotenusa = (a*2 + b2) * 0.5
            print("La hipotenusa es:", hipotenusa)

        else:
            print("Opcion incorrecta")

    # ---------------- SALIR ----------------
    elif opcion == 10:
        print("Gracias por usar la calculadora geometrica")
        break

    else:
        print("Opcion invalida, intente nuevamente")
