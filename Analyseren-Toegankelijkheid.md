Om de toegankelijkheid van mijn website te testen heb ik gebruik gemaakt van een lighthouse test om een overview te krijgen van mijn toegankelijkheids score. De initiele score was 94 met een probleem door een button met geen indicator voor screen reading devices. 

![image](https://user-images.githubusercontent.com/45001009/197990611-212b121a-a2f1-4d2c-b587-a4118edca40e.png)

Dit is opgelost door gebruik te maken van de class gevonden op: https://css-tricks.com/inclusively-hidden/.  
 
`.sr-only:not(:focus):not(:active) {  
  clip: rect(0 0 0 0);  
  clip-path: inset(50%);  
  height: 1px;   
  overflow: hidden;   
  position: absolute;  
  white-space: nowrap;  
  width: 1px;  
}  
`  
De code maakt gebruik van de sr-only class om met behulp van een clip-path een rechthoek te tekenen om het element heen om vervolgens met overflow hidden en positionering alles in dat element te verstoppen voor alle apparaten behalve screen readers.

Vervolgens ben ik met gebruik van de contrast color analyzer de kleuren op de website gaan testen. Hier bleek dat verschillende kleuren niet overeen kwamen met die minimum ratio van 4.5:1 zoals gevonden in de WAG. Met hulp van de CCA heb ik andere kleuren uitgekozen om het contrast tot AA level te krijgen.

Initiele kleur:  

![image](https://user-images.githubusercontent.com/45001009/197990946-c0871428-4066-4476-9e21-2d5155450523.png)

Verbeterde kleur:  

![image](https://user-images.githubusercontent.com/45001009/197991073-005c31e3-3c10-4caf-bbb6-0e16b41a865b.png)

