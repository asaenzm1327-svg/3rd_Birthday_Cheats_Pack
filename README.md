# The 3rd Birthday (ULES-01513) Cheats Pack - Instructions / Instrucciones

---

## [English Version]

### Why Two Versions

This pack now ships as two separate files:

- **`ULES01513_Version_Oficial_EN.ini`**
  Full pack, including the 60/30 FPS codes. Use this ONLY if you are running the official, unmodified English ISO (ULES-01513), the build these FPS codes were originally verified against.

- **`ULES01513_Parche_ES.ini`**
  Same stat cheats (Infinite Health v.1/v.2, Max BP, Infinite Ammo, Infinite Grenades), but WITHOUT the FPS codes. Use this if you are running an unofficial Spanish fan-translation patch on top of the ISO.

This split exists because real-world testing confirmed the FPS code does not work on the Spanish-patched build, while every stat cheat does. The most likely explanation: the FPS code depends on exact CODE addresses (the function that controls frame timing), not just data addresses. If the fan patch had to recompile or relocate any code to fit longer Spanish strings, those code addresses shift and the FPS cheat silently fails to trigger — while simple data writes (HP, BP, ammo) keep working because the data section is far less likely to move. This was not independently confirmed against the specific patch in use (that would require live debugging of that exact build, which the pack author cannot do without access to it) — it is the most technically consistent explanation based on how CWCheat code injection works and on what was actually observed by the user testing it.

### Credits and Acknowledgements

The 60/30 FPS code was authored by **Kabuto_Kun**, originally published in the official PPSSPP forum thread *"[Discussion] 60FPS patches for PSP games that run at 30FPS"*, and is included only in the "Version_Oficial_EN" file. The stat codes were cross-verified across three independent community sources (svr2011cheats blog, jeuxvideo.com forum, lazagames blog), all reporting identical addresses and values for ULES-01513.

### Why the FPS Code Was Not "Fixed" for the Spanish Patch

Locating the correct code addresses for a specific fan-patched build requires live memory debugging of that exact build (setting breakpoints, tracing the frame-timing function, comparing disassembly against the known-good English version). This cannot be done remotely without access to the patched ISO and an active PPSSPP debugging session. Rather than guess new addresses with no way to verify them, the FPS codes were simply removed from the Spanish-patch version. If you want to attempt locating the correct addresses yourself, the pack author is available to walk through the debugging process step by step.

### How to Use the Cheats in PPSSPP

1. Open PPSSPP and go to **Settings -> System** and check "Enable cheats".
2. Locate your emulator's directory. Look for the folder named `PSP`.
3. Inside `PSP`, look for a folder named `Cheats` (create it if it doesn't exist).
4. Copy the `.ini` file that matches YOUR build (see above) into that `Cheats` folder. Do not use both at once — they share the same game serial.
5. Open the game, pause it, go to the Cheats menu, and check the boxes of the options you want to activate.

### Critical Requirements

- (Official EN version only) Do not enable more than one FPS option (60/30) at the same time. Enable the 60FPS cheat only after the mission has started, and lower the cheat refresh rate to ~38ms.
- Do not enable both Infinite Health v.1 and v.2 at the same time.
- Always load your game from the internal game save menu. Avoid using emulator Save States to test cheats.
- Stat cheats are confirmed working by the user on the Spanish-patched build. The FPS codes are confirmed NOT working on that same build.

### Sources Consulted for Verification

- https://forums.ppsspp.org/showthread.php?tid=4799&pid=111152#pid111152
- http://svr2011cheats.blogspot.com/2011/03/parasite-eve-3rd-birthday-eur-ules.html
- https://www.jeuxvideo.com/forums/1-18351-3104837-2-0-1-0-codes-cwcheats.htm
- http://lazagames.blogspot.com/2018/06/parasite-eve-3rd-birthday-ules01513.html

---

## [Versión en Español]

### Por Qué Hay Dos Versiones

Este pack ahora se entrega en dos archivos separados:

- **`ULES01513_Version_Oficial_EN.ini`**
  Pack completo, incluye los códigos de FPS (60/30). Úsalo SOLO si tienes la ISO oficial en inglés sin modificar (ULES-01513), que es la build contra la que se verificaron originalmente estos códigos de FPS.

- **`ULES01513_Parche_ES.ini`**
  Los mismos cheats de estadísticas (Vida Infinita v.1/v.2, BP al Máximo, Munición Infinita, Granadas Infinitas), pero SIN los códigos de FPS. Úsalo si tienes un parche de traducción al español no oficial encima de la ISO.

Esta división existe porque la prueba real confirmó que el código de FPS no funciona en la build parcheada al español, mientras que todos los cheats de estadísticas sí. La explicación más probable: el código de FPS depende de direcciones exactas de CÓDIGO (la función que controla el ritmo de fotogramas), no solo de direcciones de datos. Si el parche de fans tuvo que recompilar o reubicar algo de código para encajar textos más largos en español, esas direcciones de código se desplazan y el cheat de FPS falla silenciosamente al activarse — mientras que las escrituras simples de datos (Vida, BP, munición) siguen funcionando porque la sección de datos tiene muchas menos probabilidades de moverse. Esto no fue confirmado de forma independiente contra el parche específico en uso (eso requeriría depuración en vivo de esa build exacta, algo que el autor del pack no puede hacer sin acceso a ella) — es la explicación técnicamente más coherente según cómo funciona la inyección de código de CWCheat y según lo observado realmente por el usuario al probarlo.

### Créditos y Agradecimientos

El código de 60/30 FPS fue creado por **Kabuto_Kun**, publicado originalmente en el hilo oficial del foro de PPSSPP *"[Discussion] 60FPS patches for PSP games that run at 30FPS"*, y se incluye únicamente en el archivo "Version_Oficial_EN". Los códigos de estadísticas fueron verificados de forma cruzada en tres fuentes comunitarias independientes (blog svr2011cheats, foro de jeuxvideo.com, blog lazagames), todas reportando direcciones y valores idénticos para ULES-01513.

### Por Qué No Se "Arregló" el Código de FPS para el Parche Español

Localizar las direcciones de código correctas para una build parcheada específica requiere depuración de memoria en vivo sobre esa build exacta (poner breakpoints, rastrear la función de ritmo de fotogramas, comparar el desensamblado contra la versión en inglés conocida). Esto no se puede hacer de forma remota sin acceso a la ISO parcheada y una sesión activa de debugger en PPSSPP. En lugar de adivinar nuevas direcciones sin forma de verificarlas, los códigos de FPS simplemente se eliminaron de la versión con parche español. Si quieres intentar localizar las direcciones correctas tú mismo, el autor del pack está disponible para guiarte paso a paso en el proceso de depuración.

### Cómo Instalar los Trucos en PPSSPP

1. Abre PPSSPP y ve a **Ajustes -> Sistema** y marca "Habilitar trucos".
2. Localiza el directorio raíz del emulador. Busca la carpeta llamada `PSP`.
3. Dentro de `PSP`, busca una carpeta llamada `Cheats` (créala si no existe).
4. Copia el archivo `.ini` que corresponda a TU build (ver arriba) a la carpeta `Cheats`. No uses los dos a la vez — comparten el mismo serial de juego.
5. Inicia el juego, pausa la partida, ve al menú de "Trucos" y marca las casillas que quieras activar.

### Requisitos Críticos

- (Solo versión oficial EN) No actives más de una opción de FPS (60/30) al mismo tiempo. Activa el cheat de 60FPS solo después de que la misión haya comenzado, y baja la frecuencia de actualización del cheat a ~38ms.
- No actives Vida Infinita v.1 y v.2 al mismo tiempo.
- Carga siempre tu partida desde el menú de guardado del propio juego. Evita usar Save States para probar trucos.
- Los cheats de estadísticas están confirmados como funcionales por el usuario en la build con parche español. Los códigos de FPS están confirmados como NO funcionales en esa misma build.

### Fuentes Consultadas para Verificación

- https://forums.ppsspp.org/showthread.php?tid=4799&pid=111152#pid111152
- http://svr2011cheats.blogspot.com/2011/03/parasite-eve-3rd-birthday-eur-ules.html
- https://www.jeuxvideo.com/forums/1-18351-3104837-2-0-1-0-codes-cwcheats.htm
- http://lazagames.blogspot.com/2018/06/parasite-eve-3rd-birthday-ules01513.html
