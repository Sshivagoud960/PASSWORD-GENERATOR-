import random
import string

def generate_password(length=12, use_upper=True, use_lower=True, use_digits=True, use_symbols=True):
    characters = ''
    if use_upper:
        characters += string.ascii_uppercase
    if use_lower:
        characters += string.ascii_lowercase
    if use_digits:
        characters += string.digits
    if use_symbols:
        characters += string.punctuation

    if not characters:
        return "Error: No character types selected."

    password = ''.join(random.choice(characters) for _ in range(length))
    return password

def get_user_input():
    try:
        length = int(input("Enter password length (e.g., 12): "))
    except ValueError:
        print("Invalid input. Using default length of 12.")
        length = 12

    print("\nInclude the following in your password:")
    use_upper = input("Uppercase letters? (y/n): ").lower() == 'y'
    use_lower = input("Lowercase letters? (y/n): ").lower() == 'y'
    use_digits = input("Numbers? (y/n): ").lower() == 'y'
    use_symbols = input("Symbols? (e.g., @#$)? (y/n): ").lower() == 'y'

    password = generate_password(length, use_upper, use_lower, use_digits, use_symbols)
    print(f"\n🔐 Generated Password: {password}")

# Run the password generator
get_user_input()
