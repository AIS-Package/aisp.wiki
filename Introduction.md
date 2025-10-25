## English

#### Summary:

> 1. [Introduction.](#introduction)
> 2. [Installation.](#installation)
>    1. [Dependencies](#dependencies)
>    2. [User installation](#user-installation)
> 3. [Examples.](#examples)

---
<section id='introduction'>

#### Introduction

The **AISP** is a python package that implements artificial immune systems techniques, distributed under the GNU Lesser General Public License v3.0 (LGPLv3).

The package started in **2022** as a research package at the Federal Institute of Northern Minas Gerais - Salinas campus (**IFNMG - Salinas**).


Artificial Immune Systems (AIS) are inspired by the vertebrate immune system, creating metaphors that apply the ability to detect and catalog pathogens, among other features of this system.


##### Algorithms implemented:

> - [x] [**Negative Selection.**](https://ais-package.github.io/docs/aisp-techniques/negative-selection/)
> - [x] [**Clonal Selection Algorithms.**](https://ais-package.github.io/docs/aisp-techniques/clonal-selection-algorithms/)
>     * [AIRS - Artificial Immune Recognition System](https://ais-package.github.io/docs/aisp-techniques/clonal-selection-algorithms/airs/)
>     * [CLONALG - Clonal Selection Algorithm](https://ais-package.github.io/docs/aisp-techniques/clonal-selection-algorithms/clonalg)
> - [ ] *Danger Theory.*
> - [x] [*Immune Network Theory.*](https://ais-package.github.io/docs/aisp-techniques/immune-network-theory/)
>   - [AiNet - Artificial Immune Network para Clustering and Compression](https://ais-package.github.io/docs/aisp-techniques/immune-network-theory/ainet)


</section>

<section id='installation'>

#### **Installation**

The module requires installation of [python 3.10](https://www.python.org/downloads/) or higher.

<section id='dependencies'>

##### **Dependencies:**
<div align = center> 

|    Packages   |     Version   |
|:-------------:|:-------------:|
|    numpy      |    ≥ 1.22.4   |
|    scipy      |    ≥ 1.8.1    |
|    tqdm       |    ≥ 4.64.1   |
|    numba      |    ≥ 0.59.0   |

</div>

</section>
<section id='user-installation'>

##### **User installation**

The simplest way to install AISP is using ``pip``:

```Bash
pip install aisp
```

</section>
<section id='how-to-import-the-techniques'>

##### **How to import the Techniques**

``` Python
from aisp.NSA import RNSA

nsa = RNSA(N=300, r=0.05)
```

</section>
</section>
<section id='examples'>


#### Examples:

---

---

Explore the example notebooks available in the [AIS-Package/aisp repository](https://github.com/AIS-Package/aisp/tree/main/examples).
These notebooks demonstrate how to utilize the package's functionalities in various scenarios, including applications of the RNSA,
BNSA and AIRS algorithms on datasets such as Iris, Geyser, and Mushrooms.

You can run the notebooks directly in your browser without any local installation using Binder:

[![Launch on Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/AIS-Package/aisp/HEAD?labpath=%2Fexamples)

> 💡 **Tip**: Binder may take a few minutes to load the environment, especially on the first launch.
---


## Português

</div>
## Sumário:

>1. [Introdução.](#introdução)
>2. [Instalação.](#instalação)
>    1. [Dependências](#dependências)
>    2. [Instalação do usuário](#instalação-do-usuário)
>3. [Exemplos.](#exemplos)

---

<section id='introdução'>

## Introdução

O **AISP** é um pacote python que implementa as técnicas dos sistemas imunológicos artificiais, distribuído sob a licença GNU Lesser General Public License v3.0 (LGPLv3).

O pacote foi iniciado no ano de 2022, como parte de um projeto de pesquisa desenvolvido no Instituto Federal do Norte de Minas Gerais – Campus Salinas (IFNMG – Salinas).

Os sistemas imunológicos artificiais (SIA) inspiram-se no sistema imunológico dos vertebrados, criando metáforas que aplicam a capacidade de reconhecer e catalogar os patógenos, entre outras características desse sistema.

### Algoritmos implementados:

> - [x] [**Seleção Negativa.**](https://ais-package.github.io/pt-br/docs/aisp-techniques/negative-selection/)
> - [x] [**Clonal Selection Algorithms.**](https://ais-package.github.io/pt-br/docs/aisp-techniques/clonal-selection-algorithms/)
>     * [AIRS - Artificial Immune Recognition System](https://ais-package.github.io/pt-br/docs/aisp-techniques/clonal-selection-algorithms/airs/)
>     * [CLONALG - Clonal Selection Algorithm](https://ais-package.github.io/pt-br/docs/aisp-techniques/clonal-selection-algorithms/clonalg)
> - [ ] *Teoria do Perigo.*
> - [x] [**Immune Network Theory.**](https://ais-package.github.io/pt-br/docs/aisp-techniques/immune-network-theory/)
>   - [AiNet - Artificial Immune Network para Clustering and Compression](https://ais-package.github.io/pt-br/docs/aisp-techniques/immune-network-theory/ainet)


</section>

<section id='introdução'>

## **Instalação**


O módulo requer a instalação do [python 3.10](https://www.python.org/downloads/) ou superior.

<section id='dependências'>

### **Dependências:**
<div align = center> 

|    Pacotes    |    Versão     |
|:-------------:|:-------------:|
|     numpy     |   ≥ 1.22.4    |
|     scipy     |    ≥ 1.8.1    |
|     tqdm      |   ≥ 4.64.1    |
|     numba     |   ≥ 0.59.0    |

</div>
</section>

<section id='instalação-do-usuário'>

### **Instalação do usuário**

A maneira mais simples de instalação do AISP é utilizando o ``pip``:

```Bash
pip install aisp
```

</section>

</section>
<section id='exemplos'>

## Exemplos:

---

Explore os notebooks de exemplo disponíveis no repositório [AIS-Package/aisp](https://github.com/AIS-Package/aisp/tree/main/examples).
Esses notebooks demonstram como utilizar as funcionalidades do pacote em diferentes cenários, incluindo aplicações com os algoritmos
RNSA, BNSA e AIRS em conjuntos de dados como Iris, Geyser e Cogumelos.

Você pode executar os notebooks diretamente no seu navegador, sem necessidade de instalação local, utilizando o Binder:

[![Executar no Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/AIS-Package/aisp/HEAD?labpath=%2Fexamples)

> 💡 **Dica**: O Binder pode levar alguns minutos para carregar o ambiente, especialmente na primeira vez.

---