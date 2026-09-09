<div class="dokuidris">

<div id="dw__toc">

### Table des matières

<div>

- <div class="li">

  [Jean Zay : partitions Slurm GPU](#jean_zaypartitions_slurm_gpu)

  </div>

  - <div class="li">

    [Les partitions disponibles](#les_partitions_disponibles)

    </div>

    - <div class="li">

      [Partition V100 (par défaut)](#partition_v100_par_defaut)

      </div>

    - <div class="li">

      [Partition V100 (gpu_p2)](#partition_v100_gpu_p2)

      </div>

    - <div class="li">

      [Partition A100 (gpu_p5)](#partition_a100_gpu_p5)

      </div>

    - <div class="li">

      [Partition H100 (gpu_p6)](#partition_h100_gpu_p6)

      </div>

    - <div class="li">

      [Récapitulatif partitions](#recapitulatif_partitions)

      </div>

    - <div class="li">

      [Autres partitions](#autres_partitions)

      </div>

    - <div class="li">

      [Faites attention](#faites_attention)

      </div>

  - <div class="li">

    [Les QoS disponibles](#les_qos_disponibles)

    </div>

    - <div class="li">

      [Pour la partition V100](#pour_la_partition_v100)

      </div>

    - <div class="li">

      [Pour la partition A100](#pour_la_partition_a100)

      </div>

    - <div class="li">

      [Pour la partition H100](#pour_la_partition_h100)

      </div>

</div>

</div>

# Jean Zay : partitions Slurm GPU

<div class="level1">

</div>

## Les partitions disponibles

<div class="level2">

Tous les projets DARI (Allocations Dynamiques AD, Allocations Régulières AR, …) ayant des heures GPU ont à leur disposition des partitions Slurm définies sur Jean Zay.

<div id="gpu_p13">

</div>

</div>

### Partition V100 (par défaut)

<div class="level3">

Les projets ayant des heures **GPU V100** ont accès *par défaut* (si aucune partition n'est précisée) à la partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#gpu_p13" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">gpu_p13</a>** permettant d'utiliser tous types de nœuds accélérés quadri-GPU à 160 Go de mémoire. Par défaut, le temps d'exécution est de 10 minutes et il ne peut dépasser 100 heures (soit `--time=HH:MM:SS` ≤ 100:00:00 c.f. les <a href="#pour_la_partition_v100" class="wikilink1" title="web:jean-zay:gpu:jean-zay-gpu-exec_partition_slurm ↵">QoS pour V100</a> ci-dessous).

Cette partition comprenant à la fois des **GPU Nvidia V100** ayant **16 Go** de mémoire et des **GPU Nvidia V100** ayant **32 Go** de mémoire, si vous désirez vous limiter à un seul type de GPU, vous devez le spécifier en ajoutant dans vos scripts l'une des directives SLURM suivantes :

- <div class="li">

  <a href="/jean-zay/cpu/jean-zay-cpu-hw.html#gpu_p13" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw"><code>#SBATCH -C v100-16g</code></a> \# pour sélectionner des nœuds ayant des GPU à **16 Go** de mémoire (i.e. `gpu_p3`)

  </div>

- <div class="li">

  <a href="/jean-zay/cpu/jean-zay-cpu-hw.html#gpu_p13" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw"><code>#SBATCH -C v100-32g</code></a> \# pour sélectionner des nœuds ayant des GPU à **32 Go** de mémoire (i.e. `gpu_p1`)

  </div>

**Remarque importante** : Si votre travail peut s'exécuter indifféremment sur des GPU ayant 16 Go ou 32 Go de mémoire, il est préférable de ne pas cibler spécifiquement un type de nœud donné (i.e. ne pas spécifier d'option `-C v100-16g` ou `-C v100-32g`) afin de limiter le temps d'attente en queue de vos travaux.

<div id="gpu_p2">

</div>

</div>

### Partition V100 (gpu_p2)

<div class="level3">

La partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#gpu_p2" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">gpu_p2</a>** est accessible à tous les chercheurs disposant d'heures **GPU V100**. Elle permet de lancer des calculs sur les nœuds accélérés **octo-GPU** de Jean Zay. Ces nœuds sont équipés de **GPU Nvidia V100** avec **32 Go** de mémoire. Par défaut, le temps d'exécution est de 10 minutes et il ne peut dépasser 100 heures (soit `--time=HH:MM:SS` ≤ 100:00:00 c.f. les <a href="#pour_la_partition_v100" class="wikilink1" title="web:jean-zay:gpu:jean-zay-gpu-exec_partition_slurm ↵">QoS pour V100</a> ci-dessous).  
Cette partition comporte des nœuds ayant **360 Go** de mémoire RAM et d'autres en ayant **720 Go**. Suivant la quantité de mémoire requise par votre code, vous pouvez ciblez l'une des deux sous-partitions suivantes :

- <div class="li">

  La sous-partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#gpu_p2" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">gpu_p2s</a>** donne accès au nœuds octo-GPU V100 à **360 Go** de mémoire.

  </div>

- <div class="li">

  La sous-partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#gpu_p2" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">gpu_p2l</a>** donne accès au nœuds octo-GPU V100 à **720 Go** de mémoire.

  </div>

**Remarque importante** : Si votre travail n'a pas besoin de plus de 360 Go de mémoire, il est préférable de ne pas cibler spécifiquement un type de nœud donné en spécifiant l'option **–partition=gpu_p2** afin de limiter le temps d'attente en queue de vos travaux.

<div id="gpu_p5">

</div>

</div>

### Partition A100 (gpu_p5)

<div class="level3">

La partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#gpu_p5" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">gpu_p5</a>** est accessible à tous les chercheurs ayant obtenu des heures **GPU A100** via les Accès Dynamiques (AD) ou les Accès Réguliers (projets DARI). Elle permet de lancer des calculs sur les 52 nœuds accélérés **octo-GPU** de Jean Zay qui sont équipés de **GPU Nvidia A100** reliés par une interconnexion SXM4 et ayant **80 Go** de mémoire par GPU. Par défaut, le temps d'exécution est de 10 minutes et il ne peut dépasser 20 heures (soit `--time=HH:MM:SS` ≤ 20:00:00 c.f. les <a href="#pour_la_partition_a100" class="wikilink1" title="web:jean-zay:gpu:jean-zay-gpu-exec_partition_slurm ↵">QoS pour A100</a> ci-dessous). Pour utiliser cette partition, vous devez spécifier la directive SLURM **`#SBATCH -C a100`** dans vos scripts.  
**Attention** : ces nœuds sont équipés de processeurs **AMD Milan EPYC 7543** (64 cœurs par nœud) contrairement aux autres nœuds qui comportent des processeurs Intel. Il est donc nécessaire de **charger le module `arch/a100` (`module load arch/a100`) en premier** pour avoir accès aux <a href="/jean-zay/cpu/jean-zay-cpu-doc_module.html#modules_compatibles_avec_la_partition_gpu_p5" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-doc_module">modules compatibles avec cette partition</a> **et de recompiler vos codes**.

<div id="gpu_p6">

</div>

</div>

### Partition H100 (gpu_p6)

<div class="level3">

La partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#gpu_p6" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">gpu_p6</a>** est accessible à tous les chercheurs ayant obtenu des heures **GPU H100** via les Accès Dynamiques (AD) ou les Accès Réguliers (projets DARI). Elle permet de lancer des calculs sur les 364 nœuds accélérés **quadri-GPU** de Jean Zay qui sont équipés de **GPU Nvidia H100** reliés par une interconnexion SXM5 et ayant **80 Go** de mémoire par GPU. Par défaut, le temps d'exécution est de 10 minutes et il ne peut dépasser 100 heures (soit `--time=HH:MM:SS` ≤ 100:00:00 c.f. les <a href="#pour_la_partition_h100" class="wikilink1" title="web:jean-zay:gpu:jean-zay-gpu-exec_partition_slurm ↵">QoS pour H100</a> ci-dessous). Pour utiliser cette partition, vous devez spécifier la directive SLURM **`#SBATCH -C h100`** dans vos scripts.  
**Attention** : ces nœuds ayant une architecture matérielle spécifique, il est nécessaire de **charger le module `arch/h100` (`module load arch/h100`) en premier** pour avoir accès aux <a href="/jean-zay/cpu/jean-zay-cpu-doc_module.html#modules_compatibles_avec_la_partition_gpu_p6" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-doc_module">modules compatibles avec cette partition</a> **et de recompiler vos codes**.

</div>

### Récapitulatif partitions

<div class="level3">

<div class="table sectionedit8">

|                                                                  |                              |                             |
|------------------------------------------------------------------|------------------------------|-----------------------------|
| **Tableau récapitulatif des accès aux partitions de calcul GPU** |                              |                             |
| Type de nœud souhaité                                            |                              | Option Slurm correspondante |
| CPU                                                              | GPU                          |                             |
|                                                                  |                              |                             |
| 40 CPU + RAM 160 Go utiles                                       | 4 GPU V100 + RAM 16 ou 32 Go | par défaut (sans option)    |
| 40 CPU + RAM 160 Go utiles                                       | 4 GPU V100 + RAM 16 Go       | `-C v100-16g`               |
| 40 CPU + RAM 160 Go utiles                                       | 4 GPU V100 + RAM 32 Go       | `-C v100-32g`               |
|                                                                  |                              |                             |
| 24 CPU + RAM 360 ou 720 Go utiles                                | 8 GPU V100 + RAM 32 Go       | `--partition=gpu_p2`        |
| 24 CPU + RAM 360 Go utiles                                       | 8 GPU V100 + RAM 32 Go       | `--partition=gpu_p2s`       |
| 24 CPU + RAM 720 Go utiles                                       | 8 GPU V100 + RAM 32 Go       | `--partition=gpu_p2l`       |
|                                                                  |                              |                             |
| 64 CPU + RAM 468 Go utiles                                       | 8 GPU A100 + RAM 80 Go       | `-C a100`                   |
|                                                                  |                              |                             |
| 96 CPU + RAM 468 Go utiles                                       | 4 GPU H100 + RAM 80 Go       | `-C h100`                   |

</div>

</div>

### Autres partitions

<div class="level3">

D'autres partitions sont disponibles, pour vous permettre de réaliser des compilations, des transferts de fichiers et du pré/post-traitement de données :

- <div class="li">

  La partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#prepost" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">prepost</a>** permet de lancer un travail sur l'un des nœuds pré/post-traitement de Jean Zay `jean-zay-pp`, sur lesquels les calculs ne sont pas déduits de votre allocation. Par défaut, le temps d'exécution est de 2 heures et il ne peut dépasser 20 heures (soit `--time=HH:MM:SS` ≤ 20:00:00, c.f ci-dessous).

  </div>

- <div class="li">

  La partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#visu" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">visu</a>** permet de lancer un travail sur l'un des nœuds de visualisation de Jean Zay `jean-zay-visu`, sur lesquels les heures de calcul ne sont pas déduites de votre allocation. Par défaut, le temps d'exécution est de 10 minutes et il ne peut dépasser 4 heures (soit `--time=HH:MM:SS` ≤ 4:00:00 c.f. ci-dessous).

  </div>

- <div class="li">

  La partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#archive" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">archive</a>** est dédiée aux commandes permettant de gérer les données (copies ou déplacements de fichiers, création d'archives) : les heures de calcul ne sont pas déduites de votre allocation. Par défaut, le temps d'exécution est de 2 heures et il ne peut dépasser 20 heures (soit `--time=HH:MM:SS` ≤ 20:00:00 c.f. ci-dessous).

  </div>

- <div class="li">

  La partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#compil" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">compil</a>** est dédiée aux compilations des codes et bibliothèques qui ne peuvent se faire sur la frontale car elles requièrent trop de temps cpu : les heures de calcul ne sont pas déduites de votre allocation. Par défaut, le temps d'exécution est de 2 heures et il ne peut dépasser 20 heures (soit `--time=HH:MM:SS` ≤ 20:00:00 c.f. ci-dessous).

  </div>

- <div class="li">

  La partition **<a href="/jean-zay/cpu/jean-zay-cpu-hw.html#compil_h100" class="wikilink1" title="web:jean-zay:cpu:jean-zay-cpu-hw">compil_h100</a>** est dédiée aux compilations de codes et bibliothèques **qui s'​exécuteront sur la partition Eviden H100 (gpu_p6)**. Elle contient un nœud équipé d'un processeur Intel identique à ceux de la partition Eviden H100. Elle a les mêmes caractéristiques d'​accès que la partition `​compil`​. ​

  </div>

</div>

### Faites attention

<div class="level3">

**Attention** aux limites de temps par défaut des partitions, qui sont délibérément basses. Pour des exécutions plus longues, vous *devez spécifier une limite de temps d'exécution*, qui doit rester inférieure au maximum autorisé pour la partition et la *Qos* utilisées. Vous devez alors utiliser :

- <div class="li">

  soit la directive Slurm `#SBATCH --time=HH:MM:SS` dans votre *job*,

  </div>

- <div class="li">

  soit l'option `--time=HH:MM:SS` des commandes `sbatch`, `salloc` ou `srun`.

  </div>

La partition par défaut n'a pas besoin d'être spécifiée pour être utilisée par les travaux demandant des GPU. Par contre, toutes les autres doivent être spécifiées explicitement pour être utilisées. Par exemple, pour la partition **prepost**, vous pouvez utiliser :

- <div class="li">

  soit la directive Slurm `#SBATCH --partition=prepost` dans votre *job*,

  </div>

- <div class="li">

  soit l'option `--partition=prepost` des commandes `sbatch`, `salloc` ou `srun`.

  </div>

**Attention** : **tout travail demandant plus d'un nœud tourne en mode exclusif**. Les nœuds ne sont alors pas partagés mais cela implique que les heures facturées sont calculées sur la base de la totalité des nœuds réquisitionnés, *y compris ceux qui ne sont que partiellement exploités*.  
Par exemple, la réservation de 41 cœurs CPU (soit 1 nœud + 1 cœur) sur la partition **cpu_p1** entraîne la facturation de 80 cœurs CPU (soit 2 nœuds). De manière analogue sur la partition GPU par défaut, la réservation de 5 GPU (soit 1 nœud **quadri-GPU** + 1 GPU) entraîne la facturation de 8 GPU (soit 2 nœuds **quadri-GPU**). Par contre, la totalité de la mémoire des nœuds réservés est disponible dans les deux cas (de l'ordre de 160 Go utiles par nœud).

</div>

## Les QoS disponibles

<div class="level2">

Pour chaque *job* soumis sur une partition de calcul (donc autre que **archive**, **compil**, **prepost** et **visu**), vous pouvez spécifier une *QoS* (*Quality of Service*) qui va déterminer les limites et la priorité de votre *job*.

Pour spécifier une *QoS* différente de celle par défaut, vous pouvez au choix :

- <div class="li">

  utiliser la directive Slurm `#SBATCH --qos=<qos_choisie>` dans votre *job* par exemple,

  </div>

- <div class="li">

  ou spécifier l'option `--qos=<qos_choisie>` aux commandes `sbatch`, `salloc` ou `srun`

  </div>

en remplaçant `<qos_choisie>` par le nom de la *QoS* désirée.

Notez que les noms des *Qos* diffèrent suivant les partitions utilisées.

</div>

### Pour la partition V100

<div class="level3">

- <div class="li">

  *QoS* **par défaut** pour tous les travaux GPU V100 : **qos_gpu-t3**

  </div>

  - <div class="li">

    durée max : 20h00 de temps *Elapsed*,

    </div>

  - <div class="li">

    512 GPU maximum par travail,

    </div>

  - <div class="li">

    512 GPU maximum par utilisateur (tous projets confondus),

    </div>

  - <div class="li">

    512 GPU maximum par projet (tous utilisateurs confondus).

    </div>

<!-- -->

- <div class="li">

  *QoS* pour des exécutions plus longues qui doit être spécifiée pour être utilisée (c.f. ci-dessus) : **qos_gpu-t4**

  </div>

  - <div class="li">

    durée max : 100h00 de temps *Elapsed*,

    </div>

  - <div class="li">

    16 GPU maximum par travail,

    </div>

  - <div class="li">

    96 GPU maximum par utilisateur (tous projets confondus),

    </div>

  - <div class="li">

    96 GPU maximum par projet (tous utilisateurs confondus),

    </div>

  - <div class="li">

    256 GPU maximum pour l'ensemble des travaux demandant cette QoS.

    </div>

<!-- -->

- <div class="li">

  *QoS* réservée uniquement à des exécutions brèves effectuées dans le cadre de développement des codes ou de tests d'exécutions et qui doit être spécifiée pour être utilisée (c.f. ci-dessus) : **qos_gpu-dev**

  </div>

  - <div class="li">

    un maximum de 10 travaux (*running* ou *pending*) simultanément par utilisateur,

    </div>

  - <div class="li">

    durée max : 2h00 de temps *Elapsed*,

    </div>

  - <div class="li">

    32 GPU maximum par travail,

    </div>

  - <div class="li">

    32 GPU maximum par utilisateur (tous projets confondus),

    </div>

  - <div class="li">

    32 GPU maximum par projet (tous utilisateurs confondus),

    </div>

  - <div class="li">

    512 GPU maximum pour l'ensemble des travaux demandant cette QoS.

    </div>

<div class="table sectionedit13">

<table class="inline" style="width:100%;">
<colgroup>
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
</colgroup>
<tbody>
<tr class="odd row0">
<th colspan="4" class="col0 centeralign"><strong>Tableau récapitulatif des limites sur les QoS GPU V100</strong></th>
<td></td>
<td></td>
</tr>
<tr class="even row1">
<th rowspan="2" class="col0 centeralign">QoS</th>
<th rowspan="2" class="col1">Limite en temps</th>
<th colspan="2" class="col2 centeralign">Limite en ressource</th>
<td></td>
<td></td>
</tr>
<tr class="odd row2">
<th class="col0 centeralign">par job</th>
<th class="col1">par utilisateur (tous<br />
projets confondus)</th>
<td class="col2">par projet (tous<br />
utilisateurs confondus)</td>
<td class="col3 centeralign">par QoS</td>
</tr>
<tr class="even row3">
<th class="col0">qos_gpu-t3 (défaut)</th>
<th class="col1 leftalign">20h</th>
<th class="col2 leftalign">512 GPU</th>
<th class="col3 leftalign">512 GPU</th>
<td class="col4 leftalign">512 GPU</td>
<td class="col5 leftalign"></td>
</tr>
<tr class="odd row4">
<th class="col0 leftalign">qos_gpu-t4</th>
<th class="col1 leftalign">100h</th>
<th class="col2 leftalign">16 GPU</th>
<th class="col3 leftalign">96 GPU</th>
<td class="col4 leftalign">96 GPU</td>
<td class="col5 leftalign">256 GPU</td>
</tr>
<tr class="even row5">
<th class="col0 leftalign">qos_gpu-dev</th>
<th class="col1 leftalign">2h</th>
<th class="col2 leftalign">32 GPU</th>
<th class="col3 leftalign">32 GPU<br />
10 travaux maximum<br />
(<em>running</em> ou <em>pending</em>)<br />
simultanément</th>
<td class="col4 leftalign">32 GPU</td>
<td class="col5 leftalign">512 GPU</td>
</tr>
</tbody>
</table>

</div>

</div>

### Pour la partition A100

<div class="level3">

- <div class="li">

  *QoS* **par défaut** pour tous les travaux GPU A100 : **qos_gpu_a100-t3**

  </div>

  - <div class="li">

    durée max : 20h00 de temps *Elapsed*,

    </div>

  - <div class="li">

    128 GPU maximum par travail,

    </div>

  - <div class="li">

    256 GPU maximum par utilisateur (tous projets confondus),

    </div>

  - <div class="li">

    256 GPU maximum par projet (tous utilisateurs confondus).

    </div>

<!-- -->

- <div class="li">

  *QoS* réservée uniquement à des exécutions brèves effectuées dans le cadre de développement des codes ou de tests d'exécutions et qui doit être spécifiée pour être utilisée (c.f. ci-dessus) : **qos_gpu_a100-dev**

  </div>

  - <div class="li">

    un maximum de 10 travaux (*running* ou *pending*) simultanément par utilisateur,

    </div>

  - <div class="li">

    durée max : 2h00 de temps *Elapsed*,

    </div>

  - <div class="li">

    32 GPU maximum par travail,

    </div>

  - <div class="li">

    32 GPU maximum par utilisateur (tous projets confondus),

    </div>

  - <div class="li">

    32 GPU maximum par projet (tous utilisateurs confondus),

    </div>

  - <div class="li">

    128 GPU maximum pour l'ensemble des travaux demandant cette QoS.

    </div>

<!-- -->

- <div class="li">

  **Attention** : la partition A100 ne dispose pas d'une *QoS* permettant l'exécution de travaux de plus de 20h en raison du nombre limité de nœuds A100 disponibles.

  </div>

<div class="table sectionedit15">

<table class="inline" style="width:100%;">
<colgroup>
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
</colgroup>
<tbody>
<tr class="odd row0">
<th colspan="4" class="col0 centeralign"><strong>Tableau récapitulatif des limites sur les QoS GPU A100</strong></th>
<td></td>
<td></td>
</tr>
<tr class="even row1">
<th rowspan="2" class="col0 centeralign">QoS</th>
<th rowspan="2" class="col1">Limite en temps</th>
<th colspan="2" class="col2 centeralign">Limite en ressource</th>
<td></td>
<td></td>
</tr>
<tr class="odd row2">
<th class="col0 centeralign">par job</th>
<th class="col1">par utilisateur (tous<br />
projets confondus)</th>
<td class="col2">par projet (tous<br />
utilisateurs confondus)</td>
<td class="col3 centeralign">par QoS</td>
</tr>
<tr class="even row3">
<th class="col0">qos_gpu_a100-t3 (défaut)</th>
<th class="col1 leftalign">20h</th>
<th class="col2 leftalign">128 GPU</th>
<th class="col3 leftalign">256 GPU</th>
<td class="col4 leftalign">256 GPU</td>
<td class="col5 leftalign"></td>
</tr>
<tr class="odd row4">
<th class="col0 leftalign">qos_gpu_a100-dev</th>
<th class="col1 leftalign">2h</th>
<th class="col2 leftalign">32 GPU</th>
<th class="col3 leftalign">32 GPU<br />
10 travaux maximum<br />
(<em>running</em> ou <em>pending</em>)<br />
simultanément</th>
<td class="col4 leftalign">32 GPU</td>
<td class="col5 leftalign">128 GPU</td>
</tr>
</tbody>
</table>

</div>

</div>

### Pour la partition H100

<div class="level3">

- <div class="li">

  *QoS* **par défaut** pour tous les travaux GPU H100 : **qos_gpu_h100-t3**

  </div>

  - <div class="li">

    durée max : 20h00 de temps *Elapsed*,

    </div>

  - <div class="li">

    512 GPU maximum par travail,

    </div>

  - <div class="li">

    512 GPU maximum par utilisateur (tous projets confondus),

    </div>

  - <div class="li">

    512 GPU maximum par projet (tous utilisateurs confondus).

    </div>

<!-- -->

- <div class="li">

  *QoS* pour des exécutions plus longues qui doit être spécifiée pour être utilisée (c.f. ci-dessus) : **qos_gpu_h100-t4**

  </div>

  - <div class="li">

    durée max : 100h00 de temps *Elapsed*,

    </div>

  - <div class="li">

    16 GPU maximum par travail,

    </div>

  - <div class="li">

    64 GPU maximum par utilisateur (tous projets confondus),

    </div>

  - <div class="li">

    64 GPU maximum par projet (tous utilisateurs confondus),

    </div>

  - <div class="li">

    192 GPU maximum pour l'ensemble des travaux demandant cette QoS.

    </div>

<!-- -->

- <div class="li">

  *QoS* réservée uniquement à des exécutions brèves effectuées dans le cadre de développement des codes ou de tests d'exécutions et qui doit être spécifiée pour être utilisée (c.f. ci-dessus) : **qos_gpu_h100-dev**

  </div>

  - <div class="li">

    un maximum de 10 travaux (*running* ou *pending*) simultanément par utilisateur,

    </div>

  - <div class="li">

    durée max : 2h00 de temps *Elapsed*,

    </div>

  - <div class="li">

    32 GPU maximum par travail,

    </div>

  - <div class="li">

    32 GPU maximum par utilisateur (tous projets confondus),

    </div>

  - <div class="li">

    32 GPU maximum par projet (tous utilisateurs confondus),

    </div>

  - <div class="li">

    384 GPU maximum pour l'ensemble des travaux demandant cette QoS.

    </div>

<div class="table sectionedit17">

<table class="inline" style="width:100%;">
<colgroup>
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 16%" />
</colgroup>
<tbody>
<tr class="odd row0">
<th colspan="4" class="col0 centeralign"><strong>Tableau récapitulatif des limites sur les QoS GPU H100</strong></th>
<td></td>
<td></td>
</tr>
<tr class="even row1">
<th rowspan="2" class="col0 centeralign">QoS</th>
<th rowspan="2" class="col1">Limite en temps</th>
<th colspan="2" class="col2 centeralign">Limite en ressource</th>
<td></td>
<td></td>
</tr>
<tr class="odd row2">
<th class="col0 centeralign">par job</th>
<th class="col1">par utilisateur (tous<br />
projets confondus)</th>
<td class="col2">par projet (tous<br />
utilisateurs confondus)</td>
<td class="col3 centeralign">par QoS</td>
</tr>
<tr class="even row3">
<th class="col0">qos_gpu_h100-t3 (défaut)</th>
<th class="col1 leftalign">20h</th>
<th class="col2 leftalign">512 GPU</th>
<th class="col3 leftalign">512 GPU</th>
<td class="col4 leftalign">512 GPU</td>
<td class="col5 leftalign"></td>
</tr>
<tr class="odd row4">
<th class="col0 leftalign">qos_gpu_h100-t4</th>
<th class="col1 leftalign">100h</th>
<th class="col2 leftalign">16 GPU</th>
<th class="col3 leftalign">64 GPU</th>
<td class="col4 leftalign">64 GPU</td>
<td class="col5 leftalign">192 GPU</td>
</tr>
<tr class="even row5">
<th class="col0 leftalign">qos_gpu_h100-dev</th>
<th class="col1 leftalign">2h</th>
<th class="col2 leftalign">32 GPU</th>
<th class="col3 leftalign">32 GPU<br />
10 travaux maximum<br />
(<em>running</em> ou <em>pending</em>)<br />
simultanément</th>
<td class="col4 leftalign">32 GPU</td>
<td class="col5 leftalign">384 GPU</td>
</tr>
</tbody>
</table>

</div>

</div>

</div>
