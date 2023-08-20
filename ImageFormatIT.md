# Controllo del formato delle immagini

Per la creazione dei quadranti si possono usare vari tipi e formati di immagini.
Il compilatore di EasyFace non è in grado di riconoscere automaticamente
 il tipo di immagini utilizzate.

Per far in modo che il compilatore di EasyFace sia in grado di elaborare i vari formati.
Bisogna specificare il tipo con un specifico suffisso nel nome della funzione (widget)`Name`.
Funziona per le funzioni(widget) di tipo `Image`, e nel nome del file per la `preview`.

I suffissi validi sono: `_RGB` e `_RGBA`

`_RGB` => rgb565 (2 bytes per pixel, utilizza meno spazio, però non posside un canale alfa(trasparenza).  
`_RGBA` => 32bit RGB con canale alfa, con trasparenza (4 bytes per pixel)  

## Consigli per l'uso

gli orologi di tipo gen2 non supportano la compressione, quindi è meglio usare ovunque, ove possibile, RGB
RW2, sulla MB8 a volte meglio usare RGBA, dove è richiesta la trasparenza,
questi orologi hanno la compressione, quindi non è così importante per le dimensioni,
ad esempio, un'immagine RGBA completamente trasparente può essere utilizzata come [Zona di tocco](ActionsIT)

[Torna alla main](HomeIT)