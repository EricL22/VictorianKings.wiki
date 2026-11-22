Victorian Kings adds several events which may be classed as generic, country-unique, or special event.

Note that in the lists below, where descriptions are dynamic only the default is shown.
## Generic events
These flavor events are not specific to any particular country.
### The Coronation of [Ruler]

**Key:** `vk_flavor.1`<br>
**Shown to:** The holder of the senior crown in a personal union that has just broken, typically the British monarch.

> The [former holder's title] is dead. / The former [title] has vacated the throne.
>
> With the ascension of [his/her] [relation] [Name], the realm rejoices and the crown of [Title] passes outside of [Primary title adjective] control. Long may [they] reign!

**Triggers**
- A title held in a *personal union* (one ruler holding two crowns, such as Hanover and Britain) passes to someone who does not hold the senior crown. For example, Hanover's male-only succession sends it away from Britain when a woman inherits the British throne.
- The new holder was a vassal of the senior crown's holder.

**Effects**
- The new holder of the junior title becomes independent.
- Titles are sorted by de jure ownership. Each side keeps the titles that belong to its own kingdom.
- The personal union ends.
- Administrative realms receive their historical state faith (Hanover: Lutheran; Luxembourg: Roman Catholic).

| Option | Effect |
|---|---|
| *God save the [King/Queen]!* (British monarch) or *Long live the [King/Queen]!* | None. |

---

### End of the Colonial Administration

**Key:** `vk_flavor.2`<br>
**Shown to:** An independent ruler who still has a colonial government.

> With the newfound independence from [the former overlord], the [overlord's adjective] has been completely dismantled. I look on in pleasure as the last symbols of the old rule are removed, and I finally take my throne as legitimate ruler of the realm.

*If there is no known former overlord:* "With the newfound independence from our former colonial overlord, the colonial administration has been completely dismantled..." (rest unchanged).

**Triggers.** Checked once a year:
- You have a colonial government.
- You are independent and not a tributary.

| Option | Effect |
|---|---|
| *May our reign last a thousand years!* | You and every vassal with a colonial government switch to feudal government. The former overlord loses its colonial-overlord status. The Dutch East Indies title is destroyed if you hold it. |
## Country-unique events
These flavor events relate to particular countries. Some of them are triggered by country-unique decisions.
- [United Kingdom](British-Events): the Dutch East Indies handback, the British Raj, the East India Company
- [Russia](Russian-Events): the Convention of Peking and the Treaty of Tarbagatai
## Special events
These flavor events may fire on multiple specific countries and usually pertain to international event chains. Some of them are triggered by formable country decisions.
- [Napoleonic Wars](Napoleonic-Events): the Sixth Coalition and the Congress of Vienna
- [Formables](Formables-Events): kingdom-forming events