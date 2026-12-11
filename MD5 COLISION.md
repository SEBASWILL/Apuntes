

MD5, COLISIONES Y GENERACIÓN DE PDFs CON FASTCOLL
================================================

LINK DEL PROYECTO
----------------
Repositorio oficial:
https://github.com/brimstone/fastcoll


QUE ES MD5
----------
MD5 (Message Digest 5) es una función hash criptográfica que genera un
resumen de 128 bits a partir de una entrada de tamaño arbitrario.

Fue diseñada para verificación de integridad, no para cifrado.

Actualmente MD5 está considerado criptográficamente roto debido a la
existencia de colisiones prácticas.


PROPIEDADES DE UNA FUNCIÓN HASH SEGURA
-------------------------------------
1. Resistencia a preimagen
2. Resistencia a segunda preimagen
3. Resistencia a colisiones

MD5 falla en la resistencia a colisiones.


COMO FUNCIONA MD5 (RESUMEN TECNICO)
----------------------------------
1. El mensaje se divide en bloques de 512 bits
2. Se añade padding hasta 448 mod 512
3. Se añade la longitud original del mensaje (64 bits)
4. Se procesan los bloques con una función de compresión
5. Se usan cuatro registros internos (A, B, C, D)
6. Se realizan 64 rondas de operaciones lógicas y aritméticas
7. El estado final produce un hash de 128 bits

Las debilidades del diseño permiten manipular el estado interno.


QUE ES UNA COLISION
------------------
Una colisión ocurre cuando dos mensajes distintos producen el mismo hash:

MD5(M1) = MD5(M2)
con M1 ≠ M2

En MD5, las colisiones pueden generarse de forma práctica.


CHOSEN-PREFIX COLLISION
----------------------
Una chosen-prefix collision permite elegir dos prefijos distintos P1 y P2
y generar sufijos S1 y S2 tales que:

MD5(P1 || S1) = MD5(P2 || S2)

fastcoll implementa este tipo de colisión.


IDEA CRIPTOGRAFICA CLAVE
-----------------------
Si dos mensajes A y B tienen el mismo hash MD5, entonces para cualquier C:

MD5(A || C) = MD5(B || C)

Esto permite construir archivos complejos manteniendo el mismo hash.


HERRAMIENTA UTILIZADA
--------------------
fastcoll (brimstone)

Genera dos archivos binarios distintos con el mismo hash MD5.
Incluye un Dockerfile para facilitar su ejecución.


REQUISITOS
----------
- Linux
- Docker o Podman
- Acceso a internet


PASO 1: CLONAR EL REPOSITORIO
----------------------------
git clone https://github.com/brimstone/fastcoll.git
cd fastcoll/fastcoll


PASO 2: COMPILAR LA IMAGEN DOCKER
--------------------------------
docker build -t fastcoll .


PASO 3: CREAR UN PREFIJO PDF
----------------------------
Un PDF debe comenzar con una cabecera válida:

%PDF-1.4

Se crea un prefijo PDF mínimo que define la estructura básica
(catálogo, páginas y stream).

Este prefijo se guarda como:
prefix.pdf


PASO 4: GENERAR LA COLISION MD5
-------------------------------
docker run --rm -it \
-v $PWD:/work \
-w /work \
-u $(id -u):$(id -g) \
docker.io/brimstone/fastcoll \
--prefixfile prefix.pdf -o coll1.bin coll2.bin

Resultado:
coll1.bin ≠ coll2.bin
MD5(coll1.bin) = MD5(coll2.bin)


PASO 5: CREAR EL FOOTER PDF
--------------------------
El footer contiene:
- Cierre del stream
- Tabla xref
- Trailer
- %%EOF

Este footer debe ser IDENTICO para ambos archivos.

Se guarda como:
footer.pdf


PASO 6: CONSTRUIR LOS PDFs FINALES
---------------------------------
coll1.bin + footer.pdf -> pdf1.pdf
coll2.bin + footer.pdf -> pdf2.pdf


PASO 7: VERIFICACION
-------------------
MD5:
md5sum pdf1.pdf pdf2.pdf

Hashes fuertes:
sha1sum pdf1.pdf pdf2.pdf
sha256sum pdf1.pdf pdf2.pdf

Comparación binaria:
cmp pdf1.pdf pdf2.pdf


RESULTADO FINAL
---------------
- Dos PDFs distintos
- Mismo hash MD5
- PDFs válidos
- Demostración práctica de colisiones MD5


IMPLICACIONES DE SEGURIDAD
-------------------------
MD5 no debe usarse para:
- Firmas digitales
- Verificación de integridad
- Sistemas de confianza
- Seguridad criptográfica moderna


CONCLUSION
----------
MD5 está criptográficamente roto.
Las colisiones prácticas invalidan su uso en cualquier sistema seguro.

fastcoll permite demostrar este fallo de forma reproducible y controlada.


FIN DE APUNTES
