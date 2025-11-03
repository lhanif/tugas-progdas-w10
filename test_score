#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

struct studentType {
    string studentFName;   
    string studentLName;  
    int testScore;         
    char grade;            
};

void getData(studentType students[], int size) {
    cout << "Masukkan data mahasiswa (NamaDepan NamaBelakang Nilai):\n";
    for (int i = 0; i < size; i++) {
        cout << "Mahasiswa " << i + 1 << ": ";
        cin >> students[i].studentFName
            >> students[i].studentLName
            >> students[i].testScore;
    }
    cout << endl;
}

void assignGrade(studentType students[], int size) {
    for (int i = 0; i < size; i++) {
        int score = students[i].testScore;
        if (score >= 90)
            students[i].grade = 'A';
        else if (score >= 80)
            students[i].grade = 'B';
        else if (score >= 70)
            students[i].grade = 'C';
        else if (score >= 60)
            students[i].grade = 'D';
        else
            students[i].grade = 'F';
    }
}

int findHighestScore(studentType students[], int size) {
    int highest = students[0].testScore;
    for (int i = 1; i < size; i++) {
        if (students[i].testScore > highest)
            highest = students[i].testScore;
    }
    return highest;
}

void printAll(studentType students[], int size) {
    cout << left;
    cout << setw(20) << "Nama"
         << setw(10) << "Nilai"
         << "Grade" << endl;
    cout << string(35, '-') << endl;

    for (int i = 0; i < size; i++) {
        cout << setw(20)
             << (students[i].studentLName + ", " + students[i].studentFName)
             << setw(10) << students[i].testScore
             << students[i].grade << endl;
    }
    cout << endl;
}

void printHighestScorers(studentType students[], int size, int highest) {
    cout << "Nilai tertinggi: " << highest << endl;
    cout << "Mahasiswa dengan nilai tertinggi:" << endl;

    for (int i = 0; i < size; i++) {
        if (students[i].testScore == highest)
            cout << students[i].studentLName << ", "
                 << students[i].studentFName << endl;
    }
}

int main() {
    const int SIZE = 3;
    studentType students[SIZE];

    getData(students, SIZE);

    assignGrade(students, SIZE);

    printAll(students, SIZE);

    int highest = findHighestScore(students, SIZE);

    printHighestScorers(students, SIZE, highest);

    return 0;
}
