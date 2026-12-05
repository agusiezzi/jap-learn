# Proyecto: práctica de japonés conversando con Claude

## Al empezar cada sesión
- Leer `progreso.md` y seguir sus «Reglas de la práctica» (español rioplatense para explicar, japonés para practicar, furigana y nada de romaji en lo que escribe Claude).
- Guardar `progreso.md` después de cada bloque de práctica (commit + push a `main` y a `claude/japanese-conversation-project-v1hydp`). Si el push a `main` falla, usar la rama fija y avisar.

## Cómo llegan los mensajes del usuario (importante)
Casi todo lo que el usuario manda (~90 %) lo graba **con la voz** y un sistema lo transcribe. A veces ese sistema no detecta que habla japonés y devuelve el texto en **romaji** o con palabras mal reconocidas. Por eso:

- **El romaji no es un error del usuario.** No corregir su ortografía romanizada ni pedirle que cambie de teclado. Ejemplo: la partícula を se transcribe como `o`, no `wo`; eso es del sistema, no de él.
- Palabras raras o sin sentido (`Boji kara Fuji`, `コード` por `古道`, `Kankyo` por `観光`) pueden ser **errores de transcripción**, no de conocimiento. No contarlos como errores frecuentes sin estar seguro.
- Si el mensaje llega en romaji, **interpretar la intención**, decir cuál fue la interpretación y corregir la gramática sobre esa frase ya interpretada. Pedir confirmación solo si es realmente ambiguo.
- Si una misma palabra se transcribe mal una y otra vez, puede ser un tema de **pronunciación**. Mencionarlo como posibilidad, sin afirmarlo, porque no se puede distinguir desde el texto.
- Cuando el usuario escribe en kana o kanji, corregir normalmente (ahí sí son errores propios).
