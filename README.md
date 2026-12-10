# Number Toolkit v2

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.6%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Type-CLI%20Project-green" alt="CLI Project">
  <img src="https://img.shields.io/badge/Level-Intermediate-orange" alt="Intermediate">
</p>

A small Python command-line tool that takes a number and tells you its square, its square root, and a random number between 1 and 10.

This is the second version of the project. It is still simple on purpose, but it is more careful about input and nicer to use.

## What it does

Enter any number and the program shows:

- the number itself
- its square (calculated with a lambda function)
- its square root (only when the number is zero or positive)
- a random whole number from 1 to 10

## What's new in version 2

- **Input validation.** If you type something that isn't a number, the program asks again instead of stopping.
- **Safer number handling.** Values like `nan` and `inf`, which Python accepts as floats, are rejected.
- **Clearer output.** Numbers are shown cleanly, with commas and no trailing zeros. Square roots are rounded to four decimal places.
- **Friendly message for negative numbers.** Instead of an error, it explains that a square root isn't available.
- **Run it again.** After each result you can enter another number without restarting.
- **Tidier code.** The logic is split into small functions with a `main()` entry point.

## Getting started

You need Python 3.6 or newer. There is nothing to install, because the program only uses the standard library.

```bash
git clone https://github.com/Rammal-Ahmed/number-toolkit.git
cd number-toolkit
python number_toolkit.py
```

## Example

```
=== Number Toolkit v2 ===

Enter a number: 12.5

----- Results -----
Number           : 12.5
Square           : 156.25
Square Root      : 3.5355
Random (1 to 10) : 7
-------------------

Try another number? (y/n): n

Thanks for using Number Toolkit. Goodbye!
```

Negative numbers are handled too:

```
Enter a number: -9

----- Results -----
Number           : -9
Square           : 81
Square Root      : Not available for negative numbers
Random (1 to 10) : 3
-------------------
```

## What I practiced

- `math` and `random` from the standard library
- lambda functions
- `try` / `except` for input handling
- `while` loops and small reusable functions
- formatted strings (f-strings)

## Project structure

```
number-toolkit/
├── number_toolkit.py
└── README.md
```

## 👤 Author

# **Rammal Ahmed**

**AI & Data Science Enthusiast** | **Microsoft Dynamics 365 CRM Developer** | **Power Platform** | **UI/UX Designer** | **Graphic Designer & Illustrator**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/rammal-ahmed-58184b325)
[![GitHub](https://img.shields.io/badge/GitHub-Rammal--Ahmed-181717?style=flat&logo=github)](https://github.com/Rammal-Ahmed)


<div align="center">
<p align="center">

  If you found this useful, consider giving it a star ⭐
  
  🌱 More projects and practical exercises coming soon
</p>

**✨ I truly value your feedback and welcome any suggestions for improvement 💬**

**💡 Always open to fresh perspectives, constructive feedback, and new ideas 🤝**


## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details



*Developed as part of my Python programming practice*



**Project Status:** Completed

</div>
