---
layout: ivt
title: The Tastings
permalink: /the_tastings/
---
<p class="table-title">{{ site.data.tastings | size }} International Vodka Tastings</p>
<table>
  <thead>
  <tr><th style="width: 10%">Year</th><th style="width: 60%">Tasting</th><th>Winner(s)</th></tr>
  </thead>
  <tbody>
{%- for tasting in site.data.tastings -%}
  <tr>
	<td>{{ tasting.tasting }}</td>
    <td><a href="/tastings/{{ tasting.tasting }}.html">{{ tasting.roman_num }}: {{ tasting.theme }}</a></td>
    <td>
      {%- for vodka in tasting.winners -%}
      <a href="/vodkas/{{ vodka | slugify }}.html">{{ vodka }}</a><span class="fa fa-star checked"></span><br>
      {%- endfor -%}
    </td>
  </tr>
{%- endfor -%}
  </tbody>
</table>
