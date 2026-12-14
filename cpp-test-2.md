
## sorter.cpp — C++ ядро

```cpp
// sorter.cpp
// Читает из stdin: сначала количество чисел, потом сами числа.
// Сортирует и печатает результат в stdout.
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    int n;
    std::cin >> n;
    std::vector<int> v(n);
    for (int& x : v) std::cin >> x;
    std::sort(v.begin(), v.end());
    for (int x : v) std::cout << x << " ";
    std::cout << "\n";
    return 0;
}
```

## app.py — Python оболочка

```python
# app.py
import subprocess
import random
import time

def run_cpp_sort(numbers):
    """Передаёт массив в C++ через stdin, забирает отсортированный результат из stdout."""
    input_data = f"{len(numbers)}\n" + " ".join(map(str, numbers)) + "\n"
    result = subprocess.run(
        ["./sorter"],
        input=input_data,
        capture_output=True,
        text=True
    )
    return list(map(int, result.stdout.split()))

if __name__ == "__main__":
    # генерируем данные
    n = 100000
    numbers = [random.randint(0, 1000000) for _ in range(n)]
    print(f"Сгенерировано {n} чисел, отправляем в C++...")

    # вызов C++
    t0 = time.perf_counter()
    sorted_cpp = run_cpp_sort(numbers)
    t1 = time.perf_counter()
    cpp_time = (t1 - t0) * 1000

    # сравнение со встроенной сортировкой Python
    t2 = time.perf_counter()
    sorted_py = sorted(numbers)
    t3 = time.perf_counter()
    py_time = (t3 - t2) * 1000

    print(f"C++ (внешний процесс): {cpp_time:.2f} ms")
    print(f"Python (sorted):        {py_time:.2f} ms")
    print("Результаты совпадают:", sorted_cpp == sorted_py)
```

## Как запустить

```bash
g++ sorter.cpp -o sorter     # собрать C++
python app.py                # запустить оболочку
```

## Что здесь происходит и почему это полезно показать

1. **Python запускает C++ как отдельный процесс** — через `subprocess.run`. Это самый простой и честный способ связки: не нужен pybind11, не нужны обёртки, достаточно `stdin`/`stdout`.
2. **Передача данных — через стандартный ввод**: Python формирует строку `"100000\n3 1 4 ..."` и отправляет её в `input=`. C++ читает через `std::cin` — как будто данные напечатал человек с клавиатуры.
3. **Возврат данных — через стандартный вывод**: C++ печатает отсортированный массив, Python забирает из `result.stdout` и парсит обратно в список чисел.
4. **Бонус**: сравнение с `sorted()` в Python — ученики видят цифру, которая отвечает на вопрос «зачем вообще C++?».

