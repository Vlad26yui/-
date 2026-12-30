#include <iostream>
#include <string>
#include <cctype>

using namespace std;

int charToVal(char c) {
    if (c >= '0' && c <= '9') return c - '0';
    c = toupper(static_cast<unsigned char>(c));
    if (c >= 'A' && c <= 'Z') return c - 'A' + 10;
    return -1;
}

bool parseBase(const string& s, int& base) {
    if (s.empty()) return false;
    int res = 0;
    for (char c : s) {
        if (!isdigit(static_cast<unsigned char>(c))) return false;
        res = res * 10 + (c - '0');
        if (res > 36) return false;
    }
    if (res < 2 || res > 36) return false;
    base = res;
    return true;
}

int main() {
    setlocale(LC_ALL, "Russian");
    string baseStr, numStr;

    cout << "Введите основание системы счисления (2..36): ";
    getline(cin, baseStr);

    int base = 0;
    if (!parseBase(baseStr, base)) {
        cout << "Ошибка: некорректное основание системы счисления.\n";
        return 1;
    }

    cout << "Введите число: ";
    getline(cin, numStr);

    if (numStr.empty()) {
        cout << "Ошибка: пустая строка числа.\n";
        return 1;
    }

    unsigned long long decimalResult = 0;
    for (char c : numStr) {
        int val = charToVal(c);
        if (val < 0 || val >= base) {
            cout << "Ошибка: символ '" << c << "' не входит в алфавит системы с основанием " << base << ".\n";
            return 1;
        }
        decimalResult = decimalResult * base + val;
    }

    cout << "Десятичное число: " << decimalResult << "\n";
    return 0;
}
