# goal-tree

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **Español** | [Português](README.pt-BR.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

**Tu agente de código empieza un trabajo grande lanzándose a la primera tarea que ve.** Pídele "lanzar la app" o "sacar la wiki de Notion" y escribirá código antes de que nadie haya acordado qué significa terminado, qué piezas hacen falta de verdad o qué va primero. Esta skill lo obliga a parar y armar el plan *contigo*: un objetivo principal, los objetivos que cuelgan de él y una lista ordenada de hitos que puedes comprobar.

---

## Cómo se ve

Tú dices: *"Quiero crear una app para seguir hábitos y publicarla en Play Store."*

El agente no se pone a programar. Lee el repositorio, ve que el objetivo está claro y propone un borrador:

```
Objetivo principal: App de hábitos publicada en Play Store — señal de terminado: cualquiera puede conseguirla desde un enlace de la tienda

- para ello: 1. Un usuario puede seguir un hábito de principio a fin
    - para ello: 1.1 Crear un hábito y marcarlo      (supuesto: solo almacenamiento local)
    - para ello: 1.2 Ver la racha de los últimos 7 días
- para ello: 2. La build pasa la revisión de Play Store
    - para ello: 2.1 Página de política de privacidad en una URL pública
    - para ello: 2.2 Build de release firmada subida a pruebas internas

Hitos, en orden:
- [ ] M1. Crear y marcar un hábito — terminado cuando: el flujo funciona en un emulador
- [ ] M2. ...
```

Luego pregunta solo por lo que supuso: *"¿Basta con almacenamiento local para la primera versión o necesitas sincronización?"* Respondes, el árbol cambia y no se construye nada hasta que digas que adelante.

Cuando el objetivo es difuso (*"deberíamos hacer algo con el onboarding"*), primero pregunta en lugar de proponer un borrador. Cuando hay dos o tres direcciones razonables, las ofrece como opciones con una recomendación.

## Cómo decide qué entra en el árbol

El agente revisa cada objetivo de dos maneras y te dice qué comprobación está usando:

1. **De arriba abajo, "para ello":** para llegar al objetivo padre, ¿*hace falta* esto sí o sí? Si no, pasa a "más adelante". Esta prueba viene del mapa de Objetivos Intermedios (Intermediate Objectives map) de la Teoría de Restricciones de Goldratt, tal como la describe H. William Dettmer.
2. **De abajo arriba, "así que":** si todos los hijos están terminados, ¿el padre está terminado de verdad? Un hueco significa que falta un objetivo.
3. **Quién:** cuando un objetivo depende de que unas personas cambien lo que hacen (usuarios, un equipo, quien aprueba), pregunta por ellas antes de nombrar funciones. Esto viene del Impact Mapping de Gojko Adzic.

Mantiene cada objetivo en 3–5 hijos y como mucho tres niveles. Cada objetivo del nivel más bajo se convierte en un hito con una comprobación que puedes ejecutar (un comando, un test, una captura, una URL en vivo), nunca un simple "implementado". Los hitos empiezan sin marcar y solo se marcan con evidencia. El artículo de Anthropic sobre agentes de larga duración encontró que este mismo patrón evita que los agentes canten victoria antes de tiempo.

El resultado se guarda como `goal-tree.md` junto a tus otros documentos de planificación, así la siguiente sesión retoma desde el primer hito abierto.

## Cuándo se activa

El agente la usa por su cuenta cuando una petición nombra un **resultado** que llevará varias sesiones o tres o más entregables ordenados: por ejemplo, lanzar, migrar, reemplazar un sistema o crear un producto nuevo. También se activa cuando pides objetivos, hitos, una hoja de ruta o "por dónde empiezo". Las expresiones en coreano (목표, 마일스톤, 로드맵, 어디서부터) también la activan.

No se mete en un cambio de una línea, una corrección de bug ni un trabajo que una especificación ya decide.

## Referencias

- H. William Dettmer, *The Logical Thinking Process*: el mapa de Objetivos Intermedios (IO), un árbol de objetivos construido sobre "para tener A, debemos tener B". Ver también [Thinking processes (theory of constraints)](https://en.wikipedia.org/wiki/Thinking_processes_(theory_of_constraints)).
- Gojko Adzic, [*Impact Mapping*](https://www.impactmapping.org/): objetivos ligados a las personas cuyo comportamiento debe cambiar.
- Anthropic, [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents): una lista completa de tareas que empieza fallando, se trabaja de una en una y se marca solo tras una verificación real.
- La skill [`grilling`](https://github.com/mattpocock/skills) de Matt Pocock: las rondas de preguntas numeradas con una respuesta recomendada debajo de cada una.

## Contribuir

Issues y PRs son bienvenidos, sobre todo ejemplos de peticiones en las que el agente debería haber usado la skill y no lo hizo (o la usó y no debía).

## Apoyo

Si esta skill te ahorra tiempo, puedes [invitarme a un café](https://ko-fi.com/riversound). ¡Gracias!

## Licencia

MIT, ver [`LICENSE`](./LICENSE).
