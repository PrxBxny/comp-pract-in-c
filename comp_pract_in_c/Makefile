# Явно указываем командную оболочку Windows для корректной работы команды del
SHELL = cmd.exe

# Переменные: компилятор, архиватор и флаги компиляции
CC = gcc
AR = ar
CFLAGS = -Wall
DBGFLAGS = -g
PICFLAGS = -fPIC

# Фиктивные цели (не являются именами файлов)
.PHONY: all clean help
.PHONY: lab1 lab1_prog1 lab1_prog2 lab1_prog2_lib lab1_prog3 lab1_prog3_lib lab1_stages
.PHONY: lab2 lab2_prog1 lab2_prog2 lab2_prog3
.PHONY: lab3

# Цель по умолчанию (выполняется при запуске команды make без параметров)
all: lab1 lab2 lab3

# Вывод справки по всем доступным целям
help:
	@chcp 1251 >nul
	@echo Доступные цели сборки:
	@echo   make                 - собрать программы всех лабораторных работ (1, 2, 3)
	@echo   make lab1            - собрать все программы ЛР 1
	@echo   make lab1_prog1      - ЛР 1, программа 1 (lab1/1.exe)
	@echo   make lab1_stages     - ЛР 1, этапы компиляции и оптимизации (.i, .s)
	@echo   make lab1_prog2      - ЛР 1, программа 2 через объектные файлы (lab1/prog2.exe)
	@echo   make lab1_prog2_lib  - ЛР 1, программа 2 через библиотеку libstring.a
	@echo   make lab1_prog3      - ЛР 1, программа 3 через объектные файлы (lab1/prog3.exe)
	@echo   make lab1_prog3_lib  - ЛР 1, программа 3 через библиотеку libstring.a
	@echo   make lab2            - собрать все программы ЛР 2 (с отладочной информацией -g)
	@echo   make lab2_prog1      - ЛР 2, программа 1 (lab2/1.exe)
	@echo   make lab2_prog2      - ЛР 2, программа 2 (lab2/2.exe)
	@echo   make lab2_prog3      - ЛР 2, программа 3 через libstringio.a (lab2/3.exe)
	@echo   make lab3            - собрать ЛР 3 (lab3/app.exe и библиотеки .dll)
	@echo   make clean           - очистить подкаталоги от .o, .a, .dll, .exe, .i, .s

# ЛР1
# Сводная цель для сборки всех программ 1-й работы
lab1: lab1_prog1 lab1_prog2 lab1_prog2_lib lab1_prog3 lab1_prog3_lib

# Короткие псевдонимы целей для удобного запуска из консоли
lab1_prog1: lab1/1.exe
lab1_prog2: lab1/prog2.exe
lab1_prog2_lib: lab1/prog2_lib.exe
lab1_prog3: lab1/prog3.exe
lab1_prog3_lib: lab1/prog3_lib.exe
lab1_stages: lab1/1.i lab1/1.s lab1/1_O1.s lab1/1_O2.s lab1/1_O3.s

# Препроцессирование, ассемблирование и уровни оптимизации для программы 1
# $< - первая зависимость (исходный .c файл), $@ - текущая цель
lab1/1.i: lab1/1.c
	$(CC) -E $< -o $@

lab1/1.s: lab1/1.c
	$(CC) -S $< -o $@

lab1/1_O1.s: lab1/1.c
	$(CC) -S -O1 $< -o $@

lab1/1_O2.s: lab1/1.c
	$(CC) -S -O2 $< -o $@

lab1/1_O3.s: lab1/1.c
	$(CC) -S -O3 $< -o $@

# Компиляция и линковка программы 1
lab1/1.o: lab1/1.c
	$(CC) $(CFLAGS) -c $< -o $@

lab1/1.exe: lab1/1.o
	$(CC) $< -o $@

# Общие модули ввода/вывода и обработки массивов
lab1/arrio.o: lab1/arrio.c lab1/arrio.h
	$(CC) $(CFLAGS) -c $< -o $@

lab1/arr_processing.o: lab1/arr_processing.c lab1/arr_processing.h
	$(CC) $(CFLAGS) -c $< -o $@

# Создание статической библиотеки libstring.a ($^ - список всех зависимостей)
lab1/libstring.a: lab1/arrio.o lab1/arr_processing.o
	$(AR) crs $@ $^

# Компиляция объектных файлов программ 2 и 3
lab1/2.o: lab1/2.c lab1/arrio.h lab1/arr_processing.h
	$(CC) $(CFLAGS) -c $< -o $@

lab1/3.o: lab1/3.c lab1/arrio.h lab1/arr_processing.h
	$(CC) $(CFLAGS) -c $< -o $@

# Линковка программы 2 (через объектные файлы и через статическую библиотеку)
lab1/prog2.exe: lab1/2.o lab1/arrio.o lab1/arr_processing.o
	$(CC) $^ -o $@

lab1/prog2_lib.exe: lab1/2.o lab1/libstring.a
	$(CC) $< -Llab1 -lstring -o $@

# Линковка программы 3 (через объектные файлы и через статическую библиотеку)
lab1/prog3.exe: lab1/3.o lab1/arrio.o lab1/arr_processing.o
	$(CC) $^ -o $@

lab1/prog3_lib.exe: lab1/3.o lab1/libstring.a
	$(CC) $< -Llab1 -lstring -o $@

# ЛР2
# Сводная цель для 2-й работы (все файлы собираются с флагом -g для отладчика GDB)
lab2: lab2_prog1 lab2_prog2 lab2_prog3

lab2_prog1: lab2/1.exe
lab2_prog2: lab2/2.exe
lab2_prog3: lab2/3.exe

# Программа 1
lab2/1.o: lab2/1.c
	$(CC) $(CFLAGS) $(DBGFLAGS) -c $< -o $@

lab2/1.exe: lab2/1.o
	$(CC) $(DBGFLAGS) $< -o $@

# Программа 2
lab2/2.o: lab2/2.c
	$(CC) $(CFLAGS) $(DBGFLAGS) -c $< -o $@

lab2/2.exe: lab2/2.o
	$(CC) $(DBGFLAGS) $< -o $@

# Статическая библиотека ввода/вывода строки
lab2/stringio.o: lab2/stringio.c lab2/stringio.h
	$(CC) $(CFLAGS) $(DBGFLAGS) -c $< -o $@

lab2/libstringio.a: lab2/stringio.o
	$(AR) crs $@ $^

# Программа 3 (подключает статическую библиотеку libstringio.a)
lab2/3.o: lab2/3.c lab2/stringio.h
	$(CC) $(CFLAGS) $(DBGFLAGS) -c $< -o $@

lab2/3.exe: lab2/3.o lab2/libstringio.a
	$(CC) $(DBGFLAGS) $< -Llab2 -lstringio -o $@

# ЛР3
# Цель для 3-й работы: сборка динамических библиотек (.dll) и основного приложения
lab3: lab3/app.exe

# Динамическая библиотека для работы с массивом (-fPIC и -shared)
lab3/libarray.o: lab3/libarray.c lab3/libarray.h
	$(CC) $(CFLAGS) $(PICFLAGS) -c $< -o $@

lab3/libarray.dll: lab3/libarray.o
	$(CC) -shared $< -o $@

# Динамическая библиотека для работы с матрицей (-fPIC и -shared)
lab3/libmatrix.o: lab3/libmatrix.c lab3/libmatrix.h
	$(CC) $(CFLAGS) $(PICFLAGS) -c $< -o $@

lab3/libmatrix.dll: lab3/libmatrix.o
	$(CC) -shared $< -o $@

# Объектные файлы загрузчика и основной программы
lab3/loader.o: lab3/loader.c lab3/loader.h lab3/libarray.h lab3/libmatrix.h
	$(CC) $(CFLAGS) -c $< -o $@

lab3/main.o: lab3/main.c lab3/loader.h
	$(CC) $(CFLAGS) -c $< -o $@

# Сборка app.exe (зависит также от обеих DLL, чтобы они собрались автоматически)
lab3/app.exe: lab3/main.o lab3/loader.o lab3/libarray.dll lab3/libmatrix.dll
	$(CC) lab3/main.o lab3/loader.o -o $@

# Очистка
# Удаление всех сгенерированных файлов во всех подкаталогах
clean:
	@if exist lab1\*.o del /Q lab1\*.o
	@if exist lab1\*.a del /Q lab1\*.a
	@if exist lab1\*.exe del /Q lab1\*.exe
	@if exist lab1\*.i del /Q lab1\*.i
	@if exist lab1\*.s del /Q lab1\*.s
	@if exist lab2\*.o del /Q lab2\*.o
	@if exist lab2\*.a del /Q lab2\*.a
	@if exist lab2\*.exe del /Q lab2\*.exe
	@if exist lab3\*.o del /Q lab3\*.o
	@if exist lab3\*.dll del /Q lab3\*.dll
	@if exist lab3\*.exe del /Q lab3\*.exe