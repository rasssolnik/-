прога

import tkinter as tk
from tkinter import ttk, messagebox
from PIL import Image, ImageTk
import psycopg2
import os
from datetime import datetime

# ==================== ПОДКЛЮЧЕНИЕ К БАЗЕ ====================
DB_CONFIG = {
    'host': 'localhost',
    'database': 'obuv_magazin',
    'user': 'postgres',
    'password': '1234'          # ЗАМЕНИ НА СВОЙ ПАРОЛЬ
}

def get_db_connection():
    return psycopg2.connect(**DB_CONFIG)

# ==================== ГЛАВНОЕ ПРИЛОЖЕНИЕ ====================
class ShoeStoreApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Обувь - Магазин обуви")
        self.root.geometry("1100x700")
        self.current_user = None   # {'fio': ..., 'role': ...}
        
        # Установка иконки (если файл есть)
        if os.path.exists("logo.ico"):
            self.root.iconbitmap("logo.ico")
        
        self.show_login()
    
    # ========== ОКНО ВХОДА ==========
    def show_login(self):
        self.clear_window()
        
        # Фрейм по центру
        frame = tk.Frame(self.root, bg='white')
        frame.place(relx=0.5, rely=0.4, anchor='center')
        
        # Логотип (если есть)
        if os.path.exists("logo.png"):
            img = Image.open("logo.png")
            img = img.resize((150, 80))
            logo = ImageTk.PhotoImage(img)
            logo_label = tk.Label(frame, image=logo, bg='white')
            logo_label.image = logo
            logo_label.grid(row=0, column=0, columnspan=2, pady=10)
        
        tk.Label(frame, text="Авторизация", font=("Times New Roman", 20, "bold"),
                 bg='white', fg='black').grid(row=1, column=0, columnspan=2, pady=10)
        
        tk.Label(frame, text="Логин (email):", font=("Times New Roman", 12),
                 bg='white').grid(row=2, column=0, padx=5, pady=5, sticky='e')
        self.entry_login = tk.Entry(frame, font=("Times New Roman", 12), width=25)
        self.entry_login.grid(row=2, column=1, padx=5, pady=5)
        
        tk.Label(frame, text="Пароль:", font=("Times New Roman", 12),
                 bg='white').grid(row=3, column=0, padx=5, pady=5, sticky='e')
        self.entry_password = tk.Entry(frame, show="*", font=("Times New Roman", 12), width=25)
        self.entry_password.grid(row=3, column=1, padx=5, pady=5)
        
        btn_frame = tk.Frame(frame, bg='white')
        btn_frame.grid(row=4, column=0, columnspan=2, pady=15)
        
        tk.Button(btn_frame, text="Войти", command=self.login,
                  font=("Times New Roman", 11), bg='#7FFF00', width=10).pack(side='left', padx=5)
        tk.Button(btn_frame, text="Войти как гость", command=self.guest_login,
                  font=("Times New Roman", 11), bg='#00FA9A', width=15).pack(side='left', padx=5)
    
    # ========== ЛОГИКА ВХОДА ==========
    def login(self):
        login = self.entry_login.get().strip()
        password = self.entry_password.get().strip()
        
        conn = get_db_connection()
        cur = conn.cursor()
        cur.execute("SELECT ФИО, Роль FROM Пользователь WHERE Логин=%s AND Пароль=%s",
                    (login, password))
        user = cur.fetchone()
        cur.close()
        conn.close()
        
        if user:
            self.current_user = {'fio': user[0], 'role': user[1]}
            self.show_products()
        else:
            messagebox.showerror("Ошибка", "Неверный логин или пароль")
    
    def guest_login(self):
        self.current_user = {'fio': 'Гость', 'role': 'гость'}
        self.show_products()
    
    # ========== ГЛАВНЫЙ ЭКРАН СПИСОК ТОВАРОВ ==========
    def show_products(self):
        self.clear_window()
        
        # Верхняя панель
        top_frame = tk.Frame(self.root, bg='white')
        top_frame.pack(fill='x', padx=10, pady=5)
        
        # Логотип (маленький)
        if os.path.exists("logo.png"):
            img = Image.open("logo.png")
            img = img.resize((80, 40))
            logo_small = ImageTk.PhotoImage(img)
            logo_label = tk.Label(top_frame, image=logo_small, bg='white')
            logo_label.image = logo_small
            logo_label.pack(side='left', padx=5)
        
        tk.Label(top_frame, text="Каталог обуви", font=("Times New Roman", 18, "bold"),
                 bg='white').pack(side='left', padx=20)
        
        # ФИО пользователя (правый верхний угол)
        tk.Label(top_frame, text=self.current_user['fio'], font=("Times New Roman", 10),
                 bg='white', fg='gray').pack(side='right', padx=10)
        
        # Кнопка выхода
        tk.Button(top_frame, text="Выйти", command=self.logout,
                  font=("Times New Roman", 10), bg='#FFA07A').pack(side='right', padx=5)
        
        # Таблица товаров
        columns = ('Артикул', 'Наименование', 'Категория', 'Цена', 'Скидка%', 'Цена со скидкой', 'Кол-во', 'Фото')
        self.tree = ttk.Treeview(self.root, columns=columns, show='headings', height=20)
        
        for col in columns:
            self.tree.heading(col, text=col)
            width = 100 if col != 'Наименование' else 180
            self.tree.column(col, width=width)
        
        self.tree.pack(fill='both', expand=True, padx=10, pady=10)
        
        # Скроллбар
        scroll = ttk.Scrollbar(self.root, orient='vertical', command=self.tree.yview)
        scroll.pack(side='right', fill='y')
        self.tree.configure(yscrollcommand=scroll.set)
        
        # Загрузка данных
        self.load_products()
        
        # Привязка клика для показа фото (опционально)
        self.tree.bind('<Double-1>', self.show_product_image)
    
    # ========== ЗАГРУЗКА ТОВАРОВ ИЗ БД С ПОДСВЕТКОЙ ==========
    def load_products(self):
        # Очистка
        for row in self.tree.get_children():
            self.tree.delete(row)
        
        conn = get_db_connection()
        cur = conn.cursor()
        cur.execute("""
            SELECT Артикул, Наименование, Категория, Цена, Скидка, КоличествоНаСкладе, Фото
            FROM Товар
        """)
        products = cur.fetchall()
        cur.close()
        conn.close()
        
        for prod in products:
            artikul, name, category, price, discount, quantity, photo = prod
            
            # Расчёт цены со скидкой
            if discount > 0:
                final_price = price * (100 - discount) / 100
                price_text = f"{price:.2f}"
                final_price_text = f"{final_price:.2f}"
            else:
                price_text = f"{price:.2f}"
                final_price_text = ""
            
            # Формируем отображение цены
            if discount > 0:
                price_display = f"{price_text} → {final_price_text}"
            else:
                price_display = price_text
            
            # Вставка строки
            item_id = self.tree.insert('', 'end', values=(
                artikul, name, category, price_display, f"{discount}%",
                f"{final_price_text}", quantity, photo or ''
            ))
            
            # Подсветка строки
            tags = []
            if quantity == 0:
                tags.append('out_of_stock')
            elif discount > 15:
                tags.append('high_discount')
            
            if tags:
                self.tree.item(item_id, tags=tuple(tags))
        
        # Настройка цветов
        self.tree.tag_configure('high_discount', background='#2E8B57')
        self.tree.tag_configure('out_of_stock', background='#ADD8E6')
    
    def show_product_image(self, event):
        selected = self.tree.selection()
        if not selected:
            return
        artikul = self.tree.item(selected[0])['values'][0]
        
        conn = get_db_connection()
        cur = conn.cursor()
        cur.execute("SELECT Фото FROM Товар WHERE Артикул=%s", (artikul,))
        photo_name = cur.fetchone()[0]
        cur.close()
        conn.close()
        
        # Путь к фото
        photo_path = os.path.join('photos', photo_name) if photo_name else None
        if not photo_path or not os.path.exists(photo_path):
            photo_path = 'photos/picture.png'
        
        # Окно с фото
        img_window = tk.Toplevel(self.root)
        img_window.title(f"Фото товара {artikul}")
        try:
            img = Image.open(photo_path)
            img = img.resize((300, 200))
            photo = ImageTk.PhotoImage(img)
            label = tk.Label(img_window, image=photo)
            label.image = photo
            label.pack(padx=10, pady=10)
        except:
            tk.Label(img_window, text="Не удалось загрузить изображение").pack(padx=20, pady=20)
    
    # ========== ВЫХОД ==========
    def logout(self):
        self.current_user = None
        self.show_login()
    
    # ========== ОЧИСТКА ОКНА ==========
    def clear_window(self):
        for widget in self.root.winfo_children():
            widget.destroy()
    
    # ========== ЗАВЕРШЕНИЕ ==========
    def run(self):
        self.root.mainloop()

# ==================== ЗАПУСК ====================
if __name__ == "__main__":
    root = tk.Tk()
    app = ShoeStoreApp(root)
    app.run()# -

.......

импорт Ексель (код в той же папке где и Ексель)
import pandas as pd
import psycopg2
import re

# ==================== ПОДКЛЮЧЕНИЕ ====================
conn = psycopg2.connect(
    host="localhost",
    database="obuv_magazin",
    user="postgres",
    password="ТВОЙ_ПАРОЛЬ"
)
cur = conn.cursor()

# ==================== 1. ТОВАРЫ ====================
df_tovar = pd.read_excel('Tovar.xlsx')
for _, row in df_tovar.iterrows():
    cur.execute("""
        INSERT INTO Товар (Артикул, Наименование, ЕдиницаИзмерения, Цена, Поставщик, 
                           Производитель, Категория, Скидка, КоличествоНаСкладе, Описание, Фото)
        VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s)
        ON CONFLICT (Артикул) DO NOTHING
    """, (
        row['Артикул'], row['Наименование товара'], row['Единица измерения'],
        row['Цена'], row['Поставщик'], row['Производитель'], row['Категория товара'],
        row['Действующая скидка'], row['Кол-во на складе'], row['Описание товара'], row['Фото']
    ))
print("✓ Товары загружены")

# ==================== 2. ПОЛЬЗОВАТЕЛИ ====================
df_users = pd.read_excel('user_import.xlsx')
for _, row in df_users.iterrows():
    cur.execute("""
        INSERT INTO Пользователь (Роль, ФИО, Логин, Пароль)
        VALUES (%s, %s, %s, %s)
        ON CONFLICT (Логин) DO NOTHING
    """, (row['Роль сотрудника'], row['ФИО'], row['Логин'], row['Пароль']))
print("✓ Пользователи загружены")

# ==================== 3. ПУНКТЫ ВЫДАЧИ ====================
df_punkty = pd.read_excel('Пункты выдачи_import.xlsx', header=None, names=['Адрес'])
for _, row in df_punkty.iterrows():
    cur.execute("""
        INSERT INTO ПунктВыдачи (Адрес)
        VALUES (%s)
        ON CONFLICT (Адрес) DO NOTHING
    """, (row['Адрес'],))
print("✓ Пункты выдачи загружены")

# ==================== 4. ПОЛУЧАЕМ СООТВЕТСТВИЕ ID АДРЕСОВ ====================
cur.execute("SELECT ID, Адрес FROM ПунктВыдачи")
addr_rows = cur.fetchall()
# Создаём словарь: номер из Excel → реальный ID в БД
# ВНИМАНИЕ: в файле Заказ_import.xlsx адреса записаны как 1, 11, 2, 15...
# Это номера строк в файле пунктов выдачи (начиная с 1)
addr_index_to_id = {}
for idx, (db_id, address) in enumerate(addr_rows, start=1):
    addr_index_to_id[idx] = db_id

print("Соответствие индексов и ID:", addr_index_to_id)

# ==================== 5. ЗАКАЗЫ И СОСТАВ ЗАКАЗОВ ====================
df_orders = pd.read_excel('Заказ_import.xlsx')

for _, row in df_orders.iterrows():
    # Получаем ID пункта выдачи по индексу из файла
    address_index = row['Адрес пункта выдачи']
    address_id = addr_index_to_id.get(address_index, None)
    
    if address_id is None:
        print(f"⚠️ Не найден адрес для индекса {address_index}, пропускаем заказ {row['Номер заказа']}")
        continue
    
    # Вставляем заказ
    cur.execute("""
        INSERT INTO Заказ (НомерЗаказа, ДатаЗаказа, ДатаДоставки, 
                           АдресВыдачиID, КлиентФИО, КодПолучения, СтатусЗаказа)
        VALUES (%s, %s, %s, %s, %s, %s, %s)
        ON CONFLICT (НомерЗаказа) DO NOTHING
    """, (
        row['Номер заказа'],
        pd.to_datetime(row['Дата заказа']).date() if pd.notna(row['Дата заказа']) else None,
        pd.to_datetime(row['Дата доставки']).date() if pd.notna(row['Дата доставки']) else None,
        address_id,
        row['ФИО авторизированного клиента'],
        row['Код для получения'],
        row['Статус заказа']
    ))
    
    # ========== РАЗБОР ПОЛЯ "Артикул заказа" ==========
    # Пример: "А112Т4, 2, F635R4, 2"
    articul_str = str(row['Артикул заказа'])
    
    # Регулярка ищет: БУКВЫ+ЦИФРЫ, ЗАПЯТАЯ, ПРОБЕЛ, ЧИСЛО
    # Например: "А112Т4, 2" → ('А112Т4', '2')
    pattern = r'([A-Za-z0-9]+),\s*(\d+)'
    matches = re.findall(pattern, articul_str)
    
    for articul, quantity in matches:
        cur.execute("""
            INSERT INTO СоставЗаказа (НомерЗаказа, Артикул, Количество)
            VALUES (%s, %s, %s)
        """, (row['Номер заказа'], articul, int(quantity)))
        print(f"  → Товар {articul} x{quantity} в заказ {row['Номер заказа']}")

print("✓ Заказы и состав заказов загружены")

conn.commit()
cur.close()
conn.close()
print("✅ ИМПОРТ ПОЛНОСТЬЮ ЗАВЕРШЁН!")

.......


sql таблицы

-- 1. Товары
CREATE TABLE Товар (
    Артикул TEXT PRIMARY KEY,
    Наименование TEXT NOT NULL,
    ЕдиницаИзмерения TEXT NOT NULL,
    Цена REAL NOT NULL,
    Поставщик TEXT,
    Производитель TEXT,
    Категория TEXT,
    Скидка INTEGER DEFAULT 0,
    КоличествоНаСкладе INTEGER NOT NULL,
    Описание TEXT,
    Фото TEXT
);

-- 2. Пользователи
CREATE TABLE Пользователь (
    ID INTEGER PRIMARY KEY AUTOINCREMENT,
    Роль TEXT NOT NULL,
    ФИО TEXT NOT NULL,
    Логин TEXT UNIQUE NOT NULL,
    Пароль TEXT NOT NULL
);

-- 3. Пункты выдачи
CREATE TABLE ПунктВыдачи (
    ID INTEGER PRIMARY KEY AUTOINCREMENT,
    Адрес TEXT NOT NULL
);

-- 4. Заказы
CREATE TABLE Заказ (
    НомерЗаказа INTEGER PRIMARY KEY,
    ДатаЗаказа TEXT NOT NULL,
    ДатаДоставки TEXT,
    АдресВыдачиID INTEGER,
    КлиентФИО TEXT NOT NULL,
    КодПолучения INTEGER,
    СтатусЗаказа TEXT,
    FOREIGN KEY (АдресВыдачиID) REFERENCES ПунктВыдачи(ID)
);

-- 5. Состав заказа (многие-ко-многим)
CREATE TABLE СоставЗаказа (
    ID INTEGER PRIMARY KEY AUTOINCREMENT,
    НомерЗаказа INTEGER,
    Артикул TEXT,
    Количество INTEGER NOT NULL,
    FOREIGN KEY (НомерЗаказа) REFERENCES Заказ(НомерЗаказа),
    FOREIGN KEY (Артикул) REFERENCES Товар(Артикул)
);

....

второй код приложения 

import tkinter as tk
from tkinter import ttk, messagebox
from PIL import Image, ImageTk
import psycopg2
import os

# ==================== КОНФИГУРАЦИЯ ПОДКЛЮЧЕНИЯ К БД ====================
DB_CONFIG = {
    'host': 'localhost',
    'port': 5432,
    'database': 'obuv_magazin',
    'user': 'postgres',
    'password': 'ТВОЙ_ПАРОЛЬ'          # ЗАМЕНИ НА СВОЙ
}

def get_db_connection():
    return psycopg2.connect(**DB_CONFIG)

# ==================== ГЛАВНОЕ ПРИЛОЖЕНИЕ ====================
class ShoeStoreApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Обувь - Магазин обуви")
        self.root.geometry("1200x700")
        self.current_user = None   # {'fio': '...', 'role': '...'}
        
        # Установка иконки (опционально)
        if os.path.exists("logo.ico"):
            self.root.iconbitmap("logo.ico")
        
        self.show_login()
    
    # ==================== ОКНО ВХОДА ====================
    def show_login(self):
        self.clear_window()
        
        # Центральный фрейм
        frame = tk.Frame(self.root, bg='white')
        frame.place(relx=0.5, rely=0.4, anchor='center')
        
        # Логотип (опционально)
        if os.path.exists("logo.png"):
            try:
                img = Image.open("logo.png")
                img = img.resize((150, 80))
                logo = ImageTk.PhotoImage(img)
                logo_label = tk.Label(frame, image=logo, bg='white')
                logo_label.image = logo
                logo_label.grid(row=0, column=0, columnspan=2, pady=10)
            except:
                pass
        
        tk.Label(frame, text="Авторизация", font=("Times New Roman", 20, "bold"),
                 bg='white', fg='black').grid(row=1, column=0, columnspan=2, pady=10)
        
        tk.Label(frame, text="Логин (email):", font=("Times New Roman", 12),
                 bg='white').grid(row=2, column=0, padx=5, pady=5, sticky='e')
        self.entry_login = tk.Entry(frame, font=("Times New Roman", 12), width=25)
        self.entry_login.grid(row=2, column=1, padx=5, pady=5)
        
        tk.Label(frame, text="Пароль:", font=("Times New Roman", 12),
                 bg='white').grid(row=3, column=0, padx=5, pady=5, sticky='e')
        self.entry_password = tk.Entry(frame, show="*", font=("Times New Roman", 12), width=25)
        self.entry_password.grid(row=3, column=1, padx=5, pady=5)
        
        btn_frame = tk.Frame(frame, bg='white')
        btn_frame.grid(row=4, column=0, columnspan=2, pady=15)
        
        tk.Button(btn_frame, text="Войти", command=self.login,
                  font=("Times New Roman", 11), bg='#7FFF00', width=10).pack(side='left', padx=5)
        tk.Button(btn_frame, text="Войти как гость", command=self.guest_login,
                  font=("Times New Roman", 11), bg='#00FA9A', width=15).pack(side='left', padx=5)
    
    # ==================== ЛОГИКА ВХОДА ====================
    def login(self):
        login = self.entry_login.get().strip()
        password = self.entry_password.get().strip()
        
        if not login or not password:
            messagebox.showerror("Ошибка", "Введите логин и пароль")
            return
        
        try:
            conn = get_db_connection()
            cur = conn.cursor()
            cur.execute("SELECT ФИО, Роль FROM Пользователь WHERE Логин=%s AND Пароль=%s",
                        (login, password))
            user = cur.fetchone()
            cur.close()
            conn.close()
        except Exception as e:
            messagebox.showerror("Ошибка БД", f"Не удалось подключиться к базе данных:\n{e}")
            return
        
        if user:
            self.current_user = {'fio': user[0], 'role': user[1]}
            self.show_products()
        else:
            messagebox.showerror("Ошибка", "Неверный логин или пароль")
    
    def guest_login(self):
        self.current_user = {'fio': 'Гость', 'role': 'гость'}
        self.show_products()
    
    # ==================== ГЛАВНЫЙ ЭКРАН (СПИСОК ТОВАРОВ) ====================
    def show_products(self):
        self.clear_window()
        
        # Верхняя панель
        top_frame = tk.Frame(self.root, bg='white')
        top_frame.pack(fill='x', padx=10, pady=5)
        
        # Логотип маленький (опционально)
        if os.path.exists("logo.png"):
            try:
                img = Image.open("logo.png")
                img = img.resize((80, 40))
                logo_small = ImageTk.PhotoImage(img)
                logo_label = tk.Label(top_frame, image=logo_small, bg='white')
                logo_label.image = logo_small
                logo_label.pack(side='left', padx=5)
            except:
                pass
        
        tk.Label(top_frame, text="Каталог обуви", font=("Times New Roman", 18, "bold"),
                 bg='white').pack(side='left', padx=20)
        
        # ФИО пользователя (правый верхний угол)
        tk.Label(top_frame, text=self.current_user['fio'], font=("Times New Roman", 10),
                 bg='white', fg='gray').pack(side='right', padx=10)
        
        # Кнопка выхода
        tk.Button(top_frame, text="Выйти", command=self.logout,
                  font=("Times New Roman", 10), bg='#FFA07A').pack(side='right', padx=5)
        
        # Таблица (Treeview)
        columns = ('Артикул', 'Наименование', 'Категория', 'Цена', 'Скидка', 'Цена со скидкой', 'Кол-во', 'Фото')
        self.tree = ttk.Treeview(self.root, columns=columns, show='headings', height=20)
        
        # Настройка заголовков и ширины
        col_widths = {'Артикул': 100, 'Наименование': 180, 'Категория': 120, 'Цена': 100,
                      'Скидка': 70, 'Цена со скидкой': 120, 'Кол-во': 80, 'Фото': 100}
        for col in columns:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=col_widths.get(col, 100))
        
        self.tree.pack(fill='both', expand=True, padx=10, pady=10)
        
        # Скроллбар
        scroll_y = ttk.Scrollbar(self.root, orient='vertical', command=self.tree.yview)
        scroll_y.pack(side='right', fill='y')
        self.tree.configure(yscrollcommand=scroll_y.set)
        
        # Загрузка данных
        self.load_products()
        
        # Двойной клик для показа фото
        self.tree.bind('<Double-1>', self.show_product_image)
    
    # ==================== ЗАГРУЗКА ТОВАРОВ ИЗ БД ====================
    def load_products(self):
        # Очистка таблицы
        for row in self.tree.get_children():
            self.tree.delete(row)
        
        try:
            conn = get_db_connection()
            cur = conn.cursor()
            cur.execute("""
                SELECT Артикул, Наименование, Категория, Цена, Скидка, 
                       КоличествоНаСкладе, Фото
                FROM Товар
                ORDER BY Наименование
            """)
            products = cur.fetchall()
            cur.close()
            conn.close()
        except Exception as e:
            messagebox.showerror("Ошибка БД", f"Не удалось загрузить товары:\n{e}")
            return
        
        for prod in products:
            artikul, name, category, price, discount, quantity, photo = prod
            
            # Расчёт цены со скидкой
            if discount and discount > 0:
                final_price = price * (100 - discount) / 100
                price_display = f"{price:.2f}"
                final_price_display = f"{final_price:.2f}"
                discount_display = f"{discount}%"
            else:
                price_display = f"{price:.2f}"
                final_price_display = ""
                discount_display = "0%"
            
            # Вставка строки
            item_id = self.tree.insert('', 'end', values=(
                artikul, name, category, price_display, discount_display,
                final_price_display, quantity, photo or ''
            ))
            
            # Применение подсветки
            tags = []
            if quantity == 0:
                tags.append('out_of_stock')
            elif discount and discount > 15:
                tags.append('high_discount')
            
            if tags:
                self.tree.item(item_id, tags=tuple(tags))
        
        # Настройка цветов подсветки
        self.tree.tag_configure('high_discount', background='#2E8B57')
        self.tree.tag_configure('out_of_stock', background='#ADD8E6')
    
    # ==================== ПОКАЗ ФОТО ТОВАРА ====================
    def show_product_image(self, event):
        selected = self.tree.selection()
        if not selected:
            return
        
        values = self.tree.item(selected[0])['values']
        artikul = values[0]
        photo_name = values[7] if len(values) > 7 else ''
        
        # Определяем путь к фото
        photo_path = None
        if photo_name and os.path.exists(os.path.join('photos', photo_name)):
            photo_path = os.path.join('photos', photo_name)
        elif os.path.exists('photos/picture.png'):
            photo_path = 'photos/picture.png'
        
        # Создаём окно с фото
        img_window = tk.Toplevel(self.root)
        img_window.title(f"Фото товара {artikul}")
        img_window.geometry("400x300")
        
        if photo_path:
            try:
                img = Image.open(photo_path)
                img = img.resize((350, 250))
                photo_img = ImageTk.PhotoImage(img)
                label = tk.Label(img_window, image=photo_img)
                label.image = photo_img
                label.pack(padx=10, pady=10)
            except Exception as e:
                tk.Label(img_window, text=f"Ошибка загрузки фото:\n{e}", 
                         font=("Times New Roman", 12)).pack(padx=20, pady=20)
        else:
            tk.Label(img_window, text="Изображение отсутствует", 
                     font=("Times New Roman", 14)).pack(padx=20, pady=20)
    
    # ==================== ВЫХОД ====================
    def logout(self):
        self.current_user = None
        self.show_login()
    
    # ==================== ОЧИСТКА ОКНА ====================
    def clear_window(self):
        for widget in self.root.winfo_children():
            widget.destroy()

# ==================== ЗАПУСК ====================
if __name__ == "__main__":
    root = tk.Tk()
    app = ShoeStoreApp(root)
    root.mainloop()

библиотеки pip install psycopg2-binary pillow

project/
│
├── main.py                 (главный файл приложения)
├── photos/                 (папка с фото товаров: 1.jpg, 2.jpg ...)
│   └── picture.png         (заглушка, должна быть)
├── logo.ico                (иконка приложения, если есть)
├── logo.png                (логотип для главной формы)


.....

со всеми Изменениями 

import tkinter as tk
from tkinter import ttk, messagebox
from PIL import Image, ImageTk
import psycopg2
import os

# ==================== КОНФИГУРАЦИЯ БД ====================
DB_CONFIG = {
    'host': 'localhost',
    'port': 5432,
    'database': 'obuv_magazin',
    'user': 'postgres',
    'password': 'ТВОЙ_ПАРОЛЬ'          # ЗАМЕНИ
}

def get_db_connection():
    return psycopg2.connect(**DB_CONFIG)

# ==================== ПРИЛОЖЕНИЕ ====================
class ShoeStoreApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Обувь - Магазин обуви")
        self.root.geometry("1200x700")
        self.current_user = None
        
        # Установка иконки приложения (Icon.ico)
        if os.path.exists("logo.ico"):
            self.root.iconbitmap("logo.ico")
        elif os.path.exists("Icon.ico"):
            self.root.iconbitmap("Icon.ico")
        
        self.show_login()
    
    # ==================== ОКНО ВХОДА ====================
    def show_login(self):
        self.clear_window()
        
        frame = tk.Frame(self.root, bg='white')
        frame.place(relx=0.5, rely=0.4, anchor='center')
        
        # Логотип (Icon.png или logo.png)
        logo_path = None
        if os.path.exists("logo.png"):
            logo_path = "logo.png"
        elif os.path.exists("Icon.png"):
            logo_path = "Icon.png"
        elif os.path.exists("Icon.JPG"):
            logo_path = "Icon.JPG"
        
        if logo_path:
            try:
                img = Image.open(logo_path)
                img = img.resize((150, 80))
                logo = ImageTk.PhotoImage(img)
                logo_label = tk.Label(frame, image=logo, bg='white')
                logo_label.image = logo
                logo_label.grid(row=0, column=0, columnspan=2, pady=10)
            except:
                pass
        
        tk.Label(frame, text="Авторизация", font=("Times New Roman", 20, "bold"),
                 bg='white', fg='black').grid(row=1, column=0, columnspan=2, pady=10)
        
        tk.Label(frame, text="Логин (email):", font=("Times New Roman", 12),
                 bg='white').grid(row=2, column=0, padx=5, pady=5, sticky='e')
        self.entry_login = tk.Entry(frame, font=("Times New Roman", 12), width=25)
        self.entry_login.grid(row=2, column=1, padx=5, pady=5)
        
        tk.Label(frame, text="Пароль:", font=("Times New Roman", 12),
                 bg='white').grid(row=3, column=0, padx=5, pady=5, sticky='e')
        self.entry_password = tk.Entry(frame, show="*", font=("Times New Roman", 12), width=25)
        self.entry_password.grid(row=3, column=1, padx=5, pady=5)
        
        btn_frame = tk.Frame(frame, bg='white')
        btn_frame.grid(row=4, column=0, columnspan=2, pady=15)
        
        tk.Button(btn_frame, text="Войти", command=self.login,
                  font=("Times New Roman", 11), bg='#7FFF00', width=10).pack(side='left', padx=5)
        tk.Button(btn_frame, text="Войти как гость", command=self.guest_login,
                  font=("Times New Roman", 11), bg='#00FA9A', width=15).pack(side='left', padx=5)
    
    # ==================== ЛОГИКА ВХОДА ====================
    def login(self):
        login = self.entry_login.get().strip()
        password = self.entry_password.get().strip()
        
        if not login or not password:
            messagebox.showerror("Ошибка", "Введите логин и пароль")
            return
        
        try:
            conn = get_db_connection()
            cur = conn.cursor()
            cur.execute("SELECT ФИО, Роль FROM Пользователь WHERE Логин=%s AND Пароль=%s",
                        (login, password))
            user = cur.fetchone()
            cur.close()
            conn.close()
        except Exception as e:
            messagebox.showerror("Ошибка БД", f"Не удалось подключиться:\n{e}")
            return
        
        if user:
            self.current_user = {'fio': user[0], 'role': user[1]}
            self.show_products()
        else:
            messagebox.showerror("Ошибка", "Неверный логин или пароль")
    
    def guest_login(self):
        self.current_user = {'fio': 'Гость', 'role': 'гость'}
        self.show_products()
    
    # ==================== ГЛАВНЫЙ ЭКРАН ====================
    def show_products(self):
        self.clear_window()
        
        # Верхняя панель
        top_frame = tk.Frame(self.root, bg='white')
        top_frame.pack(fill='x', padx=10, pady=5)
        
        # Маленький логотип
        logo_path = None
        if os.path.exists("logo.png"):
            logo_path = "logo.png"
        elif os.path.exists("Icon.png"):
            logo_path = "Icon.png"
        
        if logo_path:
            try:
                img = Image.open(logo_path)
                img = img.resize((80, 40))
                logo_small = ImageTk.PhotoImage(img)
                logo_label = tk.Label(top_frame, image=logo_small, bg='white')
                logo_label.image = logo_small
                logo_label.pack(side='left', padx=5)
            except:
                pass
        
        tk.Label(top_frame, text="Каталог обуви", font=("Times New Roman", 18, "bold"),
                 bg='white').pack(side='left', padx=20)
        
        tk.Label(top_frame, text=self.current_user['fio'], font=("Times New Roman", 10),
                 bg='white', fg='gray').pack(side='right', padx=10)
        
        tk.Button(top_frame, text="Выйти", command=self.logout,
                  font=("Times New Roman", 10), bg='#FFA07A').pack(side='right', padx=5)
        
        # Таблица товаров
        columns = ('Артикул', 'Наименование', 'Категория', 'Цена', 'Скидка', 'Цена со скидкой', 'Кол-во', 'Фото')
        self.tree = ttk.Treeview(self.root, columns=columns, show='headings', height=20)
        
        col_widths = {'Артикул': 100, 'Наименование': 180, 'Категория': 120, 'Цена': 100,
                      'Скидка': 70, 'Цена со скидкой': 120, 'Кол-во': 80, 'Фото': 100}
        for col in columns:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=col_widths.get(col, 100))
        
        self.tree.pack(fill='both', expand=True, padx=10, pady=10)
        
        scroll_y = ttk.Scrollbar(self.root, orient='vertical', command=self.tree.yview)
        scroll_y.pack(side='right', fill='y')
        self.tree.configure(yscrollcommand=scroll_y.set)
        
        self.load_products()
        self.tree.bind('<Double-1>', self.show_product_image)
    
    # ==================== ЗАГРУЗКА ТОВАРОВ ====================
    def load_products(self):
        for row in self.tree.get_children():
            self.tree.delete(row)
        
        try:
            conn = get_db_connection()
            cur = conn.cursor()
            cur.execute("""
                SELECT Артикул, Наименование, Категория, Цена, Скидка, 
                       КоличествоНаСкладе, Фото
                FROM Товар
                ORDER BY Наименование
            """)
            products = cur.fetchall()
            cur.close()
            conn.close()
        except Exception as e:
            messagebox.showerror("Ошибка БД", f"Не удалось загрузить товары:\n{e}")
            return
        
        for prod in products:
            artikul, name, category, price, discount, quantity, photo = prod
            
            if discount and discount > 0:
                final_price = price * (100 - discount) / 100
                price_display = f"{price:.2f}"
                final_price_display = f"{final_price:.2f}"
                discount_display = f"{discount}%"
            else:
                price_display = f"{price:.2f}"
                final_price_display = ""
                discount_display = "0%"
            
            item_id = self.tree.insert('', 'end', values=(
                artikul, name, category, price_display, discount_display,
                final_price_display, quantity, photo or ''
            ))
            
            tags = []
            if quantity == 0:
                tags.append('out_of_stock')
            elif discount and discount > 15:
                tags.append('high_discount')
            
            if tags:
                self.tree.item(item_id, tags=tuple(tags))
        
        self.tree.tag_configure('high_discount', background='#2E8B57')
        self.tree.tag_configure('out_of_stock', background='#ADD8E6')
    
    # ==================== ПОКАЗ ФОТО (из папки photos) ====================
    def show_product_image(self, event):
        selected = self.tree.selection()
        if not selected:
            return
        
        values = self.tree.item(selected[0])['values']
        artikul = values[0]
        photo_name = values[7] if len(values) > 7 else ''
        
        # Ищем фото в папке photos
        photo_path = None
        if photo_name and os.path.exists(os.path.join('photos', photo_name)):
            photo_path = os.path.join('photos', photo_name)
        elif os.path.exists('photos/picture.png'):
            photo_path = 'photos/picture.png'
        
        img_window = tk.Toplevel(self.root)
        img_window.title(f"Фото товара {artikul}")
        img_window.geometry("400x300")
        
        if photo_path:
            try:
                img = Image.open(photo_path)
                img = img.resize((350, 250))
                photo_img = ImageTk.PhotoImage(img)
                label = tk.Label(img_window, image=photo_img)
                label.image = photo_img
                label.pack(padx=10, pady=10)
            except Exception as e:
                tk.Label(img_window, text=f"Ошибка загрузки:\n{e}").pack(padx=20, pady=20)
        else:
            tk.Label(img_window, text="Изображение отсутствует").pack(padx=20, pady=20)
    
    def logout(self):
        self.current_user = None
        self.show_login()
    
    def clear_window(self):
        for widget in self.root.winfo_children():
            widget.destroy()

# ==================== ЗАПУСК ====================
if __name__ == "__main__":
    root = tk.Tk()
    app = ShoeStoreApp(root)
    root.mainloop()

плюс апдейтнуть фото в постное

-- Обновление фото для первых 10 товаров (у которых есть фото в папке)
UPDATE Товар SET Фото = '1.jpg' WHERE Артикул = 'А112Т4';
UPDATE Товар SET Фото = '2.jpg' WHERE Артикул = 'F635R4';
UPDATE Товар SET Фото = '3.jpg' WHERE Артикул = 'H782T5';
UPDATE Товар SET Фото = '4.jpg' WHERE Артикул = 'G783F5';
UPDATE Товар SET Фото = '5.jpg' WHERE Артикул = 'J384T6';
UPDATE Товар SET Фото = '6.jpg' WHERE Артикул = 'D572U8';
UPDATE Товар SET Фото = '7.jpg' WHERE Артикул = 'F572H7';
UPDATE Товар SET Фото = '8.jpg' WHERE Артикул = 'D329H3';
UPDATE Товар SET Фото = '9.jpg' WHERE Артикул = 'B320R5';
UPDATE Товар SET Фото = '10.jpg' WHERE Артикул = 'G432E4';

-- Для остальных товаров (у которых в Excel поле Фото было пустым)
-- Оставляем NULL (приложение покажет заглушку picture.png)
-- Либо можно явно указать NULL:
UPDATE Товар SET Фото = NULL WHERE Артикул IN (
    'S213E3', 'E482R4', 'S634B5', 'K345R4', 'O754F4',
    'G531F4', 'J542F5', 'B431R5', 'P764G4', 'C436G5',
    'F427R5', 'N457T5', 'D364R4', 'S326R5', 'L754R4',
    'M542T5', 'D268G5', 'T324F5', 'K358H6', 'H535R5'
);

Демэкзамен/
│
├── main.py                 (твой код приложения)
│
├── photos/                 (папка для фото товаров)
│   ├── 1.jpg
│   ├── 2.jpg
│   ├── 3.jpg
│   ├── 4.jpg
│   ├── 5.jpg
│   ├── 6.jpg
│   ├── 7.jpg
│   ├── 8.jpg
│   ├── 9.jpg
│   ├── 10.jpg
│   └── picture.png         (заглушка)
│
├── logo.ico                (иконка приложения — будет в заголовке окна)
├── logo.png                (логотип на главной форме — можешь использовать Icon.png)
│
├── Tovar.xlsx
├── user_import.xlsx
├── Заказ_import.xlsx
└── Пункты выдачи_import.xlsx