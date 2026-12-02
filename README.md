# Torneo FIFA 2v2 · ElectroSharks

Página para organizar un torneo de FIFA 2v2 en PS5 con 2 o 3 consolas (se elige al crear el torneo).

**Formatos**

| Dúos | Formatos |
|---|---|
| 6 a 9 | Todos contra todos y semifinales (con tercer puesto y final a la vez) · Todos contra todos y final directa (final y tercer puesto a la vez) |
| 8 | Además: 2 grupos de 4 con semifinales cruzadas · Eliminación doble (llave de ganadores y de perdedores, sin revancha) |
| 12 | 3 grupos de 4: pasan los 2 primeros de cada grupo y los 2 mejores terceros a cuartos |
| 16, 20, 24 | Grupos de 4 y cuartos de final, semifinales, tercer puesto y final |

Al escribir la lista, el panel muestra cuánto dura cada formato con las consolas elegidas. La pantalla grande muestra un marcador por consola, en vivo.

## Links

Cambia `USUARIO` y `REPO` por los tuyos.

| Para | Link |
|---|---|
| Jugadores (buscan su dúo, ven los partidos en vivo, las tablas y la llave) | `https://USUARIO.github.io/REPO/` |
| Pantalla grande (televisor o proyector) | `https://USUARIO.github.io/REPO/#pantalla` |
| Ayudantes (celular) | `https://USUARIO.github.io/REPO/#ayudante` |
| Organizador | `https://USUARIO.github.io/REPO/#organizar` |

La pantalla grande se ajusta sola al tamaño del televisor o proyector, sin barras de desplazamiento. Ábrela en pantalla completa (F11).

## Durante el torneo (panel del organizador)

- **Cambiar un partido:** si un dúo llega tarde o no está, toca *Cambiar* en su consola y elige otro partido para jugar en ese momento. El que no se jugó pasa a la hora del partido elegido. Solo aparecen partidos posibles (nadie juega dos veces en el mismo turno) y avisa si un dúo jugaría dos turnos seguidos. Ayudantes, pantalla y jugadores lo ven al instante, y se puede deshacer mientras esos partidos no hayan empezado.
- **Atraso:** si van tarde en general, suma minutos y todas las horas pendientes se corren.
- **Calendario en PDF:** *Compartir calendario en PDF* (en el panel y en Calendario) arma un PDF con los grupos, todos los partidos con hora y consola, los resultados que ya haya y las reglas. En el celular abre el menú de compartir para mandarlo por WhatsApp; en la computadora lo descarga. En *Mi dúo* está el PDF con el horario de un solo dúo.

## Archivos

- `index.html`: toda la página.
- `assets/`: logo, íconos de la pestaña, la imagen que aparece al compartir el link y el logo de los PDF.
- `config.js`: los datos de tu proyecto de Firebase. **Es lo único que tienes que editar.**
- `firestore.rules`: reglas de seguridad para pegar en Firebase (con tus claves).

## Conectar Firebase (una sola vez, unos 10 minutos)

GitHub Pages solo muestra la página. Los resultados se guardan en Firebase (gratis para un torneo así).

1. Entra a https://console.firebase.google.com con una cuenta de Google y crea un proyecto (puedes desactivar Google Analytics).
2. **Authentication** → Comenzar → pestaña *Sign-in method* → activa **Anónimo**.
3. **Firestore Database** → Crear base de datos → elige una ubicación cercana (por ejemplo `us-east1`) → modo de producción.
4. En Firestore, pestaña **Reglas**: borra lo que hay, pega el contenido de `firestore.rules` con tus claves en lugar de `CLAVE_AYUDANTES` y `CLAVE_ORGANIZADOR`, y toca **Publicar**.
5. **Configuración del proyecto** (el engranaje) → *Tus apps* → ícono web `</>` → registra la app (sin Hosting) → copia los valores de `firebaseConfig`.
6. Pega esos valores en `config.js` en GitHub (abre el archivo → lápiz → pega → *Commit changes*).
7. **Authentication** → Configuración → *Dominios autorizados* → agrega `USUARIO.github.io`.

Listo: abre el link del organizador, escribe la clave de organizador y crea el torneo.

## Claves

- **Clave de ayudantes:** se la das a quienes van a cargar resultados. Escriben su nombre y la clave una sola vez en su celular.
- **Clave de organizador:** solo para ti. Permite crear el torneo, cambiar el atraso, corregir resultados y ver el registro.
- Las claves viven solo en las reglas de Firebase, no en este repositorio. Para cambiarlas, edita las reglas y publícalas de nuevo.
- Para sacar a todos los ayudantes que ya entraron, borra la colección `ayudantes` en Firestore.

## Probar sin Firebase

Si `config.js` no está configurado, la página ofrece **Probar en este dispositivo**: funciona completa, pero los datos se guardan solo en ese navegador.
