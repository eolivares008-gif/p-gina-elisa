/* =========== FORMULARIO DE GUSTOS =========== */
const form = document.getElementById("formularioGustos");

form.addEventListener("submit", function (evento) {
    evento.preventDefault();

    const nombre = document.getElementById("nombre").value.trim();
    const tema = document.getElementById("tema").options[document.getElementById("tema").selectedIndex].text;

    alert(`¡Gracias por participar, ${nombre}! Qué genial que te guste el tema de ${tema}.`);
    form.reset();
});

/* =========== CARRITO DE COMPRAS (REPOSTERÍA) =========== */
const tarjeta = document.getElementById("tarjetaProducto");
const seleccionar = document.getElementById("seleccionarProducto");
const retirar = document.getElementById("retirarProducto");
const mensaje = document.getElementById("mensajeProducto");

const listaCarrito = document.getElementById("listaCarrito");
const contadorCarrito = document.getElementById("contadorCarrito");
const totalCarrito = document.getElementById("totalCarrito");
const carritoVacio = document.getElementById("carritoVacio");

const precioProducto = 250;

function actualizarCarrito() {
    const cantidad = listaCarrito.children.length;
    contadorCarrito.textContent = cantidad;

    const total = cantidad * precioProducto;

    totalCarrito.textContent = total.toLocaleString("es-MX", {
        style: "currency",
        currency: "MXN"
    });

    if (cantidad === 0) {
        carritoVacio.style.display = "block";
        tarjeta.classList.remove("border", "border-success", "border-3");
    } else {
        carritoVacio.style.display = "none";
        tarjeta.classList.add("border", "border-success", "border-3");
    }
}

function agregarProducto() {
    const producto = document.createElement("li");
    producto.textContent = "Caja de Tartas y Pasteles Caseros - $250.00";
    producto.classList.add("list-group-item", "list-group-item-success");

    listaCarrito.appendChild(producto);

    mensaje.textContent = "¡Postre agregado al carrito!";
    mensaje.classList.remove("text-danger");
    mensaje.classList.add("text-success");
    mensaje.style.display = "block";

    actualizarCarrito();
}

function retirarProducto() {
    const ultimoProducto = listaCarrito.lastElementChild;

    if (ultimoProducto) {
        ultimoProducto.remove();
        mensaje.textContent = "Postre retirado del carrito.";
    } else {
        mensaje.textContent = "El carrito ya está vacío.";
    }

    mensaje.classList.remove("text-success");
    mensaje.classList.add("text-danger");
    mensaje.style.display = "block";

    actualizarCarrito();
}

seleccionar.addEventListener("click", agregarProducto);
retirar.addEventListener("click", retirarProducto);

/* =========== GALERÍA INTERACTIVA =========== */
const urlImagen = document.getElementById("urlImagen");
const agregarImagen = document.getElementById("agregarImagen");
const galeria = document.getElementById("contenedorGaleria");

function insertarImagenGaleria() {
    const url = urlImagen.value.trim();

    if (url === "" || !urlImagen.checkValidity() || !/^https?:\/\//i.test(url)) {
        alert("Escribe una URL válida que empiece con http:// o https://");
        return;
    }

    const imagen = document.createElement("img");
    imagen.alt = "Imagen de la galería de Elisa";
    imagen.classList.add("imagen-galeria", "shadow-sm");

    const columna = document.createElement("div");
    columna.classList.add("col");
    columna.appendChild(imagen);
    galeria.appendChild(columna);

    imagen.addEventListener("error", function () {
        columna.remove();
        alert("No se pudo cargar la imagen. Verifica que el enlace sea directo a una imagen.");
    });

    imagen.src = url;
    urlImagen.value = "";
}

agregarImagen.addEventListener("click", insertarImagenGaleria);

urlImagen.addEventListener("keypress", function (evento) {
    if (evento.key === "Enter") {
        evento.preventDefault();
        insertarImagenGaleria();
    }
});

/* =========== LISTA INTERACTIVA DE PENDIENTES =========== */
const nuevaTarea = document.getElementById("nuevaTarea");
const agregarTarea = document.getElementById("agregarTarea");
const eliminarTarea = document.getElementById("eliminarTarea");
const listaTareas = document.getElementById("listaTareas");

let numeroTarea = 4;

function insertarPendiente() {
    const texto = nuevaTarea.value.trim();

    if (texto === "") {
        alert("Escribe una actividad o receta antes de agregar.");
        return;
    }

    const tarea = document.createElement("li");
    tarea.textContent = texto;
    tarea.id = "tarea" + numeroTarea;
    numeroTarea++;

    tarea.classList.add("list-group-item", "list-group-item-success");
    listaTareas.appendChild(tarea);
    nuevaTarea.value = "";
}

agregarTarea.addEventListener("click", insertarPendiente);

nuevaTarea.addEventListener("keypress", function (evento) {
    if (evento.key === "Enter") {
        evento.preventDefault();
        insertarPendiente();
    }
});

eliminarTarea.addEventListener("click", function () {
    const primeraTarea = listaTareas.firstElementChild;

    if (primeraTarea) {
        primeraTarea.remove();
    } else {
        alert("Ya no tienes pendientes en la lista.");
    }
});