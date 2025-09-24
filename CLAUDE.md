# Docker Container Environment

This Claude instance is running inside a Docker container with a specific directory structure:

## Directory Structure

- **`/output`** - Primary working directory where Claude should build and create all project files
- **`/input`** - Reference directory containing contextual files, examples, and repositories

## Input Directory Purpose

The `/input` directory serves as a contextual reference library that may contain:

- Example repositories that demonstrate preferred code styles and patterns
- Reference implementations to guide architectural decisions
- Documentation and specifications for the target project
- Sample files or directories that provide implementation context

## Working Guidelines

- **Always build in `/output`** - This is the primary workspace for all deliverables
- **Reference `/input` for context** - Use files in `/input` to understand:
  - Code style conventions from example repos
  - Architectural patterns to follow
  - Implementation approaches and best practices
- **Adapt to provided examples** - When `/input` contains reference repositories, study their:
  - File structure and organization
  - Coding conventions and style
  - Technology stack and dependencies
  - Testing approaches and configuration

This environment is designed to provide Claude with rich contextual information while maintaining a clean separation between reference materials and the actual work output.

## Important: File Persistence

**CRITICAL**: Only files in `/output` are persisted between sessions. Any work, documentation, or changes must be saved to `/output` to be available in future sessions. Files created outside `/output` will be lost.

## Current Project Context

The `/output` directory contains the working project. Anlayze the output directory before you begin working to understand the project that the user is working on. You can create an `/output/CONTEXT.md` file if needed to store this context for later.
