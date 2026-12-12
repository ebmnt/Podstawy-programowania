//https://www.codewars.com/kata/529eef7a9194e0cbc1000255/train/cpp

#include <string>
#include <algorithm>
#include <cctype>
using namespace std;

bool isAnagram(string test, string original)
{
    for (int i = 0; i < test.size(); i++)
    {
        test[i] = tolower(test[i]);
    }

    for (int i = 0; i < original.size(); i++)
    {
        original[i] = tolower(original[i]);
    }

    sort(test.begin(), test.end());
    sort(original.begin(), original.end());

    return test == original;
}