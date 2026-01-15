#task_2_codealpha
# codealpha_login-and-registration-system
#include <iostream>
#include <fstream>
#include <string>
#include <sstream>
#include <iomanip>
using namespace std;

string hashPassword(const string& password) {
    unsigned long hash = 5381;
    for (char c : password) {
        hash = ((hash << 5) + hash) + c;
    }
    stringstream ss;
    ss << hex << hash;
    return ss.str();
}

bool userExists(const string& username) {
    ifstream infile(username + ".txt");
    return infile.good();
}

void registerUser() {
    string username, password;
    cout << "Enter username: ";
    cin >> username;

    if (userExists(username)) {
        cout << "Username already exists. Try a different one.\n";
        return;
    }

    cout << "Enter password: ";
    cin >> password;

    ofstream outfile(username + ".txt");
    outfile << hashPassword(password);
    outfile.close();

    cout << "Registration successful!\n";
}

void loginUser() {
    string username, password;
    cout << "Enter username: ";
    cin >> username;

    if (!userExists(username)) {
        cout << "Username does not exist.\n";
        return;
    }

    cout << "Enter password: ";
    cin >> password;

    ifstream infile(username + ".txt");
    string storedHash;
    infile >> storedHash;
    infile.close();

    if (storedHash == hashPassword(password)) {
        cout << "Login successful! Welcome, " << username << ".\n";
    } else {
        cout << "Incorrect password. Try again.\n";
    }
}

int main() {
    int choice;
    cout << "1. Register\n2. Login\nChoose an option: ";
    cin >> choice;

    if (choice == 1)
        registerUser();
    else if (choice == 2)
        loginUser();
    else
        cout << "Invalid choice.\n";

    return 0;
}
