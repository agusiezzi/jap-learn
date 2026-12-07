# progreso.md — Práctica de japonés

> Este archivo lo lee Claude al inicio de cada sesión y lo actualiza (commit + push) después de cada bloque de práctica.

## Reglas de la práctica (para Claude)

- Explicaciones en **español rioplatense**; la práctica en **japonés**.
- **Furigana** en los kanji (formato `漢字（かんじ）`). Nada de romaji.
- Estilo Schliemann, en cada bloque:
  1. Pregunta de la vida real en japonés, acorde al nivel.
  2. El usuario responde escribiendo en japonés.
  3. Respuesta natural reformulando lo que dijo bien.
  4. Frases del usuario corregidas con una explicación breve (en español).
  5. Ejercicios cortos para reforzar.
  6. Actualizar este archivo y hacer commit + push.
- Guardar **después de cada bloque**, no solo al final.
- El usuario habla por voz (dictado): el romaji o las palabras raras pueden ser errores de transcripción, no suyos. Ver `CLAUDE.md`.
- Ramas: este archivo vive en la rama principal (`main`). Si no se puede pushear a `main`, usar `claude/japanese-conversation-project-v1hydp` y avisar al usuario.

## Nivel actual

- Ya usa correctamente と, に (momentos del día) y 〜なければなりません en ejercicios guiados; falta que le salga solo en frases libres.
- 2026-11-14: escribió un párrafo todo en japonés (sin romaji), con causa y secuencia (それで, そして); aparecen lógica narrativa y vocabulario de viaje. Sigue fallando la gramática de partículas y ある/いる.
- Maneja bien la forma て para encadenar acciones (働いて、帰って、食べて).
- Intermedio-bajo (autoevaluado, sin test formal; aprox. N4–N3 bajo).
- Se ajustará con la práctica.

## Errores frecuentes

- **Partícula を vs と**: dijo `バナナと食べました` (と = «con»); lo correcto es `バナナを食べました` (を marca lo que se come/bebe).
- **ちょっと vs ちょうど**: dijo `ちょっと8時` (= «un poco»); para «justo/en punto» es `ちょうど8時`.
- **でも (pero) mal usado**: usó `でも` sin contraste; para sumar acciones: `それから` / `〜て、〜`. Para «solo»: `だけ`.
- **〜てみる**: dijo `飲んでみました` (= «probé a tomar»); para una acción normal alcanza con `飲みました`. Usar `〜てみる` solo si es probar algo nuevo.
- **Potencial vs obligación**: dijo `行けなければなります`; «tener que ir» es `行かなければなりません` (forma ない → なければ + なりません). `行ける` = «poder ir».
- **と (con) vs を**: dijo `チームを話して`; hablar con alguien es `チームと話して`.
- **Tiempo con に**: dijo `午後で帰って`; para momentos del día es `午後に帰って`.
- **〜とか y 〜ので colgantes**: usó `〜とか` para encadenar acciones (alcanza con `〜て`; `〜とか` es «cosas como…») y cerró con `ありますので` sin oración principal. Mejor `あるので、〜` o terminar en `あります`.
- **Momento puntual con に**: dijo `3年前始めました`; mejor `3年前に始めました` (con に, como `午後に`).
- **それも (también eso) mal usado**: dijo `それも週に2回ぐらいします`; para sumar info: `そして` / `今は`.
- **Años y meses**: dijo `2018に1月と2月で`; falta `年` (`2018年`), los meses llevan `に`, y para un período es `1月から2月まで`.
- **旅行**: dijo `日本の旅行をしました`; natural: `日本を旅行しました` / `日本旅行をしました` / `日本へ旅行に行きました` (sin の).
- **Lugar de la acción con で** (error repetido): dijo `会社に働きます` dos veces; correcto `会社で働きます`. に = destino/existencia (`会社に行きます`).
- **Falta 年 en los años** (error repetido): `2018に`, `2022日本へ`; siempre `2022年に`.
- **Orden de horas**: escribió `5時から9時まで` queriendo decir 9 a 5; en japonés se dice en el orden real: `9時から5時まで`.
- **Redundancia**: `日本へ、日本旅行をしました`; basta `日本へ旅行に行きました` o `日本旅行をしました`.
- **年 otra vez** (3.ª vez): `2018の旅行`; siempre `2018年`.
- **Ortografía**: `友どち` → `友だち`; `友どちといった` → `友だちと行った` (と + 行く).
- **観光 vs 環境**: en romaji escribió `Kankyo` (環境 = medio ambiente); «hacer turismo» es `観光（かんこう）`.
- **それも** (2.ª vez) usado como «y además»; usar `それから` / `そして`.
- **思い出す**: dijo `〜旅行と思い出します`; «recordar» lleva を: `素晴らしい旅行を思い出します`; «creo que fue» es `〜だったと思います`; simple: `本当に素晴らしい旅行でした`.
- **Cerrar frases enumerando**: `冬の食べ物を食べたラーメンと…` → `冬の食べ物を食べました。ラーメンやセブンイレブンの食べ物です。`
- **Romaji = dictado por voz**: el usuario graba con la voz y a veces el sistema devuelve romaji o palabras mal reconocidas. No es un error suyo (ver `CLAUDE.md`). Algunos errores de arriba pueden ser de transcripción: `コード` por `古道`, `Kankyo` por `観光`, `友どち`.
- **選べなければならない** (error repetido, ver 行けなければ): `選べなければなりません`; correcto `選ばなければなりませんでした` (verbo en forma ない → なければ; `選べる` = poder elegir).
- **に vs で con destino** (repetido): `ディズニーランドで行って` → `ディズニーランドに行って`.
- **ある vs いる**: `大仏がいた`, `神社がいた` → `ありました` (objetos/lugares = ある; personas/animales = いる).
- **い-adjetivo + sustantivo**: `近いな町` → `近い町` (sin な).
- **Negar un deseo/acción**: `行きない` no existe; `行きたくなかった` (no quería ir) o `行かなかった`.
- **外 vs 他**: `外の町` (= afuera) → `他（ほか）の町` (otra ciudad).
- **時間があった**: «pasarla bien» = `いい時間を過ごしました` o `楽しかったです`.
- **〜と思う**: `鎌倉と思う` → `鎌倉だと思います`. También mezcla estilo plano y です/ます en un mismo texto: elegir uno.
- **犬があって** (ejercicio): usó `ある` para un animal y `〜てと` para unir; correcto `公園に犬がいて、木があります`.
- **Verbo + sustantivo sin の**: dijo `違うのところ`; correcto `違うところ` (el verbo/adjetivo modifica directo al sustantivo; sin の).
- **Orden en frases relativas**: dijo `一番ところで行きたいのは熊野`; correcto `一番行きたいところは熊野です`.
- **Palabras en katakana mal copiadas**: `コード` (code/acorde) por `古道（こどう）`; `熊野古道（くまのこどう）`.
- **について**: dijo `熊野古道のことを読みました`; para «leer sobre» usar `〜について読みました`.
- **それも** (3.ª vez, ya recurrente): usado como «y además»; usar `それから` / `そして` / `あと`.
- **Posición de 本当に**: `鎌倉本当も` → `鎌倉にも本当にまた行きたいです`.
- **について** (ejercicio): respondió `鎌倉を読んだことがある` (en romaji); la estructura 〜たことがある (experiencia) está bien, pero falta `について`: `鎌倉について読んだことがあります`.
- **い-adjetivo + な** (error repetido, ver `近いな町`): dijo `寒いな天気`; correcto `寒い天気` (い-adj va directo; los な-adj sí llevan な: `静かな町`).
- **Pasado de い-adjetivos**: dijo `美味しくなります` para contar la experiencia del viaje; correcto `美味しかったです` (い → かった).
- **〜たとき vs 〜たことがある**: dijo `旅行したことがありました`; para «cuando viajé» es `旅行したとき`.
- **天気がある**: `寒いな天気があること`; natural `とても寒かったです` / `寒い日が多かったです`.
- **い-adj + でした** (relacionado con el pasado de い-adj): dijo `楽しいでした`; correcto `楽しかったです` (lo dijo bien en la frase siguiente).
- **Contador de ciudades**: dijo `3町で見ました`; correcto `3つの町に行きました` / `3つの町を回りました`.
- **Fechas con の**: dijo `10月の30日から11月の10日まで`; correcto `10月30日から11月10日まで` (sin の; 10日 = とおか).
- **少しところ**: correcto `少ししか見ませんでした` o `少しのところ`; usó `見たことがある` (experiencia general) para algo concreto: usar `見ました`.
- **Cantidad sin が**: dijo `2つがあります`; correcto `目的は2つありました` (la cantidad va directo antes del verbo).
- **Enumerar con 1つ目/2つ目 + 〜ことでした**: dijo `1は… 2は…`; correcto `1つ目は家族に会うことでした`.
- **Frase nominalizada**: dijo `一番楽しかったのことがありますは…を見ます`; correcto `一番楽しかったのは、…を見たことです` (pasado + のは/こと).
- **それも / もう** (error recurrente, 5.ª vez): usados como «y además / también»; usar `それから` o poner `も` en el sustantivo: `アイスホッケーも見ました`.
- **Compuestos con の**: `アメリカンのフットボール` → `アメリカンフットボール`.
- **借りる / 泊まる**: `RVバンを取って` → `キャンピングカーを借りて`; `キャンピングに住んでいました` → `キャンピングカーで泊まりました` (住む = vivir; 泊まる = hospedarse).
- **い-adj + な (3.ª vez)**: `高いなレベルな試合`; correcto `レベルの高い試合` (レベル es sustantivo → の; 高い sin な). Patrón fijo: い-adj nunca lleva な.
- **い-adj sin い**: `一番強のチーム` → `一番強いチーム`.
- **だと思う**: `いい試合と思った` → `いい試合だと思いました`.
- **それも (6.ª vez)**: ahora como «además»; usar `それに` / `しかも`.
- **太い vs 太る**: `太いになれる食べ物` → `太りやすい食べ物`; `太いになりました` → `太りました` (太い = grueso, 太る = engordar).
- **取る (2.ª vez mal usado)**: `3キロを取った` → `3キロ太りました` (antes `RVバンを取って` → 借りて). 取る = «tomar/agarrar»; no se usa para alquilar ni ganar peso.
- **Pasado de い-adj**: `美味しいけど` → `美味しかったけど`.
- Tendencia: `今日の朝` → más natural `今朝（けさ）`.

## Notas de pronunciación (posibles, por dictado)

- `スプールス` por `スパーズ` (Spurs) y `フィリチースティック` por `フィリーチーズステーキ`: probablemente transcripción, no cuenta como error.
- 古道 (こどう) se transcribió dos veces mal: `コード` y `熊の行動`. Posible causa: vocales largas. 古道 = こ・どう (la primera o corta, la segunda larga); 行動 = こうどう (ambas largas). No se sabe si es pronunciación o el sistema; practicar el ritmo corto-largo.

## Vocabulario nuevo

| Palabra | Lectura | Significado | Fecha |
|---|---|---|---|
| 今朝 | けさ | esta mañana | 2026-11-01 |
| ちょうど | ちょうど | justo, en punto | 2026-11-01 |
| だけ | だけ | solo, nada más | 2026-11-01 |
| それから | それから | y después | 2026-11-01 |
| もう一度 | もういちど | una vez más | 2026-11-01 |
| 〜てみる | 〜てみる | probar a hacer algo | 2026-11-01 |
| 〜なければなりません | 〜なければなりません | tener que… | 2026-11-05 |
| 働く | はたらく | trabajar | 2026-11-05 |
| 午後 | ごご | tarde (PM) | 2026-11-05 |
| 特に | とくに | especialmente | 2026-11-05 |
| 〜ので | 〜ので | porque / ya que | 2026-11-05 |
| 〜対〜 | 〜たい〜 | … contra … | 2026-12-07 |
| それに | それに | además, y encima | 2026-12-07 |
| しかも | しかも | y encima, es más | 2026-12-07 |
| 太る | ふとる | engordar | 2026-12-07 |
| 太りやすい | ふとりやすい | que engorda fácil | 2026-12-07 |
| 大切な | たいせつな | importante, valioso | 2026-12-07 |
| レベルが高い | レベルがたかい | de alto nivel | 2026-12-07 |
| びっくりする | びっくりする | sorprenderse | 2026-12-07 |
| 目的 | もくてき | objetivo, propósito | 2026-12-07 |
| 1つ目 / 2つ目 | ひとつめ / ふたつめ | el primero / el segundo | 2026-12-07 |
| 借りる | かりる | alquilar, pedir prestado | 2026-12-07 |
| 泊まる | とまる | alojarse, pasar la noche | 2026-12-07 |
| キャンピングカー | キャンピングカー | autocaravana (RV) | 2026-12-07 |
| 試合 | しあい | partido | 2026-12-07 |
| 楽しい | たのしい | divertido | 2026-12-07 |
| 〜日間 | 〜にちかん | durante … días | 2026-12-07 |
| 3つ | みっつ | tres (cosas) | 2026-12-07 |
| 少ししか〜ない | すこししか〜ない | solo un poco | 2026-12-07 |
| 寒い | さむい | frío (clima) | 2026-12-05 |
| 天気 | てんき | clima, tiempo | 2026-12-05 |
| 美味しい | おいしい | rico, sabroso | 2026-12-05 |
| 〜とき | 〜とき | cuando… | 2026-12-05 |
| 〜たことがある | 〜たことがある | haber hecho algo alguna vez | 2026-12-05 |
| 熊野古道 | くまのこどう | Kumano Kodo (ruta de peregrinación) | 2026-11-15 |
| 有名 | ゆうめい | famoso | 2026-11-15 |
| 最近 | さいきん | últimamente | 2026-11-15 |
| 人気がある | にんきがある | ser popular | 2026-11-15 |
| 歩く | あるく | caminar | 2026-11-15 |
| 〜について | 〜について | acerca de, sobre | 2026-11-15 |
| 違う | ちがう | diferente | 2026-11-15 |
| 鎌倉 | かまくら | Kamakura | 2026-11-14 |
| 大仏 | だいぶつ | Gran Buda | 2026-11-14 |
| 神社 | じんじゃ | santuario sintoísta | 2026-11-14 |
| 選ぶ | えらぶ | elegir | 2026-11-14 |
| 一人で | ひとりで | solo/a | 2026-11-14 |
| 過ごす | すごす | pasar (el tiempo) | 2026-11-14 |
| ある日 | あるひ | un día (cierto día) | 2026-11-14 |
| 他 | ほか | otro | 2026-11-14 |
| 理由 | りゆう | motivo | 2026-11-14 |
| 観光 | かんこう | turismo | 2026-11-14 |
| 友だち | ともだち | amigo/a | 2026-11-14 |
| ずっと | ずっと | todo el tiempo, siempre | 2026-11-14 |
| たとえば | たとえば | por ejemplo | 2026-11-14 |
| 思い出す | おもいだす | recordar | 2026-11-14 |
| 素晴らしい | すばらしい | maravilloso | 2026-11-14 |
| 始める | はじめる | empezar | 2026-11-05 |
| 〜前 | 〜まえ | hace… / antes de | 2026-11-05 |
| 週に〜回 | しゅうに〜かい | … veces por semana | 2026-11-05 |
| ぐらい | ぐらい | aproximadamente | 2026-11-05 |
| 旅行 | りょこう | viaje, viajar | 2026-11-05 |
| 〜から〜まで | 〜から〜まで | desde… hasta… | 2026-11-05 |
| 本当に | ほんとうに | de verdad, realmente | 2026-11-05 |

## Temas conversados

- Rutina de la mañana: hora de levantarse y desayuno (2026-11-01).
- Planes del día: oficina, volver a la tarde, clase de tenis (2026-11-05).
- Tenis: empezó hace 3 años, juega ~2 veces por semana (2026-11-05).
- Viaje a Japón: enero–febrero de 2018 y otro viaje en 2022 (2026-11-05).
- Texas, partidos: Lakers vs Spurs (NBA Cup), comida (hot dogs, hamburguesas, Philly cheesesteak), subió 3 kg (2026-12-07).
- Texas, objetivos del viaje: ver a la familia y ver deportes (básquet lo más divertido, fútbol americano, hockey sobre hielo); viaje en autocaravana con la familia (2026-12-07).
- Viaje reciente a EE. UU. (Texas: Dallas, San Antonio, Houston), del 30 de octubre al 10 de noviembre (2026-12-07).
- Viaje futuro: quiere volver a Japón, caminar el Kumano Kodo; también Tokio, Kioto y Kamakura (2026-11-15).
- Mejor ciudad: Kamakura (Gran Buda, santuarios), fue solo mientras su amigo iba a Disneylandia (2026-11-14).
- Itinerario 2018: Tokio, Osaka, Kioto, Hokkaido (Sapporo, Hakodate), Morioka, Nikko, Hiroshima, Nagasaki; invierno; ramen y konbini (2026-11-14).

## Para la próxima vez

- Bloque 6 en curso: viaje reciente a EE. UU. (preparar relato para la clase con la sensei). Al terminar, dar una versión corregida lista para decir en clase.
- Pendientes en pausa (bloque 5): pasado de い-adj (寒かった/美味しかった), い vs な-adj, 〜たとき.
- Repasar を (objeto) y ちょうど vs ちょっと. Bloque 1 resuelto (を y ちょうど bien). Reforzar frases completas con verbo en 〜て.
- Bloque 2: ejercicios 1-4 todos correctos (と, 勉強しなければなりません, 夜に, スーパーに行かなければなりません).
- Bloque 3: tenis + viaje a Japón. Ejercicios del bloque 3 resueltos (に con 〜前, 週に3回, そして). Pendientes: 〜から〜まで, 年 en fechas (una respuesta llegó en romaji, posible dictado/teclado; después reescribió en japonés). Contó el viaje de 2018 (Tokio, Osaka, Kioto, Hokkaido, Hiroshima, Nagasaki; invierno, Japan Rail Pass). Contó por qué Kamakura fue lo mejor (fue solo a ver el Gran Buda y santuarios mientras su amigo iba a Disneylandia). Ejercicios resueltos: 2023年に一人で鎌倉に行った ✅; 勉強しなければならない (falta el pasado: ならなかった/なりませんでした); 犬が*ある* ✗ (犬はいる). Bloque 4 (viajes futuros): quiere volver a Japón, ir a Kumano Kodo, y repetir Tokio, Kioto y Kamakura. Ejercicios: 1) Kamakura について (usó 〜たことがある, bien la forma; falta について; en romaji); 3) それから ✅ (熊野古道を歩きたいです。それから京都にも行きたいです; dictado: `熊の行動` = 熊野古道 mal transcrito); 2) orden 一番行きたいところは熊野です ✅ (llegó en romaji por dictado). Bloque 4 completo. Bloque 5: comida (pregunta: comida japonesa favorita y por qué). Respondió: 一番好きな食べ物はラーメンです ✅ (冬の旅行, frío, ramen). Ejercicios pendientes: pasado de い-adj (寒かった/美味しかった), い vs な-adj, 〜たとき. Reforzar: いる/ある, pasado de なければならない.

## Historial de sesiones

- 2026-11-01 — Se crea el archivo. Bloque 1: rutina de la mañana. Frases correctas: 8時に起きました、コーヒーを飲みました. Ejercicios: を y ちょうど correctos; la traducción la rehízo bien tras autocorregirse (buena señal: se corrige solo).
- 2026-11-05 — Bloque 2: planes del día. Bien: formas て, 会社に行く. A reforzar: なければならない, と vs を, に con momentos del día.
- 2026-11-05 — Ejercicios del bloque 2 resueltos (4/4 bien). Arranca bloque 3: tenis.
- 2026-11-05 — Bloque 3 (tenis + viaje a Japón): bien 週に2回ぐらい, 5年前に日本に行きました, 週に3回スーパーに行きます. A reforzar: に con 〜前, 年/月 en fechas, 〜から〜まで, 旅行 como verbo.
- 2026-11-07 — Repaso de ejercicios del bloque 3: `会社で働きます` y `年` en fechas siguen fallando; reforzar con ejercicios en la próxima sesión.
- 2026-11-14 — Bloque 3 (viaje de 2018): párrafo largo, ambicioso, parte en romaji. Pendiente de reforzar: 年, 観光, それから en vez de それも, 思い出す.
- 2026-11-14 — Bloque 3 (Kamakura): párrafo largo todo en japonés; errores nuevos: ある/いる, 近いな, 外/他, 選べなければ (repetido), に/で destino.
- 2026-11-14 — Ejercicios Kamakura: 1/3 perfecto (2023年に一人で…), 1 casi (falta el pasado), 1 a repasar (いる/ある con animales).
- 2026-11-15 — Bloque 4 (viajes futuros): bien 〜たい, 人気がある, 熊野古道と言います, 歩きたい. A reforzar: sin の tras verbo, orden de la frase relativa, について, それも→それから.
- 2026-12-05 — Nueva sesión (contenedor nuevo, repo en sincronía con main). Ejercicio 1 del bloque 4 respondido en romaji, con 〜たことがある; faltan los ejercicios 2 y 3.
- 2026-12-05 — Ejercicio 3 del bloque 4 correcto (それから). Queda el 2.
- 2026-12-05 — Bloque 4 completo (ejercicios 1-3 correctos). Arranca bloque 5: comida.
- 2026-12-05 — Bloque 5 (comida): bien 一番好きな食べ物はラーメンです. A reforzar: い-adj sin な (2.ª vez), pasado de い-adj, 〜たとき.
- 2026-12-07 — Ejercicios del bloque 5 en pausa (pedidos por el usuario; los hará después). Bloque 6: viaje reciente a Estados Unidos, para contárselo a la sensei en clase hoy.
- 2026-12-07 — Bloque 6 (viaje a Texas): contó destino y fechas. Bien: から〜まで, と para listar ciudades, に destino, 楽しかったです. A reforzar: 楽しいでした→楽しかったです, contador 3つの町, fechas sin の.
- 2026-12-07 — Bloque 6, ronda 2: objetivos del viaje, deportes y autocaravana. A reforzar: それも→それから/も, 借りる/泊まる, 〜ことでした, cantidad sin が.
- 2026-12-07 — Bloque 6, ronda 3: partidos de la NBA y comida en Texas. Acierto: 2つの試合, レイカーズ対〜, 大切な, けど. Prioridad: い-adj sin な (3.ª vez), それも→それに, 取る mal usado (2.ª vez), 太る.
