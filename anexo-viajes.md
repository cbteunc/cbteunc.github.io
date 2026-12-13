---
layout: single
permalink: /anexo-viajes
title: "Anexo de viajes"
---
{% assign d = site.data.cbte %}

<p class="cbte-kicker">{{ d.periodo }}</p> {% for t in d.viajes.tablas %} <h2>{{ t.titulo }}</h2> <table class="tabla-canasta"> <thead><tr><th>{{ t.columna }}</th><th class="monto">Costo</th></tr></thead> <tbody> {% for f in t.filas %}<tr><td>{{ f.nombre }}</td><td class="monto">{{ f.costo }}</td></tr> {% endfor %}</tbody> </table> {% endfor %}
