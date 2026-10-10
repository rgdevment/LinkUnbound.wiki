# El selector

El selector es la ventanita que aparece junto al cursor cuando un enlace no tiene [[regla|Reglas]]. Está pensado para responderse con una tecla y luego quitarse del camino.

<p align="center">
  <img src="https://raw.githubusercontent.com/rgdevment/LinkUnbound/main/resources/assets/linkUnbound_2_0_picker_en.png" alt="El selector clásico: una lista de navegadores con las teclas 1 a 3, el sitio del enlace y la aplicación de donde vino" width="45%"/>
  &nbsp;
  <img src="https://raw.githubusercontent.com/rgdevment/LinkUnbound/main/resources/assets/linkUnbound_2_0_picker_mosaic_en.png" alt="El selector en mosaico: una tarjeta por navegador y perfil" width="45%"/>
</p>

## Qué muestra

- **La dirección**, ya desenvuelta si venía dentro de un SafeLink. Si el destino solo se conoce al abrirlo, dice *Enlace envuelto: el destino real se conocerá al abrirlo*.
- **De dónde vino**: *Desde Slack*, *Desde Outlook*… La aplicación que estaba al frente cuando hiciste clic.
- **Tus navegadores**, una fila por navegador y por perfil (Chrome con su perfil *Trabajo*, Chrome con *Personal*…), cada una con su tecla numérica.

La lista muestra nueve filas como máximo; si tienes más, el resto se desplaza por debajo.

## Abrir el enlace

| Acción | Qué hace |
| :-- | :-- |
| Clic en un navegador, o **`1`–`9`** | Abre el enlace ahí |
| Mantener **`Shift`** al elegir | Lo abre en una **ventana privada** |
| **`Ctrl+P`** (`⌘P` en Mac), o la píldora **Privada** | Fija la ventana privada, para no tener que mantener Shift |
| **`Ctrl+C`** (`⌘C`), o *Copiar la dirección* | Copia el enlace y no abre nada |
| **`Esc`**, o clic fuera | Cierra el selector sin abrir nada |

Un navegador sin modo privado (o uno personalizado sin su *argumento de ventana privada*) no puede abrirse en privado; LinkUnbound no adivina el argumento, porque uno equivocado hace que algunos navegadores abran una página de error.

## Recordar la elección: los alcances

Sobre los navegadores hay una fila de **alcances**. El que está seleccionado decide qué pasa *después* de abrir el enlace:

| Alcance | Recuerda | Ejemplo |
| :-- | :-- | :-- |
| **Solo esta vez** (por defecto) | Nada | — |
| **Esta URL** | Esta dirección exacta, con su consulta | `https://docs.google.com/document/d/abc` |
| **Subdominio** | Todos los enlaces de este host | `docs.google.com` |
| **Todo el sitio** | El sitio y todos sus subdominios | `google.com`, que cubre `mail.`, `drive.`, `docs.`… |
| **Desde Slack** (el nombre de la app) | Todo lo que envía esa aplicación, sea cual sea la dirección | Todo lo de Slack |

La fila muestra dos y deja el resto bajo **Más**. Muévete entre alcances con las **flechas** o **`Tab`**, o haz clic en ellos, y *después* elige el navegador. La etiqueta cambia para decirte lo que vas a hacer: *Recordar todo el sitio*, *Recordar desde Slack*…

Si además tenías **Privada** activada, la regla abre en privado cada vez.

> **Cuidado con *Esta URL*.** Guarda la dirección completa. Si el enlace lleva una sesión o un token para restablecer una contraseña, elige el subdominio o el sitio.

Cómo compiten las reglas y cómo cambiarlas después está en [[Reglas]].

## Dos aspectos

En **Ajustes › Aplicación › Selector**:

- **Clásico**: una lista compacta, una fila por navegador y perfil.
- **Mosaico**: una hoja de tarjetas que muestra todos los perfiles de un vistazo. Útil cuando tienes muchos.

Los dos responden a las mismas teclas.

## Actualizaciones en el selector

Cuando hay una versión nueva, aparece una franja arriba del selector: *Versión 2.x lista*, con **Actualizar** y **Ahora no**. Al presionar Actualizar se instala y LinkUnbound se reinicia solo. Más en [[Actualizaciones]].

## Cuando algo falla

Si un navegador no arranca, se borró un perfil o una regla no se puede guardar, el selector o el aviso lo dicen en palabras simples (*El navegador no arrancó*, *El perfil Trabajo ya no existe*…) y el error queda escrito en el registro local, sin datos personales. Consulta [[Solución de problemas|Solución-de-problemas]].
