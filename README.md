#include <iostream>
#include <string>
#include <cctype>
using namespace std;

int main() {
    const int MAX = 50;           // maximum number of people in the queue
    const string STAFF_PASSWORD = "Staff123";   // staff password (letters and numbers)

    int queueNo[MAX];             // queue numbers
    char letter[MAX];             // letter in front of the number (R, P or I)
    string transaction[MAX];      // what each person needs
    int count = 0;                // how many people are waiting
    int nextNo = 1;               // the next queue number to give out
    int choice = 0;

    do {
        cout << "\n=== WCC Antipolo Transaction Queuing System ===\n";
        cout << "1. Add to queue\n";
        cout << "2. Serve next in line (Staff)\n";
        cout << "3. Remove from queue (Staff)\n";
        cout << "4. Display queue\n";
        cout << "5. Exit\n";
        cout << "Choice: ";
        cin >> choice;

        // If a letter was typed instead of a number
        if (cin.fail()) {
            if (cin.eof()) {
                break;                // no more input, stop the program
            }
            cin.clear();
            cin.ignore(1000, '\n');
            choice = 0;
        }

        if (choice == 1) {
            // ----- ADD TO QUEUE -----
            if (count == MAX) {
                cout << "The queue is full!\n";
            } else {
                int type = 0;
                cout << "Transaction (1 - Request document, 2 - Pay fees, 3 - Inquiry): ";
                cin >> type;

                if (type == 1 || type == 2 || type == 3) {
                    if (type == 1) {
                        transaction[count] = "Request document";
                        letter[count] = 'R';
                    } else if (type == 2) {
                        transaction[count] = "Pay fees";
                        letter[count] = 'P';
                    } else {
                        transaction[count] = "Inquiry";
                        letter[count] = 'I';
                    }

                    queueNo[count] = nextNo;
                    nextNo++;
                    count++;

                    cout << "Your queue number is: " << letter[count - 1] << "-" << queueNo[count - 1] << endl;
                } else {
                    cout << "Invalid transaction!\n";
                }
            }
        }
        else if (choice == 2) {
            // ----- SERVE NEXT IN LINE (STAFF) -----
            string password;
            cout << "Enter staff password: ";
            cin >> password;

            if (password != STAFF_PASSWORD) {
                cout << "Access denied.\n";
            } else if (count == 0) {
                cout << "Nobody is in the queue.\n";
            } else {
                cout << "Now serving: Queue No. " << letter[0] << "-" << queueNo[0]
                     << " - " << transaction[0] << endl;

                // Move everyone one step forward
                for (int i = 0; i < count - 1; i++) {
                    queueNo[i] = queueNo[i + 1];
                    letter[i] = letter[i + 1];
                    transaction[i] = transaction[i + 1];
                }
                count--;
            }
        }
        else if (choice == 3) {
            // ----- REMOVE FROM QUEUE (STAFF) -----
            string password;
            cout << "Enter staff password: ";
            cin >> password;

            if (password != STAFF_PASSWORD) {
                cout << "Wrong password! Access denied.\n";
            } else if (count == 0) {
                cout << "The queue is empty.\n";
            } else {
                string code;
                cout << "Enter the number to remove: ";
                cin >> code;

                if (code.length() > 0) {
                    code[0] = toupper(code[0]);   // so p-20 also works
                }

                int found = -1;
                string removedCode = "";
                for (int i = 0; i < count; i++) {
                    string current = "";
                    current += letter[i];
                    current += "-";
                    current += to_string(queueNo[i]);

                    // matches the full number (P-20) or just the digits (20)
                    if (code == current || code == to_string(queueNo[i])) {
                        found = i;
                        removedCode = current;
                    }
                }

                if (found == -1) {
                    cout << "Queue number not found!\n";
                } else {
                    // Close the gap left by the removed queue number
                    for (int i = found; i < count - 1; i++) {
                        queueNo[i] = queueNo[i + 1];
                        letter[i] = letter[i + 1];
                        transaction[i] = transaction[i + 1];
                    }
                    count--;
                    cout << "Queue No. " << removedCode << " was removed from the queue.\n";

                    // Automatically serve the next number in line
                    if (count == 0) {
                        cout << "Nobody is in the queue.\n";
                    } else {
                        cout << "Now serving: Queue No. " << letter[0] << "-" << queueNo[0]
                             << " - " << transaction[0] << endl;

                        // Move everyone one step forward
                        for (int i = 0; i < count - 1; i++) {
                            queueNo[i] = queueNo[i + 1];
                            letter[i] = letter[i + 1];
                            transaction[i] = transaction[i + 1];
                        }
                        count--;
                    }
                }
            }
        }
        else if (choice == 4) {
            // ----- DISPLAY QUEUE -----
            if (count == 0) {
                cout << "The queue is empty.\n";
            } else {
                cout << "\n=== Waiting in Queue ===\n";
                for (int i = 0; i < count; i++) {
                    cout << "Queue No. " << letter[i] << "-" << queueNo[i]
                         << " - " << transaction[i] << endl;
                }
            }
        }
        else if (choice == 5) {
            cout << "Thank you for using the WCC Antipolo Queuing System!\n";
        }
        else {
            cout << "Invalid choice! Please try again.\n";
        }

    } while (choice != 5);

    return 0;
}
