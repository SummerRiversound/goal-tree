# goal-tree

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Português](README.pt-BR.md) | **Deutsch** | [Français](README.fr.md)

**Dein Coding-Agent stürzt sich bei einer großen Aufgabe auf die erste Teilaufgabe, die er sieht.** Bitte ihn, „die App zu veröffentlichen“ oder „das Wiki aus Notion umzuziehen“, und er schreibt Code, bevor irgendwer festgelegt hat, wann es fertig ist, welche Teile wirklich nötig sind oder was zuerst kommt. Dieser Skill lässt ihn anhalten und den Plan *mit dir* aufbauen: ein oberstes Ziel, die Ziele darunter und eine geordnete Liste von Meilensteinen, die du prüfen kannst.

---

## Wie das aussieht

Du sagst: *„Ich möchte eine Habit-Tracker-App bauen und in den Play Store bringen.“*

Der Agent fängt nicht an zu programmieren. Er liest das Repository, sieht, dass das Ziel klar ist, und schlägt einen Entwurf vor:

```
Oberstes Ziel: Habit-App im Play Store veröffentlicht — Fertig-Signal: jeder kann sie über einen Store-Link bekommen

- dafür nötig: 1. Ein Nutzer kann eine Gewohnheit von Anfang bis Ende erfassen
    - dafür nötig: 1.1 Gewohnheit anlegen und abhaken      (Annahme: nur lokale Speicherung)
    - dafür nötig: 1.2 Serie der letzten 7 Tage sehen
- dafür nötig: 2. Der Build besteht die Play-Store-Prüfung
    - dafür nötig: 2.1 Datenschutzseite unter einer öffentlichen URL
    - dafür nötig: 2.2 Signierter Release-Build in den internen Test hochgeladen

Meilensteine, der Reihe nach:
- [ ] M1. Gewohnheit anlegen und abhaken — fertig, wenn: der Ablauf im Emulator läuft
- [ ] M2. ...
```

Dann fragt er nur nach dem, was er angenommen hat: *„Reicht nur lokale Speicherung für die erste Version, oder brauchst du Sync?“* Du antwortest, der Baum ändert sich, und gebaut wird erst, wenn du es sagst.

Ist das Ziel noch vage (*„Wir sollten mal was am Onboarding machen“*), fragt er zuerst, statt einen Entwurf zu schreiben. Gibt es zwei oder drei vernünftige Richtungen, bietet er sie als Auswahl mit einer Empfehlung an.

## Wie er entscheidet, was in den Baum gehört

Der Agent prüft jedes Ziel in zwei Richtungen und sagt dir, welche Prüfung er gerade nutzt:

1. **Von oben nach unten, „dafür nötig“:** Brauchen wir das *unbedingt*, um das übergeordnete Ziel zu erreichen? Wenn nicht, wandert es nach „später“. Dieser Test stammt aus der Intermediate-Objectives-Map der Engpasstheorie (Theory of Constraints) von Goldratt, wie H. William Dettmer sie beschreibt.
2. **Von unten nach oben, „also“:** Wenn alle Unterziele erledigt sind, ist das übergeordnete Ziel dann wirklich erreicht? Eine Lücke heißt, dass ein Ziel fehlt.
3. **Wer:** Hängt ein Ziel davon ab, dass Menschen etwas anders machen (Nutzer, ein Team, jemand, der freigibt), fragt er nach ihnen, bevor er Funktionen nennt. Das stammt aus Gojko Adzics Impact Mapping.

Er hält jedes Ziel bei 3–5 Unterzielen und höchstens drei Ebenen. Jedes Ziel der untersten Ebene wird zu einem Meilenstein mit einer Prüfung, die du ausführen kannst (ein Befehl, ein Test, ein Screenshot, eine Live-URL), nie nur „implementiert“. Meilensteine starten unabgehakt und werden nur mit Nachweis abgehakt. Anthropics Beitrag über lang laufende Agenten kam zum selben Ergebnis: Dieses Muster hält Agenten davon ab, zu früh den Sieg zu erklären.

Das Ergebnis wird als `goal-tree.md` neben deinen anderen Planungsdokumenten gespeichert, sodass die nächste Sitzung beim ersten offenen Meilenstein weitermacht.

## Wann er greift

Der Agent greift von sich aus darauf zurück, wenn eine Anfrage ein **Ergebnis** nennt, das mehrere Sitzungen oder drei oder mehr aufeinanderfolgende Lieferungen braucht, zum Beispiel veröffentlichen, migrieren, ein System ablösen oder ein neues Produkt bauen. Er greift auch, wenn du nach Zielen, Meilensteinen, einer Roadmap oder „wo fange ich an“ fragst. Koreanische Formulierungen (목표, 마일스톤, 로드맵, 어디서부터) lösen ihn ebenfalls aus.

Bei einer Einzeiler-Änderung, einem Bugfix oder Arbeit, die eine Spezifikation schon festlegt, hält er sich heraus.

## Quellen

- H. William Dettmer, *The Logical Thinking Process*: die Intermediate-Objectives-Map (IO), ein Zielbaum nach dem Muster „um A zu haben, brauchen wir B“. Siehe auch [Thinking processes (theory of constraints)](https://en.wikipedia.org/wiki/Thinking_processes_(theory_of_constraints)).
- Gojko Adzic, [*Impact Mapping*](https://www.impactmapping.org/): Ziele, verknüpft mit den Menschen, deren Verhalten sich ändern muss.
- Anthropic, [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents): eine vollständige Aufgabenliste, die als fehlschlagend beginnt, Punkt für Punkt abgearbeitet und erst nach echter Prüfung abgehakt wird.
- Matt Pococks Skill [`grilling`](https://github.com/mattpocock/skills): nummerierte Fragerunden mit einer empfohlenen Antwort unter jeder Frage.

## Mitwirken

Issues und PRs sind willkommen, besonders Beispielanfragen, bei denen der Agent den Skill hätte nutzen sollen und es nicht tat (oder ihn nutzte, obwohl er es nicht sollte).

## Unterstützung

Wenn dir dieser Skill Zeit spart, kannst du mir [einen Kaffee spendieren](https://ko-fi.com/riversound). Danke!

## Lizenz

MIT, siehe [`LICENSE`](./LICENSE).
