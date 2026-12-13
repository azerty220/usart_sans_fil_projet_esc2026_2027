# Projet de Transmission UART Sans Fil

Projet Système réalisé en troisième année spécialité Electronique et Systèmes de Communication à l'ENSEA : 

> Mise en place d'une communication sans fil USART avec un drône

# Sommaire

1. [Cahier des charges](#cahier-des-charges)
2. [Vue d'ensemble du système émission/réception](#vue-densemble-du-système-émissionréception)
3. [Description de la chaîne d'émission](#description-de-la-chaîne-démission)
   - [Bloc génération de la porteuse et modulation ASK](#bloc-génération-de-la-porteuse-et-modulation-ask)
   - [Bloc amplificateur de puissance et filtrage](#bloc-amplificateur-de-puissance-et-filtrage)
4. [Switch RF et antenne](#switch-rf-et-antenne)
5. [Description de la chaîne de réception](#description-de-la-chaîne-de-réception)
   - [Bloc filtrage et LNA](#bloc-filtrage-et-lna)
   - [Bloc démodulateur](#bloc-démodulateur)
6. [Création du PCB commun](#création-du-pcb-commun)
7. [Résultats et conclusion](#résultats-et-conclusion)

## Cahier des charges

L'objectif de ce projet est de concevoir une chaîne de transmission/réception RF à partir de composants existants. Cet émetteur-récepteur est destiné à la communication avec un drone. Il y a donc une contrainte de place sur au moins une des versions du système.

Contraintes générales :

    Portée du système : 10m
    Durée du projet : 40h
    Budget : 250€

Paramètres de l'USART fourni : 

    Débit : 115 200 baud
    8 bits de données
    1 bit de parité (pair)
    1 bit de stop

## Choix de la fréquence porteuse et de la modulation

Nous avons choisi une porteuse à **868MHz**, ainsi que la modulation **ASK**,    

- Notre choix s'est porté sur la modulation ASK car nous avons pris en compte l'expérience d'un groupe ayant réalisé ce même projet en 2025 avec la modulation BPSK : leur choix avait entraîné de lourdes difficultés, notamment au niveau de la démodulation et de la récupération de la porteuse en phase. Cette dernière nécessitait en effet une PLL sans erreur de phase, alors qu'une PLL est initialement conçue pour minimiser les erreurs de fréquence.    
- En ce qui concerne la fréquence, nous avons choisi de réutiliser les composants des années précédentes afin de réduire les coûts. De plus, opter pour la bande des 2,4 GHz très proche de la bande Wi-Fi nous aurait exposé à de nombreux signaux parasites, qui auraient été difficiles à filtrer.

# Vue d'ensemble du système émission/réception

Voici une description de notre système. Celui-ci s'organise autour d'une chaîne d'émission (composée du modulateur ASK, du PA et du filtrage) et d'une chaîne de réception (composée du filtrage, du LNA et du démodulateur ASK). Pour permettre l'utilisation d'une seule antenne dans les deux modes, les deux chaînes sont reliées par un Switch RF qui permet de passer d'un mode à l'autre. L'ensemble est piloté par un microcontrôleur µC et la porteuse elle est générée par l'oscillateur local :    

![Schéma système](images/Schéma_simplifié_du_projet.png)
Dans un premier temps, nous avons découpé le système par fonctions : chaque binôme s'est vu assigner une tâche spécifique et devait réaliser un premier PCB (2 couches) dédié. Dans un second temps, une fois les tests validés, un PCB unique à 4 couches a été conçu pour regrouper l'ensemble du système.

# Description de la chaîne d'émission

Le rôle principal de la chaîne d'émission, consiste à traiter les données numériques reçues par liaison UART, à générer une porteuse radiofréquence à 868 MHz (stabilisée par un oscillateur local à boucle à verrouillage de phase (PLL)), puis à appliquer une modulation d'amplitude de type ASK (Amplitude Shift Keying). Le signal ainsi modulé traverse ensuite un étage de filtrage avant d'être acheminé vers l'antenne.
    <br>Le développement de cette chaîne d'émission a été structuré autour de plusieurs objectifs clés :
- 1- Garantir l'intégrité et la fiabilité de la transmission des données numériques via l'interface UART.
- 2- Produire un signal porteur RF stable, propre et paramétrable.
- 3- Exécuter une modulation ASK fidèle aux trames de données à transmettre.
- 4- Filtrer efficacement le signal radiofréquence pour respecter les normes en vigueur avant son émission par l'antenne.

## Bloc génération de la porteuse et modulation ASK

Cette partie décrit le fonctionnement des premiers bloc (Modulateur ASK et Oscillateur Local) de la chaîne détaillée précédemment, la génération de la porteuse sera réalisée par le synthétiseur de fréquence à boucle à verrouillage de phase (PLL) l’ADF4350, afin d’avoir une référence de fréquence, ce dernier sera relié à l’oscillateur ECS-TXD-20CSMV-AC-260-AY-TR et enfin pour réaliser la modulation ASK, nous utiliserons un switch RF, l’ADG918BCPZ.
![Schéma PCB ASK Mod](images/ModASK_Schematic_PCB.png)

### 1- interface Nucléo/PCB RF

La communication entre la carte microcontrôleur (Nucleo STM32) et le PCB RF est assurée par plusieurs connecteurs dédiés :
![PCB ASK Mod Connecteurs](images/ModASK_Connecteurs.png)
- Connecteur d'interface SPI (J2) : regroupant les signaux de configuration SCK (horloge de communication), DATA (données de configuration), LE (validation du registre sélectionné) et CE (activation du composant), ainsi que la masse GND, permettant le paramétrage du synthétiseur de fréquence.
- Connecteur de commande (J3) : acheminant le signal de commande UART_RX issu du microcontrôleur vers le modulateur ASK.
- Connecteur d'alimentation (J6) : fournissant les tensions +3.3V, +2V5 (utiles pour alimenter l’ADF4350, ADG918 et l’oscillateur) et la référence de masse GND à la carte.

<br>La configuration du synthétiseur de fréquence ADF4350 (U1) est réalisée via une interface série synchrone de type SPI. Cette interface permet notamment :
- l’écriture des registres de configuration de la PLL
- l’initialisation et la réinitialisation du composant
- la reprogrammation dynamique de la fréquence de sortie.

### 2- Génération de la porteuse

La génération de la porteuse radiofréquence est assurée par le composant ADF4350 (U1) d’Analog Devices. Ce circuit intègre un oscillateur commandé en tension (VCO) interne couvrant une large plage de fréquences, ainsi que l’ensemble des blocs nécessaires à la réalisation d’une PLL fractionnaire ou entière. 
<br>La référence de fréquence (26MHz) est fournie par l’oscillateur à quartz Y1 (ECS-TXD-20CSMV-AC-260-AY-TR) connecté à l’entrée REFIN via le condensateur C24 (capacité bouchon de 1 nF). Dans cette application, l’ADF4350 est configuré pour fournir une porteuse à 868 MHz.

<br>L’ADF4350 est un synthétiseur de fréquence large bande intégrant un VCO interne capable de fonctionner dans une plage allant de 137,5 MHz à 4,4 GHz. Le VCO interne opère dans une plage comprise entre 2,2 GHz et 4,4 GHz, garantissant de bonnes performances en termes de bruit de phase. Pour générer des fréquences plus basses, le composant intègre un diviseur de sortie programmable.
<br>La PLL verrouille le VCO interne autour de 3,472 GHz. Une fois la boucle stabilisée, le signal est divisé par 4 grâce au diviseur de sortie interne, permettant d’obtenir une porteuse stable. Les sorties différentielles (RF_OUT_A+ et RF_OUT_A-) entrent dans un réseau de filtrage et d’adaptation LC composé de L3, L2, L1, C3, C2 et C4 pour délivrer le signal Porteuse_RFC.
![Schéma Balun](images/ModASK_Balun.png)
<br>Pour le balun, les valeurs des inductances et des capacités sont données dans la datasheet du composant ADF4350.

<br>La sortie CPOUT / VTUNE alimente un filtre de boucle externe composé des condensateurs C5, C6, C7 et des résistances R8, R9, dont la tension de sortie pilote directement le VCO. Les valeurs des résistances et des capacités sont calculés à partir de nos contraintes par le logiciel ADIsimPLL donné dans la datasheet, voici la structure du filtre de boucle : 

![Schéma Cpout/Vtune](images/ModASK_Vtune_Cpout.png)
<br>Le courant de la pompe de charge est défini par la résistance R3 (5,1 kΩ) connectée à la broche RSET.
<br>La sortie RF principale différentielle est issue des broches RFOUTA. La référence de fréquence est appliquée sur la broche REFIN. Les différentes alimentations du composant (AVDD, DVDD, SDVDD, VP, VVCO) disposent de condensateurs de découplage posés le plus proche possible de l’entrée que l’ADF4350. Le pad thermique exposé sous le boîtier (EP) est relié au plan de masse afin d’assurer une dissipation thermique correcte et une référence RF propre.

### 3- Modulation ASK
La modulation du signal radiofréquence est réalisée par une modulation de type ASK (Amplitude Shift Keying), consistant à commuter l’amplitude de la porteuse RF en fonction de l’état logique du signal numérique. Dans cette architecture, la modulation ASK est implémentée à l’aide du commutateur RF grand bande ADG918BCPZ (U2), piloté directement par le signal UART_RX issu du microcontrôleur.
![Schéma Switch](images/ModASK_ADG918.png)
<br> Principe de la modulation ASK :
- Bit logique 1 : état CTRL Haut, la porteuse RF est transmise vers la sortie active.
- Bit logique 0 : état CTRL Bas, la porteuse RF est bloquée.
<br><br>Le modulateur (U2) reçoit :
- 1. la Porteuse_RFC à 868,6 MHz sur son port commun RFC ;
- 2. le signal de commande numérique UART_RX appliqué sur la broche CTRL.
- 3. Une alimentation +2,5 V
<br><br>Le composant comporte les ports RF suivants :
- RFC : port RF commun d'entrée ;
- RF1 : sortie RF active connectée au connecteur coaxial de sortie J4 (RF1) ;
- RF2 : sortie RF secondaire terminée par la résistance R2 (50 Ω) donc à l’état bas.
<br>Vers l'étape suivante : Le signal modulé issu du connecteur coaxial J4 (RF1) est acheminé vers le PCB d'amplification de puissance et de filtrage.
<br>Le connecteur SMA garantit une adaptation en 50Ω, une large bande passante et une faible perte d’insertion. Il permet la connexion d’équipements de mesure RF, ainsi que la connexion aux autres sous-systèmes.
<br>Entre le connecteur SMA et les blocs RF suivants, le signal est transmis par une ligne de transmission adaptée à 50 Ω, réalisée sous forme de micro-ruban ou de guide d’onde coplanaire (CPWG). Cette ligne est maintenue aussi courte que possible, correctement référencée à un plan de masse continu, afin de limiter les pertes et les réflexions.
### 4- Vue d'ensemble du PCB
![Schéma PCB](images/ModASK_PCB_KiCAD.png)
![Vue PCB](images/ModASK_PCBr.jpeg)
### 5- Configuration de la PLL
Voici le diagramme fonctionnel de notre PLL :
![Schéma PCB](images/Fonctionnement_PLL.png)
Nous savons qu'en entrée nous avons 26MHz. La limite pour fPFD étant de 32MHz et le but étant de maximiser la valeur de fPFD afin d'obtenir un minimum de bruit de phase : on met le Doubleur (D) et le Diviseur T à 0, le R-compteur sera lui configuré à 1. En ce qui concerne le reste de la chaîne, nous savons que nous voulons obtenir 868MHz en sortie (sur RFoutA), la fréquence du VCO étant comprise entre 2.2 et 4.4 GHz, nous devons régler le RFdiv à 1/4 afin que lorsque notre fVCO vaut 3.472GHz on obtienne bien le 868MHz. A partir de la relation suivante : 
![Schéma PCB](images/eq_VCO.png)
Puisque fVCO=3.472 GHz et fPFD=26MHz, on en déduit INT, FRAC et MOD qui valent respectivement 133, 7 et 13.
Les autres choix que nous avons fait sur les registres sont les suivants : 
- Registre 1 : le prescaler à 8/9 -> cela vient du fait que le fVCO>3GHz (d'après la datasheet la valeur maximale pour un prescaler à 4/5 est fVCO=3GHz), de plus le logiciel ADIsimPLL conseille également ce réglage
- Registre 2 : Noise Mode en "Low Noise Mode" cela permet de réduire le bruit de phase, mais c'est aussi une contrainte puisque la datasheet impose que le mode Low Spur est utilisable uniquement pour MOD>50
               Charge Pump Current : 5000 µA, un maximum de courant permet un minimum de bruit de phase si le filtre de boucle est dimensionné correctement
               Digital-Lock Detect : Fractional-N, car FRAC ≠ 0
               Charge Pump 3 states : disabled, cela empêcherait la boucle de verrouiller
- Registre 3 : Clock Divider OFF et Clock Divider Value 0, cela ne sert qu'en Fast Lock Mode, hors nous n'utilisons pas le verrouillage rapide
- Registre 4 : Band select clock divider : BS_CLK_DIV ≥ 208, cela provient de la datasheet, 125 kHz ≥ fBS, comme BS_CLK_DIV ≥ fPFD/125 kHz=208, on prend donc :  BS_CLK_DIV=250 
### 6- Tests du PCB
Voici un schéma de principe expliquant notre façon de tester notre PCB : 
![Schéma de principe test PCB](images/modASK_sch_test.png)
#### Vérifications préliminaires et mise sous tension :

* **Tests de continuité :** Aucun court-circuit détecté sur la carte. Cependant, le pin LD ne fonctionne pas, le placement du via sur le pin n’a pas permis sa bonne retransmission.
* **Séquence d'alimentation :** Mise sous tension effectuée dans l'ordre suivant : masse (GND), 2,5 V, puis 3,3 V.
* **Consommation électrique :** Courant mesuré entre 0,04 A et 0,09 A (40 à 90 mA), conforme aux attentes.

#### Tests fonctionnels de base :

* **Broche CE (Chip Enable) :** Tension mesurée à 3,3 V, confirmant le bon fonctionnement de la résistance de tirage (*pull-up*).
* **Oscillateur et programmation :** Sortie du diviseur R (*R-divider*) mesurée à 26 MHz, validant l'oscillateur de référence et la communication SPI/programmation de la PLL.
![Observations de LD (CH2) et du R-Divider (CH1)](images/ObservationsLDMUXOUT.png)
  * *Observations de LD (CH2) et du R-Divider (CH1)*
* **Pompe de charge :** Présence de la tension Vtune confirmant le bon fonctionnement de la sortie de la pompe de charge (CPout).

#### Configuration des registres et premiers essais RF :

* **Ajustement des diviseurs :** Correction du diviseur de sortie (*output divider*), initialement réglé sur 4 (selon la note d'application) pour la plage du VCO à 2,2 GHz. L'adaptation a nécessité le passage de la valeur entière (INT) du compteur N (*N-counter*) de 33 à 133.
* **Premières mesures :** Observation initiale d'un pic à 1 GHz (-55 dBm) décalable par les paramètres, mais hors cible.
* **Absence initiale de verrouillage :** Signal *Lock Detect* (LD) inférieur à 1 V, entraînant une coupure du signal de sortie lorsque la fonction *Mute* était active.
* **Résolution de la fréquence cible :** Recalibrage des registres (notamment MOD et INT) permettant d'atteindre la fréquence souhaitée.

#### Défauts matériels identifiés et résolutions :

* **Problème n° 1 – Condensateurs du balun :** Valeurs inadaptées provoquant une faible puissance de sortie et des variations anormales lors du réglage de puissance dans les registres.
  * **Résolution :** Remplacement manuel des condensateurs par les valeurs appropriées.
* **Problème n° 2 – Instabilité de la porteuse :** Absence de porteuse stable due à une soudure sèche sur la résistance du filtre de boucle, entraînant une forte instabilité fréquentielle.
  * **Résolution :** Reprise de la soudure.
* **Problème n° 3 – Verrouillage et dynamique du filtre de boucle :** Lors de l'observation du *N-divider* sur MUXOUT, aucun signal n'apparaissait et la fréquence chutait à 600 MHz (fréquence minimale du VCO), laissant suspecter une mauvaise dynamique de charge/décharge sur Vtune.
  * **Résolution :** Suite à l'élargissement de la bande passante du filtre de boucle (passant de 13 kHz à 21,2 kHz), la PLL se verrouille désormais correctement à 868 MHz.
Changements sur le filtre de boucle :
![Valeurs des capacités et des résistances changées pour obtenir une plus grande bande passante](images/ModASK_newconfigVtune_Cpout.png)
#### Conclusion des tests :

La puissance délivrée en entrée par la PLL étant programmable de -4 dBm jusqu’à 5 dBm (avec une précision de ± 1 dB), lorsqu’on commande notre PCB pour fournir :

* **5 dBm** en entrée, on reçoit sur l’analyseur **4,4 dBm** (0,6 dB d’erreur)
* **2 dBm** en entrée, on reçoit sur l’analyseur **1,4 dBm** (0,6 dB d’erreur)
* **-1 dBm** en entrée, on reçoit sur l’analyseur **-1,5 dBm** (0,5 dB d’erreur)

En regardant la datasheet, on trouve que normalement autour de 868 MHz, le switch produit une perte par insertion de 0,7 dB. Les pertes induites par la chaîne RF (balun, piste, câble coaxial...) ne sont donc pas mesurables.

Il est probable que la PLL délivre 1 dB de plus que celle commandée, ainsi les pertes induites par le switch seraient effectivement de 0,7 dB et celles par la chaîne RF seraient de 0,8 à 0,9 dB.

## Bloc amplificateur de puissance et filtrage

La sortie e la PLL est réglable en puissance entre -4dBm et 5dBm. Une première approximation nous a suggéré que la puissance n'était pas suffisante pour atteindre la portée voulue.

Nous avions en stock des amplificateurs SKY66185-11, utilisés pour un projet semblable l'année précédente. Ces amplificateurs Skyworks à forte linéarité fournissent un gain supplémentaire de $36.5$ dB, sur une bande de  $851$ à $894$ MHz.

Nous avons donc choisi ce composant pour amplifier le signal en sortie du modulateur.

> **NB :** Une analyse plus détaillée plus tard dans le projet nous aura indiqué que la puissance avec le PA dépasse la puissance autorisée par l'ARCEP. La puissance en sortie du modulateur aurait peut-être pu suffire.

En série avec l'amplificateur vient se placer un filtre de mise en forme pour restreindre le signal émis à la canalisation autorisée. Notre signal n'est pas large bande, donc nous ne nécessitons pas de couvrir toute la bande. En l'occurrence, nous avons choisi un passe-bande de type SAW avec une bande passante de 1.5MHz : le SF2425E.

### Configuration des composants et schéma électrique

L'amplificateur de puissance tout comme le filtre permettent de sortir sur des lignes couplées, une option que nous avons choisi d'ignorer car nous avons estimé qu'il ne serait pas utile à notre fréquence de travail, et rajouterait de la complexité inutile au circuit imprimé. Les pins concernés ne sont donc pas connectés aux pistes de signal.

Pour le reste du schéma, nous avons suivi les recommandations du constructeur, notamment vis-à-vis du découplage des alimentations, la liaison des signaux (le composant est déjà adapté en entrée/sortie).

![pa_schematic.png](images/pa_schematic.png)
![filtre_pa_schematic.png](images/pa_filtre_schematic.png)

### Réalisation du PCB

- L'évacuation thermique sur l'empreinte du PA telle que donnée dans la fiche constructeur necessite des vias très petites et rapprochées, ce qui génère pas mal d"erreurs de DRC, et n'est peut-être pas réalisable par tous les fabricants de PCB.
- A cause de l'agencement des pins de l'ampli, il a fallu traverser la piste de signal avec une piste de 3.3V, causant une rupture dans le plan de masse. Nous avons pris soin de placer ce croisement à 90° afin de minimiser la surface impactée, et au plus loin du condensateur de liaison.
- L'utilisation de ports SMA en bord de carte nécessite de coordonner le placement du footprint par rapport aux traits de coupe du PCB (remarques de fabrication "PCB Edge"). 

![pa_layout.png](images/pa_layout.png)
![pa_filtrage_pcb_reel.jpg](images/pa_filtrage_pcb_reel.jpg)

### Tests

**Tests préliminaires** : une fois le pcb soudé, nous avons procédé à des tests basique de continuité / isolation pour s'assurer qu'il n'y ait pas de court-circuit ou mauvaise connexion flagrante.

**Tests en fonctionnement** : un premier test avec toute la chaîne (sans liaison sans-fil, voir [Resultats et conclusion](#résultats-et-conclusion)) a permis de confirmer que tous les composants, l'amplificateur inclus, fonctionnaient au moins partiellement. Un test du PCB amplificateur/filtre seul, notamment à l'analyseur du spectre, aurait été souhaitable, mais n'a pas été réalisé par contrainte de temps.

# Switch RF et antenne

Commutation entre les 2 modes -> Johan

# Description de la chaîne de réception

choix des composants modules par module

## Bloc filtrage et LNA

Le signal capté par l'antenne est amplifié par le LNA **GRF2070**, puis filtré par le filtre SAW **SF2425E** centré sur 868,6 MHz.

```mermaid
flowchart LR
    A((Antenne)) --> LNA[["LNA GRF2070<br/>G = 21 dB · NF = 0,4 dB"]]
    LNA --> SAW[["Filtre SAW SF2425E<br/>BP ≈ 1,5 MHz · IL ≈ 2,65 dB"]]
    SAW --> D[Démodulateur ASK]
    style LNA fill:#dbeafe,stroke:#2563eb
    style SAW fill:#dcfce7,stroke:#16a34a
```

<p align="center"><img width="1017" height="310" alt="image" src="https://github.com/user-attachments/assets/1e92d7d8-9c2c-4791-87f6-c29950e98171" />

| Réf.            | Valeur                        | Rôle                                                |
|:---------------:|:-----------------------------:|:--------------------------------------------------- |
| C1 / C2         | 47 pF / 4,7 pF                | Liaison entrée / sortie du LNA (blocage du continu) |
| R2              | 910 Ω                         | Polarisation : fixe I<sub>DD</sub> ≈ 70 mA sous 5 V |
| L1              | 22 nH                         | Self de choc : amène le 5 V sur `RF_OUT/VDD`        |
| C3 / C4         | 100 nF / 100 pF               | Découplage BF / HF                                  |
| L2, C6 / L3, C7 | 22 nH, 2,7 pF / 33 nH, 3,9 pF | Adaptation 50 Ω ↔ filtre SAW (≈ 386 Ω ∥ 1,6 pF)     |

**Pourquoi LNA → filtre ?** D'après la formule de Friis, $F = F_1 + (F_2-1)/G_1$. Placé derrière 21 dB de gain, le filtre ne dégrade presque pas le bruit : **NF ≈ 0,43 dB**, contre ≈ 3 dB si le filtre était placé avant le LNA. Le signal ASK à 115,2 kbaud occupe environ 230 kHz et passe sans déformation dans la bande de 1,5 MHz du filtre.

| Chaîne complète | Gain ≈ **18,4 dB** | NF ≈ **0,43 dB** | Alim. **5 V / 70 mA** |
|:--------------- |:------------------:|:----------------:|:---------------------:|

**Analyse des tests**
L'analyse se base sur les trois de critères de validité et de performances. 
La première chose qu'on remarque Le courant consommé est à 72mA, ce qui est cohérent avec un courant nominal typique de 70 mA sous 5V. La valeur est trouvé sur la datasheet comme indiqué ci-dessous. À 72 mA sous 5 V, la puissance dissipée au repos est d'environ 360 mW ($P = 5\text{ V} \times 0{,}072\text{ A}$). Ce point de polarisation garantit une bonne linéarité (OIP3 élevé autour de 39 dBm), ce qui est utile pour résister aux brouilleurs hors bande avant filtrage.


<img width="407" height="267" alt="Capture d’écran 2026-12-10 à 10 05 14" src="https://github.com/user-attachments/assets/f83c62f8-2cd8-46e5-b779-05349a744c67" />

On remarque ensuite une bonne sélectivité. Le filtre SAW retient en effet la bande passante étroite de 1,5 MHz. Sur le tracé dB(S(2,1)), le marqueur m2 à 900,1 MHz affiche -60,47 dB. Par rapport au pic de gain d'environ +14 dB à 868 MHz, la réjection relative à 900,1 MHz dépasse 74 dB, ce qui protège efficacement l'étage suivant contre les signaux GSM 900.


<img width="995" height="591" alt="global" src="https://github.com/user-attachments/assets/84ea3d2c-9236-409a-8120-0c7337a243e7" />

Enfin, le LNA amplifie de *14dB* de gain. Pourtant, on s'attend à un gain nominal d'environ 18,7 dB autour de 868,6 MHz en prenant en compte les pertes d'insertion typiques du filtre SAW. Les réseaux d'adaptation (L2/C6, L3/C7, couplage C2), les pertes éventuelles des composants/pistes et un léger décalage d'impédance réduisent le gain net de la chaîne à ~14 dB. On le remarque avec le marqueur m1 à 14,143 dB à 868,0 MHz sur la capture ce-dessous. 
L'écart par rapport aux 18,7 dB attendus s'explique en principe par des pertes d'adaptation et des pertes d'insertion dans le circuit. De plus, notre référence de 18,7 dB vient d'une estimation théorique ne pare par d'éventuel écart de mesure et la non prise en compte de l'adaptation entre la LNA et le filtre. Ce disant, 14 dB reste un gain utile solide pour un étage LNA et filtre SAW.


<img width="502" height="612" alt="local" src="https://github.com/user-attachments/assets/1ee2f5ee-c57d-494d-9e53-33d0359cf4a5" />


**Synthèse des résultats**

Le point fort de notre résultat est qu'il y a une forte réjection à 900 MHz et polarisation conforme.  
La limite est que le gain ramené à ~14 dB à 868 MHz au lieu de 18,7 dB à cause des pertes du filtre SAW et des réseaux d'adaptation, avec une bande étroite qui demande de vérifier la fréquence centrale exacte par rapport à la fréquence d'usage à 868MHz. On peut remettre en question l'emplacement du filtre car si un signal à 900Mhz passe à l'entrée du LNA, il peut se mélanger et créer des interférence avec le signal porteur à 868MHz. C'est pour cela que placer le filtre SAW avant le LNA atténuerait les signaux GSM 900 en amont de l'amplification, mais pourrait dégrader nettement le facteur de bruit global (NF ≈ 3 dB au lieu de ~0,43 dB). Ce facteur est à prendre en compte pour l'analyse du signal en sortie du filtre. 



## Bloc Démodulateur

### 1. Présentation et choix du composant

![Schéma électrique AD8313](images/Shématique_demod.png)

Ce PCB a été conçu sous **KiCad 9.0** pour réaliser la démodulation d'un signal radiofréquence modulé en amplitude (**ASK**), dans le cadre du projet de transmission USART sans fil entre une station au sol et un drone.

Le circuit repose sur l'**AD8313 d'Analog Devices**, un détecteur logarithmique RF fonctionnant sur une plage de fréquences de **100 MHz à 2,5 GHz**.

Ce composant a été choisi pour :

- Sa compatibilité avec les fréquences envisagées de **868 MHz et 918 MHz**.
- Sa capacité à détecter des signaux RF de faible puissance.
- Sa sortie analogique permettant de récupérer l'enveloppe du signal ASK.
- Son faible encombrement, adapté à la conception d'un PCB compact.

Le PCB intègre également un réseau d'adaptation RF, des condensateurs de découplage et un plan de masse sur la couche **B.Cu**.

### 2. Connecteur SMA – Entrée RF (J2)

Le connecteur **SMA J2** constitue l'entrée radiofréquence du PCB.

Il permet de raccorder une antenne ou un générateur RF à l'aide d'un câble coaxial de **50 Ω**.

Le signal reçu traverse le condensateur de liaison **C2 (680 pF)**, qui bloque la composante continue, avant d'atteindre l'entrée **INHI** de l'AD8313.

La résistance **R2 (53,6 Ω)** participe à l'adaptation de l'entrée RF à une impédance proche de 50 Ω afin de limiter les réflexions.

Le connecteur SMA a été choisi pour faciliter les tests avec les équipements RF disponibles au laboratoire.

### 3. Connecteur J3 – Alimentation et sortie démodulée

Le connecteur **J3 à trois broches** regroupe l'alimentation, la masse et la sortie du démodulateur.

| Broche | Signal    | Fonction                    |
| ------ | --------- | --------------------------- |
| 1      | VCC_demod | Alimentation du circuit     |
| 2      | GND       | Masse commune               |
| 3      | demodOUT  | Sortie analogique démodulée |

L'alimentation des deux broches **VPOS** de l'AD8313 passe par les résistances **R1 et R3 (10 Ω)**, associées aux condensateurs de découplage **C1 et C4 (100 nF)** pour réduire les perturbations sur l'alimentation.

La sortie **VOUT** est reliée à **VSET** par une résistance de **0 Ω (R4)** et traverse une résistance de protection **Rprot1 (500 Ω)** avant d'atteindre le connecteur J3.


Une résistance **RL1 (1 MΩ)** est également connectée entre la sortie et la masse.

Ce connecteur facilite l'intégration du démodulateur avec les autres blocs du système de communication.
Voici sa visualisation en 3D 
![Schéma 3D](images/PCB_demod_3D.png)


## Création du PCB commun :

Le but est de regrouper tous les pcb précédents ; modulation, démodulation, LNA, PA, Switch, Antenne, Filtrages. 

#### 1. Première version

Une première version a été faite, afin de rendre le tout compact, d'enlever les liaisons par câble BNC. <br>
Les alimentations des différents PCB ont été mise en commun, avec un connecteur amenant les trois tensions utilisées : 2.5V, 3.3V, 5V. Un connecteur permet de connecter notre PCB à la carte stm qui enverra le signal ou traitera le signal reçu. 

##### Schématique : 

![Schématique](images/schematoc_gros_pcb1.png)

##### Routage : 

Nous faisons attention à mettre le filtre en Pi en amont de l'antenne, au plus proche de l'antenne, et nous mettons des vias proches des pins de masse. 

![Routage](images/routage1.png)

![Visualisation](images/visu1.png)

##### Dimension du PCB : 

4.88cm de diamètre

#### 2. Seconde version

Suite à cette version, nous avons décidé de faire une seconde version. <br>
En effet, nous avons corrigé une empreinte qui était alors fausse. Nous avons ajouté une commande pour le switch qui était absente, qui rend ainsi la première version du PCB global caduque. Nous faisons attention à bien mettre des condensateurs de découplage, notamment sur ces nouvelles tensions de commande. <br>
Nous améliorons également le PCB précédent, en introduisant un pont diviseur de tension de 3.3V à 2.5V au niveau de l'entrée du signal sur le PCB par la stm. En effet, les signaux générés par la carte ont une amplitude de 3.3V, donc cela évite de crée une fonction pour affaiblir leur amplitude en employant une solution hardware. <br>
Dans cette nouvelle version, nous réorganisons le placement des composants afin d'avoir des lignes RF plus courtes. Nous ajoutons des LED au niveau des différents pins d'alimentation qui servent de voyants lumineux pour vérifier que la puissance est bien reçue. <br>
Nous ajoutons aussi, sur cette nouvelle version, un solder-bridge lié à un port SMA afin de pouvoir choisir entre une entrée modulée par notre PCB, provenant d'une carte stm, et un signal RF introduit sur le port SMA. Nous plaçons le SMA en bord de carte, selon les composants que nous avons à notre disposition. 

##### Schématique globale :

![Last Schématique](images/schem2.png)

##### Routage : 

![Last Routage](images/routage2.png)

![Visualisation Dernier PCB](images/visu2.png)

##### Dimension PCB :

35mm x 75.5mm

# Résultats et Conclusion

Avec les petits pcb assemblés, nous recréons la chaîne de transmission : <br>

![Visualisation Dernier PCB](images/chaine.jpeg)

![Visualisation Dernier PCB](images/montage.jpeg)

Nous plaçons un atténuateur entre l'émission et la réception, à la place du switch et de l'antenne, pour reprendre le signal qui serait émis pour simuler le signal RF reçu. L'atténuateur permet de recréer les conditions réelles en permettant de présenter une puissante descente à l'amplificateur faible bruit. <br>

Nous utilisons un oscilloscope pour lire les signaux qui seraient transmis en retour à la stm. En entrée, nous envoyons en l'occurrence, une suite de bit à l'état 1. <br>

Nous nous intéressons également au pcb global : <br>

![avant passage au four](images/pcb.jpeg)
Photo du pcb, avant son passage au four
