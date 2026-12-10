# Python Basics

Open the lessons in order. The setup lesson is a list of terminal commands. Later lessons run in a notebook with Shift+Enter.

## 00 — Setup

0. [Setup](00_python_setup/00_learn_setup.ipynb) — Visual Studio Code, Python, a hello-world virtual environment, then Cursor and Git through the first push, branch, and merge conflict

## 01 — Python fundamentals

1. [How Python reads your code](01_python_fundamentals/01_learn_python_basics.ipynb) — names, indentation, lines, and types
2. [Variables, types, and input](01_python_fundamentals/02_learn_variables_and_data_types.ipynb) — storing values, converting types, and reading the keyboard
3. [Operators](01_python_fundamentals/03_learn_operators.ipynb) — arithmetic, comparison, and logic
4. [Conditionals and loops](01_python_fundamentals/04_learn_conditionals_and_loops.ipynb) — decisions, repetition, and stopping a loop early

## 02 — Python data structures

5. [Lists](02_python_data_structures/05_learn_lists.ipynb) — ordered collections you can change
6. [Tuples](02_python_data_structures/06_learn_tuples.ipynb) — ordered collections you treat as fixed
7. [Sets](02_python_data_structures/07_learn_sets.ipynb) — unique items, with no position
8. [Dictionaries](02_python_data_structures/08_learn_dictionaries.ipynb) — values stored under keys

## 03 — Python functions

9. [Functions](03_python_functions/09_learn_functions.ipynb) — defining functions, return values, lambda, map, and filter

## 04 — Files and exceptions

10. [Files](04_python_files_and_exceptions/10_learn_files.ipynb) — reading, writing, and appending text files
11. [Exceptions](04_python_files_and_exceptions/11_learn_exceptions.ipynb) — catching errors, else, and finally

## 05 — Packages and modules

12. [Imports](05_python_packages_and_modules/12_learn_imports.ipynb) — using math, numpy, and random
13. [Packages](05_python_packages_and_modules/13_learn_packages.ipynb) — your own module, plus two terminal scripts
14. [Standard library](05_python_packages_and_modules/14_learn_standard_library.ipynb) — files, JSON, CSV, dates, and text patterns

## 06 — Object-oriented programming

15. [Classes](06_python_object_oriented_programming/15_learn_classes.ipynb) — objects, attributes, and methods
16. [Inheritance](06_python_object_oriented_programming/16_learn_inheritance.ipynb) — one parent with `super()`, two parents by name
17. [Polymorphism and encapsulation](06_python_object_oriented_programming/17_learn_polymorphism_and_encapsulation.ipynb) — shared method names and private attributes
18. [Magic methods](06_python_object_oriented_programming/18_learn_magic_methods.ipynb) — `__str__`, `__repr__`, `__add__`, and `__eq__`
19. [Custom exceptions](06_python_object_oriented_programming/19_learn_custom_exceptions.ipynb) — your own exception class

## 07 — Iterators, generators, and decorators

20. [Iterators](07_python_iterators_generators_and_decorators/20_learn_iterators.ipynb) — one song at a time with `next`
21. [Generators](07_python_iterators_generators_and_decorators/21_learn_generators.ipynb) — `yield` pauses a function and continues later
22. [Decorators](07_python_iterators_generators_and_decorators/22_learn_decorators.ipynb) — extra steps around a function, including a decorator that takes an argument

## 08 — Logging

23. [Logging](08_python_logging/23_logging.ipynb) — tea-shop messages from debug through critical, saved in `app.log`

## 09 — Threads, processes, and asyncio

For lessons 24–28, open the notebook for the picture, then run the matching script from that folder with `python filename.py`. Run lesson 28.1 directly in its notebook with Shift+Enter.

24. [Threads](09_python_threads_and_processes/24_learn_threads.ipynb) — two workers start together, and `join` waits
25. [Processes](09_python_threads_and_processes/25_learn_processes.ipynb) — separate programs, started only when you run the file
26. [Thread pool](09_python_threads_and_processes/26_learn_thread_pool.ipynb) — `map` for many tasks and `submit` for one call
27. [Process pool](09_python_threads_and_processes/27_learn_process_pool.ipynb) — the same pool, with one process per task
28. [One value per call](09_python_threads_and_processes/28_learn_fetching_pages.ipynb) — `map` passes one whole value into each call
    - 28.1 [Asyncio: a classroom quiz timer](09_python_threads_and_processes/28_01_learn_asyncio.ipynb) — timed reminders with `await`, `create_task()`, and `gather()`

## 10 — Data validation

29. [Pydantic](10_python_data_validation/29_learn_pydantic.ipynb) — a student form checks the name, age, mark, and address

## 11 — A web page with Flask

Open the notebook for the picture. Then run the script from that folder with `python 30_learn_flask.py`.

30. [Flask](11_python_web_with_flask/30_learn_flask.ipynb) — a class register with a page, a form, and a JSON list

## 12 — Testing

31. [pytest](12_python_testing/31_learn_pytest.ipynb) — a `MarkBook` for Issath, created in a fixture, with tests for `add`, `total`, and `passed`

## 13 — uv and Ruff

32. [uv](13_python_uv_and_ruff/32_learn_uv.ipynb) — install uv, then `uv run` uses the project environment
33. [Ruff](13_python_uv_and_ruff/33_learn_ruff.ipynb) — check a score file, apply `--fix`, then format the tidy version
