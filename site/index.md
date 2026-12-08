---
layout: default
permalink: /
title: Projet de modification à la constitution du Mess du 9 EG
document_label: Projet de modification à la constitution
---

**Statuts et règlements proposés**

La révision de la constitution du Mess poursuit trois objectifs :

- **Simplifier l’administration du Mess** en allégeant les statuts et règlements et en clarifiant les responsabilités et les pouvoirs du comité.
- **Mettre les textes en conformité** avec les politiques applicables aux mess et à l’administration des biens non publics (BNP).
- **Encadrer les dépenses du Mess**, notamment les cadeaux aux membres, afin qu’elles puissent être effectuées conformément aux règles de financement, d’admissibilité et d’autorisation applicables.

Le projet est soumis à l’adoption de l’assemblée générale et à l’approbation du commandant.

**Ce document de travail ne remplace pas les textes en vigueur.** Les modifications entreront en vigueur après leur adoption et leur approbation, selon les modalités prévues aux statuts.

Consultez les textes proposés avec les onglets ci-dessus ou dans le recueil complet.

## Textes préliminaires

{% for doc in site.data.documents %}
{% if doc.id == 'references' or doc.id == 'avant-propos' %}
- [{{ doc.titre }}]({{ doc.url | relative_url }})
{% endif %}
{% endfor %}

## Partie I — Statuts

- [Consulter les statuts]({{ '/statuts.html' | relative_url }})

## Partie II — Règlements

- [Vue d’ensemble des règlements]({{ '/reglements.html' | relative_url }})

{% for doc in site.data.documents %}
{% assign prefix = doc.id | slice: 0, 1 %}
{% if prefix == 'r' and doc.id != 'references' %}
- [{{ doc.titre }}]({{ doc.url | relative_url }})
{% endif %}
{% endfor %}

## Annexes des responsabilités

{% for doc in site.data.documents %}
{% if doc.id contains 'annexe-' %}
- [{{ doc.titre }}]({{ doc.url | relative_url }})
{% endif %}
{% endfor %}

## Autres consultations

- [Comparatif avec la constitution initiale]({{ '/comparatif.html' | relative_url }}) — texte intégral annoté et PDF.
- [Recueil complet]({{ '/recueil.html' | relative_url }})
- [Texte original transcrit]({{ '/constitution.html' | relative_url }})

<script>
if (location.hash) location.replace({{ '/recueil.html' | relative_url | jsonify }} + location.hash);
</script>
