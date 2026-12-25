#include <stdio.h>

 

void celsiusToFahrenheit(void)

{

    float c, f;

    printf("Enter temperature in Celsius: ");

    scanf("%f", &c);

 

    f = (c * 9.0 / 5.0) + 32;

    printf("Temperature in Fahrenheit: %.2f F\n", f);

}

 

void fahrenheitToCelsius(void)

{

    float f, c;

    printf("Enter temperature in Fahrenheit: ");

    scanf("%f", &f);

 

    c = (f - 32) * 5.0 / 9.0;

    printf("Temperature in Celsius: %.2f C\n", c);

}

 

int main(void)

{

    int choice;

 

    do

    {

        printf("\n===== TEMPERATURE CONVERTER =====\n");

        printf("1. Celsius to Fahrenheit\n");

        printf("2. Fahrenheit to Celsius\n");

        printf("3. Exit\n");

        printf("Enter your choice: ");

 

        if (scanf("%d", &choice) != 1)

        {

            printf("Invalid input. Please enter a number.\n");

            return 0;

        }

 

        if (choice == 1)

        {

            celsiusToFahrenheit();

        }

        else if (choice == 2)

        {

            fahrenheitToCelsius();

        }

        else if (choice == 3)

        {

            printf("Thank you for using the converter.\n");

        }

        else

        {

            printf("Invalid choice. Try again.\n");

        }

 

    } while (choice != 3);

 

    return 0;

}
