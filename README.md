//zadanie 29
#include <string>
#include <map>
using namespace std;

string send_message(const string& message) {
    map<char, string> keys = {
        {'1', ".,?!"},
        {'2', "abc"},
        {'3', "def"},
        {'4', "ghi"},
        {'5', "jkl"},
        {'6', "mno"},
        {'7', "pqrs"},
        {'8', "tuv"},
        {'9', "wxyz"},
        {'*', "'-+="},
        {'0', " "}
    };

    string result = "";
    bool upper = false;
    char last = '\0';

    for (char c : message) {

        if ((c >= '0' && c <= '9') || c == '*' || c == '#') {
            result += c;
            result += '-';
            last = '\0';
            continue;
        }

        if ((c >= 'A' && c <= 'Z') ||
            (c >= 'a' && c <= 'z')) {

            bool isUpper = (c >= 'A' && c <= 'Z');

            if (isUpper != upper) {
                result += '#';
                upper = isUpper;
                last = '\0';
            }

            if (isUpper)
                c = c - 'A' + 'a';
        }

        for (auto [key, letters] : keys) {
            size_t pos = letters.find(c);

            if (pos != string::npos) {
                if (last == key)
                    result += ' ';

                result += string(pos + 1, key);
                last = key;
                break;
            }
        }
    }

    return result;
}

