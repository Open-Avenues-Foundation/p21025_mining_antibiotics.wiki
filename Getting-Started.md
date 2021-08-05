# Initial setup

In research we're mostly using UNIX based systems for our daily work which includes Linux and MacOS. Windows added the Windows Subsystem for Linux ([WSL](https://docs.microsoft.com/en-us/windows/wsl/about)) to make it easier for Windows users to use Unix based programs as well. In this project we'll be using Visual Studio Code [VScode](https://code.visualstudio.com) since it's available for all platforms and supports [WSL integration](https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode)

From the section below follow your system specific instructions and afterwards proceed to the [general instructions](#general-instructions) section.

## MacOS

## Windows

## Linux

## General Instructions

# How to get support

# Getting started with the terminal

We'll be using the terminal to download data, using a program called `curl` and interact with Python. Go to [ncbi genome](https://www.ncbi.nlm.nih.gov/genome/?term=Aspergillus+nidulans+FGSC+A4). Download the proteins of that organism using the link below (also reachable  by clicking on the **protein** link). `gunzip` extracts the *compressed file*.

```bash
curl -O https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/149/205/GCF_000149205.2_ASM14920v2/GCF_000149205.2_ASM14920v2_protein.faa.gz
gunzip GCF_000149205.2_ASM14920v2_protein.faa.gz
```

## Fasta format

`.fasta` or `.faa` file are used to collect (mostly protein) sequences. They start with an *identifier line* marking the beginning with `>`. On the following lines you can see the protein sequence in *one letter code* until the next record starts (`>`).

```
>XP_647833.1 hypothetical protein AN0001.2 [Aspergillus nidulans FGSC A4]
MVITDRLTKGVILEGMSEIDSESVAWALVRVLISKHGIPKAITSDRGSQFTRVSPFYLSYRYNLSLFSPTKEVEQLAEEP
AKSPIQKGEAIIQKVKEALD
>XP_647834.1 hypothetical protein AN0002.2 [Aspergillus nidulans FGSC A4]
MGADILAKSKYICWILKAITSDRGSQFTRVSPFYLSYGYNLSLFTPTEEVEHLAEEPTKSPIQKGEAIVQKVKEALDWAQ
ASMAYSQQNTENQANKHRSPATNYQVGDKVWLSLKNIRTDQPSKKLDWKNTKYEVIGLVGSHAVQLNTPPGIHPVFHVDL
LWLASSDPLPSQKNNDSQPPSIMVNGEEEYMVEKILDKRRRRYGRGHRLEYLVKWSGYAQPTWEAATALEEVQALDEWLD
HLSDSAKACAVLKARFLLPNIQGFIQQRIQQAGDSQSSQTYIIAAIVHDLSRRIFLSKRAPGEYQMPSSSTCRHI
```

# Getting started with python

In Python, there are several data types or objects:

* `"Strings"` represent text enclosed by `"` or `'`.
* `1` are **integers** (whole numbers)
* `variables` are **not enclosed with** `"` or `'` and used to store e.g. **strings** or **integers**.
* `#` is only a comment and will not be executed (see below).

E.g. we would like to assign a dna sequence and store it in a variable called `dna_sequence` we would enter the following into the *terminal*.

```python
dna_sequence = 'GTGTCACTTTCGCTTTGGCAGCAGTGTCTTGCCCGATTGCAGGATGAG'
```

### Important objects

**Lists** represented as **square brackets** `[]` are used to store things in order. You can access a list by *index* or *append* elements. Copy paste line for line into your python session execute:

```python
storage = ["a", "b", "c"]  # store "a", "b", "c" in the list called storage
len(storage)  # Return the "length" of the list
storage[0]  # Return value of storage at index 0, i.e. "a"
storage[1]  # Return value of storage at index 1, i.e "b"
storage[-1]  # Return the last element
storage[1:]  # Return all elements starting from the "1st"
storage.append("d")  # Append "d" to storage
len(storage)
print(storage)  # print all values of storage
```

**Dictionaries** represent as **curly braces** `{}` a storage for *fast retrieval*. They consist of *key*, *value* pairs.

> The protein sequences were truncated for better visibility!

```python
proteins = {"AN0001.2": "MGADILAKSKYICWILKAITSDRGSQFTRVSPFYLSYGYNL",
            "AN0002.2": "MGADILAKSKYICWILKAITSDRGSQFTRVSPFYLSYGYNLSL"}

proteins["AN0001.2"]  # "MGADILAKSKYICWILKAITSDRGSQFTRVSPFYLSYGYNL"

# We can add more values using a different syntax
# We cannot just append (like with the list), we need a key and a value:

proteins["AN0003.2"] = "MGADILAKSNLSL"  # adding another key:value pair
```

In general: Use *lists* if you want to work on all elements of it and use *dictionaries* if you want to look up certain elements quickly by their identifier.

### Imports

`import <package_name>` enables us to use functions from packages. In the snippet below we are using the `os` package to list the contents of the current directory:

```python
import os
print(os.listdir)
```

### BioPython

We'll be using the BioPython package during the project. Extensive documentation can be found [here](https://biopython.org/wiki/Documentation). For the project, the most important functions consider the reading of biological sequence data.

```python
from Bio import SeqIO

records = []

for r in SeqIO.parse("Aspergillus_nidulans_FGC4.gbff", "fasta"):
    records.append(r)

```
