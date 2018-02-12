Per la modellazione del WC sono partita dalla creazione di un box semplice, senza loop, delle dimensioni esatte del WC che ho riprodotto.
![](https://raw.githubusercontent.com/martaminazzo/labmod17_ex3/master/img/tutorial/1_WC.png)

Per conferire la forma esatta al sanitario ho creato dei loop con il comando "swift loop" a seconda di dove avrei dovuto modificare la geometria del box e in previsione anche dei buchi che avrei dovuto creare.
![](https://raw.githubusercontent.com/martaminazzo/labmod17_ex3/master/img/tutorial/2_WC.png)

Per creare la concavità del WC ho selezionato le facce del box che intendevo spostare verso il basso e con il comando "extrude" le ho abbassate tanto quanto la concavità del sanitario di riferimento.
![](https://raw.githubusercontent.com/martaminazzo/labmod17_ex3/master/img/tutorial/3_WC.png)

Per la creazione dello scarico ho creato un buco in corrispondenza della faccia scelta.
![](https://raw.githubusercontent.com/martaminazzo/labmod17_ex3/master/img/tutorial/4_WC.png)
Questo buco l'ho allungato verso il basso con il comando "extrude" e con dei loop di supporto ho modellato manualmente la forma curva dello scarico semplicemente spostando i vertici con il comando "move" nella posizione che ritenevo più adatta per riprodurre la forma originale.
![](https://raw.githubusercontent.com/martaminazzo/labmod17_ex3/master/img/tutorial/5_WC.png)
Per diminuire la presenza di loop li ho rimossi con "remove" e ricreato dei quadrilateri manualmente con il comando "cut".

Ho modellato anche la rientranza per il passaggio dell'acqua ai lati, selezionando le facce che mi interessava far rientrare e usando il comando "scale" per allargarle verso l'esterno e poi manualmente ho spostato i vertici in modo tale che ottenessi la forma desiderata.
![](https://raw.githubusercontent.com/martaminazzo/labmod17_ex3/master/img/tutorial/6_WC.png)

Per la creazione del buco da dove esce l'acqua ho seguito lo stesso procedimento dello scarico, senza però la necessità di modellare manualmente, ma semplicemente estrudendo orizzontalmente fino all'uscita dalla superficie antistante.
![](https://raw.githubusercontent.com/martaminazzo/labmod17_ex3/master/img/tutorial/7_WC.png)

Per la concavità del sanitario ho aggiunto loop e ho modellato manualmente la forma facendo riferimento a quella originale.
Alla fine ho applicato il "turbosmooth" e dove mi interessava mantenere spigoli meno arrotondati ho applicato il comando "crease" al livello desiderato, oppure ho inserito loop di supporto.
![](https://github.com/martaminazzo/labmod17_ex3/blob/master/img/tutorial/8_WC.png)
![](https://raw.githubusercontent.com/martaminazzo/labmod17_ex3/master/img/tutorial/9_WC.png)
