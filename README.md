import tkinter as tk
from tkinter import ttk, messagebox, simpledialog
import sqlite3
from datetime import datetime, date
import json
import os

class MODELO:
    def __init__(self):
        self.root = tk.Tk()
        self.root.title("MODELO - Sistema de Control de Inventario")
        self.root.geometry("1200x800")
        self.root.configure(bg="#2c3e50")
        
        # Variables globales
        self.usuario_actual = None
        self.tipo_negocio_actual = None
        
        # Crear base de datos
        self.init_database()
        
        # Configurar estilos
        self.setup_styles()
        
        # Mostrar pantalla de login
        self.show_login()
    
    def init_database(self):
        """Inicializar base de datos SQLite"""
        self.conn = sqlite3.connect('modelo_inventario.db')
        self.cursor = self.conn.cursor()
        
        # Tabla de usuarios
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS usuarios (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                nombre TEXT NOT NULL,
                pin TEXT NOT NULL,
                tipo_negocio TEXT NOT NULL,
                activo INTEGER DEFAULT 1
            )
        ''')
        
        # Tabla de productos
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS productos (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                codigo TEXT UNIQUE NOT NULL,
                nombre TEXT NOT NULL,
                precio_compra REAL NOT NULL,
                precio_venta REAL NOT NULL,
                stock INTEGER NOT NULL,
                stock_minimo INTEGER DEFAULT 5,
                categoria TEXT NOT NULL,
                usuario_id INTEGER,
                fecha_registro DATE DEFAULT CURRENT_DATE,
                FOREIGN KEY (usuario_id) REFERENCES usuarios (id)
            )
        ''')
        
        # Tabla de ventas
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS ventas (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                codigo_producto TEXT NOT NULL,
                cantidad INTEGER NOT NULL,
                precio_unitario REAL NOT NULL,
                total REAL NOT NULL,
                fecha DATETIME DEFAULT CURRENT_TIMESTAMP,
                usuario_id INTEGER,
                FOREIGN KEY (usuario_id) REFERENCES usuarios (id)
            )
        ''')
        
        # Tabla de arqueos
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS arqueos (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                fecha DATE NOT NULL,
                total_ventas REAL NOT NULL,
                gastos REAL DEFAULT 0,
                efectivo_caja REAL NOT NULL,
                diferencia REAL NOT NULL,
                usuario_id INTEGER,
                FOREIGN KEY (usuario_id) REFERENCES usuarios (id)
            )
        ''')
        
        # Tabla de devoluciones
        self.cursor.execute('''
            CREATE TABLE IF NOT EXISTS devoluciones (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                codigo_error TEXT NOT NULL,
                codigo_producto TEXT NOT NULL,
                cantidad INTEGER NOT NULL,
                motivo TEXT NOT NULL,
                fecha DATETIME DEFAULT CURRENT_TIMESTAMP,
                usuario_id INTEGER,
                FOREIGN KEY (usuario_id) REFERENCES usuarios (id)
            )
        ''')
        
        self.conn.commit()
        
        # Crear usuario admin por defecto
        self.cursor.execute("SELECT * FROM usuarios WHERE nombre='admin'")
        if not self.cursor.fetchone():
            self.cursor.execute(
                "INSERT INTO usuarios (nombre, pin, tipo_negocio) VALUES (?, ?, ?)",
                ('admin', '1234', 'Farmacia')
            )
            self.conn.commit()
    
    def setup_styles(self):
        """Configurar estilos de la aplicación"""
        style = ttk.Style()
        style.theme_use('clam')
        
        # Configurar colores
        style.configure('Title.TLabel', 
                       background='#2c3e50', 
                       foreground='#ecf0f1', 
                       font=('Arial', 16, 'bold'))
        
        style.configure('Subtitle.TLabel', 
                       background='#2c3e50', 
                       foreground='#bdc3c7', 
                       font=('Arial', 10))
        
        style.configure('Custom.TButton',
                       background='#3498db',
                       foreground='white',
                       font=('Arial', 10, 'bold'))
    
    def clear_window(self):
        """Limpiar ventana principal"""
        for widget in self.root.winfo_children():
            widget.destroy()
    
    def show_login(self):
        """Mostrar pantalla de login"""
        self.clear_window()
        
        # Frame principal de login
        login_frame = tk.Frame(self.root, bg="#34495e", relief="raised", bd=2)
        login_frame.place(relx=0.5, rely=0.5, anchor="center", width=400, height=300)
        
        # Título
        title_label = ttk.Label(login_frame, text="MODELO", style='Title.TLabel')
        title_label.configure(background='#34495e')
        title_label.pack(pady=20)
        
        subtitle_label = ttk.Label(login_frame, text="Sistema de Control de Inventario", style='Subtitle.TLabel')
        subtitle_label.configure(background='#34495e')
        subtitle_label.pack()
        
        # Campo usuario
        tk.Label(login_frame, text="Usuario:", bg="#34495e", fg="white", font=("Arial", 10)).pack(pady=(30,5))
        self.user_entry = tk.Entry(login_frame, font=("Arial", 10), width=20)
        self.user_entry.pack(pady=5)
        
        # Campo PIN
        tk.Label(login_frame, text="PIN:", bg="#34495e", fg="white", font=("Arial", 10)).pack(pady=(10,5))
        self.pin_entry = tk.Entry(login_frame, font=("Arial", 10), width=20, show="*")
        self.pin_entry.pack(pady=5)
        
        # Botones
        button_frame = tk.Frame(login_frame, bg="#34495e")
        button_frame.pack(pady=20)
        
        login_btn = tk.Button(button_frame, text="Ingresar", command=self.login, 
                             bg="#27ae60", fg="white", font=("Arial", 10, "bold"), width=12)
        login_btn.pack(side="left", padx=5)
        
        new_user_btn = tk.Button(button_frame, text="Nuevo Usuario", command=self.show_new_user, 
                                bg="#e67e22", fg="white", font=("Arial", 10, "bold"), width=12)
        new_user_btn.pack(side="left", padx=5)
        
        # Bind Enter key
        self.root.bind('<Return>', lambda event: self.login())
    
    def login(self):
        """Verificar credenciales y acceder al sistema"""
        usuario = self.user_entry.get().strip()
        pin = self.pin_entry.get().strip()
        
        if not usuario or not pin:
            messagebox.showerror("Error", "Por favor ingrese usuario y PIN")
            return
        
        self.cursor.execute("SELECT id, tipo_negocio FROM usuarios WHERE nombre=? AND pin=? AND activo=1", 
                           (usuario, pin))
        result = self.cursor.fetchone()
        
        if result:
            self.usuario_actual = result[0]
            self.tipo_negocio_actual = result[1]
            self.show_main_menu()
        else:
            messagebox.showerror("Error", "Credenciales incorrectas")
    
    def show_new_user(self):
        """Mostrar formulario para nuevo usuario"""
        new_window = tk.Toplevel(self.root)
        new_window.title("Nuevo Usuario")
        new_window.geometry("350x400")
        new_window.configure(bg="#34495e")
        new_window.transient(self.root)
        new_window.grab_set()
        
        # Campos del formulario
        tk.Label(new_window, text="Crear Nuevo Usuario", bg="#34495e", fg="white", 
                font=("Arial", 14, "bold")).pack(pady=20)
        
        tk.Label(new_window, text="Nombre de Usuario:", bg="#34495e", fg="white").pack(pady=(10,5))
        name_entry = tk.Entry(new_window, font=("Arial", 10), width=25)
        name_entry.pack(pady=5)
        
        tk.Label(new_window, text="PIN (4 dígitos):", bg="#34495e", fg="white").pack(pady=(10,5))
        pin_entry = tk.Entry(new_window, font=("Arial", 10), width=25, show="*")
        pin_entry.pack(pady=5)
        
        tk.Label(new_window, text="Tipo de Negocio:", bg="#34495e", fg="white").pack(pady=(10,5))
        business_combo = ttk.Combobox(new_window, values=[
            "Farmacia", "Mini Market", "Servicio Técnico", 
            "Accesorios Celulares", "Productos Electrónicos", "Ferretería"
        ], width=22, state="readonly")
        business_combo.pack(pady=5)
        
        def create_user():
            nombre = name_entry.get().strip()
            pin = pin_entry.get().strip()
            tipo_negocio = business_combo.get()
            
            if not all([nombre, pin, tipo_negocio]):
                messagebox.showerror("Error", "Todos los campos son obligatorios")
                return
            
            if len(pin) != 4 or not pin.isdigit():
                messagebox.showerror("Error", "El PIN debe tener exactamente 4 dígitos")
                return
            
            try:
                self.cursor.execute("INSERT INTO usuarios (nombre, pin, tipo_negocio) VALUES (?, ?, ?)",
                                   (nombre, pin, tipo_negocio))
                self.conn.commit()
                messagebox.showinfo("Éxito", "Usuario creado correctamente")
                new_window.destroy()
            except sqlite3.IntegrityError:
                messagebox.showerror("Error", "Ya existe un usuario con ese nombre")
        
        tk.Button(new_window, text="Crear Usuario", command=create_user, 
                 bg="#27ae60", fg="white", font=("Arial", 10, "bold")).pack(pady=20)
    
    def show_main_menu(self):
        """Mostrar menú principal del sistema"""
        self.clear_window()
        
        # Header
        header_frame = tk.Frame(self.root, bg="#2c3e50", height=80)
        header_frame.pack(fill="x")
        header_frame.pack_propagate(False)
        
        title_label = ttk.Label(header_frame, text=f"MODELO - {self.tipo_negocio_actual}", 
                               style='Title.TLabel')
        title_label.pack(pady=20)
        
        # Botón de logout
        logout_btn = tk.Button(header_frame, text="Cerrar Sesión", command=self.show_login,
                              bg="#e74c3c", fg="white", font=("Arial", 9))
        logout_btn.place(x=1100, y=15)
        
        # Menu principal
        main_frame = tk.Frame(self.root, bg="#ecf0f1")
        main_frame.pack(fill="both", expand=True, padx=20, pady=20)
        
        # Grid de botones del menú
        buttons_data = [
            ("Gestión de Productos", self.show_products, "#3498db"),
            ("Realizar Venta", self.show_sales, "#27ae60"),
            ("Arqueo de Caja", self.show_cash_count, "#f39c12"),
            ("Reportes y Balance", self.show_reports, "#9b59b6"),
            ("Devoluciones", self.show_returns, "#e67e22"),
            ("Configuración", self.show_config, "#95a5a6")
        ]
        
        row = 0
        col = 0
        for text, command, color in buttons_data:
            btn = tk.Button(main_frame, text=text, command=command,
                           bg=color, fg="white", font=("Arial", 12, "bold"),
                           width=20, height=3, relief="raised", bd=3)
            btn.grid(row=row, column=col, padx=15, pady=15, sticky="nsew")
            
            col += 1
            if col > 2:
                col = 0
                row += 1
        
        # Configurar grid weights
        for i in range(3):
            main_frame.grid_columnconfigure(i, weight=1)
        for i in range(2):
            main_frame.grid_rowconfigure(i, weight=1)
    
    def show_products(self):
        """Mostrar gestión de productos"""
        product_window = tk.Toplevel(self.root)
        product_window.title("Gestión de Productos")
        product_window.geometry("1000x600")
        product_window.configure(bg="#ecf0f1")
        
        # Frame de controles
        control_frame = tk.Frame(product_window, bg="#ecf0f1")
        control_frame.pack(fill="x", padx=10, pady=10)
        
        tk.Button(control_frame, text="Agregar Producto", command=lambda: self.add_product(product_window),
                 bg="#27ae60", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=5)
        
        tk.Button(control_frame, text="Editar Producto", command=lambda: self.edit_product(product_window),
                 bg="#3498db", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=5)
        
        tk.Button(control_frame, text="Eliminar Producto", command=lambda: self.delete_product(product_window),
                 bg="#e74c3c", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=5)
        
        # Búsqueda
        search_frame = tk.Frame(control_frame, bg="#ecf0f1")
        search_frame.pack(side="right")
        
        tk.Label(search_frame, text="Buscar:", bg="#ecf0f1").pack(side="left", padx=5)
        search_entry = tk.Entry(search_frame, font=("Arial", 10))
        search_entry.pack(side="left", padx=5)
        
        tk.Button(search_frame, text="🔍", command=lambda: self.search_products(product_window, search_entry.get()),
                 font=("Arial", 10)).pack(side="left", padx=5)
        
        # Treeview para productos
        columns = ("Código", "Nombre", "P.Compra", "P.Venta", "Stock", "Stock Mín", "Categoría")
        self.products_tree = ttk.Treeview(product_window, columns=columns, show="headings", height=20)
        
        for col in columns:
            self.products_tree.heading(col, text=col)
            self.products_tree.column(col, width=120, anchor="center")
        
        # Scrollbar
        scrollbar = ttk.Scrollbar(product_window, orient="vertical", command=self.products_tree.yview)
        self.products_tree.configure(yscrollcommand=scrollbar.set)
        
        self.products_tree.pack(side="left", fill="both", expand=True, padx=(10,0), pady=10)
        scrollbar.pack(side="right", fill="y", padx=(0,10), pady=10)
        
        # Cargar productos
        self.load_products()
    
    def load_products(self):
        """Cargar productos en el treeview"""
        for item in self.products_tree.get_children():
            self.products_tree.delete(item)
        
        self.cursor.execute("""
            SELECT codigo, nombre, precio_compra, precio_venta, stock, stock_minimo, categoria
            FROM productos WHERE usuario_id = ?
            ORDER BY nombre
        """, (self.usuario_actual,))
        
        for row in self.cursor.fetchall():
            # Marcar en rojo si stock bajo
            tags = ("low_stock",) if row[4] <= row[5] else ()
            self.products_tree.insert("", "end", values=row, tags=tags)
        
        # Configurar color para stock bajo
        self.products_tree.tag_configure("low_stock", background="#ffcccc")
    
    def add_product(self, parent):
        """Agregar nuevo producto"""
        self.product_form(parent, "Agregar Producto", None)
    
    def edit_product(self, parent):
        """Editar producto seleccionado"""
        selected = self.products_tree.selection()
        if not selected:
            messagebox.showwarning("Advertencia", "Seleccione un producto para editar")
            return
        
        item = self.products_tree.item(selected[0])
        values = item['values']
        self.product_form(parent, "Editar Producto", values)
    
    def product_form(self, parent, title, data=None):
        """Formulario para agregar/editar productos"""
        form_window = tk.Toplevel(parent)
        form_window.title(title)
        form_window.geometry("400x500")
        form_window.configure(bg="#ecf0f1")
        form_window.transient(parent)
        form_window.grab_set()
        
        # Campos del formulario
        fields = {}
        
        tk.Label(form_window, text=title, bg="#ecf0f1", font=("Arial", 14, "bold")).pack(pady=15)
        
        field_names = [
            ("Código/Código de Barras:", "codigo"),
            ("Nombre del Producto:", "nombre"),
            ("Precio de Compra:", "precio_compra"),
            ("Precio de Venta:", "precio_venta"),
            ("Stock Inicial:", "stock"),
            ("Stock Mínimo:", "stock_minimo"),
        ]
        
        for label, key in field_names:
            tk.Label(form_window, text=label, bg="#ecf0f1").pack(pady=(10,2))
            entry = tk.Entry(form_window, font=("Arial", 10), width=30)
            entry.pack(pady=2)
            fields[key] = entry
            
            # Llenar datos si es edición
            if data and key in ["codigo", "nombre", "precio_compra", "precio_venta", "stock", "stock_minimo"]:
                index = ["codigo", "nombre", "precio_compra", "precio_venta", "stock", "stock_minimo", "categoria"].index(key)
                entry.insert(0, str(data[index]))
        
        # Categoría
        tk.Label(form_window, text="Categoría:", bg="#ecf0f1").pack(pady=(10,2))
        category_combo = ttk.Combobox(form_window, values=self.get_categories(), width=27, state="readonly")
        category_combo.pack(pady=2)
        fields["categoria"] = category_combo
        
        if data:
            category_combo.set(data[6])
        
        def save_product():
            values = {}
            for key, widget in fields.items():
                values[key] = widget.get().strip()
            
            if not all(values.values()):
                messagebox.showerror("Error", "Todos los campos son obligatorios")
                return
            
            try:
                values["precio_compra"] = float(values["precio_compra"])
                values["precio_venta"] = float(values["precio_venta"])
                values["stock"] = int(values["stock"])
                values["stock_minimo"] = int(values["stock_minimo"])
            except ValueError:
                messagebox.showerror("Error", "Valores numéricos inválidos")
                return
            
            try:
                if data:  # Editar
                    self.cursor.execute("""
                        UPDATE productos SET nombre=?, precio_compra=?, precio_venta=?, 
                        stock=?, stock_minimo=?, categoria=? WHERE codigo=? AND usuario_id=?
                    """, (values["nombre"], values["precio_compra"], values["precio_venta"],
                          values["stock"], values["stock_minimo"], values["categoria"],
                          values["codigo"], self.usuario_actual))
                else:  # Agregar
                    self.cursor.execute("""
                        INSERT INTO productos (codigo, nombre, precio_compra, precio_venta, 
                        stock, stock_minimo, categoria, usuario_id) 
                        VALUES (?, ?, ?, ?, ?, ?, ?, ?)
                    """, (values["codigo"], values["nombre"], values["precio_compra"], 
                          values["precio_venta"], values["stock"], values["stock_minimo"],
                          values["categoria"], self.usuario_actual))
                
                self.conn.commit()
                messagebox.showinfo("Éxito", "Producto guardado correctamente")
                form_window.destroy()
                self.load_products()
                
            except sqlite3.IntegrityError:
                messagebox.showerror("Error", "Ya existe un producto con ese código")
        
        tk.Button(form_window, text="Guardar", command=save_product,
                 bg="#27ae60", fg="white", font=("Arial", 11, "bold")).pack(pady=20)
    
    def get_categories(self):
        """Obtener categorías según tipo de negocio"""
        categories = {
            "Farmacia": ["Medicamentos", "Cuidado Personal", "Primeros Auxilios", "Vitaminas", "Otros"],
            "Mini Market": ["Abarrotes", "Bebidas", "Snacks", "Limpieza", "Otros"],
            "Servicio Técnico": ["Repuestos", "Herramientas", "Componentes", "Accesorios", "Otros"],
            "Accesorios Celulares": ["Fundas", "Protectores", "Cargadores", "Audífonos", "Otros"],
            "Productos Electrónicos": ["Audio", "Video", "Computación", "Gaming", "Otros"],
            "Ferretería": ["Herramientas", "Materiales", "Pinturas", "Electricidad", "Otros"]
        }
        return categories.get(self.tipo_negocio_actual, ["General", "Otros"])
    
    def delete_product(self, parent):
        """Eliminar producto seleccionado"""
        selected = self.products_tree.selection()
        if not selected:
            messagebox.showwarning("Advertencia", "Seleccione un producto para eliminar")
            return
        
        item = self.products_tree.item(selected[0])
        codigo = item['values'][0]
        
        if messagebox.askyesno("Confirmar", f"¿Eliminar el producto {codigo}?"):
            self.cursor.execute("DELETE FROM productos WHERE codigo=? AND usuario_id=?", 
                              (codigo, self.usuario_actual))
            self.conn.commit()
            self.load_products()
            messagebox.showinfo("Éxito", "Producto eliminado")
    
    def search_products(self, parent, search_term):
        """Buscar productos"""
        for item in self.products_tree.get_children():
            self.products_tree.delete(item)
        
        if search_term:
            self.cursor.execute("""
                SELECT codigo, nombre, precio_compra, precio_venta, stock, stock_minimo, categoria
                FROM productos WHERE usuario_id = ? AND (codigo LIKE ? OR nombre LIKE ?)
                ORDER BY nombre
            """, (self.usuario_actual, f"%{search_term}%", f"%{search_term}%"))
        else:
            self.cursor.execute("""
                SELECT codigo, nombre, precio_compra, precio_venta, stock, stock_minimo, categoria
                FROM productos WHERE usuario_id = ?
                ORDER BY nombre
            """, (self.usuario_actual,))
        
        for row in self.cursor.fetchall():
            tags = ("low_stock",) if row[4] <= row[5] else ()
            self.products_tree.insert("", "end", values=row, tags=tags)
        
        self.products_tree.tag_configure("low_stock", background="#ffcccc")
    
    def show_sales(self):
        """Mostrar módulo de ventas"""
        sales_window = tk.Toplevel(self.root)
        sales_window.title("Realizar Venta")
        sales_window.geometry("800x600")
        sales_window.configure(bg="#ecf0f1")
        
        # Variables para la venta
        self.current_sale = []
        self.total_sale = 0.0
        
        # Frame superior - Búsqueda de productos
        search_frame = tk.Frame(sales_window, bg="#ecf0f1")
        search_frame.pack(fill="x", padx=10, pady=10)
        
        tk.Label(search_frame, text="Código/Nombre:", bg="#ecf0f1", font=("Arial", 10, "bold")).pack(side="left")
        self.sale_search_entry = tk.Entry(search_frame, font=("Arial", 12), width=25)
        self.sale_search_entry.pack(side="left", padx=10)
        
        tk.Button(search_frame, text="Buscar", command=self.search_product_for_sale,
                 bg="#3498db", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=5)
        
        self.sale_search_entry.bind('<Return>', lambda e: self.search_product_for_sale())
        
        # Frame medio - Detalles del producto encontrado
        product_frame = tk.LabelFrame(sales_window, text="Producto", bg="#ecf0f1", font=("Arial", 10, "bold"))
        product_frame.pack(fill="x", padx=10, pady=5)
        
        self.product_info_label = tk.Label(product_frame, text="Busque un producto...", bg="#ecf0f1", font=("Arial", 10))
        self.product_info_label.pack(pady=5)
        
        # Cantidad y botón agregar
        qty_frame = tk.Frame(product_frame, bg="#ecf0f1")
        qty_frame.pack(pady=5)
        
        tk.Label(qty_frame, text="Cantidad:", bg="#ecf0f1").pack(side="left")
        self.qty_entry = tk.Entry(qty_frame, font=("Arial", 10), width=10)
        self.qty_entry.pack(side="left", padx=5)
        self.qty_entry.insert(0, "1")
        
        self.add_to_sale_btn = tk.Button(qty_frame, text="Agregar a Venta", command=self.add_to_sale,
                                        bg="#27ae60", fg="white", font=("Arial", 10, "bold"), state="disabled")
        self.add_to_sale_btn.pack(side="left", padx=10)
        
        # Frame de venta actual
        sale_frame = tk.LabelFrame(sales_window, text="Venta Actual", bg="#ecf0f1", font=("Arial", 10, "bold"))
        sale_frame.pack(fill="both", expand=True, padx=10, pady=5)
        
        # Treeview para items de venta
        sale_columns = ("Código", "Producto", "Cantidad", "Precio Unit.", "Subtotal")
        self.sale_tree = ttk.Treeview(sale_frame, columns=sale_columns, show="headings", height=10)
        
        for col in sale_columns:
            self.sale_tree.heading(col, text=col)
            self.sale_tree.column(col, width=120, anchor="center")
        
        self.sale_tree.pack(fill="both", expand=True, padx=5, pady=5)
        
        # Frame inferior - Total y finalizar venta
        total_frame = tk.Frame(sales_window, bg="#ecf0f1")
        total_frame.pack(fill="x", padx=10, pady=10)
        
        self.total_label = tk.Label(total_frame, text="TOTAL: $0.00", bg="#ecf0f1", 
                                   font=("Arial", 14, "bold"), fg="#27ae60")
        self.total_label.pack(side="left")
        
        tk.Button(total_frame, text="Limpiar Venta", command=self.clear_sale,
                 bg="#e67e22", fg="white", font=("Arial", 10, "bold")).pack(side="right", padx=5)
        
        tk.Button(total_frame, text="Finalizar Venta", command=self.complete_sale,
                 bg="#27ae60", fg="white", font=("Arial", 12, "bold")).pack(side="right", padx=5)
        
        # Variable para producto actual
        self.current_product = None
    
    def search_product_for_sale(self):
        """Buscar producto para venta"""
        search_term = self.sale_search_entry.get().strip()
        if not search_term:
            return
        
        self.cursor.execute("""
            SELECT codigo, nombre, precio_venta, stock FROM productos 
            WHERE usuario_id = ? AND (codigo = ? OR nombre LIKE ?)
        """, (self.usuario_actual, search_term, f"%{search_term}%"))
        
        result = self.cursor.fetchone()
        
        if result:
            codigo, nombre, precio, stock = result
            self.current_product = {"codigo": codigo, "nombre": nombre, "precio": precio, "stock": stock}
            
            info_text = f"Producto: {nombre}\nCódigo: {codigo}\nPrecio: ${precio:.2f}\nStock: {stock}"
            self.product_info_label.config(text=info_text)
            self.add_to_sale_btn.config(state="normal")
            
            if stock <= 0:
                self.product_info_label.config(fg="red")
                self.add_to_sale_btn.config(state="disabled")
            else:
                self.product_info_label.config(fg="black")
        else:
            self.product_info_label.config(text="Producto no encontrado", fg="red")
            self.add_to_sale_btn.config(state="disabled")
            self.current_product = None
    
    def add_to_sale(self):
        """Agregar producto a la venta actual"""
        if not self.current_product:
            return
        
        try:
            cantidad = int(self.qty_entry.get())
            if cantidad <= 0:
                raise ValueError
        except ValueError:
            messagebox.showerror("Error", "Cantidad inválida")
            return
        
        if cantidad > self.current_product["stock"]:
            messagebox.showerror("Error", "Stock insuficiente")
            return
        
        # Agregar a la venta
        subtotal = cantidad * self.current_product["precio"]
        item = {
            "codigo": self.current_product["codigo"],
            "nombre": self.current_product["nombre"],
            "cantidad": cantidad,
            "precio": self.current_product["precio"],
            "subtotal": subtotal
        }
        
        self.current_sale.append(item)
        self.total_sale += subtotal
        
        # Actualizar treeview
        self.sale_tree.insert("", "end", values=(
            item["codigo"], item["nombre"], item["cantidad"], 
            f"${item['precio']:.2f}", f"${item['subtotal']:.2f}"
        ))
        
        # Actualizar total
        self.total_label.config(text=f"TOTAL: ${self.total_sale:.2f}")
        
        # Limpiar campos
        self.sale_search_entry.delete(0, tk.END)
        self.qty_entry.delete(0, tk.END)
        self.qty_entry.insert(0, "1")
        self.product_info_label.config(text="Busque un producto...")
        self.add_to_sale_btn.config(state="disabled")
        self.current_product = None
    
    def clear_sale(self):
        """Limpiar venta actual"""
        self.current_sale = []
        self.total_sale = 0.0
        
        for item in self.sale_tree.get_children():
            self.sale_tree.delete(item)
        
        self.total_label.config(text="TOTAL: $0.00")
    
    def complete_sale(self):
        """Finalizar venta"""
        if not self.current_sale:
            messagebox.showwarning("Advertencia", "No hay productos en la venta")
            return
        
        if messagebox.askyesno("Confirmar", f"Finalizar venta por ${self.total_sale:.2f}?"):
            # Registrar venta y actualizar stock
            for item in self.current_sale:
                # Registrar venta
                self.cursor.execute("""
                    INSERT INTO ventas (codigo_producto, cantidad, precio_unitario, total, usuario_id)
                    VALUES (?, ?, ?, ?, ?)
                """, (item["codigo"], item["cantidad"], item["precio"], item["subtotal"], self.usuario_actual))
                
                # Actualizar stock
                self.cursor.execute("""
                    UPDATE productos SET stock = stock - ? WHERE codigo = ? AND usuario_id = ?
                """, (item["cantidad"], item["codigo"], self.usuario_actual))
            
            self.conn.commit()
            messagebox.showinfo("Éxito", "Venta registrada correctamente")
            self.clear_sale()
    
    def show_cash_count(self):
        """Mostrar módulo de arqueo de caja"""
        cash_window = tk.Toplevel(self.root)
        cash_window.title("Arqueo de Caja")
        cash_window.geometry("600x500")
        cash_window.configure(bg="#ecf0f1")
        
        # Obtener ventas del día
        today = date.today()
        self.cursor.execute("""
            SELECT SUM(total) FROM ventas 
            WHERE DATE(fecha) = ? AND usuario_id = ?
        """, (today, self.usuario_actual))
        
        total_ventas = self.cursor.fetchone()[0] or 0.0
        
        # Frame de información
        info_frame = tk.LabelFrame(cash_window, text="Resumen del Día", bg="#ecf0f1", font=("Arial", 12, "bold"))
        info_frame.pack(fill="x", padx=20, pady=20)
        
        tk.Label(info_frame, text=f"Fecha: {today.strftime('%d/%m/%Y')}", bg="#ecf0f1", 
                font=("Arial", 11)).pack(pady=5)
        tk.Label(info_frame, text=f"Total Ventas del Día: ${total_ventas:.2f}", bg="#ecf0f1", 
                font=("Arial", 11, "bold"), fg="#27ae60").pack(pady=5)
        
        # Frame de arqueo
        arqueo_frame = tk.LabelFrame(cash_window, text="Arqueo de Caja", bg="#ecf0f1", font=("Arial", 12, "bold"))
        arqueo_frame.pack(fill="x", padx=20, pady=10)
        
        tk.Label(arqueo_frame, text="Efectivo en Caja:", bg="#ecf0f1", font=("Arial", 10)).pack(pady=(10,5))
        efectivo_entry = tk.Entry(arqueo_frame, font=("Arial", 11), width=15)
        efectivo_entry.pack(pady=5)
        
        tk.Label(arqueo_frame, text="Gastos del Día:", bg="#ecf0f1", font=("Arial", 10)).pack(pady=(10,5))
        gastos_entry = tk.Entry(arqueo_frame, font=("Arial", 11), width=15)
        gastos_entry.pack(pady=5)
        gastos_entry.insert(0, "0.00")
        
        # Frame de resultado
        resultado_frame = tk.Frame(cash_window, bg="#ecf0f1")
        resultado_frame.pack(fill="x", padx=20, pady=20)
        
        resultado_label = tk.Label(resultado_frame, text="", bg="#ecf0f1", font=("Arial", 11, "bold"))
        resultado_label.pack(pady=10)
        
        def calcular_arqueo():
            try:
                efectivo = float(efectivo_entry.get() or 0)
                gastos = float(gastos_entry.get() or 0)
                esperado = total_ventas - gastos
                diferencia = efectivo - esperado
                
                resultado_text = f"Efectivo Esperado: ${esperado:.2f}\n"
                resultado_text += f"Efectivo Contado: ${efectivo:.2f}\n"
                resultado_text += f"Diferencia: ${diferencia:.2f}"
                
                if diferencia == 0:
                    color = "#27ae60"
                elif diferencia > 0:
                    color = "#3498db"
                else:
                    color = "#e74c3c"
                
                resultado_label.config(text=resultado_text, fg=color)
                
                return efectivo, gastos, diferencia
                
            except ValueError:
                messagebox.showerror("Error", "Valores inválidos")
                return None, None, None
        
        def guardar_arqueo():
            efectivo, gastos, diferencia = calcular_arqueo()
            if efectivo is not None:
                # Verificar si ya existe arqueo del día
                self.cursor.execute("""
                    SELECT id FROM arqueos WHERE fecha = ? AND usuario_id = ?
                """, (today, self.usuario_actual))
                
                if self.cursor.fetchone():
                    if messagebox.askyesno("Confirmar", "Ya existe un arqueo para hoy. ¿Actualizar?"):
                        self.cursor.execute("""
                            UPDATE arqueos SET total_ventas = ?, gastos = ?, efectivo_caja = ?, diferencia = ?
                            WHERE fecha = ? AND usuario_id = ?
                        """, (total_ventas, gastos, efectivo, diferencia, today, self.usuario_actual))
                else:
                    self.cursor.execute("""
                        INSERT INTO arqueos (fecha, total_ventas, gastos, efectivo_caja, diferencia, usuario_id)
                        VALUES (?, ?, ?, ?, ?, ?)
                    """, (today, total_ventas, gastos, efectivo, diferencia, self.usuario_actual))
                
                self.conn.commit()
                messagebox.showinfo("Éxito", "Arqueo guardado correctamente")
        
        tk.Button(arqueo_frame, text="Calcular", command=calcular_arqueo,
                 bg="#3498db", fg="white", font=("Arial", 10, "bold")).pack(pady=10)
        
        tk.Button(resultado_frame, text="Guardar Arqueo", command=guardar_arqueo,
                 bg="#27ae60", fg="white", font=("Arial", 11, "bold")).pack(pady=10)
    
    def show_reports(self):
        """Mostrar módulo de reportes"""
        reports_window = tk.Toplevel(self.root)
        reports_window.title("Reportes y Balance")
        reports_window.geometry("800x600")
        reports_window.configure(bg="#ecf0f1")
        
        # Notebook para diferentes reportes
        notebook = ttk.Notebook(reports_window)
        notebook.pack(fill="both", expand=True, padx=10, pady=10)
        
        # Tab 1: Ventas Diarias
        daily_frame = ttk.Frame(notebook)
        notebook.add(daily_frame, text="Ventas Diarias")
        
        # Selector de fecha
        date_frame = tk.Frame(daily_frame, bg="#ecf0f1")
        date_frame.pack(fill="x", pady=10)
        
        tk.Label(date_frame, text="Fecha:", bg="#ecf0f1").pack(side="left", padx=5)
        date_entry = tk.Entry(date_frame, font=("Arial", 10))
        date_entry.pack(side="left", padx=5)
        date_entry.insert(0, date.today().strftime("%Y-%m-%d"))
        
        def load_daily_sales():
            selected_date = date_entry.get()
            try:
                # Limpiar treeview
                for item in daily_tree.get_children():
                    daily_tree.delete(item)
                
                # Cargar ventas
                self.cursor.execute("""
                    SELECT v.codigo_producto, p.nombre, v.cantidad, v.precio_unitario, v.total, v.fecha
                    FROM ventas v
                    JOIN productos p ON v.codigo_producto = p.codigo
                    WHERE DATE(v.fecha) = ? AND v.usuario_id = ?
                    ORDER BY v.fecha DESC
                """, (selected_date, self.usuario_actual))
                
                total_day = 0
                for row in self.cursor.fetchall():
                    daily_tree.insert("", "end", values=(
                        row[0], row[1], row[2], f"${row[3]:.2f}", f"${row[4]:.2f}", 
                        datetime.fromisoformat(row[5]).strftime("%H:%M")
                    ))
                    total_day += row[4]
                
                total_daily_label.config(text=f"Total del Día: ${total_day:.2f}")
                
            except Exception as e:
                messagebox.showerror("Error", f"Fecha inválida: {e}")
        
        tk.Button(date_frame, text="Cargar", command=load_daily_sales,
                 bg="#3498db", fg="white", font=("Arial", 10)).pack(side="left", padx=5)
        
        # Treeview para ventas diarias
        daily_columns = ("Código", "Producto", "Cant.", "P.Unit.", "Total", "Hora")
        daily_tree = ttk.Treeview(daily_frame, columns=daily_columns, show="headings")
        
        for col in daily_columns:
            daily_tree.heading(col, text=col)
            daily_tree.column(col, width=120, anchor="center")
        
        daily_tree.pack(fill="both", expand=True, padx=10, pady=5)
        
        total_daily_label = tk.Label(daily_frame, text="Total del Día: $0.00", 
                                    bg="#ecf0f1", font=("Arial", 12, "bold"), fg="#27ae60")
        total_daily_label.pack(pady=10)
        
        # Tab 2: Balance Mensual
        monthly_frame = ttk.Frame(notebook)
        notebook.add(monthly_frame, text="Balance Mensual")
        
        # Selector de mes
        month_frame = tk.Frame(monthly_frame, bg="#ecf0f1")
        month_frame.pack(fill="x", pady=10)
        
        tk.Label(month_frame, text="Mes/Año:", bg="#ecf0f1").pack(side="left", padx=5)
        month_entry = tk.Entry(month_frame, font=("Arial", 10))
        month_entry.pack(side="left", padx=5)
        month_entry.insert(0, datetime.now().strftime("%Y-%m"))
        
        def load_monthly_balance():
            month_year = month_entry.get()
            try:
                # Ventas del mes
                self.cursor.execute("""
                    SELECT SUM(total) FROM ventas 
                    WHERE strftime('%Y-%m', fecha) = ? AND usuario_id = ?
                """, (month_year, self.usuario_actual))
                
                total_ventas_mes = self.cursor.fetchone()[0] or 0.0
                
                # Gastos del mes (desde arqueos)
                self.cursor.execute("""
                    SELECT SUM(gastos) FROM arqueos 
                    WHERE strftime('%Y-%m', fecha) = ? AND usuario_id = ?
                """, (month_year, self.usuario_actual))
                
                total_gastos_mes = self.cursor.fetchone()[0] or 0.0
                
                # Calcular ganancia bruta estimada (precio_venta - precio_compra)
                self.cursor.execute("""
                    SELECT SUM((v.precio_unitario - p.precio_compra) * v.cantidad)
                    FROM ventas v
                    JOIN productos p ON v.codigo_producto = p.codigo
                    WHERE strftime('%Y-%m', v.fecha) = ? AND v.usuario_id = ?
                """, (month_year, self.usuario_actual))
                
                ganancia_bruta = self.cursor.fetchone()[0] or 0.0
                ganancia_neta = ganancia_bruta - total_gastos_mes
                
                # Mostrar resultados
                balance_text = f"""
BALANCE MENSUAL - {month_year}

Ventas Totales: ${total_ventas_mes:.2f}
Gastos Totales: ${total_gastos_mes:.2f}
Ganancia Bruta: ${ganancia_bruta:.2f}
Ganancia Neta: ${ganancia_neta:.2f}
                """
                
                balance_label.config(text=balance_text)
                
                if ganancia_neta > 0:
                    balance_label.config(fg="#27ae60")
                elif ganancia_neta < 0:
                    balance_label.config(fg="#e74c3c")
                else:
                    balance_label.config(fg="#34495e")
                
            except Exception as e:
                messagebox.showerror("Error", f"Formato de mes inválido: {e}")
        
        tk.Button(month_frame, text="Generar Balance", command=load_monthly_balance,
                 bg="#9b59b6", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=5)
        
        balance_label = tk.Label(monthly_frame, text="Seleccione un mes y genere el balance", 
                                bg="#ecf0f1", font=("Arial", 11), justify="left")
        balance_label.pack(expand=True, pady=20)
        
        # Cargar ventas del día actual al inicio
        load_daily_sales()
    
    def show_returns(self):
        """Mostrar módulo de devoluciones"""
        returns_window = tk.Toplevel(self.root)
        returns_window.title("Devoluciones")
        returns_window.geometry("700x500")
        returns_window.configure(bg="#ecf0f1")
        
        # Frame superior - Registrar devolución
        register_frame = tk.LabelFrame(returns_window, text="Registrar Devolución", 
                                      bg="#ecf0f1", font=("Arial", 11, "bold"))
        register_frame.pack(fill="x", padx=10, pady=10)
        
        # Campos del formulario
        form_frame = tk.Frame(register_frame, bg="#ecf0f1")
        form_frame.pack(pady=10)
        
        tk.Label(form_frame, text="Código de Producto:", bg="#ecf0f1").grid(row=0, column=0, sticky="w", padx=5, pady=5)
        product_code_entry = tk.Entry(form_frame, font=("Arial", 10), width=20)
        product_code_entry.grid(row=0, column=1, padx=5, pady=5)
        
        tk.Label(form_frame, text="Cantidad:", bg="#ecf0f1").grid(row=0, column=2, sticky="w", padx=5, pady=5)
        qty_return_entry = tk.Entry(form_frame, font=("Arial", 10), width=10)
        qty_return_entry.grid(row=0, column=3, padx=5, pady=5)
        
        tk.Label(form_frame, text="Motivo:", bg="#ecf0f1").grid(row=1, column=0, sticky="w", padx=5, pady=5)
        motivo_combo = ttk.Combobox(form_frame, values=[
            "Producto defectuoso", "Error en venta", "Cliente insatisfecho", 
            "Fecha vencida", "Cambio por otro producto", "Otros"
        ], width=25, state="readonly")
        motivo_combo.grid(row=1, column=1, columnspan=2, padx=5, pady=5, sticky="w")
        
        def generate_error_code():
            """Generar código de error único"""
            now = datetime.now()
            return f"ERR{now.strftime('%Y%m%d%H%M%S')}"
        
        def register_return():
            codigo_producto = product_code_entry.get().strip()
            try:
                cantidad = int(qty_return_entry.get())
            except ValueError:
                messagebox.showerror("Error", "Cantidad inválida")
                return
            
            motivo = motivo_combo.get()
            
            if not all([codigo_producto, cantidad, motivo]):
                messagebox.showerror("Error", "Todos los campos son obligatorios")
                return
            
            # Verificar que el producto existe
            self.cursor.execute("SELECT nombre FROM productos WHERE codigo = ? AND usuario_id = ?", 
                              (codigo_producto, self.usuario_actual))
            
            if not self.cursor.fetchone():
                messagebox.showerror("Error", "Producto no encontrado")
                return
            
            # Generar código de error
            codigo_error = generate_error_code()
            
            # Registrar devolución
            self.cursor.execute("""
                INSERT INTO devoluciones (codigo_error, codigo_producto, cantidad, motivo, usuario_id)
                VALUES (?, ?, ?, ?, ?)
            """, (codigo_error, codigo_producto, cantidad, motivo, self.usuario_actual))
            
            # Actualizar stock (devolver productos)
            self.cursor.execute("""
                UPDATE productos SET stock = stock + ? WHERE codigo = ? AND usuario_id = ?
            """, (cantidad, codigo_producto, self.usuario_actual))
            
            self.conn.commit()
            
            messagebox.showinfo("Éxito", f"Devolución registrada\nCódigo de Error: {codigo_error}")
            
            # Limpiar formulario
            product_code_entry.delete(0, tk.END)
            qty_return_entry.delete(0, tk.END)
            motivo_combo.set("")
            
            load_returns()
        
        tk.Button(register_frame, text="Registrar Devolución", command=register_return,
                 bg="#e67e22", fg="white", font=("Arial", 10, "bold")).pack(pady=10)
        
        # Frame inferior - Lista de devoluciones
        list_frame = tk.LabelFrame(returns_window, text="Historial de Devoluciones", 
                                  bg="#ecf0f1", font=("Arial", 11, "bold"))
        list_frame.pack(fill="both", expand=True, padx=10, pady=10)
        
        # Treeview para devoluciones
        returns_columns = ("Código Error", "Producto", "Cantidad", "Motivo", "Fecha")
        returns_tree = ttk.Treeview(list_frame, columns=returns_columns, show="headings")
        
        for col in returns_columns:
            returns_tree.heading(col, text=col)
            returns_tree.column(col, width=120, anchor="center")
        
        returns_tree.pack(fill="both", expand=True, padx=5, pady=5)
        
        def load_returns():
            """Cargar historial de devoluciones"""
            for item in returns_tree.get_children():
                returns_tree.delete(item)
            
            self.cursor.execute("""
                SELECT d.codigo_error, d.codigo_producto, d.cantidad, d.motivo, d.fecha
                FROM devoluciones d
                WHERE d.usuario_id = ?
                ORDER BY d.fecha DESC
            """, (self.usuario_actual,))
            
            for row in self.cursor.fetchall():
                fecha_format = datetime.fromisoformat(row[4]).strftime("%d/%m/%Y %H:%M")
                returns_tree.insert("", "end", values=(
                    row[0], row[1], row[2], row[3], fecha_format
                ))
        
        load_returns()
    
    def show_config(self):
        """Mostrar configuración del sistema"""
        config_window = tk.Toplevel(self.root)
        config_window.title("Configuración")
        config_window.geometry("500x400")
        config_window.configure(bg="#ecf0f1")
        
        # Información del usuario
        info_frame = tk.LabelFrame(config_window, text="Información del Usuario", 
                                  bg="#ecf0f1", font=("Arial", 11, "bold"))
        info_frame.pack(fill="x", padx=20, pady=20)
        
        # Obtener info del usuario actual
        self.cursor.execute("SELECT nombre, tipo_negocio FROM usuarios WHERE id = ?", 
                           (self.usuario_actual,))
        user_info = self.cursor.fetchone()
        
        tk.Label(info_frame, text=f"Usuario: {user_info[0]}", bg="#ecf0f1", 
                font=("Arial", 10)).pack(pady=5)
        tk.Label(info_frame, text=f"Tipo de Negocio: {user_info[1]}", bg="#ecf0f1", 
                font=("Arial", 10)).pack(pady=5)
        
        # Cambiar PIN
        pin_frame = tk.LabelFrame(config_window, text="Cambiar PIN", 
                                 bg="#ecf0f1", font=("Arial", 11, "bold"))
        pin_frame.pack(fill="x", padx=20, pady=10)
        
        tk.Label(pin_frame, text="PIN Actual:", bg="#ecf0f1").pack(pady=5)
        current_pin_entry = tk.Entry(pin_frame, font=("Arial", 10), show="*", width=20)
        current_pin_entry.pack(pady=2)
        
        tk.Label(pin_frame, text="PIN Nuevo:", bg="#ecf0f1").pack(pady=5)
        new_pin_entry = tk.Entry(pin_frame, font=("Arial", 10), show="*", width=20)
        new_pin_entry.pack(pady=2)
        
        def change_pin():
            current_pin = current_pin_entry.get()
            new_pin = new_pin_entry.get()
            
            if len(new_pin) != 4 or not new_pin.isdigit():
                messagebox.showerror("Error", "El PIN debe tener 4 dígitos")
                return
            
            # Verificar PIN actual
            self.cursor.execute("SELECT pin FROM usuarios WHERE id = ?", (self.usuario_actual,))
            stored_pin = self.cursor.fetchone()[0]
            
            if current_pin != stored_pin:
                messagebox.showerror("Error", "PIN actual incorrecto")
                return
            
            # Cambiar PIN
            self.cursor.execute("UPDATE usuarios SET pin = ? WHERE id = ?", 
                              (new_pin, self.usuario_actual))
            self.conn.commit()
            
            messagebox.showinfo("Éxito", "PIN cambiado correctamente")
            current_pin_entry.delete(0, tk.END)
            new_pin_entry.delete(0, tk.END)
        
        tk.Button(pin_frame, text="Cambiar PIN", command=change_pin,
                 bg="#3498db", fg="white", font=("Arial", 10, "bold")).pack(pady=10)
        
        # Estadísticas generales
        stats_frame = tk.LabelFrame(config_window, text="Estadísticas", 
                                   bg="#ecf0f1", font=("Arial", 11, "bold"))
        stats_frame.pack(fill="x", padx=20, pady=10)
        
        # Obtener estadísticas
        self.cursor.execute("SELECT COUNT(*) FROM productos WHERE usuario_id = ?", (self.usuario_actual,))
        total_productos = self.cursor.fetchone()[0]
        
        self.cursor.execute("SELECT COUNT(*) FROM ventas WHERE usuario_id = ?", (self.usuario_actual,))
        total_ventas = self.cursor.fetchone()[0]
        
        self.cursor.execute("SELECT SUM(total) FROM ventas WHERE usuario_id = ?", (self.usuario_actual,))
        total_ingresos = self.cursor.fetchone()[0] or 0.0
        
        tk.Label(stats_frame, text=f"Total Productos: {total_productos}", bg="#ecf0f1").pack(pady=2)
        tk.Label(stats_frame, text=f"Total Ventas Registradas: {total_ventas}", bg="#ecf0f1").pack(pady=2)
        tk.Label(stats_frame, text=f"Ingresos Totales: ${total_ingresos:.2f}", bg="#ecf0f1").pack(pady=2)
    
    def run(self):
        """Ejecutar la aplicación"""
        self.root.mainloop()
        self.conn.close()

# Ejecutar la aplicación
if __name__ == "__main__":
    app = MODELO()
    app.run()
