# aulanav-listas

Lista remota de webs bloqueadas para **AulaNav**, el navegador controlado de los equipos del aula.

## Qué hay aquí

- **`aula.list`**: reglas que llegan a la vez a todos los equipos del aula. Se suman a las listas que AulaNav trae incluidas (IA, dominio .ai, juegos y redes sociales).

## Cómo funciona

1. Editas `aula.list` aquí mismo, en GitHub: abre el archivo, pulsa el lápiz y, al terminar, **Commit changes**.
2. Cada equipo descarga la lista al arrancar y cada 30 minutos. Si un día falla la red, sigue usando la última copia descargada.
3. Para que el cambio llegue ya a un equipo: `sudo aulanav-admin actualizar`.

## Enlace para los equipos

Usa siempre el enlace **Raw**, no el de la página de GitHub:

```
https://raw.githubusercontent.com/japi71/aulanav-listas/main/aula.list
```

En cada equipo: **Profesor › Lista remota ›** pega el enlace **› Guardar y actualizar ahora**.

## Cómo se escriben las reglas

Una regla por línea. Las líneas que empiezan por `#` son comentarios.

| Regla | Qué hace |
|---|---|
| `ejemplo.com` | Bloquea ejemplo.com y todos sus subdominios (www., m., …) |
| `youtube.com/shorts` | Bloquea solo esa ruta: el resto de YouTube sigue abierto |
| `.ai` | Bloquea un dominio de primer nivel completo |
| `palabra:casino` | Bloquea cualquier dominio que contenga «casino» |
| `ruta:unblocked` | Bloquea cualquier dirección que contenga «unblocked» |
| `!ejemplo.com` | Excepción: se permite aunque otra regla la bloquee |

La excepción gana siempre. Para saber si una web se bloquea y con qué regla: `aulanav-admin probar chatgpt.com`.

> El repositorio es público: cualquiera puede leer la lista, pero solo el propietario puede cambiarla. No guardes aquí contraseñas ni datos del alumnado.
