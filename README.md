#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

// Función que devuelve el número de días en un mes determinado
int daysInMonth(int month, int year) {
    if (month == 2) {
        // Comprobación de año bisiesto
        if ((year % 4 == 0 && year % 100 != 0) || (year % 400 == 0))
            return 29;
        else
            return 28;
    }
    else if (month == 4 || month == 6 || month == 9 || month == 11)
        return 30;
    else
        return 31;
}

// Algoritmo de Zeller para calcular el día de la semana del 1º día del mes
int getStartDay(int month, int year) {
    if (month < 3) {
        month += 12;
        year--;
    }
    int K = year % 100;
    int J = year / 100;
    int h = (1 + (13 * (month + 1)) / 5 + K + K / 4 + J / 4 + (5 * J)) % 7;
    // Ajuste para que 0 = Domingo
    return (h + 6) % 7;
}

// Función que imprime el calendario del mes indicado
void printCalendar(int month, int year) {
    const string months[] = {
        "", "Enero", "Febrero", "Marzo", "Abril", "Mayo", "Junio",
        "Julio", "Agosto", "Septiembre", "Octubre", "Noviembre", "Diciembre"
    };

    cout << "\n    " << months[month] << " " << year << endl;
    cout << "  ---------------------------" << endl;
    cout << "  Dom Lun Mar Mie Jue Vie Sab" << endl;

    int startDay = getStartDay(month, year);
    int totalDays = daysInMonth(month, year);

    int day = 1;
    int i;

    // Espacios antes del primer día
    for (i = 0; i < startDay; i++)
        cout << "    ";

    // Imprimir los días del mes
    for (; day <= totalDays; day++) {
        cout << setw(4) << day;
        if (++i % 7 == 0)
            cout << endl;
    }
    cout << endl;
}

// Programa principal
int main() {
    int month, year;
    cout << "Ingrese mes (1-12): ";
    cin >> month;
    cout << "Ingrese año: ";
    cin >> year;

    // Validar datos de entrada
    if (month < 1 || month > 12 || year < 1) {
        cout << "Entrada inválida. Intente nuevamente." << endl;
        return 1;
    }

    while (true) {
        printCalendar(month, year);

        cout << "\n[n] Siguiente mes | [p] Mes anterior | [q] Salir\n> ";
        char option;
        cin >> option;

        if (option == 'n' || option == 'N') {
            month++;
            if (month > 12) {
                month = 1;
                year++;
            }
        }
        else if (option == 'p' || option == 'P') {
            month--;
            if (month < 1) {
                month = 12;
                year--;
            }
        }
        else if (option == 'q' || option == 'Q') {
            break;
        }
        else {
            cout << "Opción no válida. Usa 'n', 'p' o 'q'." << endl;
        }
    }

    cout << "\nPrograma finalizado.\n";
    return 0;
}
