import json
import os
import tkinter as tk
from tkinter import ttk, messagebox, simpledialog
from datetime import datetime
from pathlib import Path

# ============================================================
# SISTEMA DE CAJA Y VENTAS
# Interfaz gráfica con Tkinter + almacenamiento JSON
# Usuario inicial: admin | Contraseña: 1234
# ============================================================

BASE_DIR = Path(__file__).resolve().parent
ARCHIVO_DATOS = BASE_DIR / "caja_datos.json"
CARPETA_COMPROBANTES = BASE_DIR / "comprobantes"

USUARIOS_INICIALES = {"admin": "1234"}


def cargar_datos():
    """Carga productos, ventas y contadores. Crea datos iniciales si no existen."""
    if ARCHIVO_DATOS.exists():
        try:
            with open(ARCHIVO_DATOS, "r", encoding="utf-8") as archivo:
                datos = json.load(archivo)
            return {
                "productos": {str(k): v for k, v in datos.get("productos", {}).items()},
                "ventas": datos.get("ventas", []),
                "siguiente_codigo": datos.get("siguiente_codigo", 1),
                "contador_boleta": datos.get("contador_boleta", 1),
                "contador_factura": datos.get("contador_factura", 1),
            }
        except (json.JSONDecodeError, OSError):
            messagebox.showwarning(
                "Datos", "No se pudo leer caja_datos.json. Se iniciará una base vacía."
            )
    return {
        "productos": {},
        "ventas": [],
        "siguiente_codigo": 1,
        "contador_boleta": 1,
        "contador_factura": 1,
    }


def guardar_datos():
    """Guarda toda la información para conservarla al cerrar el programa."""
    datos = {
        "productos": productos,
        "ventas": ventas,
        "siguiente_codigo": siguiente_codigo,
        "contador_boleta": contador_boleta,
        "contador_factura": contador_factura,
    }
    with open(ARCHIVO_DATOS, "w", encoding="utf-8") as archivo:
        json.dump(datos, archivo, ensure_ascii=False, indent=4)


datos_cargados = cargar_datos()
productos = datos_cargados["productos"]
ventas = datos_cargados["ventas"]
siguiente_codigo = datos_cargados["siguiente_codigo"]
contador_boleta = datos_cargados["contador_boleta"]
contador_factura = datos_cargados["contador_factura"]

COLOR_FONDO = "#F3F5F9"
COLOR_LATERAL = "#172554"
COLOR_PRIMARIO = "#2563EB"
COLOR_TEXTO = "#172033"
COLOR_VERDE = "#15803D"
COLOR_ROJO = "#B91C1C"


def dinero(valor):
    return f"S/ {float(valor):,.2f}"


def fecha_actual():
    return datetime.now().strftime("%d/%m/%Y %H:%M:%S")


def validar_texto(valor, campo):
    valor = valor.strip()
    if not valor:
        raise ValueError(f"El campo {campo} no puede estar vacío.")
    return valor


def validar_numero(valor, campo, permitir_cero=False):
    try:
        numero = float(valor)
    except (TypeError, ValueError):
        raise ValueError(f"Ingresa un valor numérico válido para {campo}.")
    if numero < 0 or (numero == 0 and not permitir_cero):
        regla = "no puede ser negativo" if permitir_cero else "debe ser mayor que cero"
        raise ValueError(f"El campo {campo} {regla}.")
    return numero


def siguiente_numero_comprobante(tipo):
    global contador_boleta, contador_factura
    if tipo == "Boleta":
        numero = f"B001-{contador_boleta:06d}"
        contador_boleta += 1
    else:
        numero = f"F001-{contador_factura:06d}"
        contador_factura += 1
    return numero


def guardar_txt_comprobante(venta):
    CARPETA_COMPROBANTES.mkdir(exist_ok=True)
    ruta = CARPETA_COMPROBANTES / f"{venta['numero']}.txt"
    lineas = [
        "=" * 48,
        venta["tipo"].upper().center(48),
        f"N° {venta['numero']}".center(48),
        "=" * 48,
        f"Fecha: {venta['fecha']}",
        f"Cliente: {venta['cliente']}",
        f"{venta['tipo_documento']}: {venta['documento']}",
        f"Pago: {venta['metodo_pago']}",
        "-" * 48,
        f"{'Cant.':<7}{'Producto':<25}{'Importe':>16}",
        "-" * 48,
    ]
    for item in venta["items"]:
        nombre = item["nombre"][:24]
        lineas.append(f"{item['cantidad']:<7}{nombre:<25}{item['subtotal']:>16.2f}")
    lineas.extend(["-" * 48, f"{'TOTAL:':<32}{venta['total']:>16.2f}"])
    if venta.get("monto_pagado") is not None:
        lineas.append(f"{'Pagado:':<32}{venta['monto_pagado']:>16.2f}")
        lineas.append(f"{'Vuelto:':<32}{venta['vuelto']:>16.2f}")
    lineas.append("=" * 48)
    ruta.write_text("\n".join(lineas), encoding="utf-8")
    venta["archivo"] = str(ruta)
    return ruta


class CajaApp:
    def __init__(self, usuario):
        self.usuario = usuario
        self.carrito = []
        self.ventana = tk.Tk()
        self.ventana.title("Sistema de Caja y Ventas")
        self.ventana.geometry("1180x740")
        self.ventana.minsize(1000, 650)
        self.ventana.configure(bg=COLOR_FONDO)
        self.ventana.protocol("WM_DELETE_WINDOW", self.cerrar)

        self.estilo = ttk.Style()
        self.estilo.theme_use("clam")
        self.estilo.configure("Treeview", rowheight=29, font=("Segoe UI", 10))
        self.estilo.configure("Treeview.Heading", font=("Segoe UI", 10, "bold"))
        self.estilo.configure("TNotebook.Tab", padding=(14, 8), font=("Segoe UI", 10))

        self.construir_interfaz()
        self.mostrar_dashboard()
        self.ventana.mainloop()

    # ---------------------- Estructura principal ----------------------

    def construir_interfaz(self):
        lateral = tk.Frame(self.ventana, bg=COLOR_LATERAL, width=220)
        lateral.pack(side="left", fill="y")
        lateral.pack_propagate(False)

        tk.Label(
            lateral, text="CAJA\n& VENTAS", bg=COLOR_LATERAL, fg="white",
            font=("Segoe UI", 20, "bold"), justify="left"
        ).pack(anchor="w", padx=22, pady=(28, 5))
        tk.Label(
            lateral, text=f"Sesión: {self.usuario}", bg=COLOR_LATERAL,
            fg="#BFDBFE", font=("Segoe UI", 9)
        ).pack(anchor="w", padx=22, pady=(0, 24))

        opciones = [
            ("⌂  Dashboard", self.mostrar_dashboard),
            ("＋  Registrar producto", self.abrir_registro),
            ("▦  Inventario / Modificar", self.mostrar_inventario),
            ("⌕  Buscar productos", self.mostrar_busqueda),
            ("🛒  Nueva venta", self.mostrar_venta),
            ("▤  Historial de ventas", self.mostrar_historial),
            ("▥  Reportes", self.mostrar_reportes),
        ]
        for texto, comando in opciones:
            tk.Button(
                lateral, text=texto, command=comando, anchor="w",
                bg=COLOR_LATERAL, fg="white", activebackground="#1E40AF",
                activeforeground="white", relief="flat", bd=0,
                font=("Segoe UI", 10), padx=20, pady=12, cursor="hand2"
            ).pack(fill="x")

        tk.Frame(lateral, bg="#334155", height=1).pack(fill="x", padx=15, pady=15)
        tk.Button(
            lateral, text="⏻  Cerrar sesión", command=self.cerrar,
            anchor="w", bg=COLOR_LATERAL, fg="#FCA5A5",
            activebackground="#7F1D1D", activeforeground="white",
            relief="flat", bd=0, font=("Segoe UI", 10),
            padx=20, pady=12, cursor="hand2"
        ).pack(fill="x", side="bottom", pady=18)

        self.contenido = tk.Frame(self.ventana, bg=COLOR_FONDO)
        self.contenido.pack(side="right", fill="both", expand=True)

    def limpiar_contenido(self):
        for widget in self.contenido.winfo_children():
            widget.destroy()

    def encabezado(self, titulo, subtitulo=""):
        tk.Label(
            self.contenido, text=titulo, bg=COLOR_FONDO, fg=COLOR_TEXTO,
            font=("Segoe UI", 21, "bold")
        ).pack(anchor="w", padx=28, pady=(24, 2))
        if subtitulo:
            tk.Label(
                self.contenido, text=subtitulo, bg=COLOR_FONDO,
                fg="#64748B", font=("Segoe UI", 10)
            ).pack(anchor="w", padx=30, pady=(0, 16))

    def crear_tabla(self, parent, columnas, encabezados, alturas=12):
        marco = tk.Frame(parent, bg="white")
        marco.pack(fill="both", expand=True, padx=28, pady=10)
        tabla = ttk.Treeview(marco, columns=columnas, show="headings", height=alturas)
        for columna, titulo, ancho in encabezados:
            tabla.heading(columna, text=titulo)
            tabla.column(columna, width=ancho, anchor="center")
        scroll = ttk.Scrollbar(marco, orient="vertical", command=tabla.yview)
        tabla.configure(yscrollcommand=scroll.set)
        tabla.pack(side="left", fill="both", expand=True)
        scroll.pack(side="right", fill="y")
        return tabla

    def boton(self, parent, texto, comando, color=COLOR_PRIMARIO):
        return tk.Button(
            parent, text=texto, command=comando, bg=color, fg="white",
            activebackground=color, activeforeground="white",
            relief="flat", padx=14, pady=8, cursor="hand2",
            font=("Segoe UI", 9, "bold")
        )

    # ---------------------- Dashboard ----------------------

    def mostrar_dashboard(self):
        self.limpiar_contenido()
        self.encabezado("Panel principal", "Resumen general de la caja y el inventario")
        ventas_validas = [v for v in ventas if v.get("estado", "Activa") == "Activa"]
        ingresos = sum(float(v["total"]) for v in ventas_validas)
        unidades = sum(int(p["stock"]) for p in productos.values())
        tarjetas = tk.Frame(self.contenido, bg=COLOR_FONDO)
        tarjetas.pack(fill="x", padx=20, pady=10)
        datos = [
            ("Productos registrados", len(productos), "#DBEAFE"),
            ("Unidades en stock", unidades, "#DCFCE7"),
            ("Ventas activas", len(ventas_validas), "#FEF3C7"),
            ("Ingresos acumulados", dinero(ingresos), "#EDE9FE"),
        ]
        for titulo, valor, color in datos:
            tarjeta = tk.Frame(tarjetas, bg="white", highlightbackground="#E2E8F0", highlightthickness=1)
            tarjeta.pack(side="left", fill="both", expand=True, padx=8, pady=5, ipady=15)
            tk.Label(tarjeta, text=titulo, bg="white", fg="#64748B",
                     font=("Segoe UI", 9)).pack(anchor="w", padx=15, pady=(12, 4))
            tk.Label(tarjeta, text=str(valor), bg="white", fg=COLOR_TEXTO,
                     font=("Segoe UI", 17, "bold")).pack(anchor="w", padx=15, pady=(0, 10))

        tk.Label(self.contenido, text="Últimas ventas", bg=COLOR_FONDO,
                 fg=COLOR_TEXTO, font=("Segoe UI", 13, "bold")).pack(anchor="w", padx=30, pady=(20, 0))
        tabla = self.crear_tabla(
            self.contenido, ("numero", "fecha", "cliente", "total", "estado"),
            [("numero", "Comprobante", 150), ("fecha", "Fecha", 170),
             ("cliente", "Cliente", 220), ("total", "Total", 120), ("estado", "Estado", 110)],
            alturas=7
        )
        for venta in reversed(ventas[-7:]):
            tabla.insert("", "end", values=(
                venta["numero"], venta["fecha"], venta["cliente"],
                dinero(venta["total"]), venta.get("estado", "Activa")
            ))

    # ---------------------- Registro y modificación ----------------------

    def abrir_registro(self):
        self.formulario_producto()

    def formulario_producto(self, codigo=None):
        existente = productos.get(str(codigo), {}) if codigo else {}
        ventana = tk.Toplevel(self.ventana)
        ventana.title("Modificar producto" if codigo else "Registrar producto")
        ventana.geometry("430x430")
        ventana.resizable(False, False)
        ventana.transient(self.ventana)
        ventana.grab_set()

        tk.Label(ventana, text="Modificar producto" if codigo else "Nuevo producto",
                 font=("Segoe UI", 17, "bold")).pack(pady=(20, 15))
        campos = {}
        definiciones = [
            ("Nombre del producto", "nombre", existente.get("nombre", "")),
            ("Precio de venta (S/)", "precio", existente.get("precio", "")),
            ("Costo de compra (S/)", "costo", existente.get("costo", 0)),
            ("Stock", "stock", existente.get("stock", 0)),
        ]
        for etiqueta, clave, valor in definiciones:
            tk.Label(ventana, text=etiqueta, font=("Segoe UI", 9)).pack(anchor="w", padx=35)
            entrada = ttk.Entry(ventana, width=42)
            entrada.pack(padx=35, pady=(3, 10))
            entrada.insert(0, str(valor))
            campos[clave] = entrada

        def guardar():
            global siguiente_codigo
            try:
                nombre = validar_texto(campos["nombre"].get(), "nombre")
                precio = validar_numero(campos["precio"].get(), "precio")
                costo = validar_numero(campos["costo"].get(), "costo", permitir_cero=True)
                stock = validar_numero(campos["stock"].get(), "stock", permitir_cero=True)
                if not stock.is_integer():
                    raise ValueError("El stock debe ser un número entero.")
                if codigo:
                    productos[str(codigo)] = {
                        "nombre": nombre, "precio": precio, "costo": costo,
                        "stock": int(stock)
                    }
                    mensaje = "Producto actualizado correctamente."
                else:
                    nuevo = str(siguiente_codigo)
                    productos[nuevo] = {
                        "nombre": nombre, "precio": precio, "costo": costo,
                        "stock": int(stock)
                    }
                    siguiente_codigo += 1
                    mensaje = f"Producto registrado con código {nuevo}."
                guardar_datos()
                ventana.destroy()
                messagebox.showinfo("Correcto", mensaje)
                self.mostrar_inventario()
            except ValueError as error:
                messagebox.showerror("Revisar datos", str(error))

        self.boton(ventana, "Guardar producto", guardar, COLOR_VERDE).pack(pady=18)

    def mostrar_inventario(self):
        self.limpiar_contenido()
        self.encabezado("Inventario", "Consulta y modificación de productos registrados")
        tabla = self.crear_tabla(
            self.contenido, ("codigo", "nombre", "precio", "costo", "stock"),
            [("codigo", "Código", 80), ("nombre", "Producto", 260),
             ("precio", "Precio venta", 130), ("costo", "Costo compra", 130),
             ("stock", "Stock", 100)]
        )
        for codigo, p in productos.items():
            tabla.insert("", "end", iid=codigo, values=(
                codigo, p["nombre"], dinero(p["precio"]),
                dinero(p.get("costo", 0)), p["stock"]
            ))
        acciones = tk.Frame(self.contenido, bg=COLOR_FONDO)
        acciones.pack(fill="x", padx=28, pady=8)

        def seleccionado():
            item = tabla.focus()
            if not item:
                messagebox.showwarning("Selecciona", "Selecciona un producto de la tabla.")
                return None
            return item

        self.boton(acciones, "Modificar seleccionado",
                   lambda: self.formulario_producto(seleccionado()) if seleccionado() else None).pack(side="left", padx=4)
        self.boton(acciones, "Eliminar seleccionado", lambda: self.eliminar_producto(seleccionado()) if seleccionado() else None,
                   COLOR_ROJO).pack(side="left", padx=4)

    def eliminar_producto(self, codigo):
        if not codigo:
            return
        if any(
            v.get("estado", "Activa") == "Activa"
            and any(str(i["codigo"]) == str(codigo) for i in v["items"])
            for v in ventas
        ):
            messagebox.showwarning("No permitido", "El producto aparece en ventas activas y no se puede eliminar.")
            return
        if messagebox.askyesno("Confirmar", "¿Deseas eliminar este producto?"):
            productos.pop(str(codigo), None)
            guardar_datos()
            self.mostrar_inventario()

    # ---------------------- Búsqueda ----------------------

    def mostrar_busqueda(self):
        self.limpiar_contenido()
        self.encabezado("Buscar productos", "Busca por código o por nombre del producto")
        barra = tk.Frame(self.contenido, bg=COLOR_FONDO)
        barra.pack(fill="x", padx=28, pady=8)
        tk.Label(barra, text="Buscar:", bg=COLOR_FONDO, font=("Segoe UI", 10)).pack(side="left")
        entrada = ttk.Entry(barra, width=40)
        entrada.pack(side="left", padx=10, ipady=5)
        tabla = self.crear_tabla(
            self.contenido, ("codigo", "nombre", "precio", "stock"),
            [("codigo", "Código", 100), ("nombre", "Producto", 300),
             ("precio", "Precio", 150), ("stock", "Stock", 100)]
        )

        def buscar(event=None):
            termino = entrada.get().strip().lower()
            tabla.delete(*tabla.get_children())
            for codigo, p in productos.items():
                if termino in codigo.lower() or termino in p["nombre"].lower():
                    tabla.insert("", "end", values=(
                        codigo, p["nombre"], dinero(p["precio"]), p["stock"]
                    ))

        self.boton(barra, "Buscar", buscar).pack(side="left")
        self.boton(barra, "Mostrar todos", lambda: (entrada.delete(0, "end"), buscar())).pack(side="left", padx=5)
        entrada.bind("<Return>", buscar)
        buscar()
        entrada.focus_set()

    # ---------------------- Ventas ----------------------

    def mostrar_venta(self):
        self.limpiar_contenido()
        self.carrito = []
        self.encabezado("Nueva venta", "Selecciona productos, cantidades y registra el pago")
        if not productos:
            tk.Label(self.contenido, text="Primero debes registrar productos.",
                     bg=COLOR_FONDO, fg=COLOR_ROJO, font=("Segoe UI", 12)).pack(pady=30)
            return

        panel = tk.Frame(self.contenido, bg=COLOR_FONDO)
        panel.pack(fill="both", expand=True, padx=28)
        izquierda = tk.Frame(panel, bg="white", padx=15, pady=15)
        izquierda.pack(side="left", fill="both", expand=True, padx=(0, 10))
        derecha = tk.Frame(panel, bg="white", padx=15, pady=15, width=370)
        derecha.pack(side="right", fill="y")
        derecha.pack_propagate(False)

        tk.Label(izquierda, text="Productos disponibles", bg="white",
                 font=("Segoe UI", 12, "bold")).pack(anchor="w")
        tabla_productos = ttk.Treeview(
            izquierda, columns=("codigo", "nombre", "precio", "stock"),
            show="headings", height=13
        )
        for col, titulo, ancho in [
            ("codigo", "Código", 65), ("nombre", "Producto", 190),
            ("precio", "Precio", 90), ("stock", "Stock", 65)
        ]:
            tabla_productos.heading(col, text=titulo)
            tabla_productos.column(col, width=ancho, anchor="center")
        tabla_productos.pack(fill="both", expand=True, pady=10)

        def cargar_productos():
            tabla_productos.delete(*tabla_productos.get_children())
            for codigo, p in productos.items():
                tabla_productos.insert("", "end", iid=codigo, values=(
                    codigo, p["nombre"], dinero(p["precio"]), p["stock"]
                ))
        cargar_productos()

        tk.Label(izquierda, text="Cantidad:", bg="white").pack(anchor="w")
        cantidad_var = tk.StringVar(value="1")
        ttk.Entry(izquierda, textvariable=cantidad_var, width=12).pack(anchor="w", pady=5)

        tk.Label(derecha, text="Carrito de compra", bg="white",
                 font=("Segoe UI", 12, "bold")).pack(anchor="w")
        tabla_carrito = ttk.Treeview(
            derecha, columns=("producto", "cant", "subtotal"),
            show="headings", height=12
        )
        for col, titulo, ancho in [
            ("producto", "Producto", 145), ("cant", "Cant.", 55),
            ("subtotal", "Subtotal", 100)
        ]:
            tabla_carrito.heading(col, text=titulo)
            tabla_carrito.column(col, width=ancho, anchor="center")
        tabla_carrito.pack(fill="both", expand=True, pady=10)
        total_var = tk.StringVar(value="Total: S/ 0.00")
        tk.Label(derecha, textvariable=total_var, bg="white",
                 fg=COLOR_VERDE, font=("Segoe UI", 15, "bold")).pack(anchor="e", pady=8)

        def actualizar_carrito():
            tabla_carrito.delete(*tabla_carrito.get_children())
            total = sum(i["subtotal"] for i in self.carrito)
            for indice, item in enumerate(self.carrito):
                tabla_carrito.insert("", "end", iid=str(indice), values=(
                    item["nombre"], item["cantidad"], dinero(item["subtotal"])
                ))
            total_var.set(f"Total: {dinero(total)}")

        def agregar():
            seleccion = tabla_productos.focus()
            if not seleccion:
                messagebox.showwarning("Selecciona", "Selecciona un producto.")
                return
            try:
                cantidad = int(cantidad_var.get())
                if cantidad <= 0:
                    raise ValueError
            except ValueError:
                messagebox.showerror("Cantidad", "La cantidad debe ser un entero mayor que cero.")
                return
            p = productos[seleccion]
            ya_agregado = sum(i["cantidad"] for i in self.carrito if i["codigo"] == seleccion)
            if cantidad + ya_agregado > int(p["stock"]):
                messagebox.showerror("Stock insuficiente", f"Stock disponible: {p['stock'] - ya_agregado}")
                return
            existente = next((i for i in self.carrito if i["codigo"] == seleccion), None)
            if existente:
                existente["cantidad"] += cantidad
                existente["subtotal"] = existente["cantidad"] * existente["precio_unitario"]
            else:
                self.carrito.append({
                    "codigo": seleccion, "nombre": p["nombre"], "cantidad": cantidad,
                    "precio_unitario": float(p["precio"]),
                    "costo_unitario": float(p.get("costo", 0)),
                    "subtotal": cantidad * float(p["precio"])
                })
            actualizar_carrito()

        def quitar():
            seleccion = tabla_carrito.focus()
            if seleccion:
                self.carrito.pop(int(seleccion))
                actualizar_carrito()
            else:
                messagebox.showwarning("Selecciona", "Selecciona un producto del carrito.")

        self.boton(izquierda, "Agregar al carrito", agregar).pack(anchor="e", pady=5)
        self.boton(derecha, "Quitar del carrito", quitar, COLOR_ROJO).pack(anchor="e", pady=4)
        self.boton(derecha, "Cobrar y emitir comprobante", lambda: self.cobrar_venta(actualizar_carrito),
                   COLOR_VERDE).pack(fill="x", pady=(12, 3))

    def cobrar_venta(self, actualizar_carrito=None):
        global contador_boleta, contador_factura
        if not self.carrito:
            messagebox.showwarning("Carrito vacío", "Agrega al menos un producto.")
            return
        total = sum(i["subtotal"] for i in self.carrito)

        ventana = tk.Toplevel(self.ventana)
        ventana.title("Datos de la venta")
        ventana.geometry("420x510")
        ventana.resizable(False, False)
        ventana.transient(self.ventana)
        ventana.grab_set()

        tk.Label(ventana, text=f"Total a pagar: {dinero(total)}",
                 font=("Segoe UI", 16, "bold"), fg=COLOR_VERDE).pack(pady=15)

        campos = {}
        for etiqueta, clave in [("Nombre del cliente", "cliente"), ("DNI o RUC", "documento")]:
            tk.Label(ventana, text=etiqueta).pack(anchor="w", padx=35)
            entrada = ttk.Entry(ventana, width=42)
            entrada.pack(padx=35, pady=(3, 10))
            campos[clave] = entrada

        tk.Label(ventana, text="Tipo de comprobante").pack(anchor="w", padx=35)
        tipo_var = tk.StringVar(value="Boleta")
        ttk.Combobox(ventana, textvariable=tipo_var, values=["Boleta", "Factura"],
                     state="readonly", width=39).pack(padx=35, pady=(3, 10))
        tk.Label(ventana, text="Método de pago").pack(anchor="w", padx=35)
        metodo_var = tk.StringVar(value="Efectivo")
        ttk.Combobox(ventana, textvariable=metodo_var,
                     values=["Efectivo", "Yape/Plin", "Tarjeta"],
                     state="readonly", width=39).pack(padx=35, pady=(3, 10))
        tk.Label(ventana, text="Monto recibido (solo efectivo)").pack(anchor="w", padx=35)
        monto_entry = ttk.Entry(ventana, width=42)
        monto_entry.pack(padx=35, pady=(3, 10))

        def confirmar():
            try:
                cliente = validar_texto(campos["cliente"].get(), "cliente")
                documento = validar_texto(campos["documento"].get(), "documento")
                tipo = tipo_var.get()
                if tipo == "Boleta" and (not documento.isdigit() or len(documento) != 8):
                    raise ValueError("Para boleta, el DNI debe tener 8 dígitos.")
                if tipo == "Factura" and (not documento.isdigit() or len(documento) != 11):
                    raise ValueError("Para factura, el RUC debe tener 11 dígitos.")
                metodo = metodo_var.get()
                monto_pagado = None
                vuelto = None
                if metodo == "Efectivo":
                    monto_pagado = validar_numero(monto_entry.get(), "monto recibido")
                    if monto_pagado < total:
                        raise ValueError(f"El pago no cubre el total. Falta {dinero(total - monto_pagado)}.")
                    vuelto = round(monto_pagado - total, 2)

                # Verificación final antes de descontar stock.
                for item in self.carrito:
                    if int(productos[item["codigo"]]["stock"]) < item["cantidad"]:
                        raise ValueError(f"Stock insuficiente para {item['nombre']}.")

                numero = siguiente_numero_comprobante(tipo)
                venta = {
                    "numero": numero, "tipo": tipo, "fecha": fecha_actual(),
                    "cliente": cliente, "tipo_documento": "DNI" if tipo == "Boleta" else "RUC",
                    "documento": documento, "metodo_pago": metodo,
                    "monto_pagado": monto_pagado, "vuelto": vuelto,
                    "items": [dict(i) for i in self.carrito],
                    "total": round(total, 2), "estado": "Activa",
                    "usuario": self.usuario,
                }
                for item in self.carrito:
                    productos[item["codigo"]]["stock"] -= item["cantidad"]
                ruta = guardar_txt_comprobante(venta)
                ventas.append(venta)
                guardar_datos()
                self.carrito = []
                ventana.destroy()
                messagebox.showinfo(
                    "Venta registrada",
                    f"Comprobante: {numero}\nTotal: {dinero(total)}"
                    + (f"\nVuelto: {dinero(vuelto)}" if vuelto is not None else "")
                    + f"\n\nArchivo: {ruta}"
                )
                self.mostrar_dashboard()
            except ValueError as error:
                messagebox.showerror("No se pudo registrar", str(error))

        self.boton(ventana, "Confirmar venta", confirmar, COLOR_VERDE).pack(pady=18)

    # ---------------------- Historial y anulación ----------------------

    def mostrar_historial(self):
        self.limpiar_contenido()
        self.encabezado("Historial de ventas", "Consulta comprobantes y anula ventas registradas")
        barra = tk.Frame(self.contenido, bg=COLOR_FONDO)
        barra.pack(fill="x", padx=28)
        filtro_var = tk.StringVar(value="Todas")
        tk.Label(barra, text="Mostrar:", bg=COLOR_FONDO).pack(side="left")
        combo = ttk.Combobox(barra, textvariable=filtro_var,
                             values=["Todas", "Activas", "Anuladas"],
                             state="readonly", width=15)
        combo.pack(side="left", padx=8)
        tabla = self.crear_tabla(
            self.contenido, ("numero", "fecha", "cliente", "documento", "metodo", "total", "estado"),
            [("numero", "Comprobante", 130), ("fecha", "Fecha", 155),
             ("cliente", "Cliente", 160), ("documento", "Documento", 105),
             ("metodo", "Pago", 100), ("total", "Total", 100), ("estado", "Estado", 95)]
        )

        def cargar():
            tabla.delete(*tabla.get_children())
            filtro = filtro_var.get()
            for indice, v in enumerate(ventas):
                estado = v.get("estado", "Activa")
                if filtro != "Todas" and estado != filtro:
                    continue
                tabla.insert("", "end", iid=str(indice), values=(
                    v["numero"], v["fecha"], v["cliente"], v["documento"],
                    v["metodo_pago"], dinero(v["total"]), estado
                ))
        combo.bind("<<ComboboxSelected>>", lambda e: cargar())
        cargar()

        acciones = tk.Frame(self.contenido, bg=COLOR_FONDO)
        acciones.pack(fill="x", padx=28, pady=8)

        def ver_detalle():
            seleccion = tabla.focus()
            if not seleccion:
                messagebox.showwarning("Selecciona", "Selecciona una venta.")
                return
            venta = ventas[int(seleccion)]
            detalle = tk.Toplevel(self.ventana)
            detalle.title(f"Detalle {venta['numero']}")
            detalle.geometry("560x500")
            texto = tk.Text(detalle, font=("Consolas", 10), wrap="none")
            texto.pack(fill="both", expand=True, padx=10, pady=10)
            texto.insert("1.0", self.texto_venta(venta))
            texto.configure(state="disabled")

        def anular():
            seleccion = tabla.focus()
            if not seleccion:
                messagebox.showwarning("Selecciona", "Selecciona una venta.")
                return
            indice = int(seleccion)
            venta = ventas[indice]
            if venta.get("estado", "Activa") == "Anulada":
                messagebox.showinfo("Venta anulada", "Esta venta ya fue anulada.")
                return
            if not messagebox.askyesno(
                "Confirmar anulación",
                f"¿Anular el comprobante {venta['numero']}?\n"
                "Los productos volverán al inventario."
            ):
                return
            for item in venta["items"]:
                codigo = str(item["codigo"])
                if codigo in productos:
                    productos[codigo]["stock"] += int(item["cantidad"])
            venta["estado"] = "Anulada"
            venta["fecha_anulacion"] = fecha_actual()
            guardar_datos()
            cargar()
            messagebox.showinfo("Anulación", "Venta anulada y stock restaurado correctamente.")

        self.boton(acciones, "Ver detalle", ver_detalle).pack(side="left", padx=4)
        self.boton(acciones, "Anular venta seleccionada", anular, COLOR_ROJO).pack(side="left", padx=4)

    def texto_venta(self, venta):
        lineas = [
            "=" * 48, f"{venta['tipo'].upper()}".center(48),
            f"N° {venta['numero']}".center(48), "=" * 48,
            f"Fecha: {venta['fecha']}", f"Cliente: {venta['cliente']}",
            f"{venta['tipo_documento']}: {venta['documento']}",
            f"Método de pago: {venta['metodo_pago']}",
            f"Estado: {venta.get('estado', 'Activa')}", "-" * 48
        ]
        for item in venta["items"]:
            lineas.append(
                f"{item['cantidad']} x {item['nombre']} = {dinero(item['subtotal'])}"
            )
        lineas.extend(["-" * 48, f"TOTAL: {dinero(venta['total'])}"])
        if venta.get("vuelto") is not None:
            lineas.append(f"Vuelto: {dinero(venta['vuelto'])}")
        return "\n".join(lineas)

    # ---------------------- Reportes ----------------------

    def mostrar_reportes(self):
        self.limpiar_contenido()
        self.encabezado("Reportes de ventas", "Resumen de ingresos, costos y ganancias estimadas")
        activas = [v for v in ventas if v.get("estado", "Activa") == "Activa"]
        anuladas = [v for v in ventas if v.get("estado") == "Anulada"]
        ingresos = sum(float(v["total"]) for v in activas)
        costo_total = sum(
            float(item.get("costo_unitario", 0)) * int(item["cantidad"])
            for v in activas for item in v["items"]
        )
        ganancia = ingresos - costo_total
        unidades_vendidas = sum(
            int(item["cantidad"]) for v in activas for item in v["items"]
        )

        resumen = tk.Frame(self.contenido, bg=COLOR_FONDO)
        resumen.pack(fill="x", padx=20, pady=10)
        tarjetas = [
            ("Ingresos por ventas", dinero(ingresos)),
            ("Costo de productos", dinero(costo_total)),
            ("Ganancia estimada", dinero(ganancia)),
            ("Ventas anuladas", len(anuladas)),
            ("Ventas activas", len(activas)),
            ("Unidades vendidas", unidades_vendidas),
        ]
        for indice, (titulo, valor) in enumerate(tarjetas):
            fila, columna = divmod(indice, 3)
            tarjeta = tk.Frame(resumen, bg="white", highlightbackground="#E2E8F0", highlightthickness=1)
            tarjeta.grid(row=fila, column=columna, sticky="nsew", padx=7, pady=7, ipady=12)
            tk.Label(tarjeta, text=titulo, bg="white", fg="#64748B",
                     font=("Segoe UI", 9)).pack(anchor="w", padx=14, pady=(10, 3))
            tk.Label(tarjeta, text=str(valor), bg="white", fg=COLOR_TEXTO,
                     font=("Segoe UI", 16, "bold")).pack(anchor="w", padx=14, pady=(0, 10))
        for col in range(3):
            resumen.grid_columnconfigure(col, weight=1)

        tk.Label(self.contenido, text="Ventas activas por comprobante",
                 bg=COLOR_FONDO, fg=COLOR_TEXTO,
                 font=("Segoe UI", 12, "bold")).pack(anchor="w", padx=30, pady=(20, 0))
        tabla = self.crear_tabla(
            self.contenido, ("numero", "fecha", "cliente", "total"),
            [("numero", "Comprobante", 160), ("fecha", "Fecha", 190),
             ("cliente", "Cliente", 250), ("total", "Ingreso", 130)],
            alturas=7
        )
        for v in activas:
            tabla.insert("", "end", values=(v["numero"], v["fecha"], v["cliente"], dinero(v["total"])))

        tk.Label(
            self.contenido,
            text="Nota: la ganancia es estimada y depende de que registres correctamente el costo de compra de cada producto.",
            bg=COLOR_FONDO, fg="#64748B", font=("Segoe UI", 9), wraplength=850
        ).pack(anchor="w", padx=30, pady=8)

    # ---------------------- Cierre ----------------------

    def cerrar(self):
        try:
            guardar_datos()
        except OSError as error:
            messagebox.showerror("Error al guardar", str(error))
        self.ventana.destroy()


def iniciar_sesion():
    ventana = tk.Tk()
    ventana.title("Inicio de sesión - Sistema de Caja")
    ventana.geometry("390x360")
    ventana.resizable(False, False)
    ventana.configure(bg=COLOR_LATERAL)
    resultado = {"usuario": None}

    tk.Label(ventana, text="SISTEMA DE CAJA", bg=COLOR_LATERAL, fg="white",
             font=("Segoe UI", 19, "bold")).pack(pady=(35, 5))
    tk.Label(ventana, text="Inicia sesión para continuar", bg=COLOR_LATERAL,
             fg="#BFDBFE", font=("Segoe UI", 9)).pack(pady=(0, 25))

    tk.Label(ventana, text="Usuario", bg=COLOR_LATERAL, fg="white").pack(anchor="w", padx=55)
    usuario = ttk.Entry(ventana, width=34)
    usuario.pack(padx=55, pady=(4, 13), ipady=5)
    usuario.insert(0, "admin")

    tk.Label(ventana, text="Contraseña", bg=COLOR_LATERAL, fg="white").pack(anchor="w", padx=55)
    clave = ttk.Entry(ventana, width=34, show="*")
    clave.pack(padx=55, pady=(4, 18), ipady=5)

    def entrar(event=None):
        nombre = usuario.get().strip()
        contrasena = clave.get().strip()
        if USUARIOS_INICIALES.get(nombre) == contrasena:
            resultado["usuario"] = nombre
            ventana.destroy()
        else:
            messagebox.showerror("Acceso denegado", "Usuario o contraseña incorrectos.")
            clave.delete(0, "end")
            clave.focus_set()

    tk.Button(ventana, text="INGRESAR", command=entrar, bg=COLOR_PRIMARIO,
              fg="white", activebackground="#1D4ED8", relief="flat",
              font=("Segoe UI", 10, "bold"), cursor="hand2").pack(fill="x", padx=55, ipady=8)
    tk.Label(ventana, text="Acceso inicial: admin / 1234", bg=COLOR_LATERAL,
             fg="#93C5FD", font=("Segoe UI", 8)).pack(pady=15)
    clave.bind("<Return>", entrar)
    ventana.mainloop()
    return resultado["usuario"]


if __name__ == "__main__":
    usuario_actual = iniciar_sesion()
    if usuario_actual:
        CajaApp(usuario_actual)
