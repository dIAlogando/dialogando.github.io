---
title: Chi siamo
etichetta: Il seminario
---

## Il seminario

[Testo da scrivere: finalità del seminario, perché «permanente», a chi si rivolge.]

## Il nome

[Testo da scrivere: dialogo, IA, *logos*.]

## Gruppo di lavoro

<ul class="gruppo">
{%- for m in site.data.gruppo %}
  <li>
    <span class="relatore-nome">{% if m.link != "" and m.link %}<a href="{{ m.link }}">{{ m.nome }}</a>{% else %}{{ m.nome }}{% endif %}</span>
    <span class="relatore-aff">{{ m.ruolo }}{% if m.affiliazione %} · {{ m.affiliazione }}{% endif %}</span>
    {%- if m.bio != "" and m.bio %}<p>{{ m.bio }}</p>{% endif %}
  </li>
{%- endfor %}
</ul>

## Enti promotori

<ul class="enti">
{%- for e in site.data.enti %}
  <li><img src="{{ e.logo | relative_url }}" alt="" loading="lazy"><span>{% if e.url != "" %}<a href="{{ e.url }}">{{ e.nome }}</a>{% else %}{{ e.nome }}{% endif %}</span></li>
{%- endfor %}
</ul>

## Contatti

Per informazioni: <a href="mailto:{{ site.email }}">{{ site.email }}</a>
