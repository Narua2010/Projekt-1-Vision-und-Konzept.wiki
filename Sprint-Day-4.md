## Ziele/Deliverables

- [x] Tester für Prototyp finden
- [x] Nutzertests durchführen
- [x] Erkenntnisse aus Tests zusammenfassen und ordnen

## Nutzertests

Für die Durchführung der Nutzerinterviews wurde ein [Leitfaden](Leitfaden-Nutzertests) erstellt. Außerdem wurde ein Anwendungsfall für das Nutzerinterview formuliert. Dies sollte dem Nutzer während des Interviews ein Ziel der Benutzung verdeutlichen und die Auseinandersetzung mit dem System vereinfachen. 

## Zusammenfassung und Erkenntnisse

Alle Nutzerinterviews wurden gemeinsam mit der [WTW Gruppe 2](#) (link hinzufügen) durchgeführt. Da für beide Gruppen die selben Nutzer relevant sind und die entwickelten Lösungen von dem Feedback zu beiden Prototypen profitieren, wurde diese gemeinsame Durchführung als sinnvoll erachtet. Im folgendem ist das Feedback der Gruppe 2 stichpunktartig notiert.

Die Idee des Bildvergleichs mit überlagerten Bilder und Möglichkeiten der Einstellung mittels Konfigurator wurde grundsätzlich positiv aufgenommen. Im folgenden werden zu den einzelnen Bereichen die Anmerkungen zusammengetragen.

Die aus den Nutzerinterviews gesammelten Erkenntnisse werden in der folgenden Tabelle zusammengefasst.

> Nach welchen Kriterien wurden die Aussagen der einzelnen Nutzertests ausgewählt und aufgenommen? Einige Punkte fehlen. Reicht die textuelle Zusammenfassung mit Verweis auf die einzelnen Interviews nicht aus?

<table>
<tr>
<th colspan="2">Bereiche<br>Elemente</th>
<th>Erkenntnisse</th>
</tr>
<tr>
<td colspan="2">Icons</td>
    <td>
        <ul>
            <li>Manchmal verwirrend. Sollten ganz genau an die jeweilige Funktion angepasst werden.</li>
        </ul>
    </td>
</tr>
<tr>
<td colspan="2">Informationen</td>
    <td>
        <ul>
            <li>Gegebenenfalls mehr Informationen geben. Vor allem Informationen zu den Schichten. </li>
        </ul>
    </td>
    </tr>
</tr>
<tr>
<td colspan="2">Schieberegler</td>
    <td>
        <ul>
            <li>Auseinandersetzung mit allen Möglichkeiten des Schiebers (was ist wenn einer über die anderen geschoben wird? Wie stellt man sicher das der Regler nichts verdeckt?)</li>
            <li>Grundsätzlich kann es sein das der Regler an sich zu viel Platz wegnimmt. Es sollte überlegt werden diesen "Unsichtbar" zu gestalteten.</li>
            <li>Funktion an sich sehr schnell verständlich.</li>
            <li>Positionen merken. Beim Schieberegler und beim Zoom.</li>
        </ul>
    </td>
</tr>
<tr>
<td colspan="2">Bildvergleich</td>
    <td>
        <ul>
            <li>Welche Hindernisse existieren (technisch wie inhaltlich)? z.B. verschiedene Artefakte nicht für Vergleich geeignet (Verzerrung und Pixeldichte)</li>
            <li>Zoom Funktion ist sehr wichtig und sollte auf jeden Fall in die Entlassung eingebaut werden.</li>
            <li>Informationen welche Schicht zu sehen ist ohne Konfigurator.</li>
        </ul>
    </td>
</tr>
<tr>
<td colspan="2">Hilfetour</td>
    <td>
        <ul>
            <li>Guide/Tutorial/Hilfetour evt. überflüssig und wenn nicht dann abbrechbar gestalten</li>
            <li>Wenn der Konfigurator immer sichtbar ist, ist die die Hilfetour nicht umbedingt notwenig</li>
            <li>Gemischte Meinungen</li>
        </ul>
    </td>
</tr>
<tr>
<td colspan="2">Konfigurator</td>
    <td>
        <ul>
            <li>Alternative Lösung für den Konfigurator (immer sichtbar oder direkt sichtbar oder...)</li>
            <li>Basiert darauf das es viele kleine Probleme oder Fragen zum Konfigurator gab.</li>
            <li>Nimmt einerseits viel Platz ein und nicht alle Funktionalitäten sind verständlich. z.B. ab-und auswählen der Schichten</li>
            <li>Maximale Anzahl an Schichten festlegen? Wäre evt. gut da mehrfach gesagt wurde, dass ab 3 Ebenen keine großen Erkenntnisse gewonnen werden können.</li>
            <li>Schicken können Transparent gestaltet werden. Ist es vlt. ein Bezug zu der zweiten Gruppe?</li>
        </ul>
    </td>
</tr>
</table>

### Icons

Grundsätzlich gab es zu den eingesetzten Icons wenig direktes Feedback. Unsere Annahmen erhielten wir aus den Beobachtungen der Probanden während diese mit dem Prototypen interagierten und ihre Gedanken laut aussprachen.

Während der Interviews wurde deutlich, dass einige der gewählten Icons nicht die erwarteten mentalen Modelle der Probanden entsprachen. Im ersten Prototypen wurde das Icon (Galerie/Layers) der Bildergalerien geändert, da das zunächst benutzte, die Probanden eher mit der Konfiguration der Schichten verbant. Das daraufhin gewählte Icon (Haus) war in den Tests verständlicher.

Es sollte bei der Umsetzung darauf geachtet werden, alle Icons ihrer Funktion entsprechen verständlich auszuwählen und mit Tooltips zu unterstützen. Alternativ wäre zu überlegen, gar keine Icons einzusetzen, sondern die Funktionen textuelle zu beschreiben. Weitere Möglichkeiten der Auswahl wären denkbar (z. B. die Navigation zurück durch die Browser eigenen Schaltflächen).

### Informationen zum Gemälde

Die Möglichkeit sich weitere Informationen zu dem Gemälde anzeigen zu lassen, wurde von allen Probanden überwiegend positiv gesehen. Es wurde zudem angeregt zusätzliche Informationen zu den einzelnen Schichten mit aufzunehmen (z. B. Art der Aufnahme, kunstwissenschaftliche Erkenntnisse aus dieser). Hierüber sollte in einer Realisierung nachgedacht werden. Zu klären wäre, inwieweit das Lucas Cranach Archiv bereits zusätzliche Informationen bereitstellen kann bzw. vorliegen. In diesem Zusammenhang sollte auch das Design diskutiert werden.

### Schieberegler

Die prototypische Lösung des Schiebereglers erschwerte in manchen Fällen die Nutzung, wenngleich allen Probanden die erwartete Funktionalität auf anhieb klar war. Der erste Impuls ging bei jedem Nutzertest direkt auf den Schieberegler, der direkt ausprobiert werden wollte. Auch schlossen sich weitere Fragen an, die in einer Umsetzung betrachtet werden sollten. Hierzu gehört beispielsweise die Überlappung von zwei Reglern, wenn mehrere Schichten eingeblendet sind. Oder die Frage, wie der Regler zu gestalten ist, damit dieser nicht zu viel Platz einnimmt und Bereiche des Gemäldes verdeckt der zu analysieren ist (z. B. durch unsichtbar machen). Zusätzlich wurde angemerkt, dass der Regler seine Position ggf. merken soll. Ein Lösungsansatz für einen Regler findet sich im [Hieronymus Bosch Projekt](http://boschproject.org/view.html?mode=sync&pointer=0.388,0.011&i=75MCPVIS[r=0.3667,0.0000,0.4351,1.1108],75IRREFL[r=0.3667,0.0000,0.4351,1.1108],75XRADGR[r=0.3668,0.0000,0.4351,1.1108]).

### Bildvergleich

In diesem Bereich wurden besonders die technischen Herausforderungen (Verzerrung, Pixelgenauigkeit, Bildmaße, Überlagerung) angesprochen. Hier sollte zumindest in Teilen Proof-of-Concepts erstellt und mögliche Probleme identifiziert werden. Beispielsweise ist zu klären, ob eine pixelgenaue Überlagerung effizient algorithmisch gelöst oder manuell (ggf. durch das LCA) vorbereitet werden müsste. Hier sehen wir die größte Herausforderung für das Projekt 2.

Außerdem sollte in jedem Fall eine Zoom Funktionalität umgesetzt werden. Auch hier stellt sich die Frage, inwieweit ein paralleles Zoom mit mehrere Schichten funktionieren könnte. Auch hier sei als Ansicht auf das [Hieronymus Bosch Projekt](http://boschproject.org/view.html?mode=sync&pointer=0.432,0.000&i=75MCPVIS[r=0.3809,0.0000,0.3955,1.1108],75IRREFL[r=0.3809,0.0000,0.3955,1.1108],75XRADGR[r=0.3810,0.0000,0.3955,1.1108]) verwiesen.

### Hilfetour

Zu der Hilfetour wurde ausführliches Feedback gegeben. Einerseits ist diese verständlich, um die Funktionen der einzelnen Elemente des Bildvergleichs zu verstehen. Andererseits ist bei den Nutzertests aufgefallen, dass selbst nach dem Durchlaufen der Hilfetour die Nutzer selbstständig die Möglichkeiten entdecken wollten nach dem Prinzip des _Learning-by-Doing_. Daraus lässt sich ableiten, dass die Hilfetour in der jetzigen Form nicht nutzbringend ist und im Entwicklungsprozess nur dann aufgenommen werden sollte, wenn die Funktionalitäten umfangreich werden. Auch sollte es möglich sein, die Hilfetour zu beenden. Eine der Sprintfragen bezieht sich auf die einfache Zugänglichkeit für nicht technisch affine Personen. Wenn eine Hilfetour nicht zielführend ist, sollte trotzdem die Interaktion soweit selbsterklärend wie möglich gestaltet.

### Konfigurator

Als zentrales Element für die Konfiguration des Bildvergleiches wurde ein Interaktionsbereich - der Konfigurator - im Prototyp getestet. Grundsätzlich wurde die Möglichkeit den Bildvergleich einzustellen als positiv aufgenommen. Wünschenswert wäre, den Konfigurator direkt anzeigen zu lassen, damit die Möglichkeiten nicht untergehen. Dabei wurde angemerkt, dass der Konfigurator in der prototypischen Form viel Platz einnimmt und ggf. für die Bildanalyse im Weg sein könnte. Hieraus folgt, dass eine Konfiguration sinnvoll, aber in der Ausgestaltung zu überdenken ist. Dabei sollte insb. die Form, die Funktionen und die User Interaktionen betrachtet werden (z. B. Kontextmenü, Hotkey).

Mit dem Konfigurator sollen die verschiedene Aufnahmen als Ebenen ein- bzw. ausgeblendet. Außerdem soll hierüber die Reihenfolge der Ebenen vertauscht werden. Das ein- bzw. ausblenden war teilweise unverständlich, teilweise eindeutig. Zudem wurde die Frage gestellt, wie nützlich der Bildvergleich mit mehr als drei Schichten sein kann (ab der dritten Schichten wird min. eine Schicht immer verdeckt). Es sollte hier bezogen auf das Feedback der anderen WTW Gruppe, sich mit dem Blendmode der Transparenz auseinanderngesetzt werden. In diesem Zusammenhang konnte nicht klar geklärt werden, ob weitere Blendmodes sinnvoll für den Bildvergleich eingesetzt werden können bzw. sollten. Herrn Görres verortet diese Option im Printbereich.

Abschließend wird konstantiert, dass die Möglichkeit verschiedene Einstellung im Bildvergleich vornehmen zu können wünschenswert ist. Ob dies allerdings durch ein zentrales Element, wie den Konfigurator, zu realisieren ist kann in Frage gestellt werden. Für das Projekt 2 ist demnach zu überlegen, ob alternative Element die verschiedenen FUnktionen bereitstellen kann. Jedenfalls kann eine konfiguration als Alleinstellungsmerkmal identifiziert werden und sollte weiterhin beibehalten werden.
 
### Sonstiges

Teilweise wurde umfangreiches und wertvolles sonstoges Feedback geben und wird für die weitere Betrachtung hier mit aufgenommen und soll dem folgenden Team als zusätzlich Perspektive dienen.

## Auswertung der einzelnen Nutzertests

### Nutzerinterview Herr Prof. Christian Noss

<table>
<tr>
<th colspan="2">Bereiche<br>Elemente</th>
<th>Herr Prof. Noss</th>
</tr>
<tr>
    <td rowspan="2">Icons</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
</tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Klickt nicht auf die Info</li>
            <li>Warum gibt es den Button zurück zur Galerie?</li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Informationen</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Informationen zu den einzelnen Aufnahmen bereitstellen</li>
        </ul>
    </td>
      </tr>
<tr>
    <td rowspan="2">Schieberegler</td>
    <td>Good</td>
    <td>
        <ul>
            <li>Schieber im Prototytp ist erkennbar</li>
            <li>die Ebenen werden Verstanden, um diese zu verschieben</li>
        </ul>
    </td>
        </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li><strong>Wie können Regler verschwinden, wenn diese Wichtige stellen verdecken?</strong></li>
        </ul>
    </td>
          </tr>
<tr>
    <td rowspan="2">Hilfetour</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Für den Guide nicht ganz klare Frage</li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Konfigurator</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Warum wird Konfigurator nicht direkt angezeigt?</li>
            <li>Komplexität vieler Schichten</li>
        </ul>
    </td>
   </tr>
<tr>
    <td colspan="2">weitere Erkenntnisse / Fragen</td>
    <td>
        <ul>
            <li>Hat die Funktionen schnell selbst erkundet</li>
            <li>Fand den Zugang nicht schwierig</li>
            <li><strong>Zoomen als Funktion wird vermisst</strong></li>
            <li>Transparenz der Schichten? Auswahl Prozent der gezeigten Schicht (z.B. nur 80% der Röntgenschicht)</li>
            <li><strong>Was passiert wenn mehrere Regler überlappen?</strong></li>
            <li>Welche Artefakt?</li>
            <li><strong>Blendmodes der einzelnen Techniken (SVG, CSS, Canvas) testen</strong></li>
            <li>Wie Pixelgenau muss es sein?</li>
            <li><strong>Regler/Zoom sollte Einstellung merken<strong></li>
            <li>Im Zoom schnell mal an oder ausschalten (den Konfiguration?)</li>
            <li>Wie kann ein schneller Wechsel realisiert werden (alternatives Kontextmenü)?</li>
            <li>Anderes Verhältnis der Seite/des Gemälde ermöglichen. Konfiguration nimmt zu viel Platz ein bzw. der Platz wird dafür reserviert. vlt. den Konfiguration einschieben? </li>
        </ul>
    </td>
    </tr>
</table>


### Nutzerinterview Frau Anja Bertels

<table>
<tr>
<th colspan="2">Bereiche<br>Elemente</th>
<th>Frau Bertels</th>
</tr>
<tr>
    <td rowspan="2">Icons</td>
    <td>Good</td>
       <td>
        <ul>
            <li></li>
        </ul>
    </td>
      </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Icons nicht eindeutig</li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Informationen</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
      </tr>
<tr>
    <td rowspan="2">Schieberegler</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
        </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Schieberegler leider nur begrenzt möglich</li>
            <li>Was passiert wenn die Regler überlappen?</li>
        </ul>
    </td>
          </tr>
<tr>
    <td rowspan="2">Hilfetour</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Guide wird nicht verständlich genug erklärt</li>
           <li>Guide sollte automatisch starten</li>
           <li> <strong>Guide muss ausführlicher sein <strong></li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Konfigurator</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Entfernen der Ebenen muss klarer gemacht werden</li>
            <li>Repräsentation der Ebenen muss klar sein</li>
            <li>Icons für Ebenen verschieben</li>
        </ul>
    </td>
   </tr>
<tr>
    <td colspan="2">weitere Erkenntnisse / Fragen</td>
    <td>
        <ul>
            <li>Hat die Funktionen schnell selbst erkundet</li>
            <li><strong>Zoomfunktion unerlässlich</strong></li>
            <li>Pfeile an Regler damit diese verständlicher werden</li>
            <li><strong>Guide muss ausführlicher sein</strong></li>
            <li>Sieht Schwierigkeiten bei mehr als 3 Ebenen</li>
            <li>manche Stellen sind intuitiv, manche nicht: z.B. sollte der Guide automatisch starten</li>
        </ul>
    </td>
    </tr>
</table>

### Nutzerinterview Herr Daniel Görres

<table>
<tr>
<th colspan="2">Bereiche<br>Elemente</th>
<th>Herr Görres</th>
</tr>
<tr>
    <td rowspan="2">Icons</td>
    <td>Good</td>
       <td>
        <ul>
            <li></li>
        </ul>
    </td>
      </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Informationen</td>
    <td>Good</td>
    <td>
        <ul>
            <li>Informationen zu finden ist verständlich</li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Andere Form des Designs wünschenswert (Bildbeschreibung)</li>
        </ul>
    </td>
      </tr>
<tr>
    <td rowspan="2">Schieberegler</td>
    <td>Good</td>
    <td>
        <ul>
            <li>Konzept des Verschieben verständlich</li>
            <li>Curtonview ist super</li>
        </ul>
    </td>
        </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Regler funktioniert noch nicht ganz, kommt dem Prototyp zu schulden</li>
            <li>Überblendung ggf. mehr</li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Hilfetour</td>
    <td>Good</td>
    <td>
        <ul>
            <li>Guide war dann klar</li>
            <li>Heranführung an das Tool ist gut und hilfreich</li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Klick Einführung (die automatisch aufgeht sobald der Vergleich geöffnet wird) hat Interaktion gestört</li>
           <li> <strong>Tour muss man abbrechen können<strong></li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Konfigurator</td>
    <td>Good</td>
    <td>
        <ul>
            <li>Konfigurator Buttons sind verständlich</li>
            <li>Entfernen der Ebenen ist verständlich</li>
            <li>Verständlich das die Köpfe eingedrückt sind</li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Bedürfnis mehrer Ebenen hinzuzufügen groß, aktuell im Prototypen nicht möglich</li>
            <li>Ebene mit einem X entfernen</li>
            <li>Überblendung ggf. mehr</li>
        </ul>
    </td>
   </tr>
<tr>
    <td colspan="2">weitere Erkenntnisse / Fragen</td>
    <td>
        <ul>
            <li>Größter Erkenntnissgewinn liegt bei zwei Schichten. Mehr als 3 würden evt. zu viel sein und nicht sinnvoll.</li>
            <li><strong>Bedürfnis nach Zoom</strong></li>
            <li>Hironimus Bosch Curtonview als gutes Beispiel genannt</li>
            <li>Blendmodis (eher für Druckgrafiken, nicht so sehr für Gemälde, da eher Spielerei)</li>
        </ul>
    </td>
    </tr>
</table>

### Nutzerinterview Herrn Prof. Dr. Gunnar Heydenreich

<table>
<tr>
<th colspan="2">Bereiche<br>Elemente</th>
<th>Herr Prof. Dr. Heydenreich</th>
</tr>
<tr>
    <td rowspan="2">Icons</td>
    <td>Good</td>
       <td>
        <ul>
            <li></li>
        </ul>
    </td>
      </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Informationen</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Vermisst eine Info auf welcher Seite welcher Aufnahmetyp liegt im Bildvergleich</li>
        </ul>
    </td>
      </tr>
<tr>
    <td rowspan="2">Schieberegler</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
        </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Findet weitere Ebenen nicht direkt</li>
            <li>Findet es irritierend, dass der Schieberegler nur in einem begrenzten Bereich funktioniert</li>
            <li>Pixelgenaue Überlagerung aktuell nicht gegeben, wurde angemerkt</li>
            <li>Vermisst Informationen welche Schicht auf welcher Seite in der Ansicht liegt</li>
        </ul>
    </td>
          </tr>
<tr>
    <td rowspan="2">Hilfetour</td>
    <td>Good</td>
    <td>
        <ul>
            <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Erkennt das Tutorial nicht direkt und wird trotz der Infonotiz direkt auf den Slider aufmerksam</li>
<li>Nachdem er das Tutorial gefunden hat, war er mit dieser Funktionsweise relativ überfordert</li>
            <li>Versucht während des Tutorials die Funktionen zu testen. Nicht möglich da kein Abbruch möglich ist wäre eine mögliche Ergänzung</li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Konfigurator</td>
    <td>Good</td>
    <td>
        <ul>
            <li>Findet die Gesamtidee sehr attraktiv</li>
            <li>Pixelgenaue Bildüberlagerung wurde angemerkt</li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>durch Verzerrungen und unterschiedlicher Pixeldichte gibit eine Herausforderung in den unterschiedlichen Aufnahmen</li>
            <li>Konfigurator wurde erst nach Eingriff der Moderation erkannt</li>
        </ul>
    </td>
   </tr>
<tr>
    <td colspan="2">weitere Erkenntnisse / Fragen</td>
    <td>
        <ul>
            <li>Versucht während dem Tutorial die Funktionen zu testen</li>
            <li>Vermisst die Zoom Funktion</li>
            <li>Gesamtidee ist sehr attraktiv</li>
            <li>Herausforderung durch die unterschiedlichen Aufnahmen, besonders bezogen auf Verzerrungen und unterschiedliche Pixeldichte </li>
            <li>Würde parallel den aktuellen Bildvergleich in Form eines Splitscreens nicht komplett aus den Augen verlieren sondern dies als weitere Option einbinden</li>
            <li>im Falle das ein Bildvergleich nicht mit Schiebereglern möglich ist => Button für weitere Option auf der Seite einbinden </li>
            <li>z.B. Links den Regler mit Original und UV Ansichten. Rechts eigenes Fenster mit der Infrarotansicht (je nach Bedürfnis)</li>
            <li>im weiteren Fenster (rechts) ggf. die maximale Auflösung anzeigen anstelle der Runtergerechneten Bilder für den Bildvergleich</li>
            <li> Würde gerne den klassischen Einstieg behalten, welcher aktuell auf der Seite vorhanden ist (Startseite => Gallerie => Übersicht mit Basis Informationen => Bildvergleich)</li>
            <li> Es wäre nützlich sich das boschproject.org mit dem Simultanscrollen im Splitscreen und die Multilayer Ansicht (Synchronized Image Viewer) anzusehen. Es ist eine sehr attraktiv Lösung. Gerne auch Kontakt zu den Entwicklern aufbauen.</li>
            <li>Im Best Case beide Lösungen/Vergleiche auf der Seite kombinieren.</li>
        </ul>
    </td>
    </tr>
</table>

### Nutzerinterview Frau Olga und Herr Igor Gorodinski

<table>
<tr>
<th colspan="2">Bereiche<br>Elemente</th>
<th>Olga und Igor Gorodinski</th>
</tr>
<tr>
    <td rowspan="2">Icons</td>
    <td>Good</td>
       <td>
        <ul>
          <li></li>
        </ul>
    </td>
      </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Augenmerk nicht direkt auf den Buttons sondern zunächst nur auf dem Gemälde (evt. nicht präsent genug)</li>
            <li>Das Zahnrad steht eher für Einstellungen, diese würden hier aber nicht umbedingt ausgewählt werden. Eher verstanden als Einstellungen für die Seite im Allgemeinen.</li>
       </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Informationen</td>
    <td>Good</td>
    <td>
        <ul>
            <li>Gut und Interessant, mehr wäre auch gut.</li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Nicht direkt gefunden. </li>
            <li>Wäre gut wenn es Informationen zu den einzelnen Schichten geben würde z.B. chronologisch Informationen oder Zusätzlich Interessante Fakten </li>
        </ul>
    </td>
      </tr>
<tr>
    <td rowspan="2">Schieberegler</td>
    <td>Good</td>
    <td>
        <ul>
            <li>Sehr interessante Funktion Allgemein.</li>
            <li>Funktion des Reglers direkt verständlich.</li>
        </ul>
    </td>
        </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
          <li></li>
        </ul>
    </td>
          </tr>
<tr>
    <td rowspan="2">Hilfetour</td>
    <td>Good</td>
    <td>
        <ul>
           <li></li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Tour nicht umbedingt notwendig</li>
	    <li>Vlt besser mit einer Hover Funktion, wenn man drüber geht mit der Maus wird die Info/ Bedienung gezeigt. Auf jeden Fall wenn der Konfigurator von Anfang an zu sehen wäre</li>
            <li>Abbrechen können wäre sonst sehr sinnvoll </li>
        </ul>
    </td>
    </tr>
<tr>
    <td rowspan="2">Konfigurator</td>
    <td>Good</td>
    <td>
        <ul>
            <li>Hinzufügen und abwählen der Schichten verständlich</li>
        </ul>
    </td>
    </tr>
<tr>
    <td>Bad</td>
    <td>
        <ul>
            <li>Nicht verständlich warum der Konfigurator weggeklickt werden muss um mit dem Bild zu interagieren</li>
            <li>Schade das nicht alle Schichten ausgewählt werden können (im Prototyp)</li>
            <li>Mehr Informationen zu den Schichte wären sehr schön</li>
            <li>Nicht direkt ersichtlich das der Konfigurator für die Bearbeitung der Schichten ist</li>
        </ul>
    </td>
   </tr>
<tr>
    <td colspan="2">weitere Erkenntnisse / Fragen</td>
    <td>
        <ul>
            <li>Wäre sinnvoller immer zu sehen welche Schichten gezeigt werden</li>
            <li>Zoom Funktion wäre wünschenswert</li>
            <li>Wäre sinnvoller wenn der Konfigurator direkt da wäre und nur wenn notwendig wegklickbar wäre bzw. auswählbar</li>
        </ul>
    </td>
    </tr>
</table>



<!--

Pascal: Ich hab das mal auskommentiert, da ich keinen mehrwert für unser Projekt noch sehe.

### Anja Bertels

### Prototyp Gruppe 2

* Vollbild erkannt
* Plus mit Zoom verwechselt
* Vergleich verstanden
* Verschiedene Ebenen, anordnung, Stärke der Aktivierung verstanden
* Abwählen der Ebenen verstanden
* Infos des Gemälde entdeckt
* Ähnliche Gemälde
* Plusicon missverständlich
* Schieberegler sollte Zwischenschritte ermöglichen
* Zu uneindeutig mit den Icons
* Genauere Anleitung nötig
* **Ebenen verschieben direkt über Bild als gute Möglichkeit betrachtet**

### Daniel Görres

### Prototyp Gruppe 2

* Navigation zum Bild easy
* Informationen direkt (in Teilen) entdeckt
* **Zoomfeature ist elementar**
* Überleben ist sehr interessant. Finde es schön
* Ebeneverschieber wird als Ausklapptfunktion identifizert
* War überrascht, dass ähnliche Gemälde 
* Ahhh, Ebenen sind vertauschbar (Nutzen ist noch nicht ganz klar)
* Vollbild Icon wird nicht verstanden
* Die Art und Menge der Informationen sind interessant (Eigentümer)
* Tool findet er super
* Vermisst auf anhieb keine Funktionen
* Findet die Funktion sehr schlüssig
* Nicht alle Bilder sind geeignet
* **Problem Punktgenaue Überlappung (leichte Verzehrung der verschiedenen Aufnahmetechniken)**
* Bedienung ist intuitiv
* Icons stellen teilweise unterschiedliche Mentalekonzepte dar
* Frau Sindel (Informatikerin, die Überlappung anhand von Rissen ermittelt)

### Gunnar Heydenreich

### Prototyp Gruppe 2

* sieht den Vorteil, dass er zwei Ebenen zeitgleich sehen kann
* sieht den Nachteill, dass er keinen scharfen Vergleich zwischen zwei Aufnahmetypen hat
* Erkennt direkt, wie eine weitere Ebene hinzu bzw. entfernt werden kann
* Hätte gerne eine weitere Funktion die Ebene zu entfernen ggf. beim Ebenenregler ein Rotes X
* Pixelgenaue Bildüberlagerung wurde angemerkt
* Vermisst die Zoomfunktion
* Kann weitere Informationen aus dem Bild erkennen, da er das ganze Bild in der entsprechenden Schicht hat und nicht nur einen Teilvergleich wie beim Schieberegler
* Würde vorschlagen die weiteren Aufnahmetypen, welche hinter dem (+) verborgen sind ggf. direkt als Thumbnail zu hinterlegen um die umständlichen Mehrklicks zu umgehen
* Hat alle Funktionen ohne Probleme erkannt und fand es sehr verständlich
* Ist sich unsicher ob er die Informationen unter i benötigt
* Schlägt ebenfalls vor den aktuellen Bildvergleich in Form eines Splitscreen zu implementieren (siehe unser Prototyp)

-->

---

[**Zurück zu Sprint-Tag 3**](Sprint-Day-3) | [**Zurück zur Übersicht**](Home)