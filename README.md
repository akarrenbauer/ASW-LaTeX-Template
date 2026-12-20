Template
===========

Dieses Projekt stellt eine Hilfestellung zur Erstellung wissenschaftlicher Arbeiten gemäß des Leitfadens der [ASW](https://www.asw-ggmbh.de/) dar.
Es kann das Setup für Arbeiten jeglicher Art erleichtern, indem es eine grobe Struktur und einige Voreinstellungen festlegt und den Fokus der Nutzung auf das Verfassen der Arbeit selbst richtet.
Zudem wird ein modernes Titelblatt zur Verfügung gestellt, welches sich über Variablen konfigurieren lässt.

Das Projekt ist unter der [Creative-Common-Lizenz 3](http://creativecommons.org/licenses/by-sa/3.0/de/) veröffentlicht.


Installation
============

### TeX-Distribution

Um eine Arbeit in LaTeX zu schreiben, muss eine Distribution auf dem Rechner installiert sein.

Das Template wurde mit [TeX Live](https://www.tug.org/texlive/) entwickelt. Daher wird diese Distribution für die Arbeit mit dieser Vorlage empfohlen.


### Entwicklungsumgebungen

* LaTeX funktioniert auch ganz ohne Entwicklungsumgebung über die Kommandozeile.
* [Overleaf](https://www.overleaf.com/), ein Online LaTeX-Editor (mit eingeschränkter Funktionalität)
* Visual Studio Code
    * Extensions: [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) und [Spell Check](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker-german)
    * Im Template befindet sich .vscode/settings.json für Einstellungen für diese beiden Extensions (wird automatisch erkannt und eingelesen)
    * Die PDF-Datei lässt sich mittels Shortcut erstellen (Default: Strg+Shift+B)
    * Hier ein Einblick: ![](images/vsc_latex_workshop.png)


Erste Schritte
==============

### LaTeX Einstieg

Für blutige Anfänger lohnt es sich, zuerst über Tutorials Wissen zum Thema aufzubauen.
Ein gutes Beispiel hierfür ist die [Serie von Overleaf](https://de.overleaf.com/learn/latex/How_to_Write_a_Thesis_in_LaTeX_(Part_1):_Basic_Structure).


### Projekt

Über GitHub kann das Repository zu einem eigenen Projekt geforkt werden (erfordert einen Account) oder als .zip heruntergeladen werden.
Dies kann dann als lokales Projekt entpackt oder aber auf Overleaf hochgeladen werden.
Als erster Schritt ist es sinnvoll, aus dem Projekt in dem aktuellen Zustand eine PDF-Datei erfolgreich zu generieren.


### Projekt bearbeiten

Die wichtigsten Angaben zur Arbeit stehen direkt in main.tex. Dort werden die Paketoptionen von aswthesis gesetzt und die Daten für die Titelseiten gepflegt:

```latex
\usepackage[
  %titlepage=modern,
  %blockingnotefile=environment/sperrvermerk.tex,
  appendixfile=sections/anhang.tex,
  declarationfile=environment/pers_erklaerung.tex,
  embedfile=onlinequellen.zip,
  companylogofile=images/logo_company.png,
  thesis=Bachelorarbeit
]{aswthesis}

\title{Titel der Arbeit}
\subtitle{Optionaler Untertitel}
\author{Max Mustermann}
\Betreuerin{Erika Musterfrau}
\Gutachter{Prof.\ Dr.\ Andreas Karrenbauer}
```

Für weibliche Bezeichnungen stehen `\Betreuerin{...}` und `\Gutachterin{...}` zur Verfügung.

Die Option `titlepage=modern` aktiviert das moderne Titelblatt.
![](images/titlepage_modern.png)

Die Option `blockingnotefile=...` bindet einen Sperrvermerk nach der Titelseite ein, wenn die Option gesetzt ist, die Datei existiert und gedruckten Inhalt enthält.
Die Option `appendixfile=...` bindet den Anhang automatisch am Dokumentende ein, wenn die Option gesetzt ist, die Datei existiert und gedruckten Inhalt enthält.
Die Option `declarationfile=...` legt die verpflichtende persönliche Erklärung fest. Die Datei muss existieren und gedruckten Inhalt enthalten.
Die Option `embedfile=...` bettet eine Datei, zum Beispiel einen ZIP-Export der Onlinequellen, in das PDF ein, wenn die Option gesetzt ist und die Datei existiert.
Die Option `companylogofile=...` bindet ein Unternehmenslogo auf der Titelseite ein, wenn die Option gesetzt ist und die Datei existiert.

Für die tägliche Arbeit sind vor allem diese Dateien relevant:

* main.tex: Paketoptionen und Informationen zur Arbeit
* sections/textteil.tex: Struktur und Inhalt des Hauptteils
* sections/anhang.tex: optionaler Anhang
* references.bib: Literaturdatenbank
* environment/acronym.tex: Abkürzungen
* environment/sperrvermerk.tex: optionaler Sperrvermerk
* environment/pers_erklaerung.tex: verpflichtende persönliche Erklärung
* environment/macros.tex: eigene Kurzbefehle und Silbentrennungen


### Struktur anlegen

Es ist empfehlenswert, jedes Kapitel in eine eigene Datei auszulagern und die Struktur in sections/textteil.tex festzulegen.



Tipps
=====

### Allgemeine Hinweise

Dem Projekt ist ein LaTeX-Cheatsheet beigelegt, in dem viele nützliche Hinweise aller Art beschrieben sind.


### Kurztitel für Abbildungen und Tabellen

Für die Verzeichnisse empfehlen wir pro Eintrag nur die Nummer, einen aussagekräftigen Titel und die Seitenzahl.
Im Verzeichnis und direkt an der Abbildung oder Tabelle sollte derselbe Titel verwendet werden.

Ergänze bei übernommenen oder angepassten Darstellungen den Kurzbeleg direkt an der Abbildung oder Tabelle. Der vollständige Nachweis gehört ins Literaturverzeichnis.
Quellenbeleg und ggf.\ weitere Erläuterungen sollten nicht im Abbildungs- oder Tabellenverzeichnis erscheinen, sondern nur der Titel.

Bei `\caption[Titel]{Beschriftung}` legt der Text in eckigen Klammern den Titel im Verzeichnis fest.
Ohne diese Angabe übernimmt LaTeX die gesamte Beschriftung einschließlich der Quelle.

```latex
\caption[Das Entwurfsmuster Model-View-Controller (MVC)]{%
  Das Entwurfsmuster Model-View-Controller (MVC)\\
  Quelle: In Anlehnung an~\cite[88]{curry2008flexible}}
```

Die `88` in `\cite[88]{curry2008flexible}` bezeichnet die Seite der [Originalabbildung bei Curry und Grace (2008), Abb. 4](https://edwardcurry.org/publications/curry_Self-ManMVC_IEEESoftware_08.pdf#page=5).
Im Verzeichnis setzt LaTeX automatisch die Seite ein, auf der die Abbildung in deiner Arbeit steht.

### Tabellengenerierung

[TablesGenerator.com](http://tablesgenerator.com/) bietet ein Onlinetool zur Tabellengenerierung auch für LaTeX-Code, mit dem man auch Tabellen in verschiedene Formate umwandeln kann.


### Listings

Es gibt verschiedene Wege ein Listing zu erstellen:

```latex
% Hier wird der Inhalt von command.txt eingelesen und als Listing dargestellt
\lstinputlisting[label=lst:label2,caption=Another listing]{command.txt}

% Dies ist ein Beispiel für eine Listing-Umgebung,
% bei der der Code komplett in einer .tex Datei steht
\begin{lstlisting}[caption={Hello World},language=C]
#include<stdio.h>

int main(int argc,char **argv)
{
  printf("Hello World!\n");
  return(0);
}
\end{lstlisting}
```

Zu manchen Sprachen gibt es keinen direkten Support, wie zum Beispiel für JavaScript.
Um diesen hinzuzufügen muss folgender Code in der Präambel stehen. ([Referenz](https://tex.stackexchange.com/questions/89574/language-option-supported-in-listings))
```latex
% Beispiel mit Farb-Codierung
\usepackage{color}
\definecolor{lightgray}{rgb}{.9,.9,.9}
\definecolor{darkgray}{rgb}{.4,.4,.4}
\definecolor{purple}{rgb}{0.65, 0.12, 0.82}
\definecolor{green}{rgb}{0.4, 0.6, 0.3}
\lstdefinelanguage{JavaScript}{
  keywords={class, interface, typeof, new, true, false, catch, function, return, null, catch, switch, var, if, in, while, do, else, case, break},
  keywordstyle=\color{blue}\bfseries,
  ndkeywords={export, string, number, boolean, throw, implements, import, this},
  ndkeywordstyle=\color{darkgray}\bfseries,
  identifierstyle=\color{black},
  sensitive=false,
  comment=[l]{//},
  morecomment=[s]{/*}{*/},
  commentstyle=\color{green}\ttfamily,
  stringstyle=\color{red}\ttfamily,
  morestring=[b]',
  morestring=[b]"
}

% Voreinstellungen für Listings
\lstset{
  language=JavaScript,
  backgroundcolor=\color{lightgray},
  extendedchars=true,
  basicstyle=\footnotesize\ttfamily,
  showstringspaces=false,
  showspaces=false,
  numbers=left,
  numberstyle=\footnotesize,
  numbersep=9pt,
  tabsize=2,
  breaklines=true,
  showtabs=false,
  captionpos=b,
  % https://tex.stackexchange.com/questions/39640/typesetting-utf8-listings-with-german-umlaute
  literate=
    {Ö}{{\"O}}1
    {Ä}{{\"A}}1
    {Ü}{{\"U}}1
    {ß}{{\ss}}1
    {ü}{{\"u}}1
    {ä}{{\"a}}1
    {ö}{{\"o}}1
    {~}{{\textasciitilde}}1
    {…}{{\ldots}}1
  }
```

### Abkürzungsverzeichnis

Das Template verwendet das Paket glossaries für die Verwaltung der Abkürzungen.

Diese werden in environment/acronym.tex definiert:

```latex
% Die Definitionen der Plurale sind optional
% {key}{Abkürzung}{Langform}
\newacronym[plural=RDBMS,firstplural=relationale Datenbankmanagementsysteme]{RDBMS}{RDBMS}{relationales Datenbankmanagementsystem}
```

Im Text können die Abkürzungen folgendermaßen verwendet werden:

```latex
% Gibt bei der ersten Verwendung die Langform aus und die Abkürzung in Klammern, danach die Abkürzung.
% \gls{key}
\gls{RDBMS}
-> relationales Datenbankmanagementsystem (RDBMS)

% wie \gls aber erster Buchstabe wird groß geschrieben.
\Gls{RDBMS}
-> Relationales Datenbankmanagementsystem (RDBMS)

% gibt die Pluralform aus
\glspl{RDBMS}
-> relationale Datenbankmanagementsysteme (RDBMS)

% Pluralform und erster Buchstabe groß
\Glspl{RDBMS}
-> Relationale Datenbankmanagementsysteme (RDBMS)

% Gibt unabhängig von vorheriger Verwendung nur die Langform aus.
\acrlong{RDBMS}
-> relationales Datenbankmanagementsystem

% Gibt unabhängig von vorheriger Verwendung die Abkürzung aus.
\acrshort{RDBMS}
-> RDBMS

% Gibt unabhängig von vorheriger Verwendung die Langform mit anschließender Abkürzung aus.
\acrfull{RDBMS}
-> relationales Datenbankmanagementsystem (RDBMS)
```


### Literaturverzeichnis

Die Angaben im .bib-Format sollten immer überprüft werden

*   Alle [Pflichtfelder](http://bib-it.sourceforge.net/help/fieldsAndEntryTypes.php) ausfüllen
*   Bei der Angabe von Pages sollte "--" stehen
*   Wenn man für einzelne Literaturverweise eine andere Bezeichnung für "Bd" (Band) und "Nr" (Nummer) haben möchte, kann man die Felder in eine Notiz umformen, die am Ende des Eintrags angezeigt wird.
*   Der Leitfaden erfordert, dass bei Zitaten aus Sammelbändern sowohl das direkt zitierte Werk, als auch das Sammelwerk ins Literaturverzeichnis aufgenommen werden. Das Template bietet hierfür keine Hilfestellung. Man muss folglich beide Einträge manuell vornehmen.



Kontakt
=======

Wenn Probleme auftreten, können gerne GitHub-Issues aufgemacht werden.

Für Fragen steht Prof. Dr. Andreas Karrenbauer per [E-Mail](mailto:info@asw-ggmbh.de) gerne zur Verfügung.
