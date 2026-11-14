Victorian Kings adds several events which may be classed as generic, country-unique, or special event.

Note that in the lists below, where descriptions are dynamic only the default is shown.
## Generic events
These flavor events are not specific to any particular country.
| Name/Desc | Trigger | Immediate Effects | Options | ID |
| --- | --- | --- | --- | --- |
| **The Coronation of [NAME]**<br>*The former [TITLE] has vacated the throne. With the ascension of [her/his] [relation] [NAME], the realm rejoices and the crown of [TITLENAME] passes outside of [TITLEADJ] control. Long may [she/he] reign!* | Personal Union ended | *none visible* | **Long live the [TITLE]!**<ul><li>*no effects*</li></ul> | `vk_flavor.1` |
| **End of the Colonial Administration**<br>*With the newfound independence from our former colonial overlord, the colonial administration has been completely dismantled. I look on in pleasure as the last symbols of the old rule are removed, and I finally take my throne as legitimate ruler of the realm.* | has Colonial Administration<br>is an independent ruler<br>is not a tributary | *none visible* | **May our reign last a thousand years!**<ul><li>ruler and all vassals change government to Feudal</li><li>titular colonial titles are destroyed</li></ul> | `vk_flavor.2` |
## Country-unique events
These flavor events relate to particular countries. Some of them are triggered by country-unique decisions.
### United Kingdom
#### Southeast Asia event chain
| Name/Desc | Trigger | Immediate Effects | Options | ID |
| --- | --- | --- | --- | --- |
| **End of the British Occupation**<br>*With the victory of the Sixth Coalition in Europe, the throne of the Netherlands has been restored, and the British are handing the colony of the East Indies back to the Dutch government.* | is the Dutch East Indies<br>Napoleon loses the Coalition War | *none visible* | **And the Dutch are here to stay!**<ul><li>All English governors of the East Indies are replaced by Dutch governors</li><li>triggers event `vk_british.2` for the UK</li></ul> | `vk_british.1` |
| **End of the British Occupation**<br>*With the victory of the Sixth Coalition in Europe, the throne of the Netherlands has been restored, and [COLONYNAME] has returned to their control. A slew of fresh administrators joins my court, ready for their next assignment.* | from `vk_british.1` | all former English governors become your courtiers | **How swell!**<ul><li>*no effects*</li></ul> | `vk_british.2` |
#### Decisions
## Special events
These flavor events may fire on multiple specific countries and usually pertain to international event chains. Some of them are triggered by formable country decisions.