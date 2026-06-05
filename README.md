 PASSWORD GENERATOR
Project title
        Password Generator using Python 

Objective
Create a Python application that generates strong, random passwords based on user requirements such as:
•	Password length 
Uppercase letters 
•	Lowercase letters 
•	Numbers 
•	Special characters 
SOURCE CODE
import secrets
import string

def generate_password(length):
    characters = (
        string.ascii_letters +
        string.digits +
        string.punctuation
    )

    password = ''.join(
        secrets.choice(characters)
        for _ in range(length)
    )

    return password


def main():
    print("=== Password Generator ===")

    length = int(input("Enter password length: "))

    password = generate_password(length)

    print("\nGenerated Password:")
    print(password)


if __name__ == "__main__":
    main()
