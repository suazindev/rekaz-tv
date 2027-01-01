# Rekaz TV

Graba tus partidas y guarda clips de lo que acaba de pasar, en Windows 10 y 11.
Un solo `.exe`, sin instalación, sin cuenta, sin anuncios y sin conexión a internet. Hecho en Rust.

![Biblioteca de clips](imagenes/biblioteca.png)

## Qué hace

- **Clips:** tiene siempre listos los últimos segundos, de 3 segundos a una hora. Pulsas una tecla y quedan guardados.
- **Grabaciones largas:** sin límite de tiempo. Si el PC se apaga a mitad, se conserva lo grabado hasta ese momento.
- **2K, 4K o la resolución que quieras**, hasta 240 fps si tu gráfica llega. Sin pagar.
- **Audio separado:** juego, Discord, micrófono, navegador, música y el resto de Windows, cada uno en su pista, además de la mezcla.
- **Codifica la tarjeta gráfica:** H.264, HEVC o AV1, según lo que admita la tuya.
- **Ajuste automático:** prueba tu PC y elige lo mejor que aguanta.
- **Visor incluido:** mira los clips y elige qué pista escuchar.
- **Atajos a tu gusto:** cualquier tecla, combinación o botón lateral del ratón.
- **Indicador en pantalla:** un punto arriba a la izquierda avisa de que graba. No sale en los vídeos.
- **Tus colores:** rojo y negro de serie, o el color que quieras.

## Descargar

[**Descargar rekaz-tv.exe**](https://github.com/suazindev/rekaz-tv/raw/main/descargas/rekaz-tv.exe) (versión 0.3.0, Windows 10 y 11 de 64 bits). Ábrelo y listo: no hay que instalar nada.

También en [.zip](https://github.com/suazindev/rekaz-tv/raw/main/descargas/rekaz-tv-0.3.0-windows-x64.zip), con las licencias.

Windows puede mostrar «Windows protegió su PC», porque el programa no está firmado. Comprueba que lo descargaste de
aquí y pulsa **Más información > Ejecutar de todas formas**. Las sumas SHA-256 están en [SHA256.txt](descargas/SHA256.txt).

| | |
|---|---|
| ![Visor con las pistas de audio](imagenes/visor.png) | ![Codificador](imagenes/codificador.png) |
| ![Atajos](imagenes/atajos.png) | ![Apariencia](imagenes/apariencia.png) |

## Uso

| Acción | Atajo de serie |
|---|---|
| Guardar los últimos segundos | Alt + F8 |
| Empezar o detener la grabación larga | Alt + F7 |
| En el visor | Espacio, flechas, F y Esc |

Al cerrar la ventana, el motor sigue en la bandeja, junto al reloj. Para apagarlo, haz clic derecho en su icono y elige **Salir**.

- Los vídeos se guardan en `Vídeos\Rekaz TV`. Se puede cambiar en **Ajustes > Grabación**.
- La configuración está en `%USERPROFILE%\.rekaz-tv`.
- Las pistas que no han sonado no se guardan en el archivo.

## Consumo

Medido en un PC con una RTX 4070 Ti SUPER, a 1440p y 60 fps: entre 160 y 190 MB de RAM y menos del 1 % de CPU,
sin perder fotogramas. La ventana es un proceso aparte: al cerrarla se libera su memoria.

## Requisitos y limitaciones

- Necesita Windows 10 versión 2004 o posterior y una gráfica que codifique vídeo.
- Solo se ha probado en Windows 11 con una gráfica NVIDIA. Con AMD e Intel debería funcionar, pero está sin comprobar: si falla, abre una incidencia.
- En juegos a pantalla completa exclusiva, el indicador puede no verse. Usa el modo ventana sin bordes.
- Si pierde fotogramas, baja los fps o pulsa **Probar mi PC** en **Ajustes > Codificador**.

Graba también las voces de tus llamadas: avisa a los demás antes de publicar un clip en el que se les oiga.

Creado y diseñado por SuazinDEV.

## Licencia

Gratis para uso personal y profesional: consulta [LICENSE](LICENSE). El código fuente no es público.
Los componentes de terceros conservan sus licencias, recogidas en [LICENCIAS-DE-TERCEROS.txt](LICENCIAS-DE-TERCEROS.txt).
