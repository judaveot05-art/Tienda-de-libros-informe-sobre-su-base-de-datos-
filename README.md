# Tienda-de-libros-informe-sobre-su-base-de-datos-
Parte 2: Codigo Diagrama conceptual (E-R):

    CLIENTES ||--o{ PEDIDOS : "realiza"
    PEDIDOS ||--|{ DETALLE_PEDIDO : "incluye"
    LIBROS ||--o{ DETALLE_PEDIDO : "forma parte de"
    LIBROS }|--|{ AUTORES : "escrito por"
    EDITORIALES ||--o{ LIBROS : "publica"
    CATEGORIAS ||--o{ LIBROS : "clasifica"
    PEDIDOS ||--o{ TRANSACCIONES : "genera"

Parte 3: Codigo Diagrama (UML E-R):

class CLIENTES {
        +INT id_cliente [PK]
        +VARCHAR(100) nombre
        +VARCHAR(100) apellido
        +VARCHAR(150) correo
        +VARCHAR(200) direccion
        +VARCHAR(20) telefono
    }

    class AUTORES {
        +INT id_autor [PK]
        +VARCHAR(100) nombre
        +VARCHAR(100) apellido
    }

    class EDITORIALES {
        +INT id_editorial [PK]
        +VARCHAR(120) nombre_editorial
    }

    class CATEGORIAS {
        +INT id_categoria [PK]
        +VARCHAR(80) nombre_categoria
    }

    class LIBROS {
        +VARCHAR(17) isbn [PK]
        +VARCHAR(200) titulo
        +DATE fecha_publicacion
        +DECIMAL(10,2) precio
        +INT stock
        +INT id_editorial [FK]
        +INT id_categoria [FK]
    }

    class LIBRO_AUTOR {
        +VARCHAR(17) isbn [PK, FK]
        +INT id_autor [PK, FK]
    }

    class PEDIDOS {
        +INT id_pedido [PK]
        +DATETIME fecha_pedido
        +INT id_cliente [FK]
    }

    class DETALLE_PEDIDO {
        +INT id_pedido [PK, FK]
        +VARCHAR(17) isbn [PK, FK]
        +INT cantidad
        +DECIMAL(10,2) precio_unitario
    }

    class TRANSACCIONES {
        +INT id_transaccion [PK]
        +VARCHAR(50) metodo_pago
        +DECIMAL(10,2) monto
        +DATETIME fecha_transaccion
        +INT id_pedido [FK]
    }

    CLIENTES "1" --> "0..*" PEDIDOS : realiza
    PEDIDOS "1" *-- "1..*" DETALLE_PEDIDO : contiene
    LIBROS "1" --> "0..*" DETALLE_PEDIDO : se vende en
    LIBROS "1" *-- "1..*" LIBRO_AUTOR : tiene
    AUTORES "1" *-- "1..*" LIBRO_AUTOR : escribe
    EDITORIALES "1" --> "0..*" LIBROS : publica
    CATEGORIAS "1" --> "0..*" LIBROS : clasifica
    PEDIDOS "1" --> "1..*" TRANSACCIONES : paga con
