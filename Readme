# Hotel Management System

A simple console-based **Hotel Management System** implemented in C++. This program allows users to book rooms, manage checkouts, and calculate the total cost of a stay.

## Features
- Book a room by entering customer details, room number, number of nights, and price per night.
- Checkout functionality displaying the total amount due.
- Simple menu-driven interface for easy navigation.

## How It Works

The program uses a `Hotel` class that encapsulates the booking and checkout process:

- **bookRoom()**: Prompts the user to enter customer name, room number, nights, and price per night, then confirms the booking and displays the total price.
- **checkout()**: Displays checkout details including the customer name, room number, and total amount due.

## Usage

1. Run the program.
2. Choose an option from the menu:
   - `1` to book a room
   - `2` to checkout
   - `3` to exit the application
3. Follow the prompts to input the required information.

## Code Overview

```cpp
#include <iostream>
#include <string>
using namespace std;

class Hotel {
    string customerName;
    int roomNumber;
    int nights;
    double pricePerNight;

public:
    void bookRoom() {
        cout << "Enter customer name: ";
        cin >> customerName;
        cout << "Enter room number: ";
        cin >> roomNumber;
        cout << "Enter number of nights: ";
        cin >> nights;
        cout << "Enter price per night: ";
        cin >> pricePerNight;

        cout << "\nBooking Confirmed!\n";
        cout << "Customer: " << customerName << endl;
        cout << "Room Number: " << roomNumber << endl;
        cout << "Nights: " << nights << endl;
        cout << "Total Price: " << (nights * pricePerNight) << endl;
    }

    void checkout() {
        double total = nights * pricePerNight;
        cout << "\nCheckout Details:\n";
        cout << "Customer: " << customerName << endl;
        cout << "Room Number: " << roomNumber << endl;
        cout << "Total Amount: " << total << endl;
        cout << "Thank you! Visit Again.\n";
    }
};

int main() {
    Hotel h;
    int choice;

    do {
        cout << "\n--- HOTEL MANAGEMENT ---\n";
        cout << "1. Book Room\n";
        cout << "2. Checkout\n";
        cout << "3. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

        switch(choice) {
            case 1:
                h.bookRoom();
                break;
            case 2:
                h.checkout();
                break;
            case 3:
                cout << "Exiting...\n";
                break;
            default:
                cout << "Invalid choice! Try again.\n";
        }
    } while(choice != 3);

    return 0;
}
