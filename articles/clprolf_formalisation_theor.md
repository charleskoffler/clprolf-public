# Formalisation axiomatique d'une topologie logicielle orientée objet et vérification statique des domaines : le modèle Clprolf

Axiomatic Formalization of an Object-Oriented Software Topology and Static Domain Verification: The Clprolf Model

**Version :** v1.4 (Novembre 2026)  
**Domaine principal :** Software Design  
**Domaines secondaires :** Theory of computation — Logic and verification *(Logique et vérification formelle)* ; Software notations and tools — Domain-specific languages *(Langages dédiés / EDSL)*  
**Mots-clés :** Software Topology, Architectural Verification, Domain Invariance, First-Order Logic, Axiomatic Formalization, Static Analysis, Embedded DSL (EDSL), Domain-Driven Design (DDD), ArchUnit, Clprolf

---

## Résumé

Cet article présente la formalisation axiomatique en logique du premier ordre du cadre architectural **Clprolf** (*Clear PROgramming Language and Framework*), un DSL embarqué léger conçu pour les langages orientés objet (Java et C# .NET) et vérifié statiquement via ArchUnit et ArchUnitNET. Clprolf établit une séparation stricte entre les composants de logique métier/conceptuelle (`@ClAgent`, `@ClSystem`) et les services d'exécution technique (`@ClWorker`), tout en imposant la conservation du domaine conceptuel le long des hiérarchies d'héritage. Le modèle formel définit deux espaces duals : le Monde Concret des composants exécutables ($\mathcal{C}$) et le Monde Abstrait des contrats ($\mathcal{I}$), structuré sous forme de graphe orienté acyclique (DAG) distinguant les interfaces de famille (`@ClFamily`) des capacités transverses (`@ClTrait`). À travers une fonction d'ancrage asymétrique dite *Miroir*, nous démontrons plusieurs propriétés structurelles clés — notamment le plongement des graphes d'héritage, l'étanchéité des domaines métiers en présence d'héritage multiple et la neutralité sémantique du polymorphisme d'interfaces sur les composants d'exécution. Enfin, le papier explicite la frontière entre les invariants indécidables au sens de Turing (équivalence sémantique, appartenance domaniale) et leur approximation décidable par vérification statique en ingénierie logicielle.

## Abstract

This paper presents an axiomatic formalization in first-order logic of the **Clprolf** (*Clear PROgramming Language and Framework*) architectural framework, a lightweight embedded DSL designed for object-oriented languages (Java and C# .NET) and statically enforced via ArchUnit and ArchUnitNET. Clprolf establishes a strict separation between business/conceptual components (`@ClAgent`, `@ClSystem`) and technical execution services (`@ClWorker`), while enforcing conceptual domain preservation across inheritance hierarchies. The formal model defines two dual spaces: the Concrete World of executable components ($\mathcal{C}$) and the Abstract World of contracts ($\mathcal{I}$), structured as a Directed Acyclic Graph (DAG) distinguishing family interfaces (`@ClFamily`) from cross-cutting capabilities (`@ClTrait`). Using an asymmetric anchoring relation termed *Mirror*, we prove key structural properties—including inheritance graph embedding, domain confinement under multiple inheritance, and semantic neutrality of interface polymorphism over concrete components. Finally, the paper delineates the boundary between Turing-undecidable domain properties (semantic equivalence, domain membership) and their decidable static approximations in software engineering practice.

---


## I. Introduction

Clprolf (*Clear PROgramming Language and Framework*) est un DSL embarqué (EDSL) léger pour la pédagogie et les applications complexes. Il se présente sous la forme d'annotations (ou d'attributs) et d'un checker statique de conformité sémantique. Le langage hôte est Java ou C# .NET.
Le modèle formel Clprolf modélise la topologie logicielle statique d'une application d'automatisation orientée objet.

**Domaines d'application et positionnement :** Clprolf agit comme une couche intermédiaire entre la programmation orientée objet classique et les architectures logicielles (Architecture Hexagonale, Domain-Driven Design, Clean Architecture). Il est particulièrement adapté aux systèmes complexes, aux applications scientifiques, aux simulations, aux grands chantiers de refactoring ainsi qu'à la pédagogie de la POO et des principes SOLID. L'application reste du pur Java ou C# : les annotations sont non intrusives et vérifiées statiquement lors de la phase de test.

**Illustration minimale (Java) :**

```java
@ClAgent @ClTrait public interface Payable { void pay(); }
@ClAgent @ClFamily public interface OrderService extends Payable { void process(Order order); }
@ClWorker @ClFamily public interface OrderRepository { void save(Order order); }

@ClAgent
public class OrderServiceImpl implements OrderService {
    private final OrderRepository repository; // Injection du miroir technique
    // Logique métier...
}
```

## I.b Portée du Framework et Articulation avec le Modèle Formel

> Le modèle formel de Clprolf définit une topologie théorique complète (incluant les **Parties de l'application $\mathcal{P}_A$**, les **Atomes architecturaux $\mathcal{D}$** et la catégorisation des **Composants Autonomes**). La mise en œuvre pratique dans le framework repose sur la philosophie suivante :
> * **Contrôles focalisés sur le décidable et la valeur ajoutée :** Le checker statique (ArchUnit / ArchUnitNET) vérifie les contraintes fondamentales et décidables du modèle (séparation métier/technique, invariance du domaine par héritage, polarité des interfaces). Il ne cherche pas l'exhaustivité là où elle n'apporte aucun gain de qualité ou d'ingénierie.
> * **Absence de sur-contrainte et de bruit visuel :** Aucun artefact ou annotation supplémentaire (`@ClAtom`, `@ClPart`) n'est imposé dans le code. Les atomes, les composants autonomes au sein des parties et les sous-systèmes émergent naturellement de la structuration standard du projet (injection `@ClAgent` / `@ClWorker` / `@ClSystem`, packages/namespaces).
> * **Adoption progressive et intégration transparente :** Le checker permet une adoption en deux étapes (séparation des classes `@ClAgent`/`@ClWorker`/`@ClSystem` d'abord, puis activation optionnelle du mode strict sur les interfaces `@ClFamily`/`@ClTrait`). Il supporte également les alias de vocabulaire (ex. `@ClDomain`/`@ClInfrastructure`) ainsi que la détection automatique d'annotations natives d'écosystèmes tiers (ex. `@RestController` ou `[ApiController]` reconnus nativement comme `@ClSystem`).
> * **Vérification en temps linéaire et surcoût négligeable en intégration continue (CI) :** Comme ces contrôles reposent strictement sur une inspection locale des annotations de types et des arcs d'héritage plutôt que sur une analyse globale des graphes d'appels ou des flots de données, la vérification s'exécute en temps linéaire $O(|V| + |E|)$ sur le graphe de la hiérarchie des types (où $V$ désigne l'ensemble des classes et interfaces déclarées, et $E$ l'ensemble des arcs d'héritage et d'implémentation). Cela garantit un surcoût négligeable lors de l'exécution au sein des suites de tests unitaires classiques en intégration continue.

Cette frontière garantit une adoption fluide en entreprise et préserve la liberté du développeur, tout en verrouillant 100 % des règles d'architecture indispensables.

---

## I.c Exemple illustratif : régulation thermique domotique

Pour illustrer concrètement la topologie ternaire (`@ClAgent`, `@ClSystem`, `@ClWorker`), la direction des dépendances entre couches et le mécanisme d'ancrage Miroir avant d'en formaliser les axiomes, considérons un sous-système (package) d'automatisation domestique dédié au contrôle du chauffage.

### 1. Le Monde Abstrait ($\mathcal{I}$) : Familles miroirs et « interfaces d'interfaces »

Dans le Monde Abstrait, les contrats sont strictement partitionnés entre identités architecturales (`@ClFamily`) et capacités transverses (`@ClTrait`), qualifiés directement par les annotations de rôle cibles (`@ClAgent`, `@ClSystem`, `@ClWorker`). Un trait ne s'adresse jamais directement aux classes concrètes : il est greffé sur une famille miroir compatible.

```java
// Capacité transverse autorisée uniquement pour les rôles @ClAgent et @ClSystem
@ClTrait @ClAgent @ClSystem
public interface MonitorableTrait {
    String getDiagnosticStatus();
}

// Famille miroir de l'agent métier de régulation (cible @ClAgent)
@ClFamily @ClAgent
public interface ThermostatFamily extends MonitorableTrait {
    void evaluateTargetTemperature(double currentTemp);
}

// Famille miroir de l'actionneur technique de l'agent (cible @ClWorker)
@ClFamily @ClWorker
public interface HeaterActuatorFamily {
    void sendPowerCommand(boolean activate);
}

// Famille miroir de l'agent système de bus matériel (cible @ClSystem)
@ClFamily @ClSystem
public interface HardwareBusSystemFamily extends MonitorableTrait {
    void publishFrame(String topic, String payload);
}

// Famille miroir du worker bas niveau associé à l'atome système (cible @ClWorker)
@ClFamily @ClWorker
public interface SocketDriverFamily {
    void writeRawBytes(byte[] frame);
}

```

### 2. Le Monde Concret ($\mathcal{C}$) : Atome métier et Atome système

Dans le Monde Concret, chaque atome associe un pilote (`@ClAgent` ou `@ClSystem`) à son `@ClWorker` technique associé. Conformément à la hiérarchie topologique de Clprolf, un `@ClSystem` n'appelle jamais un `@ClAgent` métier : ce sont les `@ClWorker` (et d'autres `@ClSystem`) qui sollicitent les `@ClSystem` comme substrat technique.

```java
// --- ATOME SYSTÈME : HardwareBusSystem (@ClSystem) + SocketDriverWorker (@ClWorker) ---

// Worker bas niveau associé à l'atome système (purement opérationnel, sans état fonctionnel)
@ClWorker
public class SocketDriverWorker implements SocketDriverFamily {
    @Override
    public void writeRawBytes(byte[] frame) {
        System.out.println("[SOCKET] Envoi brut de " + frame.length + " octets.");
    }
}

// Agent système gouvernant l'accès au bus matériel (utilisé uniquement par des @ClWorker ou @ClSystem)
@ClSystem
public class HardwareBusSystem implements HardwareBusSystemFamily {
    private final SocketDriverFamily socketDriver; // Délégation vers son worker associé
    private boolean busReady = true;

    public HardwareBusSystem(SocketDriverFamily socketDriver) {
        this.socketDriver = socketDriver;
    }

    @Override
    public void publishFrame(String topic, String payload) {
        if (busReady) {
            socketDriver.writeRawBytes((topic + ":" + payload).getBytes());
        }
    }

    @Override
    public String getDiagnosticStatus() {
        return busReady ? "BUS_READY" : "BUS_DOWN";
    }
}

// --- ATOME MÉTIER : ThermostatAgent (@ClAgent) + MqttHeaterWorker (@ClWorker) ---

// Exécutant technique de l'atome métier : traduit l'ordre métier et s'appuie sur le @ClSystem
@ClWorker
public class MqttHeaterWorker implements HeaterActuatorFamily {
    private final HardwareBusSystemFamily hardwareBus; // Un @ClWorker peut utiliser un @ClSystem

    public MqttHeaterWorker(HardwareBusSystemFamily hardwareBus) {
        this.hardwareBus = hardwareBus;
    }

    @Override
    public void sendPowerCommand(boolean activate) {
        hardwareBus.publishFrame("home/heater/cmd", activate ? "ON" : "OFF");
    }
}

// Agent métier de régulation (porte la décision et l'état fonctionnel du domaine)
@ClAgent
public class ThermostatAgent implements ThermostatFamily {
    private final HeaterActuatorFamily actuator; // Délégation vers son worker miroir
    private final double targetTemp = 20.5;
    private double lastMeasuredTemp = 20.5;

    public ThermostatAgent(HeaterActuatorFamily actuator) {
        this.actuator = actuator;
    }

    @Override
    public void evaluateTargetTemperature(double currentTemp) {
        this.lastMeasuredTemp = currentTemp;
        actuator.sendPowerCommand(currentTemp < targetTemp);
    }

    @Override
    public String getDiagnosticStatus() {
        return "THERMOSTAT_ACTIVE (T=" + lastMeasuredTemp + "°C)";
    }
}

```

### 3. Ce que le checker statique bloque (garantie d'invariance)

Sans aucune règle ad hoc sur les noms de packages, le vérificateur sémantique rejette immédiatement toute violation des invariants topologiques :

* **Erreur 1 (`IllegalSystem`) :** Viole l'**Axiome 2 (section V)**, qui interdit à un composant d'implémenter directement un `@ClTrait` ($\neg \text{ImplementeDirect}(c, t)$) et exige l'ancrage sur une interface `@ClFamily` miroir.


* **Erreur 2 (`IllegalWorker`) :** Viole la définition de `MemePolarite` et l'**Axiome 3 (section V)** (*Miroir de la famille lors de l'implémentation*), car le rôle technique (`@ClWorker`) de la classe ne correspond pas au rôle cible (`@ClAgent`) de la famille `ThermostatFamily`.


* **Erreur 3 (`IllegalWorkerFamily`) :** Viole l'**Axiome 4 (section V)** (*Héritage d'un trait par une interface*), car la famille `IllegalWorkerFamily` de polarité technique (`TargetTech`) étend le trait `MonitorableTrait` qui n'est pas compatible avec le rôle technique ($\neg \text{TargetTech}(t)$).



```java
// ERREUR 1 (Axiome 2 - section V) : Implémentation directe d'un @ClTrait sans passer par une @ClFamily miroir
@ClSystem
public class IllegalSystem implements MonitorableTrait {
    @Override
    public String getDiagnosticStatus() { return "ILLEGAL"; }
}

// ERREUR 2 (MemePolarite & Axiome 3 - section V) : Rupture de polarité (un @ClWorker adopte une famille ciblant @ClAgent)
@ClWorker
public class IllegalWorker implements ThermostatFamily {
    @Override
    public void evaluateTargetTemperature(double currentTemp) { }

    @Override
    public String getDiagnosticStatus() { return "ILLEGAL"; }
}

// ERREUR 3 (Axiome 4 - section V) : Greffe d'un @ClTrait sur une @ClFamily dont le rôle cible est incompatible
@ClFamily @ClWorker
public interface IllegalWorkerFamily extends MonitorableTrait { // MonitorableTrait n'autorise que @ClAgent et @ClSystem
    void executeRawTask();
}

```

## II. Synthèse du Modèle Formel : Clprolf

### 1. L'Espace des Familles et l'Espace des Composants

* **Le Monde Abstrait ($\mathcal{I}$) :** Un espace de contrats, de traits et de familles, autorisant la composition riche et l'héritage multiple (DAG). C'est le lieu de la définition conceptuelle pure.
* **Le Monde Concret ($\mathcal{C}$) :** L'espace des composants exécutables.

### 2. La Fonction Miroir et son Asymétrie

La relation entre les deux mondes est portée par une fonction d'ancrage, dite **Miroir** :

* **Totalité à gauche :** $\forall c \in \mathcal{C}, \quad \exists! f' \in \mathcal{F}, \quad \text{Miroir}(c) = f'$
*(Tout composant concret possède obligatoirement une famille miroir unique).*
* **Partialité à droite :** $\forall f \in \mathcal{F}$, il n'existe pas nécessairement de composant $c$ associé. Mais si un tel composant existe, il est par définition le miroir de cette famille.

### 3. L'Équivalence Sémantique

Pour tout composant $c$ et son miroir $f'$ :


$$c \equiv_{\text{sem}} f' \quad (\text{ou } \mathcal{S}(c) = \mathcal{S}(f'))$$


Le composant et sa famille partagent strictement la même identité sémantique. L'un exécute, l'autre qualifie, mais le sens est rigoureusement unifié.

### 4. Le Confinement du Domaine et l'Héritage Multiple (DAG)

* **Invariance par l'héritage :** Toute relation d'héritage (directe ou au sein du DAG des familles) respecte l'invariant de domaine :

$$\text{HeriteStar}(f_1, f_2) \implies \text{MemeDomaineFamille}(f_1, f_2)$$


* **Universalité :** Même en cas d'héritage multiple, tous les parents d'une famille doivent converger vers le même domaine, garantissant l'étanchéité totale du système.

### 5. L'Interdiction du Boilerplate

Les composants concrets n'implémentent **jamais** directement d'interfaces techniques (pas d'interfaces parasites type `Serializable`). Tout contrat passe exclusivement par la hiérarchie des familles et le mécanisme de miroir.

---

## III. Dictionnaires du système

### 1. Dictionnaire des Ensembles (Univers du Discours)

* **$\mathcal{A}_{\text{aut}}$** : L'ensemble des applications d'automatisation.
* **$\mathcal{H}$** : L'ensemble des travaux humains à automatiser.
* **$\mathcal{G}$** : L'ensemble des buts / objectifs fonctionnels humains.

* **$\mathcal{M}_{\text{global}}$** : L'ensemble universel de tous les domaines métiers possibles pour l'ensemble des travaux $h \in \mathcal{H}$ (ensemble d'ensembles) :

$$\mathcal{M}_{\text{global}} = \{ \mathcal{M}_h \mid h \in \mathcal{H} \}$$
* **$\mathcal{M}_h \in \mathcal{M}_{\text{global}}$** : Le domaine métier transversal spécifique, **unique** et invariant pour un travail humain $h$ donné (il regroupe l'ensemble des règles métiers mobilisées, quel que soit le nombre de départements ou de métiers impliqués).

* **$\mathcal{SE}$** : L'ensemble des supports d'exécution physiques ou organisationnels.
* **$\mathcal{P}(\mathcal{M}_h)$** : L'ensemble des parties de $\mathcal{M}_h$. C'est l'ensemble de tous les sous-domaines $m \subseteq \mathcal{M}_h$ possibles.  $m \in \mathcal{P}(\mathcal{M}_h)$.
* **$\mathcal{P}_{A}$** : L'ensemble des parties / sous-systèmes logiques de l'application $A$. Chaque partie $p \in \mathcal{P}_{A}$ simule $m \in \mathcal{P}(\mathcal{M}_h)$.
* **$\mathcal{P}$** : L'ensemble de toutes les parties / sous-systèmes logiques, toutes applications confondues.
* **$\mathcal{D}$** : L'ensemble des atomes de domaine $d = (c, t)$.
* **$\mathcal{C}$** : L'ensemble des composants formels ($\mathcal{C} = \mathcal{C}_{\text{metier}} \cup \mathcal{C}_{\text{tech}} \cup \mathcal{C}_{\text{syst}}$).
* **$\mathcal{I}$** : L'ensemble des interfaces formelles ($\mathcal{I} = \mathcal{F} \cup \mathcal{T}$), partitionné en l'ensemble des interfaces de famille ($\mathcal{F}$) et l'ensemble des interfaces de trait ($\mathcal{T}$).
* **$\mathcal{C}_{\text{poo}}$** : L'ensemble des classes concrètes (Java / C#).
* **$\mathcal{I}_{\text{poo}}$** : L'ensemble des interfaces POO.
* **$\mathcal{S}_{\text{poo}}$** : L'ensemble des sous-systèmes du framework.
  

> *Note sur le périmètre :* Le modèle formel ci-dessous formalise le noyau strict des composants architecturaux actifs ($\mathcal{C}$) et de leurs contrats ($\mathcal{I}$). Les structures de données passives — telles que les DTO, objets-valeurs (*value objects*), entités métier, événements et exceptions échangés entre les composants — n'agissent ni comme pilotes comportementaux ni comme exécutants techniques ; par conséquent, elles se situent en dehors de $\mathcal{C}$ et ne requièrent pas d'interfaces miroirs `@ClFamily` (et peuvent être annotées avec `@ClFree` lorsqu'elles implémentent des interfaces natives du langage hôte telles que `Serializable` ou `Comparable`). De même, les mécanismes de souplesse du framework — tels que les classes en cours de prototypage (`@ClDraft`), les interfaces libres (`@ClFree`) et les contournements explicites (`@ClBypass`, `@ClInterfaceBypass`) — sont volontairement exclus du noyau axiomatique strict.

---

### 2. Dictionnaire des Prédicats

#### a. Prédicats Atomiques

* $\text{AppAutom}(A)$ : $A \in \mathcal{A}_{\text{aut}}$ est une application d'automatisation.
* $\text{TravailHumain}(h)$ : $h \in \mathcal{H}$ est un travail humain formalisé.
* $\text{ComposantMetier}(c)$ : $c$ est un composant de logique métier pure (`@ClAgent`).
* $\text{ComposantTech}(t)$ : $t$ est un service technique au service d'un agent (`@ClWorker`).
* $\text{AgentSysteme}(s)$ : $s$ est une abstraction système orientée domaine (`@ClSystem`).
* $\text{Composant}(c)$ : $c \in \mathcal{C}$ est un composant formel actif (métier, technique ou système).
* $\text{Atome}(d)$ : $d \in \mathcal{D}$ est un atome architectural indivisible.
* $\text{ButHumain}(G)$ : $G \in \mathcal{G}$ est un but fonctionnel.
* $\text{DomaineMetier}(\mathcal{M})$ : $\mathcal{M} \in \mathcal{M}_{\text{global}}$ est un univers de règles et concepts métiers.
* $\text{SupportExecution}(se)$ : $se \in \mathcal{SE}$ représente le support d'exécution du travail humain.
* $\text{SubsystemPOO}(s)$ : $s \in \mathcal{S}_{\text{poo}}$ est un module / package POO.
* $\text{SupportTech}(t)$ : $t$ est un support technique d'infrastructure.
* $\text{ComposantMetierAutonome}(c)$ : $c$ est un ComposantMetier autonome, qui se trouve dans une partie $p$, et qui n'a pas de ComposantTech combinée dans un atome.
* $\text{ComposantTechAutonome}(c)$ : $c$ est un ComposantTech autonome, qui se trouve dans une partie $p$, et qui n'est pas combiné à un atome.
* $\text{AgentSystemeAutonome}(c)$ : $c$ est un AgentSysteme autonome, qui se trouve dans une partie $p$, et qui n'a pas de ComposantTech combinée dans un atome.

---

#### b. Prédicats de relations

* $\text{Partie}(p, A)$ : $p \in \mathcal{P}$ est un sous-système / module de l'application $A$.
* $\text{Automatise}(A, h)$ : L'application $A$ automatise le travail $h$.
* $\text{Associe}(t, p)$ : Le support $t$ soutient la partie $p$.
* $\text{Simule}(p, m)$ : La partie $p$ simule le sous-domaine métier $m \subseteq \mathcal{M}_h$ (avec $m \in \mathcal{P}(\mathcal{M}_h)$).
* $\text{Contient}(p, d)$ : La partie $p$ contient l'atome $d$.
* $\text{ContientDirect}(p, c)$ : La partie $p$ contient directement le composant $c$ (sans passer par un atome $d$).
* $\text{Combine}(d, c, t)$ : L'atome $d$ lie de manière univoque le composant pilote (métier ou système) $c$ et le composant technique $t$.
* $\text{Poursuit}(h, G)$ : Le travail $h$ vise l'accomplissement du but $G$.
* $\text{APourDomaine}(h, \mathcal{M}_h)$ : Le travail $h$ s'inscrit dans l'unique domaine métier $\mathcal{M}_h$.
* $\text{SAppuieSur}(h, se)$ : Le travail $h$ repose sur le support d'exécution $se$.
* $\text{DelegueA}(t, s)$ : Le composant $t$ délègue son travail bas niveau à l'agent système $s$.
* $\text{HeriteDirectComposant}(c_1, c_2)$ : $c_1$ hérite directement de $c_2$.
* $\text{HeriteStarComposant}(c_1, c_2)$ : Fermeture réflexive-transitive de l'héritage entre composants ($\ge 0$ niveau). On peut donc conserver le MemeDomaine(c_1, c_2), qui est vrai à chaque niveau.
* $\text{MemeDomaine}(c_1, c_2)$ : $c_1$ et $c_2$ appartiennent au même domaine conceptuel. Prédicat non décidable au sens de Turing, et pouvant être remplacé par le test que les composants sont avec la même polarité.
* $\text{Annote}(elem, \alpha)$ : L'élément POO ($elem \in \mathcal{C}_{\text{poo}} \cup \mathcal{I}_{\text{poo}}$) porte l'annotation $\alpha$.
* $\text{Realise}(elem_{\text{poo}}, comp_{\text{formel}})$ : Le code POO concrétise le composant ou l'interface formelle.
* $\text{InjectDepend}(cl_1, cl_2)$ : La classe $cl_1$ injecte une dépendance $cl_2$.
* $\text{ImplementePOO}(cl, int)$ : La classe POO $cl \in \mathcal{C}_{\text{poo}}$ implémente directement l'interface POO $int \in \mathcal{I}_{\text{poo}}$.

---

#### c. Prédicats atomiques des Interfaces

* $\text{Famille}(i)$ : $i \in \mathcal{I}$ est une interface de famille (`@ClFamily`).
* $\text{Trait}(i)$ : $i \in \mathcal{I}$ est une interface de trait/capacité (`@ClTrait`).

---

#### d. Prédicats de relations des interfaces

* $\text{ImplementeDirect}(c, f)$ : Le composant/classe $c$ implémente l'interface $f$.
* $\text{TargetMetier}(i)$ / $\text{TargetTech}(i)$ / $\text{TargetAgentSyst}(i)$ : $i \in \mathcal{I}$. Indique si l'interface $i$ cible/est compatible avec le rôle Métier, Technique ou Système.
* $\text{MemePolarite}(f, c)$ : $f \in \mathcal{I}$, $c \in \mathcal{C}$. Équivalence exacte de polarité/rôle entre la famille $f$ et le composant $c$, et nécessité d'être une famille.
* $\text{EquivSem}(c, f)$ : $c \in \mathcal{C}, f \in \mathcal{I}$. Prédicat booléen primitif (indécidable au sens de Turing) exprimant l'équivalence sémantique entre le composant concret et la famille, tranché par convention ou outillage d'architecture.
* $\text{MiroirDe}(f, c)$ : $f$ est l'interface miroir exacte du composant $c$.
* $\text{HeriteDirect}(i_1, i_2)$ : L'interface $i_1$ étend directement $i_2$.
* $\text{HeriteStar}(i_1, i_2)$ : Fermeture réflexive-transitive de l'héritage d'interfaces.  On peut donc conserver le MemeDomaineFamille(i_1, i_2), qui est vrai à chaque niveau.
* $\text{MemeDomaineFamille}(i_1, i_2)$ : Condition de famille, et conservation du domaine entre deux interfaces. Comme MemeDomaine, mais pour deux interfaces Famille.
* $\text{TypeStatique}(o, f)$ : Variable/objet $o$ manipulé sous le type statique de l'interface $f$.
* $\text{InstanceDe}(o, c)$ : L'objet $o$ est une instance dynamique réelle de la classe $c$.


## IV. Axiomes et théorèmes axés sur les composants

Le premier axiome propose une approche téléologique de l'automatisation.

### Axiome 1 - Applications d'automatisation
$$\forall A \; \Big(\text{AppAutom}(A) \implies \exists h \; \big(\text{TravailHumain}(h) \land \text{Automatise}(A,h) \big) \Big)$$

### Axiome 1b.1 - Le travail humain ($h$)

$$\begin{aligned} \forall h \; \Big( \text{TravailHumain}(h) &\implies \exists G, \exists! \mathcal{M}, \exists! se_h \; \big( \text{ButHumain}(G) \land \text{DomaineMetier}(\mathcal{M}) \land \text{SupportExecution}(se_h) \\ &\land \text{Poursuit}(h, G) \land \text{APourDomaine}(h, \mathcal{M}) \land \text{SAppuieSur}(h, se_h) \big) \Big) \end{aligned}$$

### Axiome 1b.2 - Réciproque du travail humain

$$\begin{aligned} \forall h, G, \mathcal{M}, se_h \; \Big( \big( &\text{ButHumain}(G) \land \text{DomaineMetier}(\mathcal{M}) \land \text{SupportExecution}(se_h) \land \text{Poursuit}(h, G) \\ &\land \text{APourDomaine}(h, \mathcal{M}) \land \text{SAppuieSur}(h, se_h) \big) \implies \text{TravailHumain}(h) \Big) \end{aligned}$$

### Axiome 2 — Décomposition Structurelle en parties

$$\begin{aligned} \forall A, p, h, \mathcal{M} \; \Big( \big( &\text{AppAutom}(A) \land \text{Automatise}(A, h) \land \text{APourDomaine}(h, \mathcal{M}) \land \text{Partie}(p, A) \big) \implies \\ &\exists! m, \exists! t \; \big( m \subseteq \mathcal{M} \land \text{SupportTech}(t) \land \text{Simule}(p, m) \land \text{Associe}(t, p) \big) \Big) \end{aligned}$$

> **Cas des bibliothèques réutilisables :** Une bibliothèque logicielle (fournissant par exemple des structures génériques comme des collections, des agents systèmes ou composants techniques) peut définir des parties dont le sous-domaine métier propre est vide ($m = \emptyset \subseteq \mathcal{M}$), en attente d'être utilisées par les parties métiers d'une future application.

### Axiome 3 - Décomposition atomique des parties et auto-similarité structurelle

$$\begin{aligned} \forall A, p, d \; \Big( &\text{AppAutom}(A) \land \text{Partie}(p, A) \land \text{Atome}(d) \land \text{Contient}(p, d) \implies \\  &\exists! c, \exists! t \; ((\text{ComposantMetier}(c) \lor \text{AgentSysteme}(c)) \land \text{ComposantTech}(t) \land \text{Combine}(d, c, t)) \Big) \end{aligned}$$

### Axiome 3b — Exclusivité du composant pilote par application

Au sein d'une même application $A$, un composant pilote (`ComposantMetier` ou `AgentSysteme`) ne peut définir qu'un seul atome architectural (tout en restant réutilisable dans d'autres applications) :

$$\begin{aligned} \forall A, p_1, p_2, d_1, d_2, c, t_1, t_2 \; &\Big( \big( \text{AppAutom}(A) \land \text{Partie}(p_1, A) \land \text{Partie}(p_2, A) \land \text{Atome}(d_1) \land \text{Atome}(d_2) \land \\ &\text{Contient}(p_1, d_1) \land \text{Contient}(p_2, d_2) \land (\text{ComposantMetier}(c) \lor \text{AgentSysteme}(c)) \land \\ &\text{ComposantTech}(t_1) \land \text{ComposantTech}(t_2) \land \text{Combine}(d_1, c, t_1) \land \text{Combine}(d_2, c, t_2) \big) \implies d_1 = d_2 \Big)\end{aligned}$$

### Axiome 3c — Principe de délégation récursive

Un composant technique peut déléguer à un atome système les tâches de complexité lourde. L'atome système est lui-même défini comme un atome de domaine.

$$\forall t, s \; \Big( \text{ComposantTech}(t) \land \text{DelegueA}(t, s) \implies \exists a, w \; \big( \text{Atome}(s) \land \text{AgentSysteme}(a) \land \text{ComposantTech}(w) \land \text{Combine}(s, a, w) \big) \Big)$$

### Axiome 4 - Unicité de la qualification des composants

$$\begin{aligned} \forall c \; &\Big( \text{Composant}(c) \implies \big(  \text{ComposantMetier}(c) \land \neg \text{ComposantTech}(c) \land \neg \text{AgentSysteme}(c) \big) \lor \\ &\big(  \neg \text{ComposantMetier}(c) \land \text{ComposantTech}(c) \land \neg \text{AgentSysteme}(c) \big) \lor \\ &\big( \neg \text{ComposantMetier}(c) \land \neg \text{ComposantTech}(c) \land \text{AgentSysteme}(c) \big) \Big) \end{aligned}$$

### Axiome 5 - Invariance du domaine par héritage

La relation d'héritage entre deux composants implique l'appartenance au même domaine conceptuel.

$$\forall c, p \; \Big( \big( \text{Composant}(c) \land \text{Composant}(p) \land \text{HeriteDirectComposant}(c, p) \big) \implies \text{MemeDomaine}(c, p) \Big)$$

#### Définition - Composants métiers autonomes

$$\begin{aligned} \forall c \in \mathcal{C}, \quad &\text{ComposantMetierAutonome}(c) \iff \Big[ \text{ComposantMetier}(c) \;\;\land\;\; \big( \exists p \in \mathcal{P}, \; \text{ContientDirect}(p, c) \big) \;\;\land \\ &\big( \forall t \in \mathcal{C}, \forall d \in \mathcal{D}, \; \neg \text{Combine}(d, c, t) \big) \Big] \end{aligned}$$

#### Définition - Composants techniques autonomes

$$\begin{aligned} \forall t \in \mathcal{C}, \quad &\text{ComposantTechAutonome}(t) \iff \Big[ \text{ComposantTech}(t) \;\;\land\;\; \big( \exists p \in \mathcal{P}, \; \text{ContientDirect}(p, t) \big) \;\;\land \\ &\big( \forall c \in \mathcal{C}, \forall d \in \mathcal{D}, \; \neg \text{Combine}(d, c, t) \big) \Big] \end{aligned}$$

#### Définition - Agents systèmes autonomes

$$\begin{aligned} \forall a \in \mathcal{C}, \quad &\text{AgentSystemeAutonome}(a) \iff \Big[ \text{AgentSysteme}(a) \;\;\land\;\; \big( \exists p \in \mathcal{P}, \; \text{ContientDirect}(p, a) \big) \;\;\land \\ &\big( \forall t \in \mathcal{C}, \forall d \in \mathcal{D}, \; \neg \text{Combine}(d, a, t) \big) \Big] \end{aligned}$$

### Axiome COMPS-VERS-CLPROLF

1. **Composant métier (dans un atome)**

$$\forall d, c, t \; \Big( \text{Atome}(d) \land \text{Combine}(d, c, t) \land \text{ComposantMetier}(c) \implies \exists! classe \in \mathcal{C}_{\text{poo}} \; \big( \text{Annote}(classe, @ClAgent) \land \text{Realise}(classe, c) \big) \Big)$$

2. **Composant technique (dans un atome)**

$$\forall d, c, t \; \Big(  \text{Atome}(d) \land \text{Combine}(d, c, t) \land \text{ComposantTech}(t) \implies \exists! classe \in \mathcal{C}_{\text{poo}} \; \big( \text{Annote}(classe, @ClWorker) \land \text{Realise}( classe, t) \big) \Big)$$

3. **Composant système (dans un atome)**

$$\forall d, c, t \; \Big(  \text{Atome}(d) \land \text{Combine}(d, c, t) \land \text{AgentSysteme}(c) \implies \exists! classe \in \mathcal{C}_{\text{poo}} \; \big( \text{Annote}(classe, @ClSystem) \land \text{Realise}( classe, c) \big) \Big)$$

4. **Composants métiers autonomes**

$$\forall c \in \mathcal{C} \Big( \text{ComposantMetierAutonome}(c) \implies \exists! classe \in \mathcal{C}_{poo} \big( \text{Annote}(classe, @ClAgent) \land \text{Realise}(classe, c) \big) \Big)$$

5. **Composants techniques autonomes**

$$\forall c \in \mathcal{C} \Big( \text{ComposantTechAutonome}(c) \implies \exists! classe \in \mathcal{C}_{poo} \big( \text{Annote}(classe, @ClWorker) \land \text{Realise}(classe, c) \big) \Big)$$

6. **Composants systèmes autonomes**

$$\forall c \in \mathcal{C} \Big( \text{AgentSystemeAutonome}(c) \implies \exists! classe \in \mathcal{C}_{poo} \big( \text{Annote}(classe, @ClSystem) \land \text{Realise}(classe, c) \big) \Big)$$

### Axiome ATOMES-VERS-CLPROLF

$$\forall d, c, t, cl_c, cl_t \; \Big( \big( \text{Atome}(d) \land \text{Combine}(d, c, t) \land \text{Realise}(cl_c, c) \land \text{Realise}(cl_t, t) \big) \implies \text{InjectDepend}(cl_c, cl_t) \Big)$$

### Axiome PARTIES-VERS-CLPROLF

$$\forall A, p \; \Big( \text{AppAutom}(A) \land \text{Partie}(p, A) \implies \exists! s \in \mathcal{S}_{\text{poo}} \; \big( \text{SubsystemPOO}(s) \land \text{Realise}(s, p) \big) \Big)$$

### Axiome RECIPR-ATOME-METIER

$$\begin{aligned} \forall cl_c, cl_t \in \mathcal{C}_{\text{poo}} \; &\Big( \big( \text{Annote}(cl_c, \text{@ClAgent}) \land \text{Annote}(cl_t, \text{@ClWorker}) \land \text{InjectDepend}(cl_c, cl_t) \big) \implies \\ &\exists! d, \exists! c, \exists! t \; \big( \text{Atome}(d) \land \text{Combine}(d, c, t) \land \text{ComposantMetier}(c) \land \text{ComposantTech}(t) \land \\ &\text{Realise}(cl_c, c) \land \text{Realise}(cl_t, t) \big) \Big) \end{aligned}$$

### Axiome RECIPR-ATOME-SYSTEME

$$\begin{aligned} \forall cl_c, cl_t \in \mathcal{C}_{\text{poo}} \; &\Big( \big( \text{Annote}(cl_c, \text{@ClSystem}) \land \text{Annote}(cl_t, \text{@ClWorker}) \land \text{InjectDepend}(cl_c, cl_t) \big) \implies \\ &\exists! d, \exists! a, \exists! t \; \big( \text{Atome}(d) \land \text{Combine}(d, a, t) \land \text{AgentSysteme}(a) \land \text{ComposantTech}(t) \land \\ &\text{Realise}(cl_c, a) \land \text{Realise}(cl_t, t) \big) \Big) \end{aligned}$$

> **Note sur `RECIPR-ATOME-METIER` et `RECIPR-ATOME-SYSTEME` :** Ces deux axiomes poussent la formalisation jusqu'à son terme pour montrer qu'une reconstruction univoque de l'atome formel à partir de l'observation du code (`@ClAgent` / `@ClSystem`, `@ClWorker` et injection de dépendance) est théoriquement possible dans un modèle cohérent. Ils relèvent de la complétude de la formalisation et ne correspondent pas à une vérification effectuée par le *checker* statique sur les atomes.
> 

### Axiome RECIPR-COMPOSANT-METIER

$$\forall cl \in \mathcal{C}_{\text{poo}} \; \Big( \text{Annote}(cl, \text{@ClAgent}) \implies \exists! c \; \big( \text{ComposantMetier}(c) \land \text{Realise}(cl, c) \big) \Big)$$

### Axiome RECIPR-COMPOSANT-TECHN

$$\forall cl \in \mathcal{C}_{\text{poo}} \; \Big( \text{Annote}(cl, \text{@ClWorker}) \implies \exists! t \; \big( \text{ComposantTech}(t) \land \text{Realise}(cl, t) \big) \Big)$$

### Axiome RECIPR-COMPOSANT-SYST

$$\forall cl \in \mathcal{C}_{\text{poo}} \; \Big( \text{Annote}(cl, \text{@ClSystem}) \implies \exists! a \; \big( \text{AgentSysteme}(a) \land \text{Realise}(cl, a) \big) \Big)$$

### Axiome RECIPR-SOUS-SYST

$$\forall s \in \mathcal{S}_{\text{poo}} \; \Big( \text{SubsystemPOO}(s) \implies \exists! p, \exists A \; \big( \text{Partie}(p, A) \land \text{Realise}(s, p) \big) \Big)$$

> **Remarque — Émergence topologique des composants et cohérence des axiomes (Section IV)**
> 
> L'ensemble des axiomes de la Section IV forme un système logique cohérent (exempt de contradiction interne et admettant des modèles finis non triviaux) dont la géométrie descendante justifie directement l'existence et la partition des trois rôles de composants de Clprolf :
> 
> **1. Justification topologique des trois rôles de composants (`@ClAgent`, `@ClWorker`, `@ClSystem`)**
> * **La dualité domaine / support engendre le couple `ComposantMetier` – `ComposantTech` (Axiomes 1b, 2 et 3) :** Tout travail automatisé articule deux dimensions orthogonales : la logique d'un domaine métier ($\mathcal{M}_h$) et un support d'exécution ($se_h$). Projetée dans chaque partie $p$ de l'application ($\text{Simule}(p, m)$ face à $\text{Associe}(t, p)$), cette dualité impose au niveau de l'atome $d = (c, t)$ une séparation stricte entre le **pilote métier** (`ComposantMetier`, `@ClAgent`), qui porte les règles et décisions du sous-domaine $m \subseteq \mathcal{M}_h$, et l'**exécutant technique** (`ComposantTech`, `@ClWorker`), qui opère sur le support sans logique métier.
> 
> * **La délégation d'infrastructure engendre l'`AgentSysteme` (Axiomes 2, 3 et 3c) :** L'infrastructure possède elle-même des logiques complexes (protocoles réseau, bus matériels, transactions, stockage) qui ne relèvent pas du domaine métier ($m = \emptyset$ dans l'Axiome 2 pour les bibliothèques et parties purement techniques), mais dépassent le rôle d'un simple exécutant passif. Lorsqu'un `ComposantTech` délègue cette complexité ($\text{DelegueA}(t, s)$, Axiome 3c), l'auto-similarité de la structure atomique (Axiome 3) fait émerger un **atome système** $s = (a, w)$ gouverné par un pilote dédié — l'**`AgentSysteme` (`@ClSystem`)** — qui orchestre la logique d'infrastructure et pilote son propre `ComposantTech` bas niveau $w$.
> 
> * **Partition exclusive et formes autonomes (Axiome 4 et définitions autonomes) :** L'Axiome 4 garantit que ces trois rôles forment une partition disjointe de $\mathcal{C}$, tandis que les définitions autonomes ($\text{ContientDirect}$ sans $\text{Combine}$) autorisent chacun à exister isolément dans une partie $p$ lorsqu'un couplage pilote/exécutant n'est pas requis (par exemple un algorithme métier pur ou un utilitaire technique autonome).
> 
> 
> **2. Consistance et stratification non circulaire du système**
> * **Ancrage téléologique sans rétroaction (Axiomes 1, 1b.1 et 1b.2) :** L'application ($\text{AppAutom}(A)$) s'ancre sur un travail $h$ déterminé par un objectif ($\text{ButHumain}(G)$), un unique domaine ($\exists! \mathcal{M}$) et un unique support ($\exists! se_h$). La réciproque définitionnelle (Axiome 1b.2) ferme cette caractérisation au niveau téléologique sans rétroagir sur les couches logicielles inférieures, écartant tout cycle déductif.
> 
> * **Exclusivité locale, récursivité orientée et invariance par héritage (Axiomes 3b, 3c, 4 et 5) :** L'unicité de l'atome porté par un pilote $c$ est circonscrite à une même application $A$ ($d_1 = d_2$, préservant la réutilisation inter-applications). La délégation $\text{DelegueA}$ descend strictement vers le substrat système sans jamais rebasculer vers un `ComposantMetier`, tandis que l'Axiome 5 verrouille l'invariance du domaine le long des hiérarchies d'héritage ($\text{HeriteDirectComposant} \implies \text{MemeDomaine}$).
> 
> * **Bijection structurelle avec le code POO (`*-VERS-CLPROLF` et `RECIPR-*`) :** Les axiomes directs et réciproques établissent une correspondance bijective ($\exists!$) entre les entités formelles et les artefacts annotés (`@ClAgent`, `@ClWorker`, `@ClSystem`, `SubsystemPOO`), l'exclusivité entre `@ClAgent` et `@ClSystem` empêchant toute ambiguïté lors de la reconstruction d'un atome à partir d'une injection de dépendance.
>

## V. Axiomes et théorèmes sur les interfaces 

### Définitions

$$\text{TargetMetier}(i) \triangleq \begin{cases} \text{PolariteMetier}(i) & \text{si } i \in \mathcal{I} \land \text{Famille}(i) \quad (\text{Famille : polarité exclusive}) \\ \text{EstCompatibleMetier}(i) & \text{si } i \in \mathcal{I} \land \text{Trait}(i) \quad (\text{Trait : compatibilité dépendante du contexte}) \end{cases}$$

$$\text{TargetTech}(i) \triangleq \begin{cases} \text{PolariteTech}(i) & \text{si } i \in \mathcal{I} \land \text{Famille}(i) \quad (\text{Famille : polarité exclusive}) \\ \text{EstCompatibleTech}(i) & \text{si } i \in \mathcal{I} \land \text{Trait}(i) \quad (\text{Trait : compatibilité dépendante du contexte}) \end{cases}$$

$$\text{TargetAgentSyst}(i) \triangleq \begin{cases} \text{PolariteAgentSyst}(i) & \text{si } i \in \mathcal{I} \land \text{Famille}(i) \quad (\text{Famille : polarité exclusive}) \\ \text{EstCompatibleAgentSyst}(i) & \text{si } i \in \mathcal{I} \land \text{Trait}(i) \quad (\text{Trait : compatibilité dépendante du contexte}) \end{cases}$$

$$\begin{aligned} \text{MemePolarite}(f, c) \iff & \text{Famille}(f) \land \Big( \big( \text{ComposantMetier}(c) \iff \text{TargetMetier}(f) \big) \land \\ & \big( \text{ComposantTech}(c) \iff \text{TargetTech}(f) \big) \land \\ & \big( \text{AgentSysteme}(c) \iff \text{TargetAgentSyst}(f) \big) \Big) \end{aligned}$$

$$\text{MiroirDe}(f, c) \iff \big( \text{Famille}(f) \land \text{ImplementeDirect}(c, f) \land \text{MemePolarite}(f, c) \land \text{EquivSem}(c, f) \big)$$

### Axiome 1 - Polarité stricte des familles

$$\begin{aligned} \forall f \in \mathcal{I} \; &\Big( \text{Famille}(f) \implies \big( (\text{TargetMetier}(f) \land \neg \text{TargetTech}(f) \land \neg \text{TargetAgentSyst}(f)) \lor \\ &(\neg \text{TargetMetier}(f) \land \text{TargetTech}(f) \land \neg \text{TargetAgentSyst}(f)) \lor \\ &(\neg \text{TargetMetier}(f) \land \neg \text{TargetTech}(f) \land \text{TargetAgentSyst}(f)) \big) \Big) \end{aligned}$$

### Axiome 2 - Présence de la famille du composant, et interdiction des traits directs

$$\begin{aligned} \forall c \in \mathcal{C} \; &\Big( \Big( \exists! f \in \mathcal{I} \; \big( \text{Famille}(f) \land \text{ImplementeDirect}(c, f) \big) \Big) \land \\ &\Big( \forall t \in \mathcal{I} \; \big( \text{Trait}(t) \implies \neg \text{ImplementeDirect}(c, t) \big) \Big) \Big) \end{aligned}$$

### Axiome 3 - Miroir de la famille lors de l'implémentation

$$\forall c \in \mathcal{C}, \forall f \in \mathcal{I} \quad \Big( \text{Famille}(f) \land \text{ImplementeDirect}(c, f) \implies \text{MiroirDe}(f, c) \Big)$$

### Axiome 4 - Héritage d'un trait par une interface

$$\begin{aligned} \forall i, t \in \mathcal{I} \; &\Big( \text{Trait}(t) \land \text{HeriteDirect}(i, t) \implies \big( (\text{TargetMetier}(i) \implies \text{TargetMetier}(t)) \land \\ &(\text{TargetTech}(i) \implies \text{TargetTech}(t)) \land (\text{TargetAgentSyst}(i) \implies \text{TargetAgentSyst}(t)) \big) \Big) \end{aligned}$$

### Axiome 5 — Héritage des traits

$$\forall t, i \in \mathcal{I} \; \Big( \text{Trait}(t) \land \text{HeriteDirect}(t, i) \implies \text{Trait}(i) \Big)$$

### Axiome 6 - Invariance du domaine lors de l'héritage entre familles

$$\forall f_1, f_2 \in \mathcal{I} \; \Big( \text{HeriteDirect}(f_1, f_2) \land \text{Famille}(f_1) \land \text{Famille}(f_2) \implies \text{MemeDomaineFamille}(f_1, f_2) \Big)$$

### Axiome 6b - Préservation de la polarité lors de l'héritage entre familles

$$\begin{aligned} \forall f_1, f_2 \in \mathcal{I} \; &\Big( \text{HeriteDirect}(f_1, f_2) \land \text{Famille}(f_1) \land \text{Famille}(f_2) \implies \\ &\big( (\text{TargetMetier}(f_1) \iff \text{TargetMetier}(f_2)) \land (\text{TargetTech}(f_1) \iff \text{TargetTech}(f_2)) \land \\ & (\text{TargetAgentSyst}(f_1) \iff \text{TargetAgentSyst}(f_2)) \big) \Big) \end{aligned}$$

### Axiome 7 - Transmission de l'héritage direct à la famille miroir

$$\begin{aligned} \forall c, p \in \mathcal{C}, &\forall f_c, f_p \in \mathcal{I} \; \Big( \big( \text{HeriteDirectComposant}(c, p) \land \text{Famille}(f_c) \land \text{Famille}(f_p) \land \text{MiroirDe}(f_c, c) \land \\&\text{MiroirDe}(f_p, p) \big) \implies \text{HeriteDirect}(f_c, f_p) \Big) \end{aligned}$$

### Axiome INTERFS-VERS-CLPROLF

1. **Interface de Famille**

$$\forall f \in \mathcal{I} \; \Big( \text{Famille}(f) \implies \exists! interfacePoo \in \mathcal{I}_{\text{poo}} \; \big( \text{Annote}(interfacePoo, @ClFamily) \land \text{Realise}(interfacePoo, f) \big) \Big)$$

2. **Interface de Trait**

$$\forall t \in \mathcal{I} \; \Big( \text{Trait}(t) \implies \exists! interfacePoo \in \mathcal{I}_{\text{poo}} \; \big( \text{Annote}(interfacePoo, @ClTrait) \land \text{Realise}(interfacePoo, t) \big) \Big)$$

### Axiome RECIPR-INTERF-FAM

$$\forall int \in \mathcal{I}_{\text{poo}} \; \Big( \text{Annote}(int, \text{@ClFamily}) \implies \exists! f \in \mathcal{I} \; \big( \text{Famille}(f) \land \text{Realise}(int, f) \big) \Big)$$

### Axiome RECIPR-INTERF-TRAIT

$$\forall int \in \mathcal{I}_{\text{poo}} \; \Big( \text{Annote}(int, \text{@ClTrait}) \implies \exists! t \in \mathcal{I} \; \big( \text{Trait}(t) \land \text{Realise}(int, t) \big) \Big)$$


### Lemmes de structuration et de plongement


#### Lemme 1 — Clôture et propagation des traits

Pour toute famille $f$ et tout trait $t$, si $f$ hérite de $t$ (directement ou par transitivité), alors la polarité / cible du trait $t$ est nécessairement compatible avec la polarité de la famille $f$.

$$\begin{aligned} \forall f, t \in \mathcal{I} \; &\Big( \text{Famille}(f) \land \text{Trait}(t) \land \text{HeriteStar}(f, t) \implies \big( \text{TargetMetier}(f) \implies \text{TargetMetier}(t) \big) \land \\  &\big( \text{TargetTech}(f) \implies \text{TargetTech}(t) \big) \land \big( \text{TargetAgentSyst}(f) \implies \text{TargetAgentSyst}(t) \big) \Big) \end{aligned}$$

*Preuve déductive (Récurrence structurelle sur la longueur du chemin $k \ge 1$, puisque $f \neq t$ par disjonction des familles et des traits ; en notant $\text{Target}(x)$ de manière générique pour chacun des prédicats $\text{TargetMetier}(x)$, $\text{TargetTech}(x)$ et $\text{TargetAgentSyst}(x)$) :*

$$\begin{array}{rll} 1. & \text{Famille}(f) \land \text{Trait}(t) \land \text{HeriteStar}(f, t) & \text{[Hypothèse]} \\ 2. & \text{Cas de base } (k=1) : \text{HeriteDirect}(f, t) \implies \big(\text{Target}(f) \implies \text{Target}(t)\big) & \text{[Application directe de l'Axiome 4]} \\ 3. & \text{Pas récursif } (k+1) : \exists i \in \mathcal{I} \; \big(\text{HeriteStar}(f, i) \land \text{HeriteDirect}(i, t)\big) & \text{[Décomposition de la chaîne d'interfaces]} \\ 4. & \text{Trait}(i) \lor \text{Famille}(i) & \text{[Partition de } \mathcal{I} \text{ en traits et familles]} \\ 5. & \text{Target}(f) \implies \text{Target}(i) & \text{[Hypothèse de récurr. si Trait(i) ; Axiomes 5 et 6b si Famille(i)]} \\ 6. & \text{HeriteDirect}(i, t) \implies \big(\text{Target}(i) \implies \text{Target}(t)\big) & \text{[Axiome 4 appliqué sur } i \to t \text{]} \\ 7. & \text{Target}(f) \implies \text{Target}(t) & \text{[Transitivité de l'implication]} \\ \hline \therefore & \text{HeriteStar}(f, t) \implies \big( \text{TargetMetier}(f) \implies \text{TargetMetier}(t) \big) \land \dots & \blacksquare \end{array}$$

**Remarque (Stratification en deux phases des chemins d'une famille vers un trait).** Comme l'**Axiome 5** interdit aux traits d'hériter de familles, un chemin d'héritage partant d'une famille $f$ vers un trait $t$ ne peut jamais entrelacer des familles et des traits (des motifs tels que $f \to t' \to f'$ sont impossibles). Tout chemin dans $\text{HeriteStar}(f, t)$ est donc strictement stratifié en deux phases contiguës :

$$
\underbrace{f = f_1 \longrightarrow \dots \longrightarrow f_r}_{\text{Préfixe pur de familles } (\mathcal{F})} \longrightarrow \underbrace{t_1 \longrightarrow \dots \longrightarrow t_m = t}_{\text{Suffixe pur de traits } (\mathcal{T})} \qquad (r \ge 1, \; m \ge 1)
$$

Cela explique l'étape 5 de la récurrence : chaque fois que le prédécesseur immédiat $i$ de $t$ est encore une famille ($r \ge 2$), l'**Axiome 5** garantit que chaque nœud de la sous-chaîne $f \to \dots \to i$ est également une famille, ce qui permet à l'**Axiome 6b** de préserver la polarité cible étape par étape sur tout le préfixe de familles avant que l'**Axiome 4** ne régisse la transition vers les traits.

---

#### Lemme 2 — Plongement des graphes de même domaine conceptuel, des composants vers les familles

Pour tous composants liés par une relation d'héritage transitif, leurs interfaces familles miroirs existent de manière unique et préservent exactement cette même relation d'héritage transitif. Le graphe des composants appartenant au même domaine conceptuel s'inscrit au sein du graphe des familles miroirs du même domaine.

$$\begin{aligned} \forall c_1, c_2 \in \mathcal{C} \; &\Big( \text{HeriteStarComposant}(c_1, c_2) \implies \exists! f_1, \exists! f_2 \in \mathcal{I} \; \big( \text{Famille}(f_1) \land \text{Famille}(f_2) \land \\ &\text{MiroirDe}(f_1, c_1) \land \text{MiroirDe}(f_2, c_2) \land \text{HeriteStar}(f_1, f_2) \big) \Big) \end{aligned}$$

*Preuve déductive :*

$$\begin{aligned} \begin{array}{rll} 1. & \text{HeriteStarComposant}(c_1, c_2) & \text{[Hypothèse : relation d'héritage transitif dans } \mathcal{C} \text{]} \\  2. & \exists! f_1, \exists! f_2 \in \mathcal{I} \quad \text{Famille}(f_1) \land \text{Famille}(f_2) \land & \\ & \quad \text{MiroirDe}(f_1, c_1) \land \text{MiroirDe}(f_2, c_2) & \text{[Axiomes 2 et 3 (Section V) — Ancrage miroir unique]} \\  3. & \text{Cas de base } (k=0) : c_1 = c_2 \implies f_1 = f_2 \implies \text{HeriteStar}(f_1, f_1) & \text{[Unicité du miroir et réflexivité de l'héritage]} \\  4. & \text{Pas récursif } (k+1) : \exists p \in \mathcal{C} \; \big(\text{HeriteStarComposant}(c_1, p) \land & \\ & \quad \text{HeriteDirectComposant}(p, c_2)\big) & \text{[Décomposition de la chaîne d'héritage dans } \mathcal{C} \text{]} \\  5. & \exists! f_p \in \mathcal{I} \quad \text{Famille}(f_p) \land \text{MiroirDe}(f_p, p) & \text{[Axiomes 2 et 3 (Section V) — Ancrage miroir unique]} \\  6. & \text{HeriteStar}(f_1, f_p) & \text{[Hypothèse de récurrence]} \\  7. & \text{HeriteDirect}(f_p, f_2) & \text{[Axiome 7 (Section V) — Propagation de l'héritage direct]} \\  8. & \text{HeriteStar}(f_1, f_2) & \text{[Transitivité de l'héritage dans } \mathcal{I} \text{]} \\  \hline \therefore & \exists! f_1, \exists! f_2 \in \mathcal{I} \; \big( \text{Famille}(f_1) \land \text{Famille}(f_2) \land & \\ & \quad \text{MiroirDe}(f_1, c_1) \land \text{MiroirDe}(f_2, c_2) \land \text{HeriteStar}(f_1, f_2) \big) & \blacksquare \end{array} \end{aligned}$$

---

**Lemme 3 (Projection du typage statique à travers les miroirs).**

Pour tout objet $o$ manipulé sous un type statique de famille $f$, la famille $f$ appartient nécessairement au cône d'héritage ascendant ($\text{HeriteStar}$) de l'unique famille miroir $f'$ associée au composant concret $c$ de $o$.

$$\begin{aligned} \forall o \in \mathcal{O}, \forall f \in \mathcal{I} \; \Big( \text{TypeStatique}(o, f) \land \text{Famille}(f) \implies \exists! c \in \mathcal{C}, \exists! f' \in \mathcal{I} \; \Big( & \text{InstanceDe}(o, c) \land \text{Famille}(f') \land \\ & \text{MiroirDe}(f', c) \land \text{HeriteStar}(f', f) \Big) \Big) \end{aligned}$$

**Démonstration.** Nous procédons directement à partir des axiomes de Clprolf en établissant d'abord l'unique composant concret $c$ et l'unique famille miroir $f'$, puis en effectuant une disjonction de cas sur la nature structurelle de $f$ et sa relation avec $c$ :

1. **Hypothèses et existence/unicité de $c$ et $f'$ :** Supposons que $\text{TypeStatique}(o, f)$ et $\text{Famille}(f)$ soient vérifiés pour un objet $o \in \mathcal{O}$ et une famille $f \in \mathcal{I}$. Tout objet à l'exécution $o \in \mathcal{O}$ est instancié à partir d'un unique composant concret $c \in \mathcal{C}$ ($\text{InstanceDe}(o, c)$). Par l'**Axiome 2**, $c$ hérite directement d'une seule famille — son unique famille miroir $f' \in \mathcal{I}$ satisfaisant $\text{Famille}(f')$ et $\text{MiroirDe}(f', c)$ — et d'aucun trait. Il reste à montrer que $\text{HeriteStar}(f', f)$.
2. **Première disjonction de cas (tiers exclu sur l'existence d'un composant miroir pour $f$) :**
  - *Cas 1 :* $\exists c_2 \in \mathcal{C},\ \text{MiroirDe}(f, c_2)$ ($f$ est la famille miroir d'un composant concret $c_2$).
  - *Cas 2 :* $\neg \exists c_2 \in \mathcal{C},\ \text{MiroirDe}(f, c_2)$ ($f$ est une famille purement abstraite sans composant miroir).
3. **Cas 1 ($\exists c_2 \in \mathcal{C},\ \text{MiroirDe}(f, c_2)$) :** Nous appliquons une seconde disjonction de cas par le principe du tiers exclu selon que $c$ hérite concrètement de $c_2$ dans $\mathcal{C}$ ou non :
  - **Sous-cas 1a ($\text{HeriteStarComposant}(c, c_2)$) :** Ici, $c$ hérite transitivement de $c_2$ dans l'arbre des composants concrets $\mathcal{C}$. Puisque $\text{MiroirDe}(f', c)$ et $\text{MiroirDe}(f, c_2)$, l'application du **Lemme 2** (plongement de $\mathcal{C}$ dans le graphe des familles sur $\mathcal{I}$) projette directement ce chemin d'héritage concret sur les familles :

    $$
    \text{HeriteStar}(f', f)
    $$

  - **Sous-cas 1b ($\neg \text{HeriteStarComposant}(c, c_2)$) :** Ici, $c$ n'hérite *pas* concrètement de $c_2$ dans $\mathcal{C}$, de sorte que $\text{TypeStatique}(o, f)$ ne peut pas provenir de l'héritage des composants concrets vers $c_2$. Par conséquent, le lien de sous-typage vers $f$ doit entrer dans $\mathcal{I}$ via un certain contrat $f_0 \in \mathcal{I}$ directement hérité par $c$ ou par un ancêtre concret $c_1 \in \mathcal{C}$ ($\text{HeriteStarComposant}(c, c_1)$) tel que $\text{HeriteStar}(f_0, f)$. Par l'**Axiome 2** (aucun héritage de trait, et une unique famille miroir directement héritée), $f_0$ est soit $f'$ lui-même (lorsque $c_1 = c$), soit la famille miroir de $c_1$ — auquel cas le **Lemme 2** donne $\text{HeriteStar}(f', f_0)$. Par transitivité, on obtient immédiatement :

    $$
    \text{HeriteStar}(f', f)
    $$

4. **Cas 2 ($\neg \exists c_2 \in \mathcal{C},\ \text{MiroirDe}(f, c_2)$) :** Ici, $f$ n'a pas de composant miroir dans $\mathcal{C}$, de sorte que $\text{TypeStatique}(o, f)$ entre à nouveau dans $\mathcal{I}$ par un certain contrat $f_0 \in \mathcal{I}$ directement hérité par $c$ ou par un ancêtre concret $c_1 \in \mathcal{C}$ ($\text{HeriteStarComposant}(c, c_1)$) avec $\text{HeriteStar}(f_0, f)$. Par l'**Axiome 2** et le **Lemme 2**, $f_0$ est soit $f'$ (si $c_1 = c$), soit une famille miroir ancêtre satisfaisant $\text{HeriteStar}(f', f_0)$, et par transitivité :

    $$
    \text{HeriteStar}(f', f)
    $$

5. **Conclusion :** Puisque le Sous-cas 1a, le Sous-cas 1b et le Cas 2 épuisent toutes les possibilités logiques et que chacun conduit à $\text{HeriteStar}(f', f)$, le couple unique $(c, f')$ satisfait inconditionnellement les quatre conjonctions. $\blacksquare$

**Remarque (Démêlage des chemins de sous-typage de la POO).** Dans les langages orientés objet traditionnels (tels que Java ou C#), le polymorphisme de sous-typage vers une interface $f$ résulte de deux mécanismes enchevêtrés : l'héritage concret de classes (hériter d'une super-classe qui implémente directement ou indirectement $f$) et l'héritage abstrait d'interfaces (implémenter une interface ou un trait qui étend $f$). Autoriser les classes concrètes à implémenter des interfaces ou des traits arbitraires à n'importe quel niveau brouille la frontière entre la hiérarchie d'implémentation et la hiérarchie des contrats. Clprolf élimine cet enchevêtrement via l'**Axiome 2**, qui interdit aux composants d'hériter de traits et restreint chaque composant $c$ à hériter d'une seule famille — son unique famille miroir $f'$. Par conséquent, la démonstration du Lemme 3 isole proprement les deux mécanismes : le **Sous-cas 1a** rend compte du sous-typage soutenu par l'héritage des composants concrets (projeté par le **Lemme 2**), tandis que le **Sous-cas 1b** et le **Cas 2** rendent compte du sous-typage pur au niveau des contrats au sein de $\mathcal{I}$ (imposé par l'**Axiome 2**).

6. **Exemple (Héritage multiple de familles sans héritage de composants concrets).** Considérons un domaine équin où le graphe des familles $\mathcal{F}$ définit `Horse` (miroir de `HorseImpl`), `Donkey` (miroir de `DonkeyImpl`) et `Mule` (miroir de `MuleImpl`). Dans $\mathcal{F}$, `Mule` combine les deux contrats par héritage multiple :

$$
\text{HeriteStar}(\text{Mule}, \text{Horse}) \quad \text{et} \quad \text{HeriteStar}(\text{Mule}, \text{Donkey})
$$

Dans l'arbre des composants concrets $\mathcal{C}$, en revanche, l'héritage simple est préservé : `MuleImpl` hérite uniquement de `AnimalImpl` et *non* de `DonkeyImpl` (c'est-à-dire que $\text{HeriteStarComposant}(\text{MuleImpl}, \text{DonkeyImpl})$ est faux).

Supposons qu'une opération attende un paramètre de type statique $f = \text{Donkey}$ et reçoive une instance $o$ de $c = \text{MuleImpl}$ (dont le miroir est $f' = \text{Mule}$). Bien que $f = \text{Donkey}$ possède un composant miroir concret $c_2 = \text{DonkeyImpl}$ (Cas 1 du Lemme 3), la démonstration évite tout raccourci invalide via $\text{HeriteStarComposant}(c, c_2)$ : elle traverse l'unique miroir $f' = \text{Mule}$ de $c = \text{MuleImpl}$ via l'Axiome 2 et conclut directement $\text{HeriteStar}(\text{Mule}, \text{Donkey})$.

---

**Lemme 4 (Confinement hiérarchique des traits).**

Pour tout objet $o$ manipulé sous un type statique de trait $t$, le trait $t$ est nécessairement hérité par au moins une famille $f$ ($\text{HeriteStar}(f, t)$) appartenant au cône d'héritage ascendant ($\text{HeriteStar}(f', f)$) de l'unique famille miroir $f'$ associée au composant concret $c$ de $o$.

$$\begin{aligned} \forall o \in \mathcal{O}, \forall t \in \mathcal{I} \; \Big( \text{TypeStatique}(o, t) \land \text{Trait}(t) \implies \exists! c \in \mathcal{C}, \exists! f' \in \mathcal{I}, \exists f \in \mathcal{I} \; \Big( & \text{InstanceDe}(o, c) \land \text{Famille}(f') \land \text{MiroirDe}(f', c) \land \\ & \text{Famille}(f) \land \text{HeriteStar}(f', f) \land \text{HeriteStar}(f, t) \Big) \Big) \end{aligned}$$

**Démonstration.** Nous montrons d'abord que $t$ doit être hérité par l'intermédiaire d'au moins une famille $f$ typant $o$ (via l'**Axiome 2** et l'**Axiome 5**), ce qui ramène le problème à un type statique de famille direct afin que le **Lemme 3** s'applique immédiatement :

1. **Hypothèses :** Supposons que $\text{TypeStatique}(o, t)$ et $\text{Trait}(t)$ soient vérifiés pour un objet à l'exécution $o \in \mathcal{O}$ et un trait $t \in \mathcal{I}$.
2. **Existence d'une famille $f$ typant $o$ et héritant de $t$ (via l'Axiome 2 et l'Axiome 5) :** Par l'**Axiome 2**, aucun composant concret de $\mathcal{C}$ ne peut hériter directement d'un trait ; l'entrée dans le graphe des contrats $\mathcal{I}$ s'effectue exclusivement par les familles. De plus, par l'**Axiome 5**, les traits ne peuvent hériter que d'autres traits, ce qui exclut toute imbrication de familles au-dessus des traits. Par conséquent, par définition du typage statique, $o$ ne peut posséder le type statique de trait $t$ que par l'intermédiaire d'au moins une famille $f \in \mathcal{I}$ ($\text{Famille}(f)$) qui type $o$ et hérite transitivement de $t$ :

$$
\text{Famille}(f) \land \text{TypeStatique}(o, f) \land \text{HeriteStar}(f, t)
$$

3. **Réduction à un type statique de famille direct (via le Lemme 3) :** Tout se ramène ainsi au cas où $o$ est directement manipulé sous le type statique de famille $f$ ($\text{TypeStatique}(o, f) \land \text{Famille}(f)$). L'application directe du **Lemme 3** à $o$ et $f$ fournit immédiatement l'unique composant concret $c \in \mathcal{C}$ et son unique famille miroir $f' \in \mathcal{I}$ tels que :

$$
\text{InstanceDe}(o, c) \land \text{Famille}(f') \land \text{MiroirDe}(f', c) \land \text{HeriteStar}(f', f)
$$

4. **Conclusion :** La combinaison du couple unique $(c, f')$ issu du **Lemme 3** avec la famille $f$ de l'étape 2 établit inconditionnellement les six conjonctions. $\blacksquare$

*Remarque.* Contrairement à $c$ et $f'$, la famille témoin $f$ n'est pas nécessairement unique ($\exists f \in \mathcal{I}$) : alors que chaque composant concret possède une unique famille miroir, un même trait $t$ peut être hérité par plusieurs familles — de sorte que plusieurs familles $f$ dans le cône d'héritage ascendant de $f'$ peuvent satisfaire $\text{TypeStatique}(o, f)$ et $\text{HeriteStar}(f, t)$. Toutefois, d'après le **Lemme 3**, chacune de ces familles témoins $f$ se projette sur exactement le même couple unique $(c, f')$, garantissant une résolution concrète sans ambiguïté.

---

#### Lemme 5 — Propagation du domaine par héritage de composants

La fermeture réflexive-transitive de l'héritage entre composants préserve par transitivité l'appartenance au même domaine conceptuel.

$$\forall c_1, c_2 \in \mathcal{C}, \quad \text{HeriteStarComposant}(c_1, c_2) \implies \text{MemeDomaine}(c_1, c_2)$$

*Démonstration (par induction structurelle sur la chaîne d'héritage direct) :*
Le cas de base ($c_1 = c_2$) est vérifié par réflexivité de $\text{MemeDomaine}$. Pour tout pas d'héritage direct $\text{HeriteDirectComposant}(a, b)$ au sein de $\mathcal{C}$, l'**Axiome 5 (Section IV)** garantit $\text{MemeDomaine}(a, b)$. Par transitivité de la relation d'équivalence de domaine le long de la chaîne $\text{HeriteStarComposant}$, la propriété se propage à l'ensemble du cône d'héritage. $\blacksquare$

---

#### Lemme 6 — Propagation du domaine par héritage de familles et structuration en graphe

De même, l'héritage étendu entre interfaces familles garantit une préservation stricte, pas à pas, du domaine. Il en découle que l'ensemble des familles associées à un même domaine conceptuel forme un graphe orienté (DAG) hiérarchique et strictement confiné.

$$\begin{aligned} \forall f_1, f_2 \in \mathcal{I}, \quad \big( \text{Famille}(f_1) \land \text{Famille}(f_2) \land \text{HeriteStar}(f_1, f_2) \big) \implies \text{MemeDomaineFamille}(f_1, f_2) \end{aligned}$$

*Démonstration :*
Comme l'**Axiome 5** interdit aux traits d'hériter de familles, tout nœud intermédiaire le long d'une chaîne d'héritage de $f_1$ vers $f_2$ est nécessairement une famille. Le résultat découle alors directement de l'**Axiome 6** ($\text{HeriteDirect} \implies \text{MemeDomaineFamille}$) étendu à la fermeture réflexive-transitive $\text{HeriteStar}$ par réflexivité (pour $f_1 = f_2$) et transitivité de $\text{MemeDomaineFamille}$. $\blacksquare$

---

### Théorèmes de polymorphisme et d'ancrage

Alors que les Lemmes 3 et 4 établissent une accessibilité purement topologique dans le graphe d'héritage (localisant la famille miroir $f'$ au-dessus d'une famille statique $f$ ou d'un trait $t$), le Théorème 1 et le Corollaire 1.1 élèvent ces résultats structurels aux niveaux sémantique et territorial — démontrant que l'accès polymorphe préserve à la fois l'équivalence sémantique (`EquivSem`) avec le composant concret et l'invariance du domaine conceptuel (`MemeDomaineFamille`).

#### Théorème 1 — Neutralité sur les composants du polymorphisme de famille

Pour tout objet $o$ typé statiquement par une famille $f$, il existe un unique composant concret $c$ dont $o$ est l'instance directe, et une unique famille miroir $f'$ ancrée à $c$, tels que $f'$ hérite de $f$, appartient au même domaine conceptuel que $f$ et garantit l'équivalence sémantique avec le composant concret $c$.

$$\begin{aligned}
\forall o \in \mathcal{O}, \, f \in \mathcal{I}, \quad & \Big( \text{TypeStatique}(o, f) \land \text{Famille}(f) \Big) \implies \\
 & \exists! c \in \mathcal{C}, \, \exists! f' \in \mathcal{I} \; \Big( \text{InstanceDe}(o, c) \land \text{Famille}(f') \land \text{MiroirDe}(f', c) \land \\
 & \quad \text{EquivSem}(c, f') \land \text{HeriteStar}(f', f) \land \text{MemeDomaineFamille}(f', f) \Big)
\end{aligned}$$

*Preuve déductive :*

$$\begin{aligned}
\begin{array}{rll}
1. & \text{TypeStatique}(o, f) \land \text{Famille}(f) & \text{[Hypothèse : qualification par une interface famille]} \\
2. & \exists! c \in \mathcal{C}, \, \exists! f' \in \mathcal{I} \quad \text{InstanceDe}(o, c) \land \text{Famille}(f') \land & \\
 & \quad \text{MiroirDe}(f', c) \land \text{HeriteStar}(f', f) & \text{[Application directe du Lemme 3]} \\
3. & \text{EquivSem}(c, f') & \text{[Définition de MiroirDe sur } f' \text{]} \\
4. & \text{MemeDomaineFamille}(f', f) & \text{[Lemme 6 sur } \text{HeriteStar}(f', f) \text{]} \\
\hline
\therefore & \exists! c \in \mathcal{C}, \, \exists! f' \in \mathcal{I} \; \Big( \text{InstanceDe}(o, c) \land \text{Famille}(f') \land \text{MiroirDe}(f', c) \land & \\
 & \quad \text{EquivSem}(c, f') \land \text{HeriteStar}(f', f) \land \text{MemeDomaineFamille}(f', f) \Big) & \blacksquare
\end{array}
\end{aligned}$$

---


#### Corollaire 1.1 — Neutralité sur les composants du polymorphisme de trait

Pour tout objet $o$ typé statiquement par un trait $t$, il existe un unique composant concret $c$ dont $o$ est l'instance directe, une unique famille miroir $f'$ ancrée à $c$, et une famille pivot $f$ héritant de $t$, tels que $f'$ garantit l'équivalence sémantique avec $c$, hérite de $f$, appartient au même domaine conceptuel que $f$, et que $f$ possède un rôle cible compatible avec $t$.

$$\begin{aligned}
\forall o \in \mathcal{O}, \, t \in \mathcal{I}, \quad & \Big( \text{TypeStatique}(o, t) \land \text{Trait}(t) \Big) \implies \\
 & \exists! c \in \mathcal{C}, \, \exists! f' \in \mathcal{I}, \, \exists f \in \mathcal{I} \; \Big( \text{InstanceDe}(o, c) \land \text{Famille}(f') \land \text{MiroirDe}(f', c) \land \\
 & \quad \text{EquivSem}(c, f') \land \text{Famille}(f) \land \text{HeriteStar}(f', f) \land \\
 & \quad \text{MemeDomaineFamille}(f', f) \land \text{HeriteStar}(f, t) \land \\
 & \quad \big( \text{TargetMetier}(f) \implies \text{TargetMetier}(t) \big) \land \\
 & \quad \big( \text{TargetTech}(f) \implies \text{TargetTech}(t) \big) \land \\
 & \quad \big( \text{TargetAgentSyst}(f) \implies \text{TargetAgentSyst}(t) \big) \Big)
\end{aligned}$$

*Preuve déductive :*

$$\begin{aligned}
\begin{array}{rll}
1. & \text{TypeStatique}(o, t) \land \text{Trait}(t) & \text{[Hypothèse : qualification par une interface trait]} \\
2. & \exists! c \in \mathcal{C}, \, \exists! f' \in \mathcal{I}, \, \exists f \in \mathcal{I} \quad \text{InstanceDe}(o, c) \land & \\
 & \quad \text{Famille}(f') \land \text{MiroirDe}(f', c) \land \text{Famille}(f) \land & \\
 & \quad \text{HeriteStar}(f', f) \land \text{HeriteStar}(f, t) & \text{[Application directe du Lemme 4]} \\
3. & \text{EquivSem}(c, f') & \text{[Définition de MiroirDe sur } f' \text{]} \\
4. & \text{MemeDomaineFamille}(f', f) & \text{[Lemme 6 sur } \text{HeriteStar}(f', f) \text{]} \\
5. & \big( \text{TargetMetier}(f) \implies \text{TargetMetier}(t) \big) \land & \\
 & \quad \big( \text{TargetTech}(f) \implies \text{TargetTech}(t) \big) \land & \\
 & \quad \big( \text{TargetAgentSyst}(f) \implies \text{TargetAgentSyst}(t) \big) & \text{[Lemme 1 sur } \text{HeriteStar}(f, t) \text{]} \\
\hline
\therefore & \exists! c \in \mathcal{C}, \, \exists! f' \in \mathcal{I}, \, \exists f \in \mathcal{I} \; \Big( \text{InstanceDe}(o, c) \land \text{Famille}(f') \land \text{MiroirDe}(f', c) \land & \\
 & \quad \text{EquivSem}(c, f') \land \text{Famille}(f) \land \text{HeriteStar}(f', f) \land & \\
 & \quad \text{MemeDomaineFamille}(f', f) \land \text{HeriteStar}(f, t) \land & \\
 & \quad \big( \text{TargetMetier}(f) \implies \text{TargetMetier}(t) \big) \land & \\
 & \quad \big( \text{TargetTech}(f) \implies \text{TargetTech}(t) \big) \land & \\
 & \quad \big( \text{TargetAgentSyst}(f) \implies \text{TargetAgentSyst}(t) \big) \Big) & \blacksquare
\end{array}
\end{aligned}$$

---

### Synthèse — Neutralité des interfaces sur les composants

> Le Théorème 1 et le Corollaire 1.1 établissent la conclusion suivante : **le polymorphisme d'interface — qu'il s'exprime à travers des familles ou des traits — ne constitue jamais une trahison sémantique, de domaine ou de rôle architectural du code concret.** Le système formel des composants, des atomes et des parties s'en trouve ainsi préservé.
> 
> 1. **La fidélité sémantique entre interfaces et composants est inviolable :** Le lien d'ancrage (`MiroirDe`) couplé à l'équivalence (`EquivSem`) garantit que le composant d'exécution concrétise rigoureusement le sens qualifié par le contrat.
> 2. **L'invariance de domaine est préservée :** La propagation transitive pas à pas (`HeriteStar` et `HeriteStarComposant`) assure qu'aucune fuite conceptuelle ni hybridation illégitime ne corrompt le territoire métier initial.
> 3. **La préservation des rôles cibles architecturaux est garantie :** Dans le cadre du polymorphisme de trait (Corollaire 1.1), tout trait transverse $t$ est nécessairement médié par une famille pivot $f$ dont le rôle cible (`TargetMetier`, `TargetTech` ou `TargetAgentSyst`) est compatible avec $t$, empêchant toute trahison de rôle à travers les frontières architecturales.

---


#### Théorème 2 — Concrétisation d'une famille (0 ou plusieurs composants)

Pour toute interface de famille $f$, soit il n'existe aucun composant concret dont $f$ est la famille miroir (spécification pure), soit il existe un ou plusieurs composants concrets $c$ dont $f$ est la famille miroir.

$$\begin{aligned} \forall f \in \mathcal{F}, \quad \text{Famille}(f) \implies & \Big( \neg \exists c \in \mathcal{C} \; \text{MiroirDe}(f, c) \Big) \;\lor\; \Big( \exists c \in \mathcal{C} \; \text{MiroirDe}(f, c) \Big) \end{aligned}$$

*Démonstration déductive :*

$$\begin{aligned} \begin{array}{rll} 1. & \text{Famille}(f) & \text{[Hypothèse]} \\  2. & \forall c \in \mathcal{C}, \quad \exists! f'_c \in \mathcal{F} \quad \text{MiroirDe}(f'_c, c) & \text{[Axiomes 2 et 3 — Totalité à gauche du miroir]} \\  3. & \text{Soit } C_f = \{ c \in \mathcal{C} \mid \text{MiroirDe}(f, c) \} & \text{[Ensemble des composants miroirs de } f \text{]} \\  4. & \text{Cas } C_f = \emptyset \implies \neg \exists c \in \mathcal{C} \; \text{MiroirDe}(f, c) & \text{[Spécification pure : 0 composant]} \\  5. & \text{Cas } C_f \neq \emptyset \implies \exists c \in \mathcal{C} \; \text{MiroirDe}(f, c) & \text{[Concrétisation : 1 à } N \text{ composants]} \\  \hline \therefore & \text{Une famille correspond à 0 ou plusieurs composants miroirs} & \blacksquare \end{array} \end{aligned}$$

---


#### Théorème 3 — Structure en DAG et héritage multiple des familles

Le Monde Abstrait $\mathcal{F}$ admet l'héritage multiple : une interface de famille $f \in \mathcal{F}$ peut dériver directement de plusieurs familles parentes distinctes $f_1, \dots, f_k \in \mathcal{F}$ ($k \ge 0$). Cette structure en graphe orienté acyclique (DAG) préserve l'invariance stricte du domaine métier sur chaque branche.

$$\begin{aligned} \forall f \in \mathcal{F}, \quad \text{Famille}(f) \implies & \Big( \exists k \ge 0, \exists f_1, \dots, f_k \in \mathcal{F} \quad \big( \big(\bigwedge_{i=1}^k \text{Famille}(f_i) \land \text{HeriteDirect}(f, f_i)\big) \land \\ & \big(\bigwedge_{i=1}^k \text{MemeDomaineFamille}(f, f_i)\big) \big) \Big) \end{aligned}$$

*Démonstration déductive :*

$$\begin{aligned} \begin{array}{rll} 1. & \text{Famille}(f) & \text{[Hypothèse]} \\  2. & \text{Soient } f_1, \dots, f_k \in \mathcal{F} \text{ telles que } \text{Famille}(f_i) \land \text{HeriteDirect}(f, f_i) & \text{[Parentes directes de } f \text{ dans } \mathcal{F} \text{]} \\  3. & \forall i \in \{1, \dots, k\}, \quad \text{MemeDomaineFamille}(f, f_i) & \text{[Application directe de l'Axiome 6 sur chaque arc]} \\  \hline \therefore & \text{L'héritage multiple dans } \mathcal{F} \text{ conserve le domaine métier sur } \\ &\text{toutes ses branches} & \blacksquare \end{array} \end{aligned}$$

---

#### Théorème 4 — Factorisation et requalification du polymorphisme POO

Pour toute classe POO homogène $cl$ (annotée par `@ClAgent`, `@ClWorker` ou `@ClSystem`) implémentant directement un ensemble d'interfaces POO $\{int_1, \dots, int_k\}$, il existe une fonction de requalification de domaine $\psi : \mathcal{I}_{\text{poo}} \to \mathcal{I}$ (où $\mathcal{I} = \mathcal{F} \cup \mathcal{T}$), un unique composant formel $c \in \mathcal{C}$ et une unique famille miroir pivot $f_{\text{pivot}} \in \mathcal{I}$ tels que :
1. $cl$ concrétise le composant $c \in \mathcal{C}$ ($\text{Realise}(cl, c)$).
2. L'unique famille miroir directe du composant $c$ est $f_{\text{pivot}}$ ($\text{MiroirDe}(f_{\text{pivot}}, c)$).
3. Chaque interface POO $int_j$ est requalifiée par $\psi$ soit en **Famille** ($\text{Famille}(\psi(int_j))$), soit en **Trait** ($\text{Trait}(\psi(int_j))$).
4. $f_{\text{pivot}}$ rassemble et hérite dans le Monde Abstrait $\mathcal{I}$ de l'ensemble des abstractions requalifiées $\psi(int_j)$.
5. Pour toute interface requalifiée en famille ($\text{Famille}(\psi(int_j))$), l'invariance du domaine métier est strictement préservée ($\text{MemeDomaineFamille}(f_{\text{pivot}}, \psi(int_j))$).

$$\begin{aligned}
\forall cl \in \mathcal{C}_{\text{poo}}, \, \forall \{int_1, \dots, int_k\} \subseteq \mathcal{I}_{\text{poo}}, \quad & \Big( \big(\text{Annote}(cl, \text{@ClAgent}) \lor \text{Annote}(cl, \text{@ClWorker}) \lor \text{Annote}(cl, \text{@ClSystem})\big) \;\land \\
 & \quad \big(\bigwedge_{j=1}^k \text{ImplementePoo}(cl, int_j)\big) \Big) \implies \\
 & \exists \psi : \mathcal{I}_{\text{poo}} \to \mathcal{I}, \, \exists! c \in \mathcal{C}, \, \exists! f_{\text{pivot}} \in \mathcal{I} \; \Big( \text{Realise}(cl, c) \;\land\; \text{Famille}(f_{\text{pivot}}) \;\land \\
 & \quad \text{MiroirDe}(f_{\text{pivot}}, c) \;\land\; \big(\bigwedge_{j=1}^k \text{HeriteStar}(f_{\text{pivot}}, \psi(int_j))\big) \;\land \\
 & \quad \big(\bigwedge_{j=1}^k \big(\text{Famille}(\psi(int_j)) \implies \text{MemeDomaineFamille}(f_{\text{pivot}}, \psi(int_j))\big)\big) \Big)
\end{aligned}$$

*Preuve déductive :*

$$\begin{aligned}
\begin{array}{rll}
1. & \big(\text{Annote}(cl, \text{@ClAgent}) \lor \text{Annote}(cl, \text{@ClWorker}) \lor \\ &\text{Annote}(cl, \text{@ClSystem})\big) \land \bigwedge_{j=1}^k \text{ImplementePoo}(cl, int_j) & \text{[Hypothèse : classe POO homogène]} \\
2. & \exists! c \in \mathcal{C} \quad \text{Realise}(cl, c) & \text{[Axiomes converses de composants (Section IV)]} \\
3. & \exists! f_{\text{pivot}} \in \mathcal{I} \quad \text{Famille}(f_{\text{pivot}}) \land \text{MiroirDe}(f_{\text{pivot}}, c) & \text{[Axiomes 2 et 3 (Section V) — Famille miroir unique]} \\
4. & \exists \psi : \mathcal{I}_{\text{poo}} \to \mathcal{I}, \, \forall j \in \{1, \dots, k\}, \quad \text{Realise}(int_j, \psi(int_j)) \land \\ &\big(\text{Famille}(\psi(int_j)) \lor \text{Trait}(\psi(int_j))\big) & \text{[Axiomes converses de Famille/Trait (Section V)]} \\
5. & \forall j \in \{1, \dots, k\}, \quad \text{HeriteStar}(f_{\text{pivot}}, \psi(int_j)) & \text{[Axiomes 2 et 3 (Section V) : aucun trait direct sur } c \text{ ;} \\
   & & \text{tous les contrats réalisés se factorisent via } f_{\text{pivot}} \text{]} \\
6. & \forall j \in \{1, \dots, k\}, \quad \text{Famille}(\psi(int_j)) \implies \\ &\text{MemeDomaineFamille}(f_{\text{pivot}}, \psi(int_j)) & \text{[Lemme 6 sur } \text{HeriteStar}(f_{\text{pivot}}, \psi(int_j)) \text{]} \\
\hline
\therefore & \exists \psi : \mathcal{I}_{\text{poo}} \to \mathcal{I}, \, \exists! c \in \mathcal{C}, \, \exists! f_{\text{pivot}} \in \mathcal{I} \; \Big( \text{Realise}(cl, c) \land \text{Famille}(f_{\text{pivot}}) \land \\ &\text{MiroirDe}(f_{\text{pivot}}, c) \land \quad \big(\bigwedge_{j=1}^k \text{HeriteStar}(f_{\text{pivot}}, \psi(int_j))\big) \land \\ &\big(\bigwedge_{j=1}^k \big(\text{Famille}(\psi(int_j)) \implies \text{MemeDomaineFamille}(f_{\text{pivot}}, \psi(int_j))\big)\big) \Big) & \blacksquare
\end{array}
\end{aligned}$$

---

> **Remarque — Boussole topologique des Mondes Abstrait ($\mathcal{I}$) et Concret ($\mathcal{C}$)**
> 
> **Convention d'orientation :** Dans l'ensemble de ce document, les relations d'héritage ($\text{HeriteDirect}(x, y)$) et d'ancrage ($\text{Miroir}(c, f)$) sont systématiquement orientées **de l'enfant $x$ vers le parent $y$** ($x \to y$, conformément au sens de la généralisation UML). Parcourir un chemin revient donc toujours à progresser des entités les plus spécialisées vers les abstractions les plus générales.
> 
> **1. Le Monde Abstrait ($\mathcal{I} = \mathcal{F} \sqcup \mathcal{T}$) : îlots de familles et canopée des traits**
> 
> Sous l'effet des axiomes précédents, le graphe orienté acyclique $(\mathcal{I}, \text{HeriteDirect})$ s'organise selon une géométrie stratifiée entre **sources** et **puits** :
> 
> * **Les sources (degré entrant nul) et les îlots de familles ($\mathcal{F}$) :** Dans $\mathcal{I}$, les `@ClFamily` les plus spécialisées (dont aucune sous-famille n'hérite) constituent les **sources** des lignées : aucun arc n'y entre, les flèches en partent vers leurs parents. Prises entre elles, les familles forment des composantes connexes hermétiques, strictement mono-domaines et mono-polarités (Axiomes 6 et 6b).
> 
> * **La canopée des traits ($\mathcal{T}$) et les puits (degré sortant nul) :** L'Axiome 5 interdit à un `@ClTrait` d'hériter d'une `@ClFamily`. Les arcs reliant les deux sous-ensembles sont donc strictement unidirectionnels ($\mathcal{F} \to \mathcal{T}$) : un chemin d'héritage peut passer d'une famille vers un trait, mais ne peut jamais revenir d'un trait vers une famille. L'ensemble $\mathcal{T}$ forme ainsi une **zone terminale close** dont les traits maximaux (qui n'héritent d'aucun autre trait) sont des **puits** du graphe : tout chemin d'héritage qui entre dans $\mathcal{T}$ y aboutit sans pouvoir se poursuivre au-delà.
> 
> 
> Les traits opèrent dès lors comme des *interfaces d'interfaces* : situés du côté des puits, ils permettent de fédérer des îlots de domaines distincts tout en contenant la transversalité. Leurs *targets* (polarités) — le plus souvent restreintes à une seule valeur — filtrent strictement les types d'îlots autorisés à s'y connecter, évitant ainsi de mélanger des natures architecturales incompatibles et préservant le cloisonnement global du système.
> 
> **2. Le Monde Concret ($\mathcal{C}$) : îlots d'implémentation et familles sémantiques**
> 
> Ontologiquement séparé du Monde Abstrait, le graphe d'héritage des composants concrets ($\mathcal{C}$) se fragmente en composantes connexes indépendantes : on y trouve **un îlot par implémentation complète d'un type de domaine précis**. Le terme `@ClFamily` traduit directement cette vocation : il ne désigne pas la hiérarchie d'héritage abstraite, mais la **famille d'implémentations** partageant une même sémantique domaniale. Par le plongement de $\mathcal{C}$ dans $\mathcal{F}$ (via l'unique famille miroir de chaque composant, orientée $c \to f$), un même îlot abstrait de familles peut ainsi accueillir plusieurs îlots concrets distincts réalisant cette sémantique commune — variantes métier, adaptateurs techniques ou bouchons de test — tandis que ses familles intermédiaires les plus générales demeurent purement abstraites. Chaque îlot concret s'ancre intégralement à l'intérieur d'un unique îlot de familles et en épouse strictement le domaine et la polarité, sans jamais pouvoir jeter de pont vers un autre domaine ni se raccorder directement aux traits.
> 

## VI. État de l'art et positionnement

Le modèle Clprolf se situe à la convergence de trois courants de recherche et d'ingénierie logicielle : la vérification architecturale statique, les langages et systèmes de types orientés composants ou traits, et la structuration topologique des architectures centrées sur le domaine et l'automatisation.

### 1. Vérification architecturale statique et analyse de dépendances

De nombreux outils et travaux académiques visent à prévenir l'érosion architecturale en vérifiant la conformité du code source vis-à-vis d'une architecture cible. Des approches telles que les matrices de structure de dépendance (DSM) [Sangal et al., 2005], Sonargraph, Lattix, ou plus récemment les bibliothèques de tests architecturaux comme **ArchUnit** (Java) et **ArchUnitNET** (C#) [Gafert, 2017] permettent de formuler des règles sur la structure du code.

Toutefois, l'usage classique de ces outils repose essentiellement sur des **contrôles topologiques de graphes d'appels ou de dépendances entre espaces de noms** (par exemple, interdire à un package `domain` d'importer un package `infrastructure`). Ces vérifications s'appuient sur des conventions de nommage ou de découpage en dossiers ad hoc, dépourvues de sémantique intrinsèque au niveau des types. Clprolf adopte une approche radicalement différente : il n'impose aucun contrôle rigide sur les graphes d'appels entre couches, mais utilise ArchUnit et ArchUnitNET comme de simples moteurs d'exécution pour vérifier un **système de types sémantiques** (au sens des *pluggable type systems* [Bracha, 2004]). L'accent est mis sur la qualification intrinsèque des entités et la conservation de leur domaine le long des hiérarchies d'héritage, laissant aux architectures logicielles de niveau supérieur le soin d'organiser les flux d'exécution.

### 2. Langages architecturaux, traits et rôles en programmation orientée objet

L'intégration de concepts architecturaux directement dans les langages orientés objet a été explorée notamment par **ArchJava** [Aldrich et al., 2002], qui étend Java avec des constructions dédiées (`component`, `port`, `connect`) afin de garantir statiquement l'intégrité des connexions à la compilation. Néanmoins, ArchJava présente deux limites majeures par rapport à Clprolf : d'une part, son concept de `component` reste **purement structurel et agnostique du rôle sémantique** (il ne distingue pas la logique métier pure du support technique ou système) ; d'autre part, il nécessite un compilateur modifié et une syntaxe propriétaire, freinant son adoption industrielle. À l'inverse, Clprolf demeure un EDSL non intrusif fondé sur des annotations standards du langage hôte.

Sur le plan de la structuration des interfaces, Clprolf s'inspire des travaux fondateurs sur les **traits** [Schärli et al., 2003 ; Ducasse et al., 2006] et sur la modélisation des **rôles** en POO [Steimann, 2000], qui permettent une composition horizontale fine des comportements sans les écueils de l'héritage multiple d'état. Clprolf transpose toutefois cette dualité au niveau architectural : il sépare strictement les **familles** (`@ClFamily`, porteuses d'une polarité exclusive et d'une identité domaniale) des **traits** (`@ClTrait`, véritables « interfaces d'interfaces » exprimant des capacités transverses soumises à compatibilité de rôle), tout en interdisant aux composants concrets d'implémenter directement des traits sans transiter par une famille miroir.

### 3. Architectures centrées sur le domaine et topologie atomique de l'automatisation

Sur le plan méthodologique, le *Domain-Driven Design* (DDD) [Evans, 2003], l'*Architecture Hexagonale* [Cockburn, 2005] et la *Clean Architecture* [Martin, 2017] posent le principe fondamental d'isolation du cœur métier vis-à-vis des détails techniques d'infrastructure. Cependant, ces approches demeurent des cadres conceptuels informels : elles ne fournissent ni langage d'annotation unifié entre classes et interfaces, ni preuve formelle que le polymorphisme objet ne compromet pas l'étanchéité des domaines.

Plus fondamentalement, là où ces architectures découpent le logiciel en strates horizontales ou cercles concentriques génériques, Clprolf introduit une **organisation topologique originale** pensée pour les applications d'automatisation orientées objet. Il structure l'application autour de l'**atome architectural** : une unité cohérente associant un pilote (`@ClAgent` pour le domaine métier, ou `@ClSystem` pour les atomes systèmes d'infrastructure) à ses exécutants techniques (`@ClWorker`), l'ensemble s'organisant au sein des parties (sous-systèmes) de l'application.

De même, au niveau macroscopique, les sous-systèmes de Clprolf (incarnés par des packages Java ou namespaces C#) s'alignent naturellement avec la notion de Bounded Context du Domain-Driven Design (DDD), les modules d'un monolithe modulaire ou le périmètre interne d'un microservice. Toutefois, là où ces approches gouvernent le découpage externe des frontières de domaine et des flux entre contextes, Clprolf opère en couche intermédiaire interne : il garantit par vérification statique que l'intérieur même de chaque sous-système demeure structuré en atomes sémantiquement étanches, sans dépendre de simples conventions de nommage.

En agissant comme une **couche intermédiaire** entre la programmation orientée objet classique et les styles architecturaux macroscopiques, Clprolf unifie cette topologie ternaire avec une formalisation rigoureuse : sa relation asymétrique **Miroir** entre le Monde Concret ($\mathcal{C}$) et le Monde Abstrait ($\mathcal{I}$) permet de démontrer déductivement en logique du premier ordre que l'héritage multiple de familles et la composition de traits préservent invariablement la pureté sémantique et domaniale des atomes exécutables.

### Synthèse comparative

| Approche / Outil | Niveau d'abstraction | Typage sémantique des rôles | Vérification de l'héritage & du polymorphisme | Intrusivité dans le langage hôte | Fondement formel |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ArchUnit / ArchUnitNET** | Graphes de dépendances (packages/couches) | Non (conventions de nommage) | Règles ad hoc manuelles | Nulle (tests unitaires) | Aucun (analyse de bytecode) |
| **ArchJava** | Composants, ports et connecteurs | Non (composant structurel unique) | Contrôle des connexions de ports | Élevée (extension de syntaxe & compilateur) | Système de types dédié |
| **Traits (Schärli et al.)** | Réutilisation comportementale fine | Non (agnostique du domaine) | Composition horizontale d'opérations | Intégré au langage (Smalltalk, Scala, Rust...) | Calcul opérationnel / algèbre de traits |
| **DDD / Clean Architecture** | Strates macroscopiques centrées domaine | Conceptuel (informel) | Non formalisé | Nulle (méthodologie) | Informel |
| **Clprolf (ce travail)** | **Couche intermédiaire & topologie atomique (`Agent`–`Worker`–`System`)** | **Oui (`@ClAgent`, `@ClWorker`, `@ClSystem`)** | **Oui (invariance domaniale & ancrage Miroir)** | **Nulle (annotations Java / C# standards)** | **Axiomatique en logique du 1er ordre** |

---

## VII. Discussion et perspectives

### 1. Frontière entre structuration conceptuelle et génération de code par LLM

Clprolf permet de distinguer la structuration conceptuelle de l'implémentation opérationnelle, un enjeu accru par l'usage de grands modèles de langage (LLM) dans le développement logiciel. Même sur des tâches algorithmiques ou techniques, un modèle génératif produit souvent un code peu hiérarchisé et n'introduit pas spontanément de découpage tel qu'un `@ClAgent` intermédiaire ou un `@ClSystem` distinct pour isoler des responsabilités.

En formalisant la structure attendue via des rôles explicites (`@ClAgent`, `@ClSystem`, `@ClWorker`, `@ClFamily` et relations *Miroir*) soumis à vérification statique, le cadre offre un point d'ancrage pour encadrer le code généré automatiquement. La génération peut ainsi se concentrer sur l'implémentation locale — comme le corps de méthodes ou certains `@ClWorker` — tandis que le vérificateur signale les écarts aux contraintes structurelles et d'invariance domaniale définies par le modèle.

---

### 2. Perspectives d'évolution du modèle formel

En cohérence avec son positionnement de **couche intermédiaire** entre la programmation orientée objet et les macro-architectures (DDD, Architecture Hexagonale, Clean Architecture), Clprolf n'a pas vocation à contraindre les graphes d'appels ou les dépendances directionnelles entre rôles (par exemple interdire à un `@ClAgent` de solliciter un `@ClSystem`), ces politiques relevant des architectures logicielles de niveau supérieur. Trois axes d'extension se dégagent néanmoins de cette formalisation :

* **Complémentarité avec les règles de macro-architecture :** Bien que hors du noyau intermédiaire de Clprolf, les qualifications sémantiques (`@ClAgent`, `@ClWorker`, `@ClSystem`) et le découpage en parties ($\mathcal{P}_A$) fournissent un socle naturel sur lequel une macro-architecture peut s'appuyer pour exprimer ses propres règles d'isolation ou de sens des appels.


* **Outillage de diagnostic et lecture topologique :** L'exploitation de la structure en atomes ($\mathcal{D}$), en parties ($\mathcal{P}_A$) et en hiérarchies d'héritage/familles ouvre la voie à des outils d'analyse statique capables de dresser la cartographie d'une application — recenser les agents, workers et systèmes, visualiser les héritages et repérer les atomes complets ou composants isolés.


* **Extension à d'autres langages orientés objet :** Bien qu'ancré aujourd'hui dans Java et C# .NET, le noyau axiomatique de Clprolf est agnostique du langage hôte et peut être transposé à d'autres écosystèmes orientés objet typés statiquement (tels que TypeScript, Kotlin ou Scala).

---

### 3. Réduction du surcoût structurel par l'outillage des IDE modernes (*Extract Interface*)
 
Une critique fréquente adressée aux architectures imposant une séparation systématique entre contrat et implémentation réside dans le coût syntaxique (*boilerplate*) lié à la création d'une interface miroir `@ClFamily` pour chaque composant concret. Dans la pratique de l'ingénierie logicielle contemporaine, ce frein est largement neutralisé par les fonctionnalités natives de refactoring des environnements de développement modernes (tels qu'IntelliJ IDEA, Visual Studio ou VS Code), et plus particulièrement l'action d'extraction d'interface (*Extract Interface*).

Sur le plan du modèle formel, l'opération d'extraction d'interface constitue l'opérateur pratique réalisant la projection de **Miroir** ($\text{Miroir}(c) = f'$) depuis le Monde Concret ($\mathcal{C}$) vers le Monde Abstrait ($\mathcal{I}$). L'IDE automatise la génération syntaxique du contrat et la mise à jour des signatures, tandis que le développeur conserve la maîtrise sémantique en qualifiant la polarité de la famille générée (`@ClAgent`, `@ClWorker` ou `@ClSystem`) et en isolant d'éventuelles capacités transverses vers des `@ClTrait`. L'alliance entre l'automatisation des IDE et la vérification statique en temps linéaire réduit ainsi le coût d'adoption du modèle à un effort négligeable, tout en préservant l'intégralité de ses garanties topologiques.

## Références bibliographiques

* **[Aldrich et al., 2002]** Aldrich, J., Chambers, C., & Notkin, D. (2002). *ArchJava: Connecting software architecture to implementation*. In Proceedings of the 24th International Conference on Software Engineering (ICSE '02), 187–197. ACM.
* **[Bracha, 2004]** Bracha, G. (2004). *Pluggable Type Systems*. In OOPSLA'04 Workshop on Revival of Dynamic Languages.
* **[Cockburn, 2005]** Cockburn, A. (2005). *Hexagonal architecture (Ports and Adapters)*. Alistair in the Hexagone. https://cockburn.us
* **[Ducasse et al., 2006]** Ducasse, S., Nierstrasz, O., Schärli, N., Wuyts, R., & Black, A. P. (2006). *Traits: A mechanism for fine-grained reuse*. ACM Transactions on Programming Languages and Systems (TOPLAS), 28(2), 331–388.
* **[Evans, 2003]** Evans, E. (2003). *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley Professional.
* **[Gafert, 2017]** Gafert, P. (2017). *ArchUnit: Unit test your Java architecture* [Logiciel]. TNG Technology Consulting. https://archunit.org
* **[Martin, 2017]** Martin, R. C. (2017). *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Prentice Hall.
* **[Sangal et al., 2005]** Sangal, N., Jordan, E., Sinha, V., & Jackson, D. (2005). *Using dependency models to manage complex software architecture*. In Proceedings of the 20th Annual ACM SIGPLAN Conference on Object-Oriented Programming, Systems, Languages, and Applications (OOPSLA '05), 167–176.
* **[Schärli et al., 2003]** Schärli, N., Ducasse, S., Nierstrasz, O., & Black, A. P. (2003). *Traits: Composable units of behaviour*. In European Conference on Object-Oriented Programming (ECOOP 2003), LNCS 2743, 248–274. Springer.
* **[Steimann, 2000]** Steimann, F. (2000). *On the representation of roles in object-oriented and conceptual modelling*. Data & Knowledge Engineering, 35(1), 83–106.

## VIII. Implémentation et Ressources

* **Dépôt principal Clprolf (documentation, exemples et code source) :** [https://github.com/charleskoffler/clprolf-public](https://github.com/charleskoffler/clprolf-public)
* **Checker statique Java (basé sur ArchUnit) :** [https://github.com/charleskoffler/clprolf-public/tree/main/clprolf_checker](https://github.com/charleskoffler/clprolf-public/tree/main/clprolf_checker)
* **Checker statique C# .NET (basé sur ArchUnitNET) :** [https://github.com/charleskoffler/clprolf-public/tree/main/Clprolf.ArchUnitNet](https://github.com/charleskoffler/clprolf-public/tree/main/Clprolf.ArchUnitNet)