# AWS Cloud Institute Notes

This repository contains my personal notes for the AWS Cloud Institute program, built with [Hugo](https://gohugo.io/) and the [Hextra](https://imfing.github.io/hextra/) theme.

## Site Structure
The notes are organized hierarchically:
- **Semesters**: Top-level grouping.
- **Courses**: Individual courses within a semester.
- **Weeks**: Detailed weekly notes.

## Deployment
The site is automatically deployed to GitHub Pages via GitHub Actions on every push to `main`.

## Local Development

1.  Clone the repository:
    ```bash
    git clone --recurse-submodules https://github.com/mandloideep/aci.git
    ```
2.  Run the Hugo server:
    ```bash
    hugo server
    ```
3.  Visit `http://localhost:1313`.

## Guidelines
For internal maintenance and structure rules, refer to [GUIDELINES.md](./GUIDELINES.md).
