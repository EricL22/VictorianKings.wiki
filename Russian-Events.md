Russia's eastern expansion plays out as two treaties. The first is started by the [Peking Convention](Russian-Decisions) decision. If China signs it, the second can follow.

---

### The Convention of Peking

**Key:** `vk_russia.100`
**Shown to:** The ruler of China.
**Triggers:** Russia takes [The Peking Convention](Russian-Decisions).

> The Russians have demanded that we acquiesce to their theft of our rightful territory. This is outrageous, but we may have no recourse but to accept their demands. If we do, they shall help ensure our sovereignty vis-à-vis the other Europeans. Also, we may be incapable of defeating them if the Russians decide to resolve this issue by force, and opening up a second front can prove disastrous for our failing war effort.

| Option | AI chance | Effect |
|---|---|---|
| *We have no choice, sign their treaty.* | 90% | Every county in your realm that belongs to the Upper Amur, Amur or Ainu-mosir kingdoms, or the Anwon or Yeojintang duchies, transfers to Russia. This also makes the Treaty of Tarbagatai possible. |
| *The Czar can go to hell!* | 10% | Russia receives *China rejects the Convention*. |

---

### China rejects the Convention

**Key:** `vk_russia.101`
**Shown to:** The ruler of Russia.
**Triggers:** China refuses the Convention of Peking.

> The ungrateful Chinese would rather watch their cities burn than agree to our rightful demands. We may just have to accommodate the desires of our wayward Asiatic neighbors.

| Option | Effect |
|---|---|
| *Where once the Russian flag is raised, it must not be lowered!* | China's opinion of Russia drops sharply. Russia gains pressed claims on every Chinese-held county in the regions listed above. |

---

### The Treaty of Tarbagatai

**Key:** `vk_russia.102`
**Shown to:** The ruler of China.

> Pursuant to Article III of the Treaty of Peking, we have been forced to define the boundaries of our western territories. If we refuse to grant the Russians any land, war is most certainly going to follow.

**Triggers.** Checked once a year, with a 25% chance each time:
- China signed the Convention of Peking, and this treaty has not yet happened.
- You hold the Chinese Emperor title.
- Your realm still contains a county belonging to the Zhetysu or Alakol duchies.

| Option | AI chance | Effect |
|---|---|---|
| *Agree to the Russian demands.* | 90% | Every county in your realm belonging to Zhetysu, Alakol, Saryarka, Cuman, Kipchak or Syr Darya transfers to Russia, and the Kingdom of Zhetysu is destroyed if it exists. A human Russian ruler sees *Demands Accepted*. |
| *No, we shall not bend to foreign invaders!* | 10% | Russia gains pressed claims on those counties, and Russia's opinion of China drops sharply. A human Russian ruler sees *Demands Refused*. |

---

### The Treaty of Tarbagatai - Demands Accepted

**Key:** `vk_russia.103`
**Shown to:** The ruler of Russia, if human.

> Pursuant to Article III of the Treaty of Peking, the Chinese have agreed to delimit their western territories in our favor, gaining us a new foothold in Central Asia.

| Option | Effect |
|---|---|
| *Let's put this land to good use!* | None (notification). |

---

### The Treaty of Tarbagatai - Demands Refused

**Key:** `vk_russia.104`
**Shown to:** The ruler of Russia, if human.

> In complete defiance of the Treaty of Peking, the Chinese have refused to grant us any concessions in Central Asia!

| Option | Effect |
|---|---|
| *This slight must be repaid with blood!* | None (notification). |