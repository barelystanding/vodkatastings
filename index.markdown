---
layout: index
title: About the International Vodka Tastings
---

*Coming soon...*

{% include display_results_incl.html %}

## {{ page.title | escape }}

The <a href="/the_tastings/"><em>International Vodka Tastings</em></a> have been hosted each year by <a href="/the_hosts/">The Barely Standing Committee</a> since 1991&#42; &mdash; <a href="/tastings/1991.html">La Première Année</a>. Each year five different vodkas are in competition which is **fully blinded:** none of the participants (and not even the hosts) knows which vodka is which. Vodkas are graded for clarity, bouquet, taste, finish, effect and "overall" as shown in the sample ballot below. (There is also an *Out of Competition* vodka each year which serves to demonstrate the process to new invitees.)

*(One can read more about the double-blinding procedure at the  "<a href="/the_protocol/">Vodka Tasting Protocol</a>" page.)*

<img width="60%" src="/assets/img/invite_2025.jpg">
<p><small><em>From the archives: The invitation for <a href="/tastings/2025.html">Vodka Tasting XXXIII</a></em></small></p>

<small>&#42;With the very unfortunate exceptions of two COVID years (2021 and 2022).</small>

## Vodkas in Competition

In the <a href="/the_tastings/">{{ site.data.tastings | size }} Vodka Tastings</a> held to date, the following <a href="/the_vodkas/">{{  site.data.vodkas | size }} vodkas</a> have been in competition (winners marked by a gold star <span class="fa fa-star checked"></span>):

<p class="list-vodkas">
  {%- assign vodkas = site.data.vodkas | sort: 'vodka' -%}
{%- for vodka in vodkas -%}
<a href="/vodkas/{{ vodka.vodka | slugify }}.html">{{ vodka.vodka }}</a>
{%- if vodka.has_won -%}
  {%- for i in (1..vodka.has_won) -%}
  <span class="fa fa-star checked"></span>
  {%- endfor -%}
{%- endif -%}&nbsp; &nbsp;
{%- endfor -%}
</p>

## Vodka Origins

We have tasted vodkas from <a href="/the_origins/">{{ site.data.origins | size }} countries and states</a> (winners again marked by a gold star <span class="fa fa-star checked"></span>):

<p class="list-origins">
 {%- assign origins = site.data.origins | sort: 'origin' -%}
 {%- for origin in origins -%}
 <a href="/origins/{{ origin.origin | slugify }}.html">{{ origin.origin }}</a>&nbsp;
 {%- if origin.has_won -%}
	 {%- for i in (1..origin.has_won) -%}
		 <span class="fa fa-star checked"></span>
	 {%- endfor -%}
 {%- endif -%}&nbsp; &nbsp;
{%- endfor -%}
</p>
