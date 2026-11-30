#include <stdio.h>

// GLOBAL VARIABLES
int total = 0;
int count = 0;

// STRUCTURES

struct Customer {

int id;

char name[30];

};

struct Transaction {

int customerID;

float amount;

};

// ARRAYS

struct Customer c[50];

struct Transaction t[100];

// 1. CUSTOMER REGISTRATION

void registration() {

auto int i;

printf("\nEnter Customer ID: ");
scanf("%d", &i);
c[total].id = i;
printf("Enter Customer Name: ");
scanf("%29s", c[total].name);
total++;
printf("Customer Registered!\n");

}

// 2. RECORD TRANSACTION

void transaction() {
printf("\nEnter Customer ID: ");
scanf("%d", &t[count].customerID);
printf("Enter Amount: ");
scanf("%f", &t[count].amount);
count++;
printf("Transaction Recorded!\n");

}



// 3. DAILY LIMIT CHECK

void dailyLimit() {
float sum = 0;
for (int i = 0; i < count; i++) {
sum = sum + t[i].amount;
}
printf("\nTotal Transaction: %.2f\n", sum);
if (sum > 50000)
printf("Daily Limit Exceeded!\n");
else
printf("Daily Limit Normal!\n");
}



// 4. REPEATED TRANSACTION

void repeated() {
int found = 0;
for (int i = 0; i < count; i++) {   
    for (int j = i + 1; j < count; j++) {
        if (t[i].customerID == t[j].customerID && t[i].amount == t[j].amount) {
        printf("Repeated Transaction Found!\n");
        found = 1;
        }
    }

}
if (found == 0)
printf("No Repeated Transaction!\n");
}


// 5. LARGE TRANSACTION

void largeTransaction() {
    for (int i = 0; i < count; i++) {
        if (t[i].amount > 100000) {
            
        printf("Large Transaction: %.2f\n", t[i].amount);

        }
    }
}

// 6. REPORT

void report() {
static int reports = 0;
reports++;
printf("\n===== BANKING REPORT =====\n");

printf("Total Customers: %d\n", total);

printf("Total Transactions: %d\n", count);

printf("Report Number: %d\n", reports);

dailyLimit();
repeated();
largeTransaction();
}



// MAIN FUNCTION

int main() {

int choice;
do {

printf("\n===== BANKING SYSTEM =====\n");

printf("1. Customer Registration\n");

printf("2. Record Transaction\n");

printf("3. Daily Limit Check\n");

printf("4. Repeated Transaction\n");

printf("5. Large Transaction\n");

printf("6. Generate Report\n");

printf("0. Exit\n");



printf("Enter Choice: ");
scanf("%d", &choice);

switch (choice) {
case 1:
registration();
break;

case 2:
transaction();
break;

case 3:
dailyLimit();
break;

case 4:
repeated();
break;

case 5:
largeTransaction();
break;

case 6:
report();
break;

case 0:
printf("Thank You!\n");
break;

default:
printf("Invalid Choice!\n");

}

} while (choice != 0);

return 0;
}
