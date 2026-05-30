# Trait-based Plugin Registry

## Description
Define a trait for a small command plugin (e.g., `run(&self, args: &[String]) -> Result<String>`). Register 2+ implementations in a `HashMap` keyed by name. Demonstrate dynamic dispatch and error propagation.

## Grading Rubric
- Trait defines plugin contract with Result return type
- At least two distinct plugin implementations registered
- Main dispatches by name without unwrap on user input
- cargo test covers success and unknown-plugin paths
