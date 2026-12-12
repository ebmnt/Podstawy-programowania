//https://www.codewars.com/kata/56abc5e63c91630882000057

using namespace std;

long long szukaj(long long n, long long liczba,
                 long long potega, int maska)
{
    if (liczba * potega + potega - 1 <= n)
        return -1;

    if (potega == 1)
    {
        if (liczba % 2 == 1 && liczba % 3 == 0)
            return liczba;

        return -1;
    }

    for (int c = (liczba == 0 ? 1 : 0); c <= 9; c++)
    {
        if (maska & (1 << c))
            continue;

        if (potega == 10 && c % 2 == 0)
            continue;

        long long wynik = szukaj(
            n, liczba * 10 + c,
            potega / 10, maska | (1 << c)
        );

        if (wynik != -1)
            return wynik;
    }

    return -1;
}

long long nextNumb(long long n)
{
    for (long long potega = 10;
         potega <= 10000000000LL; potega *= 10)
    {
        long long wynik = szukaj(n, 0, potega, 0);

        if (wynik != -1)
            return wynik;
    }

    return -1;
}