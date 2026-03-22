# sistema-avanzado
import json
import os


# ==========================
# Clase Producto
# ==========================
class Producto:
    def __init__(self, id_producto, nombre, cantidad, precio):
        self.__id = id_producto
        self.__nombre = nombre
        self.__cantidad = cantidad
        self.__precio = precio

    # Getters
    def get_id(self):
        return self.__id

    def get_nombre(self):
        return self.__nombre

    def get_cantidad(self):
        return self.__cantidad

    def get_precio(self):
        return self.__precio

    # Setters
    def set_nombre(self, nombre):
        self.__nombre = nombre

    def set_cantidad(self, cantidad):
        self.__cantidad = cantidad

    def set_precio(self, precio):
        self.__precio = precio

    # Convertir objeto a diccionario (para guardar en archivo)
    def to_dict(self):
        return {
            "id": self.__id,
            "nombre": self.__nombre,
            "cantidad": self.__cantidad,
            "precio": self.__precio
        }

    # Crear objeto desde diccionario
    @staticmethod
    def from_dict(data):
        return Producto(
            data["id"],
            data["nombre"],
            data["cantidad"],
            data["precio"]
        )


# ==========================
# Clase Inventario
# ==========================
class Inventario:
    def __init__(self):
        # Diccionario para búsqueda rápida por ID
        self.productos = {}

    def añadir_producto(self, producto):
        if producto.get_id() in self.productos:
            print("⚠️ El producto ya existe.")
        else:
            self.productos[producto.get_id()] = producto
            print("✅ Producto añadido correctamente.")

    def eliminar_producto(self, id_producto):
        if id_producto in self.productos:
            del self.productos[id_producto]
            print("✅ Producto eliminado.")
        else:
            print("❌ Producto no encontrado.")

    def actualizar_producto(self, id_producto, cantidad=None, precio=None):
        if id_producto in self.productos:
            if cantidad is not None:
                self.productos[id_producto].set_cantidad(cantidad)
            if precio is not None:
                self.productos[id_producto].set_precio(precio)
            print("✅ Producto actualizado.")
        else:
            print("❌ Producto no encontrado.")

    def buscar_por_nombre(self, nombre):
        encontrados = [
            p for p in self.productos.values()
            if nombre.lower() in p.get_nombre().lower()
        ]

        if encontrados:
            for p in encontrados:
                self.mostrar_producto(p)
        else:
            print("❌ No se encontraron productos.")

    def mostrar_producto(self, producto):
        print(f"ID: {producto.get_id()} | "
              f"Nombre: {producto.get_nombre()} | "
              f"Cantidad: {producto.get_cantidad()} | "
              f"Precio: ${producto.get_precio():.2f}")

    def mostrar_todos(self):
        if not self.productos:
            print("📦 Inventario vacío.")
        else:
            for producto in self.productos.values():
                self.mostrar_producto(producto)

    # Guardar inventario en archivo
    def guardar_en_archivo(self, archivo="inventario.json"):
        data = [p.to_dict() for p in self.productos.values()]
        with open(archivo, "w") as f:
            json.dump(data, f, indent=4)
        print("💾 Inventario guardado correctamente.")

    # Cargar inventario desde archivo
    def cargar_desde_archivo(self, archivo="inventario.json"):
        if os.path.exists(archivo):
            with open(archivo, "r") as f:
                data = json.load(f)
                for item in data:
                    producto = Producto.from_dict(item)
                    self.productos[producto.get_id()] = producto
            print("📂 Inventario cargado correctamente.")
        else:
            print("⚠️ No existe archivo previo. Se creará uno nuevo.")


# ==========================
# Menú Interactivo
# ==========================
def menu():
    inventario = Inventario()
    inventario.cargar_desde_archivo()

    while True:
        print("\n===== SISTEMA DE INVENTARIO =====")
        print("1. Añadir producto")
        print("2. Eliminar producto")
        print("3. Actualizar producto")
        print("4. Buscar producto por nombre")
        print("5. Mostrar todos los productos")
        print("6. Guardar inventario")
        print("7. Salir")

        opcion = input("Seleccione una opción: ")

        if opcion == "1":
            id_producto = input("ID: ")
            nombre = input("Nombre: ")
            cantidad = int(input("Cantidad: "))
            precio = float(input("Precio: "))
            producto = Producto(id_producto, nombre, cantidad, precio)
            inventario.añadir_producto(producto)

        elif opcion == "2":
            id_producto = input("ID del producto a eliminar: ")
            inventario.eliminar_producto(id_producto)

        elif opcion == "3":
            id_producto = input("ID del producto a actualizar: ")
            cantidad = input("Nueva cantidad (enter para omitir): ")
            precio = input("Nuevo precio (enter para omitir): ")

            cantidad = int(cantidad) if cantidad else None
            precio = float(precio) if precio else None

            inventario.actualizar_producto(id_producto, cantidad, precio)

        elif opcion == "4":
            nombre = input("Nombre a buscar: ")
            inventario.buscar_por_nombre(nombre)

        elif opcion == "5":
            inventario.mostrar_todos()

        elif opcion == "6":
            inventario.guardar_en_archivo()

        elif opcion == "7":
            inventario.guardar_en_archivo()
            print("👋 Saliendo del sistema...")
            break

        else:
            print("❌ Opción inválida.")


# Ejecutar programa
if __name__ == "__main__":
    menu()












    # ==============================
# Clase Libro
# ==============================
class Libro:
    def __init__(self, titulo, autor, categoria, isbn):
        # Usamos una tupla para título y autor porque no cambiarán
        self.info = (titulo, autor)
        self.categoria = categoria
        self.isbn = isbn

    def mostrar_info(self):
        return f"Título: {self.info[0]}, Autor: {self.info[1]}, Categoría: {self.categoria}, ISBN: {self.isbn}"


# ==============================
# Clase Usuario
# ==============================
class Usuario:
    def __init__(self, nombre, id_usuario):
        self.nombre = nombre
        self.id_usuario = id_usuario
        
        # Lista para guardar los libros prestados
        self.libros_prestados = []

    def prestar_libro(self, libro):
        self.libros_prestados.append(libro)

    def devolver_libro(self, isbn):
        for libro in self.libros_prestados:
            if libro.isbn == isbn:
                self.libros_prestados.remove(libro)
                return libro
        return None

    def listar_libros(self):
        if not self.libros_prestados:
            print("No tiene libros prestados.")
        else:
            for libro in self.libros_prestados:
                print(libro.mostrar_info())


# ==============================
# Clase Biblioteca
# ==============================
class Biblioteca:
    def __init__(self):
        # Diccionario para libros disponibles (ISBN como clave)
        self.libros = {}

        # Diccionario para usuarios registrados
        self.usuarios = {}

        # Conjunto para IDs únicos
        self.ids_usuarios = set()

    # --------------------------
    # Añadir libro
    # --------------------------
    def añadir_libro(self, libro):
        if libro.isbn not in self.libros:
            self.libros[libro.isbn] = libro
            print("Libro añadido correctamente.")
        else:
            print("El libro ya existe.")

    # --------------------------
    # Quitar libro
    # --------------------------
    def quitar_libro(self, isbn):
        if isbn in self.libros:
            del self.libros[isbn]
            print("Libro eliminado.")
        else:
            print("Libro no encontrado.")

    # --------------------------
    # Registrar usuario
    # --------------------------
    def registrar_usuario(self, usuario):
        if usuario.id_usuario not in self.ids_usuarios:
            self.usuarios[usuario.id_usuario] = usuario
            self.ids_usuarios.add(usuario.id_usuario)
            print("Usuario registrado correctamente.")
        else:
            print("ID de usuario ya existe.")

    # --------------------------
    # Dar de baja usuario
    # --------------------------
    def eliminar_usuario(self, id_usuario):
        if id_usuario in self.usuarios:
            del self.usuarios[id_usuario]
            self.ids_usuarios.remove(id_usuario)
            print("Usuario eliminado.")
        else:
            print("Usuario no encontrado.")

    # --------------------------
    # Prestar libro
    # --------------------------
    def prestar_libro(self, id_usuario, isbn):
        if id_usuario in self.usuarios and isbn in self.libros:
            usuario = self.usuarios[id_usuario]
            libro = self.libros.pop(isbn)  # Se quita de disponibles
            usuario.prestar_libro(libro)
            print("Libro prestado correctamente.")
        else:
            print("Usuario o libro no encontrado.")

    # --------------------------
    # Devolver libro
    # --------------------------
    def devolver_libro(self, id_usuario, isbn):
        if id_usuario in self.usuarios:
            usuario = self.usuarios[id_usuario]
            libro = usuario.devolver_libro(isbn)

            if libro:
                self.libros[isbn] = libro
                print("Libro devuelto correctamente.")
            else:
                print("El usuario no tiene ese libro.")
        else:
            print("Usuario no encontrado.")

    # --------------------------
    # Buscar libros
    # --------------------------
    def buscar_libro(self, criterio, valor):
        resultados = []

        for libro in self.libros.values():
            if criterio == "titulo" and libro.info[0].lower() == valor.lower():
                resultados.append(libro)

            elif criterio == "autor" and libro.info[1].lower() == valor.lower():
                resultados.append(libro)

            elif criterio == "categoria" and libro.categoria.lower() == valor.lower():
                resultados.append(libro)

        if resultados:
            for libro in resultados:
                print(libro.mostrar_info())
        else:
            print("No se encontraron libros.")

    # --------------------------
    # Listar libros prestados
    # --------------------------
    def listar_libros_usuario(self, id_usuario):
        if id_usuario in self.usuarios:
            usuario = self.usuarios[id_usuario]
            usuario.listar_libros()
        else:
            print("Usuario no encontrado.")
            

# ======================================
# PRUEBA DEL SISTEMA
# ======================================

# Crear biblioteca
biblioteca = Biblioteca()

# Crear libros
libro1 = Libro("Cien años de soledad", "Gabriel Garcia Marquez", "Novela", "111")
libro2 = Libro("Don Quijote", "Miguel de Cervantes", "Clásico", "222")
libro3 = Libro("Python Básico", "Juan Perez", "Programación", "333")

# Añadir libros
biblioteca.añadir_libro(libro1)
biblioteca.añadir_libro(libro2)
biblioteca.añadir_libro(libro3)

# Crear usuarios
usuario1 = Usuario("Carlos", "U1")
usuario2 = Usuario("Ana", "U2")

# Registrar usuarios
biblioteca.registrar_usuario(usuario1)
biblioteca.registrar_usuario(usuario2)

# Prestar libro
biblioteca.prestar_libro("U1", "111")

# Ver libros prestados
biblioteca.listar_libros_usuario("U1")

# Devolver libro
biblioteca.devolver_libro("U1", "111")

# Buscar libro por categoría
biblioteca.buscar_libro("categoria", "Programación")




# Importar la librería Tkinter
import tkinter as tk

# Función para agregar texto a la lista
def agregar_dato():
    dato = entrada.get()  # Obtener texto del campo
    if dato != "":
        lista.insert(tk.END, dato)  # Agregar a la lista
        entrada.delete(0, tk.END)   # Limpiar campo de texto

# Función para limpiar la lista
def limpiar_lista():
    lista.delete(0, tk.END)

# Crear ventana principal
ventana = tk.Tk()
ventana.title("Aplicación GUI - Lista de Datos")
ventana.geometry("400x300")

# Etiqueta
label = tk.Label(ventana, text="Ingrese un dato:")
label.pack()

# Campo de texto
entrada = tk.Entry(ventana, width=30)
entrada.pack()

# Botón agregar
boton_agregar = tk.Button(ventana, text="Agregar", command=agregar_dato)
boton_agregar.pack(pady=5)

# Lista para mostrar datos
lista = tk.Listbox(ventana, width=40, height=10)
lista.pack(pady=10)

# Botón limpiar
boton_limpiar = tk.Button(ventana, text="Limpiar", command=limpiar_lista)
boton_limpiar.pack()

# Ejecutar la aplicación
ventana.mainloop()




import tkinter as tk
from tkinter import ttk, messagebox
from tkcalendar import DateEntry  # Necesita instalar: pip install tkcalendar

class AgendaApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Agenda Personal")
        self.root.geometry("600x400")

        # ====== FRAME PRINCIPAL ======
        main_frame = tk.Frame(root)
        main_frame.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)

        # ====== FRAME LISTA ======
        frame_lista = tk.LabelFrame(main_frame, text="Eventos Programados")
        frame_lista.pack(fill=tk.BOTH, expand=True, padx=5, pady=5)

        # Treeview
        self.tree = ttk.Treeview(frame_lista, columns=("Fecha", "Hora", "Descripción"), show="headings")
        self.tree.heading("Fecha", text="Fecha")
        self.tree.heading("Hora", text="Hora")
        self.tree.heading("Descripción", text="Descripción")

        self.tree.pack(fill=tk.BOTH, expand=True)

        # ====== FRAME ENTRADAS ======
        frame_entrada = tk.LabelFrame(main_frame, text="Nuevo Evento")
        frame_entrada.pack(fill=tk.X, padx=5, pady=5)

        # Fecha
        tk.Label(frame_entrada, text="Fecha:").grid(row=0, column=0, padx=5, pady=5)
        self.date_entry = DateEntry(frame_entrada, date_pattern="yyyy-mm-dd")
        self.date_entry.grid(row=0, column=1, padx=5, pady=5)

        # Hora
        tk.Label(frame_entrada, text="Hora:").grid(row=0, column=2, padx=5, pady=5)
        self.hora_entry = tk.Entry(frame_entrada)
        self.hora_entry.grid(row=0, column=3, padx=5, pady=5)

        # Descripción
        tk.Label(frame_entrada, text="Descripción:").grid(row=1, column=0, padx=5, pady=5)
        self.desc_entry = tk.Entry(frame_entrada, width=40)
        self.desc_entry.grid(row=1, column=1, columnspan=3, padx=5, pady=5)

        # ====== FRAME BOTONES ======
        frame_botones = tk.Frame(main_frame)
        frame_botones.pack(fill=tk.X, padx=5, pady=5)

        tk.Button(frame_botones, text="Agregar Evento", command=self.agregar_evento).pack(side=tk.LEFT, padx=5)
        tk.Button(frame_botones, text="Eliminar Evento", command=self.eliminar_evento).pack(side=tk.LEFT, padx=5)
        tk.Button(frame_botones, text="Salir", command=root.quit).pack(side=tk.RIGHT, padx=5)

    # ====== FUNCIONES ======
    def agregar_evento(self):
        fecha = self.date_entry.get()
        hora = self.hora_entry.get()
        descripcion = self.desc_entry.get()

        if not hora or not descripcion:
            messagebox.showwarning("Campos vacíos", "Por favor complete todos los campos")
            return

        self.tree.insert("", tk.END, values=(fecha, hora, descripcion))

        # Limpiar campos
        self.hora_entry.delete(0, tk.END)
        self.desc_entry.delete(0, tk.END)

    def eliminar_evento(self):
        seleccion = self.tree.selection()

        if not seleccion:
            messagebox.showwarning("Selección vacía", "Seleccione un evento para eliminar")
            return

        confirmacion = messagebox.askyesno("Confirmar", "¿Desea eliminar el evento seleccionado?")
        if confirmacion:
            for item in seleccion:
                self.tree.delete(item)


# ====== EJECUCIÓN ======
if __name__ == "__main__":
    root = tk.Tk()
    app = AgendaApp(root)
    root.mainloop()
