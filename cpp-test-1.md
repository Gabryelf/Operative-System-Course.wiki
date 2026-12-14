```cpp
// =============================================================
//  logan — анализатор логов веб-сервера (базовая, кривая версия)
//  Сборка: g++ -std=c++17 -O0 logan.cpp -o logan
//  Правило: ускоряем секции, но контрольные суммы должны
//           совпасть с базовыми. Иначе — «улучшение» сломало всё.
// =============================================================

#include <iostream>
#include <fstream>
#include <sstream>
#include <string>
#include <vector>
#include <map>
#include <chrono>
#include <iomanip>
#include <random>

const int         LINES  = 300000;
const std::string LOG    = "access.log";
const std::string REPORT = "report.txt";

unsigned long long hash_str(const std::string& s, unsigned long long h) {
    for (unsigned char c : s) h = h * 131 + c;
    return h;
}

// ---------- генерация тестового лога (детерминированная) ----------
void generate_log_if_missing() {
    std::ifstream f(LOG);
    if (f.good()) return;
    std::ofstream out(LOG);
    std::mt19937 rng(1234);
    const char* levels[]  = {"INFO", "WARN", "ERROR"};
    const char* users[]   = {"alice","bob","carol","dave","eve","frank","grace","henry"};
    const char* actions[] = {
        "GET /index.html", "GET /about", "POST /login", "GET /products",
        "POST /cart", "GET /static/app.js", "POST /api/orders", "GET /favicon.ico"
    };
    for (int i = 0; i < LINES; ++i) {
        int day = 1 + rng() % 3, hour = rng() % 24, min = rng() % 60, sec = rng() % 60;
        out << "2026-12-" << (day < 10 ? "0" : "") << day << ' '
            << (hour < 10 ? "0" : "") << hour << ':' << (min < 10 ? "0" : "") << min
            << ':' << (sec < 10 ? "0" : "") << sec << ' '
            << levels[rng() % 3] << " user=" << users[rng() % 8]
            << " action=\"" << actions[rng() % 8] << "\"\n";
    }
}

// ---------- СЕКЦИЯ 1. Загрузка лога в память ----------
unsigned long long section_load() {
    std::ifstream in(LOG);
    std::vector<std::string> lines;
    std::string tmp;
    while (std::getline(in, tmp)) lines.push_back(tmp);
    unsigned long long h = lines.size();
    for (const std::string& s : lines) h = h * 131 + s.size();
    return h;
}

// ---------- СЕКЦИЯ 2. Подсчёт уровней INFO/WARN/ERROR ----------
unsigned long long section_levels() {
    std::ifstream in(LOG);
    std::map<std::string, int> counts;
    std::string line;
    while (std::getline(in, line)) {
        std::istringstream iss(line);          // поток на каждую строку — дорого
        std::string date, time, level;
        iss >> date >> time >> level;
        counts[level]++;
    }
    unsigned long long h = 0;
    for (auto& p : counts) h = h * 1000003 + p.second;
    return h;
}

// ---------- СЕКЦИЯ 3. Извлечение сообщений об ошибках ----------
unsigned long long section_errors() {
    std::ifstream in(LOG);
    std::map<std::string, int> msgs;
    std::string line;
    while (std::getline(in, line)) {
        if (line.find("ERROR") == std::string::npos) continue;
        size_t a = line.find("action=\"");
        if (a == std::string::npos) continue;
        a += 8;
        size_t b = line.find('"', a);
        std::string msg = line.substr(a, b - a);
        msgs[msg]++;
    }
    unsigned long long h = 0;
    for (auto& p : msgs) h = h * 1000003 + (unsigned long long)p.first[0] + p.second;
    return h;
}

// ---------- СЕКЦИЯ 4. Статистика по часам ----------
unsigned long long section_hours() {
    std::ifstream in(LOG);
    std::map<std::string, int> hours;          // строковый ключ для числа!
    std::string line;
    while (std::getline(in, line)) {
        std::string hour = line.substr(11, 2);
        hours[hour]++;
    }
    unsigned long long h = 0;
    for (auto& p : hours) h = h * 100 + p.second;
    return h;
}

// ---------- СЕКЦИЯ 5. Кто что делал (пользователь × действие) ----------
unsigned long long section_users() {
    std::ifstream in(LOG);
    std::map<std::string, std::map<std::string, int>> table;
    std::string line;
    while (std::getline(in, line)) {
        size_t u = line.find("user=");
        size_t ue = line.find(' ', u);
        std::string user = line.substr(u + 5, ue - (u + 5));
        size_t a = line.find("action=\"") + 8;
        size_t b = line.find('"', a);
        std::string action = line.substr(a, b - a);
        table[user][action]++;
    }
    unsigned long long h = 0;
    for (auto& u : table)
        for (auto& a : u.second)
            h = h * 31 + a.second + u.first.size();
    return h;
}

// ---------- СЕКЦИЯ 6. Сборка текстового отчёта ----------
unsigned long long section_report() {
    std::ifstream in(LOG);
    std::string report;
    report += "=== ОТЧЁТ ===\n";
    int errorCount = 0;
    std::string line;
    while (std::getline(in, line)) {
        if (line.find("ERROR") != std::string::npos) {
            errorCount++;
            report = report + "  [ошибка] " + line + "\n";  // полная копия строки!
        } else {
            report = report + line + "\n";
        }
    }
    report = report + "Всего ошибок: " + std::to_string(errorCount) + "\n";
    std::ofstream out(REPORT);
    out << report;
    return hash_str(report, report.size());
}

// ---------- хронометраж ----------
template <typename F>
void run(const std::string& name, F fn) {
    auto t0 = std::chrono::steady_clock::now();
    unsigned long long cs = fn();
    auto t1 = std::chrono::steady_clock::now();
    double ms = std::chrono::duration<double, std::milli>(t1 - t0).count();
    std::cout << std::setw(10) << std::left << name
              << std::setw(8) << std::fixed << std::setprecision(0) << ms
              << " ms   checksum: " << cs << "\n";
}

int main() {
    generate_log_if_missing();
    std::cout << "=== Анализатор логов ===\n";
    run("load",    section_load);
    run("levels",  section_levels);
    run("errors",  section_errors);
    run("hours",   section_hours);
    run("users",   section_users);
    run("report",  section_report);
    return 0;
}
```