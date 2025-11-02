# level3-task12
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Ededi daxil edin: ";
    cin >> n;

    cout << n << " ededinin bolenleri: ";

    for (int i = 1; i <= n; i++) {
        if (n % i == 0) {
            cout << i << " ";
        }
    }

    cout << endl;
    return 0;
}
