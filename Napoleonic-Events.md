Events relating to the War of the Sixth Coalition (present in the 1812 bookmark) as well as subsequent settlements in the Congress of Vienna.

---

### To Vanquish an Emperor

**Key:** `vk_napoleon.1`<br>
**Shown to:** Rulers of the Kingdom of Prussia and the Austrian Empire.

> For years, [Napoleon] has spread terror throughout all of Europe, taking down kings and uprooting the old order, and drowning battlefields in the blood of our countrymen.
>
> But, at the moment, it does appear that [his] luck has seemingly run out. Faced with disastrous defeats in Russia and elsewhere, [Napoleon] has been put on the defensive, [his] empire teetering on the brink of instability. Now is our chance to drive the Sixth Coalition's advantage home and take down this tyrant forever!

**Triggers.** Checked every quarter:
- You hold Prussia or the Austrian Empire.
- The Emperor of France is the attacker in a Napoleonic Invasion and is currently losing.
- You are not already at war with him.
- You have not already refused to join.

| Option | Effect |
|---|---|
| *Onwards to victory!* | You join the war against France on the defenders' side. |
| *I couldn't care less.* | You are never offered this event again. The AI always joins. |

---

### The Congress of Vienna

**Key:** `congress_of_vienna.1`<br>
**Shown to:** One human Great Power (the rulers of Britain, Russia, Austria or Prussia), chosen at random. If none is human, the war leader of the allies (which is always Russia).

> With the defeat of [Napoleon], the Napoleonic Wars which have ravaged Europe for so long have come to an end. The victors are meeting in Vienna, a neutral location to discuss peace terms. What shall we do with the French Emperor?

**Triggers.** One day after France loses the Napoleonic Invasion.

#### Effects of every choice

France cedes all lands east of the Rhine and the Alps and south of the Pyrenees. The changes below take land held by the French Emperor's realm.

| Recipient | Receives |
|---|---|
| **United Kingdom** | The new **Kingdom of Hanover**, made up of Angria, Ostfalen and Westfalen. It is held in a personal union with Britain (the same ruler holds both crowns), has male-only succession and is part of the German empire. Also East Frisia, the counties of Osnabrück, Tecklenburg, Stade and Göttingen, French-held Hessian lands in Angria and Ostfalen, and the vassals of the Epirus region (the Ionian Islands). |
| **Netherlands** | The Dutch duchies (Holland, Utrecht, Gelre, Frisia) go to the Dutch ruler (William I of Orange if alive), forming the **Kingdom of the Netherlands**. It gets an administrative government with Imperial Bureaucracy I and Province War Law I. |
| **Prussia** | Lusatia (taken from Saxony), Stendal, Waldeck, Paderborn, Dortmund, French-held Westphalian lands, Greater Poland and its counties, Anhalt-region counties, and all German holdings of the Duchy of Berg. |
| **Austria** | Salzburg and Tyrol (taken from Bavaria, with Eschenlohe, Alpsee and Ravensburg becoming part of Tyrol), French-held Balkan lands, Terebovl, Tetina, the Kingdom of Venice, and all remaining holdings of the Kingdom of Italy (which is destroyed). |
| **Bavaria** | German holdings of the Duchy of Würzburg. |
| **Sardinia** | Piedmont, Genoa and Tortona. |
| **Papal States** | Romagna and its duchies. |
| **Spain** | French-held lands of Spain. |
| **Russia** | Poland (the Kingdom of Poland title and Warsaw holdings), except Kraków. |
| **Denmark** | Ditmarschen. |
| **Duke of Würzburg** | Tuscany, as compensation. |

Also:
- **Free cities:** Lübeck and Hamburg become independent republics with new Lutheran rulers. Kraków becomes a free city (a republic if AI-ruled).
- **Restored rulers:** Hesse, West Franconia, Brunswick, Modena and Parma return to their rightful rulers (Modena and Parma independent). Coburg becomes independent if it was a vassal.
- **Sicily:** The King of Sicily gains a pressed claim on Naples.
- **Destroyed titles:** the Confederation of the Rhine, the Duchy of Warsaw, Würzburg, Berg and the Kingdom of Westphalia.
- **Dutch East Indies:** If its holder has a colonial government, [End of the British Occupation](Events-British-Empire) follows.

#### Options

| Option | Availability | Additional effect |
|---|---|---|
| *Cede all lands outside of France's natural borders.* | Always | None beyond the settlement above. |
| *Force him to abdicate.* | Always | One day later, the Emperor of France is deposed. |
| *Restore the Bourbon monarchy.* | Only if a Bourbon claimant exists | France is restored to its 1792 borders and the Bourbon claimant is recognized as King of France. See below. |

The AI becomes more likely to choose the harsher options after 1815 and 1816.

**Bourbon claimant.** Louis XVIII if alive. Otherwise the eldest eligible male-line Bourbon, or failing that, the eldest adult French-culture Bourbon male.

**Restoring the Bourbons** adds these changes two days later:
- Boulogne, Guînes and Lille become part of Normandy, and Cambrai part of Valois.
- French-held lands in the Netherlands' region go to the Netherlands.
- Geneva and Neuchâtel go to Switzerland.
- Savoy and Nice go to Sardinia.
- Lower Lorraine goes to Prussia.
- Saarbrücken goes to Bavaria.
- Pondicherry returns to France.
- Two days after that, the French Emperor receives [The Congress of Vienna - Resolution](#the-congress-of-vienna---resolution).

---

### The Congress of Vienna - Resolution

**Key:** `congress_of_vienna.6`<br>
**Shown to:** The Emperor of France.<br>
**Triggers:** The Congress chooses to restore the Bourbon monarchy.

> The monarchs in Vienna have successfully concluded their redrawing of Europe. They have decided that I should be deposed and sent to an island in the middle of nowhere to live out the rest of my days!

| Option | Effect |
|---|---|
| *How the mighty have fallen...* | The Bourbon claimant becomes King of France. He receives all of the Emperor's vassals and titles except the Empire of France, which is destroyed, and also gets Île-de-France. He gains an administrative government (Imperial Bureaucracy I, Province War Law I), +500 legitimacy and male-only succession. If you were playing the French Emperor, you continue as the Bourbon king. |