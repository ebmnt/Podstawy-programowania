
//https://www.codewars.com/kata/580a4734d6df748060000045
#include <string>
#include <vector>
using namespace std;

string is_sorted_and_how(vector<int> array)
{
    bool rosnaco = true;
    bool malejaco = true;

    for (int i = 1; i < array.size(); i++)
    {
        if (array[i] < array[i - 1])
            rosnaco = false;

        if (array[i] > array[i - 1])
            malejaco = false;
    }

    if (rosnaco)
        return "yes, ascending";

    if (malejaco)
        return "yes, descending";

    return "no";
}