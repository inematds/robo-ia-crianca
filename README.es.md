# Robot de IA para niños: qué necesitas saber antes de comprar

[![Robot de IA para niños](guia/assets/banner.jpg)](https://inematds.github.io/robo-ia-crianca/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Esta guía explica cómo son los robots de IA baratos para niños que aparecen en los marketplaces brasileños. No tienen inteligencia dentro: graban la voz (y, en algunos modelos, la imagen) y la envían por internet a servicios de IA en China, que responden con voz. Aquí encontrarás los riesgos, una lista de verificación para usar antes de comprar, los cuidados que debes tener si ya compraste uno, un **kit para educadores** (clase de 30 min con póster, actividad y nota), un **monitor de red** que muestra con quién se comunica el robot y cuánto envía, y una opción, todavía pendiente de probar, para ejecutar el «cerebro» en tu propia computadora. El **control parental** (historial, horarios, filtro y alerta) está en la [hoja de ruta](ROADMAP.es.md). No hace falta saber de tecnología: solo tienes que leer.

## 📖 Guía

Guía completa (página de presentación + paso a paso): **https://inematds.github.io/robo-ia-crianca/guia/es/**

🎬 Video: https://www.youtube.com/shorts/2td4u5iq3MU

🎬 Short (en portugués) — el reloj infantil con IA que se vuelve confidente: https://youtube.com/shorts/zSi33pfQI3Q

🎬 Short (en portugués) — panda de peluche con IA que dijo, en una prueba, dónde encontrar cuchillos: https://youtube.com/shorts/3JaSnCc9Q2A

## Qué hay en el repositorio

| Archivo | Para qué sirve |
|---|---|
| [`guia/`](guia/) | La guía en PT, EN y ES (GitHub Pages) |
| [`docs/checklist.md`](docs/checklist.md) | Lista de verificación para imprimir: antes de comprar y si ya compraste |
| [`docs/cerebro-local.md`](docs/cerebro-local.md) | Guía técnica **pendiente de probar** para ejecutar el cerebro del robot en casa |
| [`kit-educador/es/`](kit-educador/es/) | Clase de 30 min para niños de 6 a 12 años + [hojas para imprimir](https://inematds.github.io/robo-ia-crianca/kit-educador/es/imprimir.html) (PT/EN/ES) |
| [`vigia/`](vigia/) | Monitor de red: con quién se comunica el robot y cuánto envía (`./teste.sh` funciona sin robot) |
| [`ROADMAP.md`](ROADMAP.es.md) | Etapas y control parental planificado |
| [`capa/capa.png`](capa/capa.png) | Portada del catálogo de INEMA |

## Cuánto cuesta

La guía, el checklist, el kit del educador y el vigía de red son gratuitos y no piden suscripción de IA. Solo pagas el robot, si quieres uno: revisa el precio en el anuncio de la tienda donde lo compres. El cerebro en casa, todavía por probar, pide una computadora tuya. El kit no cobra por uso.

- **🧠 IA:** Ninguna etapa del kit usa suscripción de IA. En el cerebro en casa, la IA funciona en tu computadora, sin gastar el límite de tu plan. Ese camino todavía no se ha probado.
- **⚙️ Programa, sin IA:** El vigía de red funciona en tu notebook Linux, sin cuenta y sin IA. El checklist y las hojas de la clase son solo para leer e imprimir.
- **🔌 Servicio externo:** El robot de fábrica envía la voz a una IA en la nube. La guía no informa si el fabricante cobra por eso: pregunta antes de comprar.

## Qué incluye el kit

Este kit te ayuda a decidir con calma sobre el robot de IA, enseñarle al niño a no contarle todo y ver a dónde envía datos. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Checklist de compra y de uso (en portugués)](docs/checklist.md)**: reúne 9 preguntas para hacer antes de comprar y 7 cuidados para quien ya tiene el robot en casa.
- **[Clase de 30 minutos](kit-educador/es/aula.md)**: guía al adulto en una clase para niños de 6 a 12 años, con el juego del cordón y acuerdos.
- **[Hojas para imprimir](kit-educador/es/imprimir.html)**: trae listos el cartel con las 3 preguntas, la hoja de actividad y dos notas para los padres por página.
- **[Vigía de red](vigia/vigia_robo.py)**: muestra con qué direcciones conversa el robot y cuánto envía por minuto; no lee lo que se dijo.
- **[Red wifi para el vigía](vigia/hotspot.sh)**: convierte la computadora Linux en la wifi del robot y enumera los aparatos conectados; falta probarla en vivo.

**Lo que viene incluido**

- **[Actividad y nota en texto](kit-educador/es/bilhete-pais.md)**: te permite adaptar la hoja del niño y copiar el mensaje a los padres para la agenda o WhatsApp.
- **[Kit del educador en inglés y español](kit-educador/en)**: repite la clase, la actividad, la nota y las hojas para imprimir en los dos idiomas.
- **[Lista de empresas](vigia/dominios.json)**: relaciona nombres de sitios con la empresa dueña y su país; es corta y puedes corregirla o completarla.
- **[Informe de ejemplo (en portugués)](vigia/exemplo/relatorio-exemplo.md)**: muestra cómo queda el resultado del vigía, con datos inventados, sin medir ningún robot real.
- **[Prueba sin robot](vigia/teste.sh)**: comprueba en 7 pruebas si el vigía lee bien una captura de red inventada.
- **[Guía del cerebro en casa (en portugués)](docs/cerebro-local.md)**: describe cómo intentar ejecutar la IA del robot en tu computadora; es técnica y todavía no se ha probado.
- **[Plan del control parental](ROADMAP.es.md)**: explica lo que está planeado, como historial, horarios y alertas; nada de eso funciona todavía.

## El proceso, de principio a fin

Quién lo hace: 🧠 sesión con Nei · ⚙️ script/timer · 🤖 `claude -p`

1. 🧠 **Investigación** — anuncios de robots de IA para niños en un marketplace brasileño, investigaciones públicas sobre juguetes de IA y proyectos abiertos (xiaozhi-esp32-server, OpenToys). Separar lo confirmado de lo probable.
2. ⚙️ **Portada y hero** — `node ~/.claude/skills/capa-inema/assets/gerar-capa.cjs --repo . --title "Robô de IA para criança" --cat "Segurança" --gerador auto --save-raw guia/assets/hero.png` (Codex image_gen; flux2-klein solo si falla).
3. ⚙️ **Banners** — `bash ~/.claude/skills/projetos-landing-guia/assets/gerar-banner.sh` con los estilos `live` y `grade`, en PT, EN y ES (6 imágenes en `guia/assets/`). Revisar el texto de cada una.
4. 🧠 **Guía PT** — `guia/index.html`, a partir de la plantilla de la skill `projetos-landing-guia`.
5. ⚙️ **Traducción** — `guia/en/` y `guia/es/`, y los READMEs con el traductor central: `cat pedido.txt | ~/projetos/wifi/scripts/inema-traduz`.
6. 🧠 **Documentos** — `docs/checklist.md` y `docs/cerebro-local.md`.
7. 🤖 **Revisión independiente** — un agente nuevo lee la guía con la lista fija de la skill.
8. 🧠 **Publicación** — `git push`; GitHub Actions (`.github/workflows/pages.yml`) publica GitHub Pages. Comprobar que `/guia/`, `/guia/en/` y `/guia/es/` respondan con HTTP 200.
9. 🧠 **Kit para educadores** — `kit-educador/aula.md` + `kit-educador/imprimir.html` (póster, actividad y nota); EN/ES en `kit-educador/en/` y `es/` con el traductor central.
10. ⚙️ **Monitor de red** — `cd vigia && ./teste.sh` (7 pruebas con una captura inventada); en vivo: `./hotspot.sh --ligar` → `sudo python3 vigia_robo.py --iface <placa> --ip <robô>`.
11. 🧠 **Prueba del cerebro en casa** (pendiente) — comprar un Bean Bun, abrirlo, seguir `docs/cerebro-local.md` y actualizar la guía y los documentos con el resultado.
12. 🧠 **Control parental** (planificado) — consultar [`ROADMAP.md`](ROADMAP.es.md); depende del paso 11.
13. 🧠 **Portal y Telegram** — se hacen fuera de este repositorio (portal inema.club, tema INEMA.ROBOT).

## Aviso

Contenido educativo de INEMA. No mencionamos marcas de vendedores ni enlaces a anuncios. INEMA todavía no ha probado la opción del «cerebro en casa».

---
[INEMA.CLUB](https://inema.club)
