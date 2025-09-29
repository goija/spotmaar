Wat een leuk idee\! U wilt de logica van de Python MIDI-generator overzetten naar een **HTML- en JavaScript-omgeving** om de akkoordprogressie **visueel** weer te geven met behulp van de **HTML Canvas** en deze mogelijk ook **af te spelen** in de browser.  
Omdat de midiutil bibliotheek Python-specifiek is en niet direct in de browser kan draaien, moeten we een paar dingen aanpassen:

1. We gebruiken **HTML** om de Canvas op te zetten.  
2. We gebruiken **JavaScript** om de akkoorddata te verwerken en te tekenen.  
3. We gebruiken de **Web Audio API** of een bibliotheek om geluid in de browser te genereren (dit kan complex zijn, dus ik focus eerst op de visualisatie).

Hieronder vindt u de code voor de **visualisatie van de akkoordprogressie op een Canvas**.  
---

## **1\. HTML-structuur (index.html)**

Dit bestand zet het Canvas-element en de JavaScript-code op:

HTML

\<\!DOCTYPE html\>  
\<html lang="nl"\>  
\<head\>  
    \<meta charset="UTF-8"\>  
    \<title\>Akkoordprogressie Visualisatie\</title\>  
    \<style\>  
        body { font-family: sans-serif; display: flex; flex-direction: column; align-items: center; }  
        canvas { border: 1px solid \#333; margin-top: 20px; }  
    \</style\>  
\</head\>  
\<body\>  
    \<h1\>Akkoordprogressie in D-mineur\</h1\>  
    \<canvas id="musicCanvas" width="800" height="300"\>\</canvas\>

    \<script src="progressie\_visualizer.js"\>\</script\>  
\</body\>  
\</html\>

## **2\. JavaScript Visualisatie (progressie\_visualizer.js)**

Dit script vertaalt uw akkoorddata naar een visuele piano-roll-achtige weergave op het Canvas.

JavaScript

// \--- Data uit de Python-code (vertaald naar JavaScript) \---

// Akkoorden als MIDI-noten  
const chords \= \[  
    // \[62, 65, 69\], // Dm (i)  
    \[67, 70, 74\], // Gm (iv)  
    \[62, 65, 69\], // Dm (i)  
    \[69, 73, 76\], // A (V)  
    \[70, 74, 77\], // B♭ (VI)  
    \[67, 70, 74\], // Gm (iv)  
    \[62, 65, 69\], // Dm (i)  
    \[63, 66, 69\], // E♭ dim (ii° approx.)  
    \[62, 65, 69\]  // Dm (i) (laatste akkoord na cadens)  
\];

const durationPerChord \= 4; // Beats per akkoord (één maat)  
const tempo \= 60; // BPM

// Namen van de noten om te helpen bij de visualisatie (octaven 3 t/m 5\)  
const noteNames \= {  
    60: 'C3', 61: 'C\#3', 62: 'D3', 63: 'Eb3', 64: 'E3', 65: 'F3', 66: 'F\#3', 67: 'G3', 68: 'G\#3', 69: 'A3', 70: 'Bb3', 71: 'B3',  
    72: 'C4', 73: 'C\#4', 74: 'D4', 75: 'Eb4', 76: 'E4', 77: 'F4', 78: 'F\#4', 79: 'G4', 80: 'G\#4', 81: 'A4', 82: 'Bb4', 83: 'B4',  
    84: 'C5'  
};

// De canvas en context instellen  
const canvas \= document.getElementById('musicCanvas');  
const ctx \= canvas.getContext('2d');  
const { width, height } \= canvas;

// Parameters voor de visualisatie  
const totalDuration \= chords.length \* durationPerChord;  
const noteRange \= 25; // Van MIDI 60 (C3) tot 84 (C5)  
const noteHeight \= height / noteRange; // Hoogte per noot op het canvas  
const beatWidth \= width / totalDuration; // Breedte per beat

// Begin MIDI-noot voor de visualisatie schaal (C3)  
const baseMidiNote \= 60; 

/\*\*  
 \* Tekent een enkele MIDI-noot op het Canvas  
 \* @param {number} midiNote \- De MIDI-waarde van de noot (e.g., 69\)  
 \* @param {number} startBeat \- De starttijd in beats  
 \* @param {number} duration \- De duur in beats  
 \*/  
function drawNote(midiNote, startBeat, duration, color) {  
    // Bereken positie en grootte  
    const x \= startBeat \* beatWidth;  
    const y \= height \- ((midiNote \- baseMidiNote) \* noteHeight) \- noteHeight;  
    const w \= duration \* beatWidth;  
    const h \= noteHeight;

    // Teken de noot (als rechthoek)  
    ctx.fillStyle \= color;  
    ctx.fillRect(x, y, w, h);  
      
    // Optioneel: teken de nootnaam  
    ctx.fillStyle \= 'white';  
    ctx.font \= '10px Arial';  
    const noteName \= noteNames\[midiNote\] || midiNote;  
    ctx.fillText(noteName, x \+ 5, y \+ h / 2 \+ 4);   
}

/\*\*  
 \* Tekent de hele akkoordprogressie  
 \*/  
function drawProgressie() {  
    let currentBeat \= 0;  
      
    // Achtergrond schilderen  
    ctx.fillStyle \= '\#f0f0f0';  
    ctx.fillRect(0, 0, width, height);

    // Teken horizontale lijnen voor de noten (Piano Roll)  
    ctx.strokeStyle \= '\#ddd';  
    for (let i \= 0; i \< noteRange; i++) {  
        const y \= height \- (i \* noteHeight);  
        ctx.beginPath();  
        ctx.moveTo(0, y);  
        ctx.lineTo(width, y);  
        ctx.stroke();  
    }  
      
    // Kleurenschema voor de akkoorden  
    const colors \= \['\#007bff', '\#28a745', '\#ffc107', '\#dc3545', '\#17a2b8', '\#6610f2', '\#fd7e14', '\#e83e8c', '\#343a40'\];  
    let colorIndex \= 0;

    // Doorloop de akkoorden  
    for (let i \= 0; i \< chords.length; i++) {  
        const chordNotes \= chords\[i\];  
          
        // Bepaal de kleur. Gebruik een unieke kleur per akkoord (of herhaal na de 8e)  
        const color \= colors\[colorIndex % colors.length\];  
          
        // Teken de verticale maatlijn  
        ctx.strokeStyle \= 'rgba(0,0,0,0.5)';  
        ctx.beginPath();  
        ctx.moveTo(currentBeat \* beatWidth, 0);  
        ctx.lineTo(currentBeat \* beatWidth, height);  
        ctx.stroke();

        // Teken elke noot in het akkoord  
        for (const note of chordNotes) {  
            drawNote(note, currentBeat, durationPerChord, color);  
        }  
          
        // Teken de akkoordnaam/functie boven de maat  
        const chordNames \= \['Dm (i)', 'Gm (iv)', 'Dm (i)', 'A (V)', 'B♭ (VI)', 'Gm (iv)', 'Dm (i)', 'E♭ dim', 'Dm (i)'\];  
        ctx.fillStyle \= '\#333';  
        ctx.font \= 'bold 12px Arial';  
        ctx.fillText(chordNames\[i\], currentBeat \* beatWidth \+ 5, 20);

        currentBeat \+= durationPerChord;  
        colorIndex++;  
    }  
}

// Start de tekening wanneer de pagina geladen is  
window.onload \= drawProgressie;

## **Hoe het te gebruiken**

1. Sla de eerste code op als **index.html**.  
2. Sla de tweede code op als **progressie\_visualizer.js** in dezelfde map.  
3. Open **index.html** in uw webbrowser.

U zou nu een grafische weergave van de akkoordprogressie op de Canvas moeten zien, geordend als een piano-rol: **tijd** horizontaal en **toonhoogte** (MIDI-noot) verticaal.

### **Volgende stap: Geluid Toevoegen**

Om deze visualisatie om te zetten in **hoorbaar geluid** in de browser, moeten we de **Web Audio API** gebruiken om een oscillator te genereren voor elke noot op het juiste moment. Dit is een complexere stap, maar zeer goed mogelijk. Laat het me weten als u die functionaliteit ook wilt toevoegen\!