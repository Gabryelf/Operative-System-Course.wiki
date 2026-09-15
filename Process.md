"""
Демонстрация: процессы vs потоки + замер памяти и времени.
Запуск: python process_demo.py
"""

import os
import sys
import time
import threading
import multiprocessing
import tracemalloc

# ============================================================
# 1. ФУНКЦИЯ, КОТОРУЮ БУДЕМ ЗАПУСКАТЬ В ПРОЦЕССАХ И ПОТОКАХ
# ============================================================
def heavy_work(name, iterations=1_000_000):
    """
    Имитация полезной работы: считаем сумму квадратов.
    Возвращает результат и информацию о процессе/потоке.
    """
    # Узнаём, кто мы: процесс или поток
    pid = os.getpid()                    # ID процесса (одинаковый для потоков одного процесса)
    thread_name = threading.current_thread().name  # Имя текущего потока
    
    # Замеряем время
    start = time.time()
    
    # Полезная работа
    total = 0
    for i in range(iterations):
        total += i * i
    
    elapsed = time.time() - start
    
    # Возвращаем результат работы
    return {
        "name": name,
        "pid": pid,
        "thread": thread_name,
        "result": total,
        "time": elapsed,
    }


# ============================================================
# 2. ЗАМЕР ПАМЯТИ ЧЕРЕЗ tracemalloc
# ============================================================
def measure_memory_of_function(func, *args, **kwargs):
    """
    Запускает функцию и замеряет, сколько памяти она заняла.
    Возвращает: (результат_функции, пиковая_память_в_МБ)
    """
    tracemalloc.start()          # Начинаем следить за памятью
    result = func(*args, **kwargs)  # Запускаем функцию
    current, peak = tracemalloc.get_traced_memory()  # Получаем статистику
    tracemalloc.stop()           # Останавливаем слежение
    
    peak_mb = peak / (1024 * 1024)  # Переводим байты в мегабайты
    return result, peak_mb


# ============================================================
# 3. ДЕМОНСТРАЦИЯ 1: ПОСЛЕДОВАТЕЛЬНЫЙ ЗАПУСК (без процессов и потоков)
# ============================================================
def demo_sequential():
    print("\n" + "=" * 60)
    print("🐢 ДЕМО 1: ПОСЛЕДОВАТЕЛЬНЫЙ ЗАПУСК (без потоков)")
    print("=" * 60)
    
    start_total = time.time()
    
    # Запускаем функцию 3 раза подряд
    for i in range(3):
        result, mem = measure_memory_of_function(heavy_work, f"Задача-{i+1}")
        print(f"  {result['name']}: PID={result['pid']}, "
              f"поток={result['thread']}, "
              f"время={result['time']:.3f}с, "
              f"память={mem:.2f} МБ")
    
    total_time = time.time() - start_total
    print(f"\n  ⏱️  Общее время: {total_time:.3f}с")
    print("  💡 Всё выполнялось в ОДНОМ процессе и ОДНОМ потоке.")


# ============================================================
# 4. ДЕМОНСТРАЦИЯ 2: ПОТОКИ (threading)
# ============================================================
def demo_threads():
    print("\n" + "=" * 60)
    print("🧵 ДЕМО 2: ПОТОКИ (threading)")
    print("=" * 60)
    
    start_total = time.time()
    results = []
    
    # Функция-обёртка для потока
    def worker(name):
        res = heavy_work(name)
        results.append(res)
    
    # Создаём 3 потока
    threads = []
    for i in range(3):
        t = threading.Thread(target=worker, args=(f"Поток-{i+1}",))
        threads.append(t)
        t.start()   # Запускаем поток
    
    # Ждём завершения всех потоков
    for t in threads:
        t.join()
    
    total_time = time.time() - start_total
    
    # Показываем результаты
    for res in results:
        print(f"  {res['name']}: PID={res['pid']}, "
              f"поток={res['thread']}, "
              f"время={res['time']:.3f}с")
    
    print(f"\n  ⏱️  Общее время: {total_time:.3f}с")
    print("  💡 Все потоки в ОДНОМ процессе (PID одинаковый),")
    print("     но у каждого своё имя потока.")
    print("  ⚠️  Из-за GIL в Python потоки НЕ работают параллельно")
    print("     на CPU-задачах. Они хороши для ввода-вывода.")


# ============================================================
# 5. ДЕМОНСТРАЦИЯ 3: ПРОЦЕССЫ (multiprocessing)
# ============================================================
def demo_processes():
    print("\n" + "=" * 60)
    print("⚙️  ДЕМО 3: ПРОЦЕССЫ (multiprocessing)")
    print("=" * 60)
    
    start_total = time.time()
    
    # Создаём пул из 3 процессов
    with multiprocessing.Pool(processes=3) as pool:
        # Запускаем 3 задачи параллельно
        tasks = [f"Процесс-{i+1}" for i in range(3)]
        results = pool.map(heavy_work, tasks)
    
    total_time = time.time() - start_total
    
    # Показываем результаты
    for res in results:
        print(f"  {res['name']}: PID={res['pid']}, "
              f"поток={res['thread']}, "
              f"время={res['time']:.3f}с")
    
    print(f"\n  ⏱️  Общее время: {total_time:.3f}с")
    print("  💡 У каждого процесса СВОЙ PID (разные номера),")
    print("     и они работают параллельно на разных ядрах.")
    print("  ✅  Процессы обходят GIL и реально ускоряют CPU-задачи.")


# ============================================================
# 6. ДЕМОНСТРАЦИЯ 4: ЗАМЕР ПАМЯТИ ДЛЯ ПРОЦЕССА И ПОТОКА
# ============================================================
def demo_memory_comparison():
    print("\n" + "=" * 60)
    print("🧠 ДЕМО 4: СРАВНЕНИЕ ПАМЯТИ (процесс vs поток)")
    print("=" * 60)
    
    # --- Замер памяти для ПОТОКА ---
    print("\n  📊 Поток (threading):")
    tracemalloc.start()
    t = threading.Thread(target=heavy_work, args=("Тест-поток",))
    t.start()
    t.join()
    current, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print(f"     Пиковая память потока: {peak / (1024*1024):.2f} МБ")
    
    # --- Замер памяти для ПРОЦЕССА ---
    print("\n  📊 Процесс (multiprocessing):")
    # Память процесса замеряем через psutil, если он есть
    try:
        import psutil
        parent = psutil.Process(os.getpid())
        
        # Создаём процесс
        p = multiprocessing.Process(target=heavy_work, args=("Тест-процесс",))
        p.start()
        p.join()
        
        # Смотрим память родителя (главного процесса)
        mem_parent = parent.memory_info().rss / (1024 * 1024)
        print(f"     Память родительского процесса: {mem_parent:.2f} МБ")
        print("     (Дочерний процесс имеет свою отдельную память)")
    except ImportError:
        print("     ⚠️  Установите psutil для замера памяти процессов:")
        print("        pip install psutil")
    
    print("\n  💡 ВЫВОД:")
    print("     • Поток делит память с процессом → экономно")
    print("     • Процесс имеет свою память → дороже, но изолирован")


# ============================================================
# 7. ГЛАВНАЯ ФУНКЦИЯ
# ============================================================
def main():
    print("=" * 60)
    print("   ДЕМОНСТРАЦИЯ: ПРОЦЕССЫ, ПОТОКИ, ПАМЯТЬ, ВРЕМЯ")
    print("=" * 60)
    print(f"Главный процесс: PID={os.getpid()}")
    print(f"Ядер CPU: {multiprocessing.cpu_count()}")
    print(f"Потоков в главном процессе: {threading.active_count()}")
    
    # Запускаем все демонстрации
    demo_sequential()
    demo_threads()
    demo_processes()
    demo_memory_comparison()
    
    print("\n" + "=" * 60)
    print("✅ ДЕМОНСТРАЦИЯ ЗАВЕРШЕНА")
    print("=" * 60)


if __name__ == "__main__":
    main()