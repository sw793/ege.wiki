## Размер строки. Size
```c++
#include<bits/stdc++.h>
using namespace std;
int main(){
    string stroka;
    stroka = "12345";
    cout << stroka.size();
}
```
> Выводится: 5


## Поиск номера позиции элемента. Find
Важно помнить, что нумерация в строке начинается с нуля, как в масиве.
Функция `find` находит первое вхождение элемента в строке:
```c++
#include<bits/stdc++.h>
using namespace std;
int main(){
    string stroka;
    stroka = "12345";
    cout << stroka.find("234");
}
```
> Выводится: 1


### Find в условии
Если использовать `find` внутри условия, то при отсутсвии элемента в строке выводится число -1, таким образом, можно понять, есть ли он в строке, или нет.
```c++
#include<bits/stdc++.h>
using namespace std;
int main(){
    string stroka;
    stroka = "12345";
    if (stroka.find("egor") != -1)
        cout << "egorа нет";
    else
        cout << "egor есть!";
}
```
> Выводится: egor есть!


## Вставка. Insert
```c++
#include<bits/stdc++.h>
using namespace std;
int main(){
    string stroka;
    stroka = "12345";
    stroka.insert(0, "E");
    cout << stroka;
}
```
> Выводится: E12345

Внутри скобок пишется сначала номер позиции, куда вставляется эллемент, затем в кавычках пишется сам элемент. В примере «E» будет вставлено в самое начало, на нулевую позицию.


## Удаление. Erase

Аналогично `insert`: внутри скобок пишется два параметра. Первый: с какой позиции удаляется элемент. Второй: сколько элементов нужно удалить

`stroka.erase(4, 2)` — с четвертой позиции удаляется два элемента.
> Вставив это в код выше, выведится: E123


## Замена. Replace
```c++
#include<bits/stdc++.h>
using namespace std;
int main(){
    string stroka;
    stroka = "12345678";
    stroka.replace(2, 6, "EGOR");
    cout << stroka;
}
```
> Выведится: 12EGOR

В `replace` записывается три параметра. Первый: с какого номера начинается замена. Второй: сколько элементов заменяем. Третий (в кавычках): на что заменяем.