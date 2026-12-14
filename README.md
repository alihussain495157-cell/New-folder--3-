Fire and water game
//g++ game.cpp && .\a.exe
#include <iostream>
#include <windows.h>
#include <conio.h>
#include <cctype>
using namespace std;

void gotoxy(int x, int y);
void printMap(char map[7][15]);
void Choice();
void Instructions();
void Score();
void Start();
int Playermove(int &x, int &y, char map[7][15]);

char player = 'F';
int points = 0;

char maps[5][7][15] = {
    {
        "##############",
        "#     #      #",
        "#   ###      #",
        "#       ~    #",
        "# ###   ###  #",
        "#          E #",
        "##############"
    },
    {
        "##############",
        "#     #      #",
        "### # # ##   #",
        "#   #     ~  #",
        "# ### ### ## #",
        "#        E   #",
        "##############"
    },
    {
        "##############",
        "#      #    E#",
        "# ###  # ### #",
        "#   ~  !     #",
        "### ###  ##  #",
        "#            #",
        "##############"
    },
    {
        "##############",
        "#      ^     #",
        "### #### ### #",
        "#      #  ~  #",
        "###### ####  #",
        "#        E   #",
        "##############"
    },
    {
        "##############",
        "#      #    E#",
        "# ##### # ## #",
        "#   ~   ! ^  #",
        "### ###  ##  #",
        "#            #",
        "##############"
    }
};

int main() {
    char option;

    do {
        system("cls");

       cout << "\n";
       cout << "  ==========================================\n";
       cout << "  ||                                      ||\n";
       cout << "  ||        FIRE AND WATER GAME           ||\n";
       cout << "  ||                                      ||\n";

       cout << "  ||        /\\^^/\\        ~~~~~~~~        ||\n";
       cout << "  ||      /  FIRE  \\     / WATER  \\       ||\n";
       cout << "  ||     |  o    o  |    |  o  o  |       ||\n";
       cout << "  ||     |   ____   |    |  ____  |       ||\n";
       cout << "  ||      \\        /      \\      /        ||\n";
       cout << "  ||         | F |          | W |         ||\n";
       cout << "  ||        /|   |\\        /|   |\\        ||\n";
       cout << "  ||       /_|___|_\\      /_|___|_\\       ||\n";

       cout << "  ||                                      ||\n";
       cout << "  ||       TWO ELEMENTS, ONE QUEST        ||\n";
       cout << "  ||                                      ||\n";
       cout << "  ==========================================\n";

       cout << "       S - Start Game\n";
       cout << "       C - Choose Character\n";
       cout << "       I - Instructions\n";
       cout << "       P - Score\n";
       cout << "       E - Exit\n";
       cout << "\n       Enter Choice: ";
        cin >> option;
        option = toupper(option);

        switch (option) {
        case 'S':
            Start();
            break;

        case 'C':
            Choice();
            break;

        case 'I':
            Instructions();
            break;

        case 'P':
            Score();
            break;

        case 'E':
            cout << "\nThanks for playing!\n";
            break;

        default:
            cout << "\nInvalid choice!";
            Sleep(1000);
        }

    } while (option != 'E');

    return 0;
}

//------------------ CHARACTER CHOICE ------------------

void Choice() {
    system("cls");

    cout << "CHOOSE CHARACTER\n\n";
    cout << "F - Fire\n";
    cout << "W - Water\n";
    cout << "Enter choice: ";

    char ch;
    cin >> ch;
    ch = toupper(ch);

    if (ch == 'F' || ch == 'W') {
        player = ch;
        cout << "\nCharacter selected!";
    }
    else {
        cout << "\nInvalid character!";
    }

    Sleep(1000);
}

//------------------ INSTRUCTIONS ------------------

void Instructions() {
    system("cls");

    cout << "INSTRUCTIONS\n\n";
    cout << "W - Up\n";
    cout << "A - Left\n";
    cout << "S - Down\n";
    cout << "D - Right\n";
    cout << "Q - Return to Menu\n\n";

    cout << "# = Wall\n";
    cout << "~ = Water\n";
    cout << "^ = Lava\n";
    cout << "! = Harmful for both\n";
    cout << "E = Exit\n\n";

    cout << "Fire cannot cross water.\n";
    cout << "Water cannot cross lava.\n";
    cout << "Both must avoid !.\n";

    cout << "\nPress any key...";
    _getch();
}

//------------------ SCORE ------------------

void Score() {
    system("cls");

    cout << "YOUR SCORE: " << points << endl;

    cout << "\nPress any key...";
    _getch();
}

//------------------ START GAME ------------------

void Start() {
    for (int level = 0; level < 5; ) {

        int x = 1, y = 1;
        system("cls");

        cout << "CHARACTER: " << player;
        cout << "     MAP: " << level + 1 << endl;

        printMap(maps[level]);

        gotoxy(x, y+1);
        cout << player;

        int result;

        while (true) {
            result = Playermove(x, y, maps[level]);

            if (result != 0)
                break;
        }

        if (result == 1) {
            points += 10;
            level++;

            if (level == 5) {
                system("cls");
                cout << "CONGRATULATIONS!\n";
                cout << "ALL MAPS COMPLETED!\n";
                cout << "Your Score: " << points;

                cout << "\n\nPress any key...";
                _getch();
                return;
            }
        }

        else if (result == 2) {
            gotoxy(0, 9);
            cout << "Game Over! R-Retry M-Menu";

           char choice;

          do {
              choice = toupper(_getch());
            } while (choice != 'R' && choice != 'M');

           if (choice == 'R')
             continue;
          else
             return;
        }

        else if (result == -1) {
            return;
        }
    }
}

//------------------ PLAYER MOVEMENT ------------------

int Playermove(int &x, int &y, char map[7][15]) {

    char key = tolower(_getch());

    int nx = x, ny = y;

    if (key == 'd') nx++;
    else if (key == 'a') nx--;
    else if (key == 'w') ny--;
    else if (key == 's') ny++;
    else if (key == 'q') return -1;
    else return 0;

    if (nx < 0 || nx >= 14 || ny < 0 || ny >= 7)
        return 0;

    char next = map[ny][nx];

    if (next == '#') {
        gotoxy(0, 9);
        cout << "Wall detected!          ";
        return 0;
    }

    if (next == '!' ||
        (next == '~' && player == 'F') ||
        (next == '^' && player == 'W')) {
        return 2;
    }

    if (next == 'E')
        return 1;

    gotoxy(x, y+1);
    cout << map[y][x];

    x = nx;
    y = ny;

    gotoxy(x, y+1);
    cout << player;

    return 0;
}

//------------------ PRINT MAP ------------------

void printMap(char map[7][15]) {
    for (int i = 0; i < 7; i++)
        cout << map[i] << endl;
}

//------------------ CURSOR POSITION ------------------

void gotoxy(int x, int y) {
    COORD coordinates;
    coordinates.X = x;
    coordinates.Y = y;

    SetConsoleCursorPosition(
        GetStdHandle(STD_OUTPUT_HANDLE), coordinates);
}
