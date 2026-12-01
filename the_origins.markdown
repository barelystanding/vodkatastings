---
layout: ivt
title: Vodka Origins
permalink: /the_origins/
---
  {%- assign origins = site.data.origins | sort: 'origin' -%}

<p class="table-title">{{  origins | size }} Countries and States of Origin</p>
<table>
<tbody>
  <tr><th class="60_pct">Origin</th><th class="40_pct">Tastings</th></tr>
{%- for origin in origins -%}
  <tr>
	<td>
	<img width="15%" src = "/assets/flags/{{ origin.flag_name }}">&nbsp;&nbsp;
	<a href="/origins/{{ origin.origin | slugify }}.html">{{ origin.origin }}</a>&nbsp;
	{%- if origin.has_won -%}
		{%- for i in (1..origin.has_won) -%}
		<span class="fa fa-star checked"></span>
		{%- endfor -%}
	{%- endif -%}</td>
	<td>{%- for tasting in origin.tastings -%}
		 {{ tasting | replace: '*', '<span class="fa fa-star checked"></span>' }}<br>
	   {%- endfor -%}</td>
  </tr>
{%- endfor -%}
</tbody>
</table>
