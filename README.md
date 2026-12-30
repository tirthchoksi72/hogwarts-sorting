# Hogwarts Sorting & Grading Simulation

> 📦 **Migrated from [@Tirthchoksi22](https://github.com/Tirthchoksi22/hogwarts-sorting)**: this is my own project, moved here from my original GitHub account. I lost access to that account after losing its security credentials (2FA/recovery), so I've moved all my repositories to this new account, [@tirthchoksi72](https://github.com/tirthchoksi72). The full commit history is preserved, and you can compare it with the original repo.


![Hogwarts](./Hogwarts_project/Hogwarts.png)

A Python command-line program that sorts students into Hogwarts houses based on a characteristic, and assigns each one a school grade from their birth year. It can process a whole CSV of students or sort a single person interactively.

## Features

- **House sorting** by characteristic:

  | House | Characteristics |
  |---|---|
  | Gryffindor | courage, loyalty, adventure, confidence |
  | Hufflepuff | patience, dedication, honesty, smartness |
  | Ravenclaw | wisdom, creativity, perfectionism |
  | Slytherin | ambition, competitive, leadership, knowledge |
  | No House | anything else |

- **Grade calculation:** `grade = (2022 − birth year) − 5`.
- **CSV mode** reads an input CSV and writes the results to an output CSV.
- **Interactive mode** prompts for name, characteristic and birth year when you run it without arguments.
- **Input validation** for argument count and `.csv` file extensions, plus a friendly message for missing files.

## Requirements

- Python 3.x, standard library only (`csv`, `sys`)

## Usage

```bash
git clone https://github.com/tirthchoksi72/hogwarts-sorting.git
cd hogwarts-sorting
```

### CSV mode

Prepare an input file such as `students.csv`:

```csv
name,characteristic,birthdate
Harry,courage,2010
Hermione,wisdom,2011
Draco,ambition,2010
```

Run:

```bash
python Hogwarts_project/project.py students.csv sorted.csv
```

The output, `sorted.csv`:

```csv
name,house,Grade
Harry,Griffindor,Grade 7
Hermione,Ravenclaw,Grade 6
Draco,Slytherin,Grade 7
```

### Interactive mode

```bash
python Hogwarts_project/project.py
```

Answer `yes`, then enter your name, a characteristic and your birth year. If you were born before 2005, the Sorting Hat says you're too old to be admitted.

## Disclaimer

This is a fan-made project inspired by the world of Harry Potter. It isn't affiliated with or endorsed by J.K. Rowling or Warner Bros.
