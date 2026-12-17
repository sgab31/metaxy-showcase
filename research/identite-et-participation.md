# Metaxy — identité, participation et confidentialité

Note de conception publique adaptée de la note interne « Identification des participants », révisions des 26 et 27 novembre 2026, et du bilan de mise en production du 3 décembre 2026.

## Intention

Permettre une continuité de participation sans imposer de nom réel ni d'adresse électronique. Distinguer l'identité pseudonyme, le droit de participer, la récupération volontaire d'une identité et la possibilité de contacter une personne.

## Arbitrages documentés

L'identité repose sur une preuve cryptographique locale ; la clé privée ne quitte pas le navigateur. La note d'évolution V4 décrit le rattachement volontaire d'appareils supplémentaires et des possibilités de récupération, sans copie de la clé privée. L'email reste facultatif. Ces choix visent la continuité sans rendre l'identification civile obligatoire.

## Limites

Un pseudonyme n'est pas un anonymat absolu. Une identité technique ne prouve pas l'unicité d'un être humain. Le changement d'appareil ou la perte des moyens de récupération doit être expliqué. L'agrégation des réponses et le masquage des petits effectifs ne garantissent pas à eux seuls la confidentialité : les inférences indirectes doivent être évaluées.

## Participation et publication

La version 5.1.1 documente une découverte neutre et une participation facultative, des publications de tranches d'accord sous conditions, ainsi que des discussions et actions accessibles publiquement. La modération humaine reste centrale.

## Questions ouvertes

Évaluer la compréhension de ces choix, la continuité sur différents appareils, la protection des données et les risques d'abus, puis améliorer l'UX et l'UI. Aucun audit indépendant de sécurité ou de confidentialité n'est revendiqué. La note de novembre est historique ; la conformité de chaque mécanisme avec la version publique actuelle reste à vérifier.

Source : notes de conception et de livraison Metaxy. Cette adaptation omet les paramètres opérationnels et les détails internes de sécurité.

## Architecture fonctionnelle

```mermaid
flowchart LR
  U[Participant] --> N[Découverte neutre]
  U --> P[Participation volontaire]
  P --> I[Identité pseudonyme]
  P --> A[Agrégation sous conditions]
  N --> D[Discussions et actions]
  A --> D
  D --> H[Modération humaine]
```

Le socle documenté utilise Next.js/React et PostgreSQL. La séparation des données d'identité et des données de participation répond à des responsabilités distinctes ; elle ne suffit pas à garantir un anonymat absolu. Les publications de résultats doivent être examinées au regard des risques de réidentification et de comparaison d'agrégats dans le temps.

## Parcours et critères de validation

Découvrir une aspiration sans obligation de se prononcer, participer si on le souhaite, puis explorer des convergences et prolonger une réflexion par une contribution ou une expérimentation. Vérifier la compréhension des conditions de publication, la continuité d'identité et la maîtrise des choix de participation. Le bilan de version rapporte des tests unitaires et SQL ainsi que des scènes de démonstration ; les données fictives ne sont pas des chiffres d'usage réel.

[Découvrir le site public](https://metaxy.groups.id/) — l'expérience utilisateur et l'interface visuelle restent évolutives. Source complémentaire : bilan de livraison 5.1.1, 3 décembre 2026.
