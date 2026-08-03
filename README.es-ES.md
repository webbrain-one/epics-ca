

# epics-ca

Bindings de Rust para el protocolo Channel Access de [EPICS](https://epics-controls.org/).

## Requisitos

Este crate requiere [`epics-base`](https://github.com/epics-base/epics-base) compilado o, al menos, la biblioteca `ca`.

Durante la compilación, debe proporcionar una ruta a una biblioteca estática (`libca.a` o `ca.lib`). Esto se puede hacer de la siguiente manera:

+ estableciendo la variable de entorno `EPICS_BASE` que contenga la ruta a la raíz de `epics-base`, o
+ añadiendo a `RUSTFLAGS` una ruta donde se almacena el archivo de la biblioteca estática (por ejemplo, `-L /opt/epics-base/lib/linux-x86_64`).

En tiempo de ejecución, el crate también necesita una biblioteca dinámica (`libca.so` o `ca.dll`).
Debe proporcionar la ruta a su ubicación (por ejemplo, mediante `LD_LIBRARY_PATH`) o colocarla donde pueda ser encontrada automáticamente (por ejemplo, junto al ejecutable).

## Pruebas

Para ejecutar las pruebas, debe tener un IOC simulado en ejecución (ubicado en el directorio `ioc`):

+ Establezca la ruta adecuada para `EPICS_BASE` en `configure/RELEASE`.
+ Compile con `make`.
+ Vaya a `iocBoot/iocTest/` y ejecute el script `st.cmd` sin detenerlo.

En una terminal separada, ejecute `cargo test`.

## Licencia

Licenciado bajo cualquiera de

 * Licencia Apache, Versión 2.0 ([LICENSE-APACHE](LICENSE-APACHE) o http://www.apache.org/licenses/LICENSE-2.0)
 * Licencia MIT ([LICENSE-MIT](LICENSE-MIT) o http://opensource.org/licenses/MIT)

a su elección.

### Contribución

A menos que se indique explícitamente lo contrario, cualquier contribución enviada intencionalmente
para su inclusión en la obra por su parte, tal como se define en la licencia Apache-2.0, será licenciada dualmente como se indica arriba, sin
términos o condiciones adicionales.
