# Heredity

A Python implementation of a Bayesian network that estimates the probability that
each person in a family has 0, 1, or 2 copies of a gene and whether they express
an associated trait.

The program combines known family relationships and observed trait evidence with
genetic mutation probabilities. It evaluates all possible assignments of genes
and traits, calculates each assignment's joint probability, and returns normalized
marginal probabilities for every person.

## Requirements

- Python 3
- No third-party packages

## Project Structure

```text
heredity/
├── heredity.py
├── README.md
└── data/
    ├── family0.csv
    ├── family1.csv
    └── family2.csv
```

## Usage

Run the program from the project directory and provide a family data CSV:

```powershell
python heredity.py data\family0.csv
```

Other included datasets can be used in the same way:

```powershell
python heredity.py data\family1.csv
python heredity.py data\family2.csv
```

The script prints the estimated gene and trait probabilities for each person.
Gene values represent the number of copies: `0`, `1`, or `2`. Trait values are
`True` or `False`.

## CSV Data Format

Each CSV file must contain the following columns:

```csv
name,mother,father,trait
Harry,Lily,James,
James,,,1
Lily,,,0
```

- `name`: Unique name of the person.
- `mother`: Mother's name, or blank for a person with no listed mother.
- `father`: Father's name, or blank for a person with no listed father.
- `trait`: `1` if the trait is known to be present, `0` if known to be absent,
  or blank if unknown.

Both parents should be blank for a person at the start of a family pedigree.
Otherwise, both parent names should match names in the CSV file.

## Probability Model

The model uses the following probabilities:

- A person has 0, 1, or 2 copies of the gene according to unconditional
  probabilities of `0.96`, `0.03`, and `0.01`, respectively.
- Gene inheritance is based on each parent's number of gene copies.
- A child inherits a gene with probability `0.5` from a parent who has one copy.
- A parent with two copies passes a gene with probability `0.99`.
- A parent with no copies passes a gene only through mutation, with probability
  `0.01`.
- Trait probabilities depend on gene count:

| Gene copies | Present trait | Absent trait |
|---|---:|---:|
| 0 | 0.01 | 0.99 |
| 1 | 0.56 | 0.44 |
| 2 | 0.65 | 0.35 |

## How It Works

1. Load family relationships and known trait information from the CSV file.
2. Generate every possible assignment of people to gene-copy and trait sets.
3. Discard assignments that conflict with the known trait evidence.
4. Calculate the joint probability of each valid assignment.
5. Add each assignment's probability to the matching marginal totals.
6. Normalize the totals so they represent probabilities.
