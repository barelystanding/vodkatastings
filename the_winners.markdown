---
layout: ivt
title: The Winners
permalink: /the_winners/
---
  {%- assign winners = site.data.vodkas | where_exp: "item", "item.has_won > 0" -%}
<p class="table-title">{{  winners | size }} Winning Vodkas</p>
<table>
  <tr><th class="30_pct">Vodka</th><th class="30_pct">Origin</th><th class="40_pct">Winning Year(s)</th></tr>
{%- for vodka in winners -%}
<tr>
  <td><a href="/vodkas/{{ vodka.vodka | slugify }}.html">{{ vodka.vodka }}</a>
      {%- for i in (1..vodka.has_won) -%}
      <span class="fa fa-star checked"></span>
      {%- endfor -%}
  </td>
  <td>
    <!-- get flag -->
    {% assign origins = site.data.origins | where: "origin", vodka.origin %}
    {% for origin in origins %}
      <img width="15%" src = "/assets/flags/{{ origin.flag_name }}">&nbsp;&nbsp;
    {% endfor %}
    <a href="/origins/{{ vodka.origin | slugify }}.html">{{ vodka.origin }}</a>
  </td>
  <td>
    {%- for year in vodka.tastings -%}
      {%- assign year_size = year | size -%}
      {%- if year_size > 4 -%}
      <a href="/tastings/{{ year | replace: '*', '' }}.html">{{ year | replace: '*', '' }}</a><br>
      {%- endif -%}
    {%- endfor -%}
  </td>
</tr>
{%- endfor -%}
</table>
