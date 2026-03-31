# contact-book-python
A simple Contact Book program built using python that allows users to add,search,update and delete contacts.
ontacts = {}

while True:

    print("\n--- Contact Book ---")
    print("1. Add Contact")
    print("2. View Contact")
    print("3. Delete Contact")
    print("4. View All Contacts")
    print("5. Exit")

    choice = input("Enter your choice: ").strip()

    
    if choice == "1":
        name = input("Enter Name: ")
        number = input("Enter number: ")

        contacts[name] = number

        print("Contact added successfully!")

    
    elif choice == "2":
        name = input("Enter name: ")

        if name in contacts:
            print("Phone number:", contacts[name])
        else:
            print("Contact not found")

    
    elif choice == "3":
        name = input("Enter name: ")

        if name in contacts:
            del contacts[name]
            print("Contact deleted successfully")
        else:
            print("Contact not found")

    
    elif choice == "4":

        if contacts:
            for name, number in contacts.items():
                print(name, ":", number)
        else:
            print("No contacts saved")

    
    elif choice == "5":
        print("Exiting program...")
        break

    
    else:
        print("Invalid choice, try again")
