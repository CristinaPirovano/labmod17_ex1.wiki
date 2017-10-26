# Modellazione di una formaggera
Per prima cosa ho inserito le immagini dell'oggetto, che saranno da considerare come riferimento per l'intera modellazione.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(196).png)
## 1. Modellazione del “contenitore di vetro”
Partendo da un cilindro (Height Segments: 1) ho **scalato** la faccia superiore (poi eliminata) ed in seguito ho applicato dei loop di supporto per rendere la figura più definita.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(183).png)
## 2. Modellazione del “coperchio”
Partendo da un cerchio, ricavato da un cilindro avente 13 facce laterali, ho applicato **inset** 4 volte.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(158).png)
Per ottenere la curvatura ho adottato più volte il comando **move** lungo l'asse z, selezionando  di volta in volta gli edges interessati.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(161).png)
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(165).png)
Ho poi continuato la modellazione del coperchio eliminando 4 facce create precedentemente con l'aggiunta di ulteriori edges; successivamente ho spostato un vertice.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(171).png)
Ho poi creato, utilizzando i comandi **move** e **shift**, le facce laterali, per poi **estruderne** una e applicare dei loop che definissero l'oggetto.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(176).png)
In seguito, selezionando le tre facce del coperchio interessate, ho applicato i comandi **extrude**, **scale** e **move** ed ho applicato nuovi loop per conferire la giusta curvatura all'elemento.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(178).png)
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(181).png)
## 3. Modellazione della "base" e del "manico"
Come nel punto 1. mi sonno servita di un cilindro (Height Segments: 1, sides: 10) e ho **scalato** la faccia superiore per ottenere l'inclinazione desiderata.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(105).png)
In seguito ho eliminato la faccia superiore e una faccia laterale. Ho poi creato altre due superfici (**move**+**shift**), partendo dai due edges laterali, e ho spostato contemporaneamente i due vertici coinvolti per dare la forma e l'inclinazione voluta alle nuove superfici.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(114).png)
Ho aggiunto una faccia applicando il comando **bridge** ai due edges interessati.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(116).png)
Con il comando **cap** ho creato un'ulteriore faccia.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(118).png)
Ho poi modellato altre superfici (**move**+**shift**), mantenendo l'inclinazione, per definire la forma del manico
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(120).png)
Per definire l'intero oggetto ho aggiunto loops di controllo.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(127).png)
Selezionando due edges e applicando il comando **bridge** ho creato un'altra faccia, a cui poi ho applicato altri loop.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(130).png)
Con il comando **inset** ho aggiunto un loop anche alla base.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(131).png)
Per creare la foratura nel manico, facendo coincidere il manico con il coperchio e continuando ad avere come riferimento le immagini inizialmente inserite nel file, ho posizionato altri loop in corrispondenza delle facce da eliminare.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(132).png)
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(136).png)
Infine ho aggiunto altri loop in corrispondenza del foro.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(153).png)
## 4. Unione dei tre elementi
Ho fatto coincidere, con l'ausilio delle foto e delle diverse viste, i tre elementi modellati, a cui sono stati in seguito applicati i comandi **turboSmooth** e **shell** (Outer Amount: 0,2). Infine i tre elementi sono stati uniti in un unico oggetto con il comando **attach**.
![](https://github.com/CristinaPirovano/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(200).png)
