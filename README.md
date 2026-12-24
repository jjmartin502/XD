# Custom Go Indicator

Mod de Geode para Geometry Dash 2.2091, solo Windows x64. Requiere Geode 6.1.0 o superior.

## Obtener el archivo .geode (sin instalar nada en tu PC)

1. Crea una cuenta en https://github.com y un repositorio nuevo (puede ser privado).
2. Descomprime el ZIP. En el repositorio: "Add file" > "Upload files", arrastra el **contenido** de la carpeta
   `CustomGoIndicator` (`mod.json` debe quedar en la raiz) y confirma.
3. Comprueba que exista `.github/workflows/build.yml`. Si no se subio, usa "Add file" > "Create new file",
   escribe ese nombre y pega el contenido del archivo.
4. Abre la pestana **Actions** > "Compilar mod (Windows x64)". Si no arranco solo, pulsa "Run workflow".
5. Al terminar en verde, entra en la ejecucion y descarga el artefacto **CustomGoIndicator**.
   Es un ZIP que contiene `CustomGoIndicator.geode`.

Si termina en rojo, copia el texto del paso que fallo para corregirlo.

## Instalar

1. Ten Geode instalado (https://geode-sdk.org).
2. En Steam: clic derecho en Geometry Dash > Administrar > Ver archivos locales.
3. Copia `CustomGoIndicator.geode` en `geode/mods/` y reinicia el juego.

## Usar

- En un nivel clasico: pausa > boton **GO** (abajo a la derecha).
- Predeterminados: menu de Geode > Custom Go Indicator > Ajustes > "Predeterminados".
- En el texto, escribe `\n` para saltar de linea.
- Cambiar el color permite ajustar tambien su transparencia.
- Los niveles del editor se identifican por su nombre: si lo renombras, pierde sus marcas,
  y dos niveles locales con el mismo nombre las comparten.
- Las fuentes del juego no muestran todos los acentos.
- En modo plataforma no hay marcas, porque no hay progreso por porcentaje.

## Compilar en tu propio PC (opcional)

Con Visual Studio (carga de trabajo C++), CMake y Geode CLI + SDK configurados:

    geode build

## Prueba de la logica

    clang++ -std=c++23 tests/logic_test.cpp -o logic_test && ./logic_test

## Lista de pruebas en el juego (pendientes)

- [ ] Las marcas 25/50/75/90/100 aparecen y coinciden con el relleno de la barra.
- [ ] Agregar, editar, desactivar y borrar un indicador.
- [ ] Salir y volver a entrar conserva los cambios; otro nivel no los muestra.
- [ ] Reiniciar varias veces no duplica marcas y el pulso se repite.
- [ ] "Ocultar en pausa" oculta y vuelve a mostrar.
- [ ] Los popups se ven bien a tu resolucion.
