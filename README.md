
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_VEHICLES 1000
#define FILE_NAME "parking.dat"

enum VehicleType {
    TWO_WHEELER = 1,
    FOUR_WHEELER,
    HEAVY_VEHICLE
};

struct Vehicle {
    int token;
    char vehicleNumber[20];
    char ownerName[50];
    enum VehicleType type;
    int hours;
    float charge;
};

int readInt(const char *message)
{
    char line[100];
    char *end;
    long value;

    while (1) {
        printf("%s", message);

        if (fgets(line, sizeof(line), stdin) == NULL)
            return 0;

        value = strtol(line, &end, 10);

        if (end != line && (*end == '\n' || *end == '\0'))
            return (int)value;

        printf("Invalid input. Enter a whole number.\n");
    }
}

void readText(const char *message, char text[], int size)
{
    printf("%s", message);

    if (fgets(text, size, stdin) != NULL) {
        text[strcspn(text, "\n")] = '\0';
    }
}

int loadVehicles(struct Vehicle vehicles[])
{
    FILE *fp = fopen(FILE_NAME, "rb");
    int count = 0;

    if (fp == NULL)
        return 0;

    count = (int)fread(vehicles, sizeof(struct Vehicle),
                       MAX_VEHICLES, fp);

    fclose(fp);
    return count;
}

void saveVehicles(struct Vehicle vehicles[], int count)
{
    FILE *fp = fopen(FILE_NAME, "wb");

    if (fp == NULL) {
        printf("Error saving records.\n");
        return;
    }

    fwrite(vehicles, sizeof(struct Vehicle), count, fp);
    fclose(fp);
}

float calculateCharge(enum VehicleType type, int hours)
{
    switch (type) {
        case TWO_WHEELER:
            return 10.0f * hours;

        case FOUR_WHEELER:
            return 20.0f * hours;

        case HEAVY_VEHICLE:
            return 30.0f * hours;

        default:
            return 0.0f;
    }
}

void addVehicle()
{
    struct Vehicle vehicles[MAX_VEHICLES];
    int count = loadVehicles(vehicles);
    int i, type, maxToken = 0;

    if (count >= MAX_VEHICLES) {
        printf("Parking record limit reached.\n");
        return;
    }

    for (i = 0; i < count; i++) {
        if (vehicles[i].token > maxToken)
            maxToken = vehicles[i].token;
    }

    struct Vehicle v;

    v.token = maxToken + 1;

    printf("\n--- Add Vehicle ---\n");
    printf("Token Number: %d\n", v.token);

    readText("Enter vehicle number: ",
             v.vehicleNumber, sizeof(v.vehicleNumber));

    readText("Enter owner name (use underscores for spaces): ",
             v.ownerName, sizeof(v.ownerName));

    printf("\n1. Two Wheeler (Rs.10/hour)\n");
    printf("2. Four Wheeler (Rs.20/hour)\n");
    printf("3. Heavy Vehicle (Rs.30/hour)\n");

    type = readInt("Select vehicle type: ");

    if (type < 1 || type > 3) {
        printf("Invalid vehicle type.\n");
        return;
    }

    v.type = (enum VehicleType)type;

    v.hours = readInt("Enter parking hours: ");

    if (v.hours <= 0) {
        printf("Invalid parking hours.\n");
        return;
    }

    v.charge = calculateCharge(v.type, v.hours);

    vehicles[count] = v;
    count++;

    saveVehicles(vehicles, count);

    printf("\nVehicle added successfully!\n");
    printf("Token Number: %d\n", v.token);
    printf("Parking Charge: Rs.%.2f\n", v.charge);
}

void displayVehicles()
{
    struct Vehicle vehicles[MAX_VEHICLES];
    int count = loadVehicles(vehicles);
    int i;

    printf("\n--- Parking Records ---\n");

    if (count == 0) {
        printf("No vehicles found.\n");
        return;
    }

    for (i = 0; i < count; i++) {
        printf("\nToken Number: %d\n", vehicles[i].token);
        printf("Vehicle Number: %s\n", vehicles[i].vehicleNumber);
        printf("Owner Name: %s\n", vehicles[i].ownerName);

        switch (vehicles[i].type) {
            case TWO_WHEELER:
                printf("Vehicle Type: Two Wheeler\n");
                break;
            case FOUR_WHEELER:
                printf("Vehicle Type: Four Wheeler\n");
                break;
            case HEAVY_VEHICLE:
                printf("Vehicle Type: Heavy Vehicle\n");
                break;
        }

        printf("Parking Hours: %d\n", vehicles[i].hours);
        printf("Parking Charge: Rs.%.2f\n", vehicles[i].charge);
    }
}

void searchVehicle()
{
    struct Vehicle vehicles[MAX_VEHICLES];
    int count = loadVehicles(vehicles);
    int token, i, found = 0;

    token = readInt("\nEnter token number to search: ");

    for (i = 0; i < count; i++) {
        if (vehicles[i].token == token) {
            printf("\nVehicle Found!\n");
            printf("Token Number: %d\n", vehicles[i].token);
            printf("Vehicle Number: %s\n", vehicles[i].vehicleNumber);
            printf("Owner Name: %s\n", vehicles[i].ownerName);
            printf("Parking Hours: %d\n", vehicles[i].hours);
            printf("Parking Charge: Rs.%.2f\n", vehicles[i].charge);
            found = 1;
            break;
        }
    }

    if (!found)
        printf("Vehicle record not found.\n");
}

void removeVehicle()
{
    struct Vehicle vehicles[MAX_VEHICLES];
    int count = loadVehicles(vehicles);
    int token, i, j, found = 0;

    token = readInt("\nEnter token number to remove: ");

    for (i = 0; i < count; i++) {
        if (vehicles[i].token == token) {
            found = 1;

            for (j = i; j < count - 1; j++) {
                vehicles[j] = vehicles[j + 1];
            }

            count--;
            saveVehicles(vehicles, count);

            printf("Vehicle record removed successfully.\n");
            break;
        }
    }

    if (!found)
        printf("Vehicle record not found.\n");
}

int main()
{
    int choice;

    do {
        printf("\n================================\n");
        printf("   PARKING LOT MANAGEMENT SYSTEM\n");
        printf("================================\n");
        printf("1. Add Vehicle\n");
        printf("2. Display All Vehicles\n");
        printf("3. Search Vehicle by Token\n");
        printf("4. Remove Vehicle Record\n");
        printf("5. Exit\n");

        choice = readInt("Enter your choice: ");

        switch (choice) {
            case 1:
                addVehicle();
                break;

            case 2:
                displayVehicles();
                break;

            case 3:
                searchVehicle();
                break;

            case 4:
                removeVehicle();
                break;

            case 5:
                printf("Thank you for using the system!\n");
                break;

            default:
                printf("Invalid choice. Please try again.\n");
        }

    } while (choice != 5);

    return 0;
}
