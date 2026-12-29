:::: titlepage
::: center
Gymnasium Strausberg II

Fachbereich Informatik

Wahlpflichtkurs Informatik

**Python**

Eine Einführung

Strausberg, 2026-12-29
:::
::::

# Einleitung

Es werden hier Gedanken, Links, schöne Skriptbeispiele für die Sprache
*Python* abgelegt.\
I want to improve my English by writing in English regularly. I would
like ChatGPT to correct my mistakes and give me tips on how to express
myself more naturally.

# Some useful Python Patterns

- Python is generally slower and uses more memory than C++

- the Python interpreter CPython is slow, whereas PyPy is significantly
  faster

- for faster input use `stdin.readline()` instgead of `input()`

- the built-in recursion limit is 1000, this is too low

- recursion in Python is very slow

**Patterns**\
[Reading input]{style="color: blue"}

::: codeblock
python a = int(input()) \# One integer on a line a, b, c, = map(int,
input().split()) \# Multiple integers on a line a = list(map(int,
input().split()) \# List of integers on a line
:::

[Faster input]{style="color: blue"}

::: codeblock
python from sys import stdin input = stdin.readline
:::

# Python challenge

In the following capture you can test your python knowledge. Analyze the
code snippets and give the right answer.\
Task 1:\

::: codeblock
python \# Find the mistake. Comment your answer. i = 1 while i \<= 5:
print(i)
:::

Task 2:\

::: codeblock
python \# What is the output? x = \"Python\" print(x\[1:4\]) \# A: Pyt
B: tho \# C: yth D: ytho
:::

Task 3:\

::: codeblock
python \# What is the output? x = \"Python\" print(x\[1:4\]) \# A: Pyt
B: tho \# C: yth D: ytho
:::

# Recursion and recursive Functions

I want to start with a quote: (Quelle:
[Recursion](https://www.python-kurs.eu/python3_rekursive_funktionen.php))\
„Rekursion hat etwas mit Unendlichkeit zu tun. Ich weiß, dass Rekursion
etwas mit Unendlichkeit zu tun hat. Ich glaube, ich weiß, dass Rekursion
etwas mit Unendlichkeit zu tun hat. Er ist sich sicher, dass ich weiß,
dass Rekursion etwas mit Unendlichkeit zu tun hat. Wir bezweifeln, dass
er sicher ist, dass ich weiß \...\" Wir glauben, dass wir Sie jetzt
davon überzeugt haben, dass wir mit diesem Beispiel einer Rekursion aus
der natürlichen Sprache für immer weitermachen können. Rekursion ist
nicht nur ein grundlegendes Merkmal der natürlichen Sprache, sondern
auch der kognitiven Fähigkeiten des Menschen. Unsere Denkweise basiert
auf rekursiven Denkprozessen."\
The term „recursion"is derived from the Latin verb „recurerre", meaning
„to run back (zurücklaufen)".\
In computer science, recursion occurs when a function calls itself. The
recursive calls continue until a base case is reached. The base case
defines the condition under which the recursion stops.

You can see how this works in the following example:

$$\begin{equation*}
    n! = n\cdot(n-1)!,\; if\; n > 1 \; \text{and} \; 0! = 1
\end{equation*}$$ In python

::: codeblock
python def Fakultät(n): if n == 1: return 1 else: return n \*
Fakultät(n-1)

print(Fakultät(4))
:::

Hint: You can visualize the rekursion tree with the package *Invocation
Tree*. Look
[here:](https://www.python-kurs.eu/python3_rekursive_funktionen.php)\

**Aufgabe: Fibonacchi Folge**\
Implementiere die Folge der Zahlen 1,1,2,3,5,8,13,\...!\
Es ist üblich die Fakultät auf das Argument 0 zu erweitern: Wir
definieren „0!"als „1"zu definieren, da es genau eine Permutation von
Nullobjekten gibt, d.h. wenn nichts permutieren soll, bleibt „Alles"an
Ort und Stelle.\
In Python sieht das dann wie folgt aus:

::: codeblock
python def Fakultät(n): if n == 0: return 1 else: return n \*
Fakultät(n-1)

print(Fakultät(4))
:::

\
Und wozu braucht man das? Eine immer wieder gern gestellte Frage. Man
nehme mal an, wir mischen ein Kartenspiel mit 52 Karten. Wenn man jetzt
die Karten in eine bestimmte Reihenfolge gebracht hat, dann behaupte
ich, dass diese Reihenfolge mit hoher Wahrscheinlichkeit noch niemals im
Laufe der Menschheitsgeschichte existiert hat. Wie kommt man darauf? Das
erscheint ziemlich fragwürdig. Und was hat das mit Fakultät zu tun? Ganz
einfach. Betrachten wir z. B. mal die Bücher in einem Regal. Wir wollen
uns fragen\...\
**Aufgabe: Schätze die Wahrscheinlichkeit ab, mit der eine bestimmte
Kartenreihenfolge nach dem Mischen schonmal in einem Spiel aufgetreten
ist. Wir nehmen an, dass bisher rund 100 Mrd. Menschen auf der Erde
gelebt haben, die etwa zu einem Promille Karten spielen. Wenn wir nun
annehmen, dass jeder dieser Menschen einmal ein Kartenspiel mischt und
diese alle verschieden sortiert sind, dann kannst du die
Wahrscheinlichkeit ausrechnen, mit der eine dieser Anordnungen in meiner
gemischten Folge auftritt.**\
Eine andere Frage ist die folgende interessante Rundreiseproblematik.
Rundreiseproblem\....\
Für die Mathematik hat folgendes Problem Relevanz. Möchtest du wissen
wieviele mögliche k-elementige Teilmengen aus einer n-elementigen Menge
gibt (z. B. Auswahl von 4 Personen aus einer Gruppe von 10 Schülern) so
ist das der Binonialkoeffizient $\binom{n}{k}$. Dieser berechnet sich
$$\begin{equation*}
    \binom{n}{k}=\frac{n!}{k!(n-k)!}
\end{equation*}$$

So, nun zurück zu den Rekursionen. Hier ein paar Übungen!\

1.  Überlege dir eine rekursive Version der Funktion $f(n) = 3 \cdot n$

2.  Schreibe eine rekursive Python-Funktion, die die Summe der ersten n
    ganzen Zahlen zurückgibt. (Hinweis: Die Funktion ähnelt der
    Fakultätsfunktion!)

3.  Das Begrüßungsproblem:\
    Stell dir vor du wirst 18 Jahre alt und du möchtest das ordentlich
    feiern. Du lädst 65 Freunde ein. Nun muss sich jeder mit jedem
    Begrüßen. Entwickle ein rekursives Programm, welches die Anzahlen
    der Begrüßungen ermittelt. Hinweis: Überlege zuerst, wieviele
    Begrüßungen notwendig sind, wenn du zuerst alleine bist (die Anzahl
    der Begrüßungen wäre dann 0, denn du musst dich nicht selbst
    begrüßen) und eine erste Person zur Party kommt. Dann kommt die
    dritte Person. Wieviele Begrüßungen sind notwendig? Verallgemeinere
    den Fall und implementiere eine Funktion `anzahlBegrüßungen(n)`.

4.  Potenzen berechnen

5.  (schwer) Pascalsches Dreieck

6.  ggT

7.  Spiele Türme von Hanoi.

8.  Traversierung von strukturierten Typen (Listen und Bäume)

9.  Rekursive Zinseszinsrechnung:\
    Gegeben ist ein Kapital von 1000 Euro und ein Zins von 5 % p.a.
    Entwickle eine rekursive Funktion `kapital(n)` für den Kapitalwert
    nach n Jahren.

10. Ein Patient nimmt jeden Morgen 5 mg eines Medikaments ein. Im Laufe
    des Tages werden 40 % des Medikamentes vom Körper abgebaut. Die
    Funktion `medikamentenmenge(n)` berechnet die Menge des im Körper
    befindlichen Medikamentes nach n Tagen.

11. Eine seltsamer Quadratbaum: Bilde einfügen

Weitere anspruchsvolle Aufgaben unter
[Übungen](https://www.linkedin.com/pulse/pythonic-coding-exercises-recursion-patrick-nicolas-mqbic/)
