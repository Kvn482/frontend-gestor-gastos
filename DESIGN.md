# Diseño de Monetra

## Filosofía y alcance

**Refinar antes que reemplazar.** La referencia de Monetra es su frontend actual. La primera pregunta ante un cambio es «¿qué le cuesta hacer o entender a la persona en esta pantalla?». Una mejora puede consistir en aclarar un importe, facilitar un toque o conservar el contexto al volver. La calidad se aprecia especialmente al registrar un gasto con una mano, consultar varias alertas y saber qué ocurrió después de guardar.

Esta guía distingue tres niveles:

- **Decisiones establecidas por el producto.** Conservar la identidad violeta, diseñar primero para móvil, integrar cuentas, movimientos, análisis y alertas, y respetar las funciones e interacciones existentes. Distinguir visualmente el dinero propio de la deuda total es una dirección de producto. Su composición y sus reglas de cálculo siguen abiertas.
- **Referencia actual.** Los comportamientos descritos en las secciones siguientes se observaron en el frontend Angular. Sirven para comparar el antes y el después. Una limitación de la implementación, como una fecha de respaldo o un control sin nombre accesible, no constituye una decisión de diseño.
- **Recomendaciones pendientes.** Las opciones de la sección final requieren aprobación antes de incorporarlas al producto. Órbita es una referencia que gustó especialmente. Su anillo de crédito, composición y navegación siguen siendo exploraciones.

## Identidad visual y temas

La marca se reconoce en la «M» violeta, el índigo de las acciones, las superficies redondeadas y el contraste entre el balance destacado y la actividad cotidiana. El balance actual usa un degradado de 135° que pasa por `#4f46e5`, `#7c3aed` y `#9333ea`, con círculos suaves en el extremo derecho. El frontend importa Inter. Los importes grandes, la unidad MXN en un tamaño menor y los nombres de cuenta permiten leer las cifras en contexto.

El violeta identifica marca, selección y acciones. Los colores de categorías y cuentas sirven para reconocerlas. Los estados financieros añaden otro significado: una entrada, un gasto y un vencimiento deben poder distinguirse también por su texto, signo o icono. Una superficie coloreada por el usuario merece la misma comprobación de legibilidad que una superficie de marca.

Se conservan **Claro, Oscuro y Sistema** y la preferencia guardada. En claro predominan superficies blancas sobre fondos pizarra claros. En oscuro, fondos pizarra profundos y superficies elevadas distinguen contenido, diálogo y fondo atenuado. La misma acción debe conservar nombre, posición relativa y significado al cambiar de tema. Revisar especialmente texto secundario, importes, errores, selecciones y controles deshabilitados.

Referencias: [estilos globales](src/styles.css), [balance general](src/app/shared/balance-general/balance-general.html) y [preferencia de tema](src/app/features/tema/tema.ts).

## Mobile First, experiencia nativa y navegación

Diseñar el recorrido completo primero a **390 px**, incluyendo el teclado abierto, el área segura inferior y el desplazamiento con una mano. Después ampliar a tablet y escritorio. A mayor ancho se pueden mostrar más movimientos o mantener datos relacionados a la vista. El orden de una operación, sus validaciones y la posibilidad de volver siguen siendo reconocibles.

| Área | Propósito y accesos actuales que deben preservarse |
| --- | --- |
| Inicio | Consultar el balance, ocultarlo por privacidad, revisar cortes y pagos, iniciar un registro y leer actividad reciente. En móvil hay un botón flotante de nuevo movimiento por encima de la navegación. Al desplazarse aparece una cabecera con balance y búsqueda. |
| Cuentas y detalle | Reconocer las cuentas propias y de crédito, consultar su actividad y operar sobre la cuenta elegida. Mantener accesibles la creación, edición, gestión de estado, transferencia y pago según corresponda. |
| Movimientos | Buscar, filtrar, ordenar y consultar registros. Se llega desde el historial de Inicio, desde Cuentas y desde el desglose de Análisis. |
| Análisis | Entender ingresos, gastos y resultado para un periodo y una cuenta. Preservar el paso desde una cifra, categoría o mes a los movimientos que la explican. |
| Configuración | Mantener el acceso a perfil, apariencia, categorías y movimientos frecuentes, junto con los recorridos existentes de acceso y recuperación de cuenta. |

La barra móvil actual flota sobre el área segura y contiene Inicio, Cuentas, Análisis y Configuración. El indicador se desplaza hasta la opción activa. En escritorio se utiliza una barra lateral con acceso a Configuración desde el perfil. La distribución de cinco controles del estudio de prototipos sigue pendiente de una decisión específica. [Navegación actual](src/app/layout/layout.html) · [Análisis y navegación al historial](src/app/features/analisis/analisis.ts)

## Modales, formularios y movimiento

**La unidad que se preserva es el recorrido entero.** Incluye el control que abre el modal, la cuenta preseleccionada, la posición del importe, la transición entre vistas, el teclado, las validaciones y lo que ocurre al cerrar o guardar.

| Componente | Comportamiento actual que sirve de referencia |
| --- | --- |
| Nuevo movimiento | Hoja inferior en móvil, con indicador superior, esquinas de 32 px y contenido con desplazamiento interno. Desde 640 px pasa a una tarjeta centrada. Mantiene el menú de gasto o ingreso, los frecuentes de un toque, la gestión de frecuentes y el formulario con importe destacado, teclado decimal, cuenta, fecha, concepto y notas plegables. Los selectores de etiquetas y calendario tienen su propia vista. |
| Detalle de movimiento | Comparte la presentación de hoja móvil y tarjeta de escritorio. Conserva el contexto del registro, los datos de origen y destino en transferencias y las acciones de editar y eliminar. |
| Crear o editar cuenta | Usa el diálogo compartido centrado. El tipo de cuenta determina los campos, incluidos límite, corte y día de pago para crédito. La edición conserva la restricción para cambiar el tipo de una cuenta con saldo. |
| Transferir saldo y pagar tarjeta | Usan el diálogo compartido. Transferir distingue origen y destino, admite etiquetas y notas, y valida cuentas distintas y saldo suficiente. Pagar conserva la tarjeta de destino, la cuenta que paga y las validaciones de fondos y de importe superior a la deuda. |

En **Nuevo movimiento**, la hoja entra desde abajo en 280 ms y sale en 200 ms. El fondo y las vistas internas tienen transiciones independientes. En escritorio la tarjeta usa otra entrada. Escape cierra primero el selector abierto, luego puede volver al menú y finalmente cerrar según la vista y el modo de edición. El diálogo compartido tiene su propia entrada con rebote y una salida de 350 ms. Son referencias por componente. Aplicar una duración global cambiaría el ritmo de ambos recorridos.

La respuesta al toque debe ayudar a entender qué ocurrió: el indicador señala un destino, la transición presenta una vista, la validación explica cómo corregir el campo y el aviso confirma el resultado. Preservar «Deshacer» cuando el registro frecuente devuelve el identificador necesario. Distinguir la opción de corregir un formulario antes de enviarlo de la posibilidad de revertir una operación ya guardada.

Referencias: [vistas del registro](src/app/features/components/nuevo-movimiento-modal/nuevo-movimiento-modal.html), [secuencia de interacción](src/app/features/components/nuevo-movimiento-modal/nuevo-movimiento-modal.ts), [animaciones de la hoja](src/app/features/components/nuevo-movimiento-modal/nuevo-movimiento-modal.css) y [diálogo compartido](src/app/shared/modal/modal.html).

## Información financiera y alertas simultáneas

**Dinero propio, deuda y crédito disponible responden a preguntas diferentes.** El balance general es el resumen actual. Al explorar su evolución, identificar qué cuentas y saldos componen el dinero propio, cuánto se adeuda y qué parte de una línea de crédito queda disponible. Mostrar el periodo cuando una cifra representa actividad durante un intervalo. Una deuda actual y un importe exigible al corte necesitan etiquetas y datos distintos.

Ejemplo ficticio para revisar una propuesta: una persona tiene $3,200 MXN en débito y debe $1,200 MXN en una tarjeta. Al registrar un pago de $500 MXN desde débito quedan $2,700 MXN en esa cuenta y $700 MXN de deuda. La interfaz debe permitir entender ambos efectos y distinguir este pago de una compra nueva. Mantener la opción de ocultar el balance al evaluar cualquier resumen adicional.

**Las alertas son una colección.** Inicio muestra el número de alertas activas y permite recorrerlas horizontalmente, con controles adicionales cuando hay varias. Cada aviso conserva cuenta, estado, fecha, detalle, importe si existe y su acción. Un pago atrasado, de hoy o próximo abre el pago de la tarjeta correspondiente. Un aviso de corte conduce al detalle de esa cuenta. Tras registrar el pago se vuelve a consultar la colección.

Caso de revisión: con una tarjeta vencida, otra que vence hoy y una tercera con corte mañana, la persona debe poder descubrir las tres, distinguir corte de pago y actuar sobre la cuenta correcta. Resolver una alerta no debe ocultar las demás que sigan vigentes. El diseño también debe funcionar con una sola alerta y con ninguna. [Alertas en Inicio](src/app/features/dashboard/dashboard.html) · [Acciones y actualización](src/app/features/dashboard/dashboard.ts)

## Accesibilidad y patrones que deben evitarse

Evaluar cada tarea con una mano, texto ampliado, teclado y lector de pantalla. Comprobar nombres de controles, foco visible, alcance de los botones con el teclado abierto y lectura de errores junto a su campo. Al abrir un selector dentro de una hoja, verificar qué se anuncia y dónde regresa el foco al cerrarlo. La preferencia de movimiento reducido merece una alternativa que conserve la secuencia y el significado de la transición. Estos son criterios de evaluación, no una certificación del frontend actual.

Evitar reducir todas las operaciones al mismo modal, ocultar funciones para que una pantalla parezca más limpia, convertir una sola alerta destacada en la única accesible o sumar crédito disponible al dinero propio. Evitar también duplicar el historial en cada sección, usar un color como única señal de urgencia y trasladar una tabla de escritorio al teléfono a costa de perder el importe o la cuenta.

## Recomendaciones pendientes de aprobación

| Decisión abierta | Qué conviene comparar antes de elegir |
| --- | --- |
| Presentación de dinero propio y deuda | Probar ambos importes dentro del balance violeta y como desglose inmediato. Acordar el tratamiento de ahorro, inversiones, saldos a favor y cuentas inactivas. Definir qué importes cubre el control de privacidad. |
| Prioridad entre varias alertas | Comparar el carrusel actual con una opción de ver el conjunto cuando crece. Evaluar el orden por urgencia y fecha conservando el acceso a cada cuenta. |
| Acceso a Movimientos y registro | Evaluar la facilidad para encontrar el historial y reconocer la ruta activa. Medir el efecto de cualquier cambio en el acceso actual a registro y Configuración. |
| Refinamientos de accesibilidad y estados | Priorizar nombres accesibles, gestión del foco, anuncios de resultado, contraste y movimiento reducido a partir de pruebas. Explorar tratamientos distintos para cero confirmado, carga, error y fecha desconocida, conservando el espacio y el comportamiento de los formularios. |

## Cómo evaluar una propuesta

Comparar el recorrido actual y el propuesto con los mismos datos ficticios. Una captura permite evaluar la composición. La interacción permite evaluar el teclado, los pasos intermedios, la animación y el regreso.

1. **Identidad.** ¿Se reconoce Monetra en ambos temas por su marca, tipografía, balance y uso del violeta? ¿Qué decisión concreta mejora la lectura?
2. **Uso móvil.** A 390 px, ¿se puede registrar un gasto con una mano, corregir el monto con el teclado abierto y alcanzar la acción final? ¿Qué agrega el escritorio al mismo recorrido?
3. **Fidelidad de los modales.** ¿Se puede abrir un selector, volver con los datos conservados y terminar o cancelar? Comparar la edición, los frecuentes, el cierre y el resultado con la versión actual.
4. **Claridad financiera.** Con el ejemplo del pago parcial, ¿se pueden identificar el dinero de origen y la deuda restante? Con tres alertas, ¿se llega a cada cuenta y a la acción correspondiente?
5. **Continuidad funcional y accesibilidad.** ¿Siguen accesibles los filtros, las acciones secundarias, los estados de error y las preferencias? ¿Se entiende el resultado sin depender del color, la animación o la precisión de un toque?

Registrar el problema observado, qué mejora la propuesta, qué comportamiento conserva y qué queda por decidir. La elección de una solución visual corresponde a una aprobación posterior.
