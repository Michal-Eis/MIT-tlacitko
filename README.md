# Tlačítko přepíná svit LED

## Účel/Zadání/Funkce

* tlačítko reaguje na hranu
* když tlačítko pustím, Přepne se svit LEDky

## Schéma zapojení

![schéma zapojení](./docs/schema.png)

## Popis funkce

Program po spuštění nastaví hodinový kmitočet mikrokontroléru STM8S208RB na 16 MHz, inicializuje časovač `milis` a nastaví pin PC5 (zelená LED) jako výstup. V nekonečné smyčce se každých 10 ms (pomocí podmínky `milis() - time > 10`) kontroluje stav uživatelského tlačítka na pinu PE4, čímž se zároveň ošetří jeho mechanické zákmity. Pokud byl předchozí stav tlačítka nestisknutý (`btn_state != 1`) a aktuálně program detekuje změnu stavu na hraně pomocí makra `PUSH(BTN)`, zavolá makro `REVERSE(LED)`, které zneguje logickou úroveň na pinu PC5 a tím přepne svit LED.

## Zhodnocení

Na tomto projektu jsem si prakticky vyzkoušel práci se vstupy a výstupy na vývojové desce STM8 Nucleo a pochopil jsem, jak v jazyce C naprogramovat reakci na hranu tlačítka bez blokování běhu programu. Došlo mi, proč nestačí jen jednoduše číst stav pinu, ale je potřeba hlídat změnu mezi předchozím a aktuálním průchodem a zároveň řešit ošetření zákmitů pomocí časovače `milis()`.Největší výzvou pro mě bylo správně nastavit a propojit celý projekt s GitHubem, zorientovat se ve struktuře repozitáře a dotáhnout dokumentaci včetně schématu a videa.

## Ukázka funkčnosti 


https://github.com/user-attachments/assets/97c87de3-9235-41fd-874f-0dac46c6498f





