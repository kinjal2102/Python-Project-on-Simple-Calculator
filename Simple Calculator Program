import math

history = []

def show_menu():
    print("\n===== SIMPLE CALCULATOR =====")
    print("1.  Addition")
    print("2.  Subtraction")
    print("3.  Multiplication")
    print("4.  Division")
    print("5.  Modulus")
    print("6.  Sine")
    print("7.  Cosine")
    print("8.  Tangent")
    print("9.  Cosecant")
    print("10. Secant")
    print("11. Cotangent")
    print("12. Square root")
    print("13. Square")
    print("14. Show history")
    print("15. Clear history")
    print("16. Exit")

while True:
    show_menu()
    choice = input("Enter your choice (1-16): ")

    try:
        # Two-number operations
        if choice in ["1", "2", "3", "4", "5"]:
            a = float(input("Enter first number: "))
            b = float(input("Enter second number: "))

            if choice == "1":
                result = a + b
                text = f"{a} + {b} = {result}"
            elif choice == "2":
                result = a - b
                text = f"{a} - {b} = {result}"
            elif choice == "3":
                result = a * b
                text = f"{a} * {b} = {result}"
            elif choice == "4":
                result = a / b          # error if b is 0
                text = f"{a} / {b} = {result}"
            else:
                result = a % b          # error if b is 0
                text = f"{a} % {b} = {result}"

            print("Result:", text)
            history.append(text)

        # Trigonometric functions (angle in degrees)
        elif choice in ["6", "7", "8", "9", "10", "11"]:
            angle = float(input("Enter angle in degrees: "))
            rad = math.radians(angle)   # convert degree to radian

            if choice == "6":
                result = math.sin(rad)
                text = f"sin({angle}) = {result}"
            elif choice == "7":
                result = math.cos(rad)
                text = f"cos({angle}) = {result}"
            elif choice == "8":
                result = math.tan(rad)
                text = f"tan({angle}) = {result}"
            elif choice == "9":
                result = 1 / math.sin(rad)
                text = f"cosec({angle}) = {result}"
            elif choice == "10":
                result = 1 / math.cos(rad)
                text = f"sec({angle}) = {result}"
            else:
                result = 1 / math.tan(rad)
                text = f"cot({angle}) = {result}"

            print("Result:", text)
            history.append(text)

        # Square root
        elif choice == "12":
            n = float(input("Enter a number: "))
            result = math.sqrt(n)       # error if n is negative
            text = f"sqrt({n}) = {result}"
            print("Result:", text)
            history.append(text)

        # Square
        elif choice == "13":
            n = float(input("Enter a number: "))
            result = math.pow(n, 2)
            text = f"square({n}) = {result}"
            print("Result:", text)
            history.append(text)

        # Show history
        elif choice == "14":
            if len(history) == 0:
                print("History is empty.")
            else:
                print("\n--- History ---")
                for i in range(len(history)):
                    print(i + 1, ".", history[i])

        # Clear history
        elif choice == "15":
            history.clear()
            print("History cleared.")

        # Exit
        elif choice == "16":
            print("Thank you! Bye.")
            break

        else:
            print("Invalid choice! Please enter 1 to 16.")

    except ValueError:
        print("Error: Please enter a valid number.")
    except ZeroDivisionError:
        print("Error: Cannot divide by zero.")
    except Exception as e:
        print("Something went wrong:", e)
