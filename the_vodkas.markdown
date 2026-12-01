---
layout: ivt
title: The Vodkas
permalink: /the_vodkas/
---
  {%- assign vodkas = site.data.vodkas | sort: 'vodka' -%}
<p class="table-title">{{ site.data.vodkas | size }} Candidate Vodkas</p>

<table>
  <tr><th class="30_pct">Vodka</th><th class="30_pct">Origin</th><th class="40_pct">Tastings</th></tr>
{%- for vodka in vodkas -%}
<tr>
  <td><a href="/vodkas/{{ vodka.vodka | slugify }}.html">{{ vodka.vodka }}</a>
    {%- if vodka.has_won -%}
      {%- for i in (1..vodka.has_won) -%}
      <span class="fa fa-star checked"></span>
      {%- endfor -%}
    {%- endif -%}
  </td>
  <td>
    <!-- get flag -->
    {% assign origins = site.data.origins | where: "origin", vodka.origin %}
    {% for origin in origins %}
      <img width="15%" src = "/assets/flags/{{ origin.flag_name }}">&nbsp;&nbsp;
    {% endfor %}
    <a href="/origins/{{ vodka.origin | slugify }}.html">{{ vodka.origin }}</a></td>
  <td>
  {%- for year in vodka.tastings -%}
  {%- assign year_size = year | size -%}
  <a href="/tastings/{{ year | replace: '*', '' }}.html">
  {{ year | replace: '*', '<span class="fa fa-star checked"></span>' }}</a><br>
  {%- endfor -%}
  </td>
</tr>
{%- endfor -%}
</table>
