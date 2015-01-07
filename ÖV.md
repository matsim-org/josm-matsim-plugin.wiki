Kai: Die Koordinaten, die in der StopFacility stehen, sind da, wo der Nutzer einsteigt.

Wir wollen zwei Möglichkeiten unterstützen:
*Wir haben den Fahrweg in OSM, und er stimmt auch.
*Wir haben keinen Fahweg in OSM, oder er stimmt nicht / ist nicht konsistent.

Gesetzt ist, dass wir das bestehende TransitSchedule-Format auch editieren können wollen. Die StopFacilities werden "platform"-nodes. Für das linkRef-Attribut der StopFacility gibt es keine naheliegende Art, das ins OSM-Schema zu übersetzen. Dafür denken wir uns eine eigene Relation aus.

Der Rest ist klar: die route-Relation von OSM beinhaltet die Platform-Nodes und die Links für den Fahrweg.