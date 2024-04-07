## FAQ (Domande Frequenti)

<details>
    <summary>D: Dove devono essere posizionate le immagini?</summary>

- **R:** Il compilatore non rileva le sottocartelle, le immagini devono essere posizionate nella cartella principale delle immagini denominata "images".
***
</details>

<details>
    <summary>D: La risoluzione delle immagini nei vari set può variare?</summary>

- **R:** No, La risoluzione delle immagini per ciascun set deve essere la stessa!
***
</details>

<details>
    <summary>D: Qual è la risoluzione dello sfondo e del anteprima (preview) per il Redmi Watch 3 ?</summary>

- **R:** La risoluzione massima supportata varia per ogni modello. Vedi [Lista](ResolutionListIT).
***
</details>

<details>
    <summary>D: Come faccio ad inserire i giorni della settimana o creare un widget grafico per il tempo (meteo)?</summary>

- **R:** la sequenza di immagini di testo per visualizzare i giorni della settimana e il tempo (Meteo)
 possono solo essere creati usando la funzione `ImageList`.(Vale anche per i mesi)
***
</details>

<details>
    <summary>D: Come faccio a creare un widget grafico per il tempo (meteo)?</summary>

- **R:** Creando una sequenza di icone grafiche con indicizzazione corrispondente ad ogni singolo stato meteorologico usanndo la funzione `ImageList`. (Lista indici)
***
</details>

<details>
    <summary>D:Quali sono gli indici corrispondenti ad ogni singolo stato meteorrologico?</summary>

- **R:** Decomprimere un quadrante dell'orologio con un widget meteo e copiare da li o consultare la tabella di [riferimento Indici/Stati](WeatherTableIT).
***
</details>

<details>
    <summary>D: Come vanno indicizzati i giorni della settimana?</summary>

- **R:** Il primo giorno è domenica con indice = 0, lunedi = 1 e cosi via fino a sabato = 6.
***
</details>

<details>
    <summary>D: Come faccio ad aggiungere un AOD (AlwaysOnDisplay)?</summary>

- **R:** Per creare un AOD, è necessario creare un nuovo progetto denominato AOD all'interno di un progetto già esistente. Questo creera una cartella AOD nel ramo principale con all'interno un file AOD.fprj  e una cartella images dove andranno copiate le immagini che verranno utilizzate per creare l'AOD.Una volta creato l'AOD non va compilato ma solo salvato.Ci penserà poi il compilatore a compilare in automatico quando si compilera il progetto principale.
***
</details>

<details>
    <summary>D: Come faccio a verificare se ci sono errori?</summary>

- **R:** Per il controllo iniziale degli errori, è possibile utilizzare l'unpacker.
***
</details>

<details>
    <summary>D: Come posso ottenere l'anteprima (preview)del quadrante?</summary>

- **R:** L'anteprima può essere ottenuta decomprimendo il quadrante dell'orologio
***
</details>

<details>
    <summary>D: Che valore devo usare per il segno negativo nella funzione `DigitalNumbers`?</summary>

- **R:** Il valore del segno negativo deve essere inserito, è possibile impostare qualsiasi numero dal set, di norma sceglier
e "0". Peri valori di temperatura lì impostano il segno "-"
***
</details>

<details>
    <summary>D: Si può fare un quadrante analogico senza la lancetta dei secondi?</summary>

- **R:** Si, se si vuole si può tralasciare di inserire la lancetta dei secondi.
***
</details>

<details>
    <summary>D:Voglio creare un quadrante con sfondo nero, devo aggiungerlo?</summary>

- **R:** Se sul quadrante è presente uno sfondo nero, non è necessario creare un'immagine di sfondo. L'assenza di uno sfondo viene interpretata come nero.
***
</details>

<details>
    <summary>D: Le immagini trasparenti riducono le dimensioni del quadrante?</summary>

- **R:** Le immagini trasparenti non riducono il volume del quadrante. Il volume riduce la diminuzione delle dimensioni lineari delle immagini. Nel complesso, più piccole sono le dimensioni dell'immagine, meglio è.
***
</details>

<details>
    <summary>D: Come faccio a conoscere le dimensioni della Preview del Redmi Watch 3 Actve ?</summary>

- **R:** Consulta la [lista delle risoluzioni](ResolutionListIT) o decomprimi un quadrante e verifica.
***
</details>

<details>
    <summary>D: EasyFace è Opensource e funziona anche con Linux ?
</summary>

- **R:** No, EasyFace non è Opensource e non funziona con Linux! Per Linux si può usare [Mi-Create](https://github.com/ooflet/Mi-Create) che è più qggiornata ed anche OpenSource.(Va bene anche perr Windows)
***

***
[Torna alla main](HomeIT)
