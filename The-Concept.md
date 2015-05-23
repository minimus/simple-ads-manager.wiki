The main object of the plugin is “**Ads Place**“. Each Ads Place is a container for the advertisements and provides the logic of the show and rotation. In addition, one of the parameters of “**Ads Place**“ is “patch ad code” aka "default ad", ie ad to be shown if and only if the logic of ads this Ads Place does not permit to show none of the advertisements contained in this Ads Place. One Ads Place can contain any number of objects “**advertisement**”.

Object “**advertisement**” rigidly attached to his container “**Ads Place**”. Its parameters determine frequency (weight) of displaying and limiting displaying from “show all pages” to “show the articles with ID … ” and show from date to date (the schedule) and etc.

Additional object “**Ads Zone**” is selector developed for increasing the flexibility of displaying ads. This optional object can be useful for conducting advertising campaigns using a large number of promotional materials.

The additional object “**Ads Block**” allows to display the block of advertisements arranged as the grid..