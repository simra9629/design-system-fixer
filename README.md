# Design System Fixer

A browser-based tool that analyzes, evaluates, and improves UI design systems, focusing on color palettes, typography, and usability.

---

## Overview

Design systems often look visually appealing but fail in structure, resulting in poor contrast, weak hierarchy, or inconsistent usage.

This tool evaluates how colors and typography behave in real UI scenarios. It assigns semantic roles, detects usability and accessibility issues, and provides actionable improvements.

---

## Key Features

### Color System Analysis

* Contrast scoring based on WCAG principles
* Accessibility evaluation (AA / AAA levels)
* Palette harmony analysis
* Detection of conflicting or weak color relationships

### Semantic Role System

* Assign roles such as background, surface, text, and accent
* Link roles to palette colors or custom values
* Evaluate design systems based on roles instead of raw colors

### Auto-Fix Engine

* Generates multiple improvement suggestions
* Enhances contrast, hierarchy, and balance
* Allows selective application of fixes
* Supports locking important colors

### Goal Mode (Strict vs Expressive)

* Strict mode prioritizes accessibility and structure
* Expressive mode allows more stylistic flexibility

### System Quality Scoring

* Evaluates contrast, accessibility, hierarchy, harmony, and typography
* Provides real-time score updates
* Tracks improvements and regressions

### Heatmap and Accent Strength

* Visualizes color usage across the system
* Identifies unused, balanced, and dominant colors
* Measures accent dominance and impact

### Stress Testing

* Generates simulated UI layouts
* Evaluates system performance in real usage conditions
* Detects hidden issues in contrast and hierarchy

### Simulation Tools

* Color blindness simulation
* UI preview components
* Multi-scenario contrast testing

### Typography Analyzer

* Font pairing evaluation
* Heading and body contrast checks
* Basic compatibility scoring

### Preset System

* Prebuilt palettes for different styles
* Useful for quick starting points and experimentation

### Export System

* Structured output for colors and typography
* Designed for integration into development workflows

---

## How to Use

1. Add or generate a color palette
2. Assign roles to colors
3. Review the System Quality Score
4. Explore issues in the Issues & Insights section
5. Apply fixes or refine manually
6. Test the system using preview, simulation, and stress tools

---

## Tech Stack

* HTML
* CSS
* Vanilla JavaScript

Built as a single-file application without frameworks.

---

## Project Background

This project originated from the idea of recreating a paid design tool.

During development, it evolved into a more comprehensive system that focuses on evaluating design decisions rather than simply generating palettes. It emphasizes both usability and creative flexibility, while simulating real UI behavior.

---

## Notes

* Runs entirely in the browser
* No installation required — open `index.html` to use
* Fully client-side

