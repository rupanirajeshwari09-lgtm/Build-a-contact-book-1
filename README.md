# Task 3: Contact Book using Python
# Libraries: numpy, pandas, matplotlib

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# List to store contacts
contacts = []

# Function to add contact
def add_contact():
    name = input("Enter Name: ")
    phone = input("Enter Phone Number: ")
    email = input("Enter Email: ")

    contact = {
        "Name": name,
        "Phone": phone,
        "Email": email
    }

    contacts.append(contact)
    print("✅ Contact Added Successfully!")

# Function to view contacts
def view_contacts():
    if len(contacts) == 0:
        print("📂 No contacts found.")
    else:
        df = pd.DataFrame(contacts)
        print("\n📋 Contact List:")
        print(df)

# Function to search contact
def search_contact():
    search_name = input("Enter name to search: ")

    found = False

    for contact in contacts:
        if contact["Name"].lower() == search_name.lower():
            print("\n🔍 Contact Found:")
            print(contact)
            found = True
            break

    if not found:
        print("❌ Contact not found.")

# Function to delete contact
def delete_contact():
    delete_name = input("Enter name to delete: ")

    for contact in contacts:
        if contact["Name"].lower() == delete_name.lower():
            contacts.remove(contact)
            print("🗑️ Contact Deleted Successfully!")
            return

    print("❌ Contact not found.")

# Main program loop
while True:

    print("\n===== CONTACT BOOK =====")
    print("1. Add Contact")
    print("2. View Contacts")
    print("3. Search Contact")
    print("4. Delete Contact")
    print("5. Show Contact Statistics")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_contact()

    elif choice == "2":
        view_contacts()

    elif choice == "3":
        search_contact()

    elif choice == "4":
        delete_contact()

    elif choice == "5":

        if len(contacts) == 0:
            print("📂 No contacts available for statistics.")

        else:
            # Convert to DataFrame
            df = pd.DataFrame(contacts)

            # NumPy array for analysis
            total_contacts = np.array([len(contacts)])

            print(f"\n📊 Total Contacts: {total_contacts[0]}")

            # Plot graph
            plt.bar(["Contacts"], total_contacts)
            plt.title("Contact Book Statistics")
            plt.ylabel("Number of Contacts")
            plt.show()

    elif choice == "6":
        print("👋 Exiting Contact Book...")
        break

    else:
        print("❌ Invalid Choice! Please try again.")# Build-a-contact-book-1