# Encapsulation Smart Door System

## Overview

This repository contains a Python implementation of a Smart Door Access System for UMaT administrative staff.

The project demonstrates the Object-Oriented Programming (OOP) concept of **Encapsulation** by protecting staff access codes from direct modification.

## Features

- Staff class with:
  - Public attribute: `s_name`
  - Private attribute: `__access_code`
- Uses Python's `@property` decorator instead of traditional getter and setter methods.
- Validates access code length before updating.
- Displays staff information.
- Demonstrates secure access code management.

## Files

- `staff.py` – Main Python program
- `README.md` – Project documentation

## Example

```python
staff1 = Staff("Ama Mensah", "UMAT123")
print(staff1.access_code)

staff1.access_code = "ADMIN456"
staff1.display_info()# Smart_Door_Access_System
