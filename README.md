#include <iostream>
#include <string>
#include <bitset>
#include <sstream>
#include <cstdlib>
#include <ctime>
#include <iomanip>

using namespace std;

// Function 1: Decimal to Binary
string decimalToBinary(int decimal) {
    return bitset<32>(decimal).to_string().substr(32 - bitset<32>(decimal).count());
}

// Function 2: Binary to Decimal
int binaryToDecimal(const string& binary) {
    try {
        return stoi(binary, nullptr, 2);
    } catch (...) {
        cout << "Invalid binary input." << endl;
        return -1;
    }
}

// Function 3: Decimal to Hexadecimal
string decimalToHexadecimal(int decimal) {
    stringstream ss;
    ss << uppercase << hex << decimal;
    return ss.str();
}

// Function 4: Hexadecimal to Decimal
int hexadecimalToDecimal(const string& hexStr) {
    try {
        return stoi(hexStr, nullptr, 16);
    } catch (...) {
        cout << "Invalid hexadecimal input." << endl;
        return -1;
    }
}

// Function 5: Demo - Generate and convert random integer to binary
void demoRandomBinary() {
    srand(static_cast<unsigned int>(time(0)));
    int randomNum = rand() % 100;
    string binary = decimalToBinary(randomNum);
    cout << "Generated random integer: " << randomNum << endl;
    cout << "Binary representation: " << binary << endl;
}

// Menu-driven interface
int main() {
    int choice;
    do {
        cout << "\nConversion Menu:\n";
        cout << "1. Convert Decimal to Binary\n";
        cout << "2. Convert Binary to Decimal\n";
        cout << "3. Convert Hexadecimal to Decimal\n";
        cout << "4. Convert Decimal to Hexadecimal\n";
        cout << "5. Demo (Generate and convert random integers to binary)\n";
        cout << "6. Exit\n";
        cout << "Enter your choice (1-6): ";
        cin >> choice;

        switch (choice) {
            case 1: {
                int decimal;
                cout << "Enter a decimal number: ";
                cin >> decimal;
                cout << "Binary representation: " << decimalToBinary(decimal) << endl;
                break;
            }
            case 2: {
                string binary;
                cout << "Enter a binary number: ";
                cin >> binary;
                int result = binaryToDecimal(binary);
                if (result != -1)
                    cout << "Decimal representation: " << result << endl;
                break;
            }
            case 3: {
                string hexStr;
                cout << "Enter a hexadecimal number: ";
                cin >> hexStr;
                int result = hexadecimalToDecimal(hexStr);
                if (result != -1)
                    cout << "Decimal representation: " << result << endl;
                break;
            }
            case 4: {
                int decimal;
                cout << "Enter a decimal number: ";
                cin >> decimal;
                cout << "Hexadecimal representation: " << decimalToHexadecimal(decimal) << endl;
                break;
            }
            case 5:
                demoRandomBinary();
                break;
            case 6:
                cout << "Exiting the program." << endl;
                break;
            default:
                cout << "Invalid choice. Please enter a number between 1 and 6." << endl;
        }
    } while (choice != 6);

    return 0;
}
