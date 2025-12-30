---
name: code_reader
type: knowledge
version: 1.0.0
agent: CodeActAgent
triggers: []
---

# Code Reader Microagent

This microagent helps with reading and understanding the Activiti codebase.

## Purpose

The purpose of this microagent is to assist in reading and analyzing code within the Activiti repository. It provides guidance on navigating the codebase, understanding the project structure, and comprehending the implementation details.

## Repository Structure

The Activiti repository is organized as follows:

- **modules/**: Contains the main source code modules for Activiti
- **distro/**: Distribution-related files and configurations
- **eclipse/**: Eclipse IDE configuration files
- **qa/**: Quality assurance and testing resources
- **scripts/**: Utility scripts for the project
- **tooling/**: Development tooling configurations
- **userguide/**: User documentation and guides
- **pom.xml**: Maven project configuration file

## How to Use

When reading code in this repository:

1. **Explore the modules directory**: The main source code is located in the `modules/` directory. Each module represents a specific component of the Activiti workflow engine.

2. **Understand the Maven structure**: This is a Maven-based project. The `pom.xml` file at the root defines the project structure and dependencies.

3. **Check the userguide**: For understanding the intended functionality, refer to the `userguide/` directory.

4. **Review test cases**: Test cases in the `qa/` directory can help understand expected behavior and usage patterns.

## Code Analysis Tips

- Start with the main entry points and work your way through the call hierarchy
- Pay attention to interfaces and their implementations
- Look for configuration files to understand how components are wired together
- Use the project's documentation to understand the domain concepts
