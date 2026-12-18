# Testing and Validation

Contains the existing validation/security utility classes and a testing guide. The uploaded project did not contain any Java test source files, so this package documents that gap rather than claiming tests already exist.

## Repository layout
All original file paths are preserved under `CivicSense/`. This is a logical source-code split, not an independently deployable microservice or separately compilable Maven project.

## Combining the four engines
Extract all four ZIP files into the same parent directory. They intentionally retain the original `CivicSense/` paths; common project files (`README.md`, `SETUP.md`, and `backend/pom.xml`) are included in each archive for reference and are identical. Keep one copy of each when extracting.

## GitHub
For a working repository, combine all four engines first and push the resulting complete `CivicSense/` project. Do not push only one engine ZIP if you expect the application to build and run.
