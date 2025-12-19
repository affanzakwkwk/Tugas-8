#include <iostream>
#include <string>
using namespace std;

struct Barang {
    string idBarang;
    string namaBarang;
    int jumlahBarang;
};

int main() {
    Barang inventory[50];
    int itemCount = 0;
    int menuChoice;

    while (true) {
        cout << "Menu:\n";
        cout << "1. Input data barang\n";
        cout << "2. View data barang\n";
        cout << "3. Exit\n";
        cout << "Pilih menu: ";
        cin >> menuChoice;

        switch (menuChoice) {
        case 1:
            if (itemCount < 50) {
                cout << "Masukkan ID Barang: ";
                cin >> inventory[itemCount].idBarang;
                cout << "Masukkan Nama Barang: ";
                cin.ignore();
                getline(cin, inventory[itemCount].namaBarang);
                cout << "Masukkan Jumlah Barang: ";
                cin >> inventory[itemCount].jumlahBarang;
                itemCount++;
                cout << "Data barang berhasil ditambahkan.\n";
            }
            else {
                cout << "Inventory penuh, tidak bisa menambah data.\n";
            }
            break;
        case 2:
            if (itemCount == 0) {
                cout << "Belum ada data barang.\n";
            }
            else {
                cout << "Daftar Barang:\n";
                for (int i = 0; i < itemCount; i++) {
                    cout << "ID Barang: " << inventory[i].idBarang
                        << ", Nama Barang: " << inventory[i].namaBarang
                        << ", Jumlah Barang: " << inventory[i].jumlahBarang << endl;
                }
            }
            break;
        case 3:
            cout << "Keluar dari program.\n";
            return 0;
        default:
            cout << "Pilihan tidak valid. Silakan coba lagi.\n";
        }
    }

    return 0;
}
